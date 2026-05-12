# From Failing Builds to Fixed PRs in Minutes: An Autonomous CI Remediation System

*A technical white paper on the architecture of a three-stage agentic pipeline that parses 700MB build logs, ranks root cause files, and generates code fixes — covering the design patterns, tradeoffs, and engineering decisions behind a system that gets cheaper with every build it processes.*

---

A CI build fails. A developer context-switches out of feature work. They open the build logs — sometimes thousands of lines, sometimes hundreds of megabytes — scroll to find the actual error, cross-reference it with their recent changes, diagnose the root cause, write a fix, push, and wait.

This happens thousands of times a day across large engineering organizations. A surprising number of these failures are *repetitive*: the same dependency conflicts, the same compilation errors, the same test failures caused by the same kinds of mistakes. The human-in-the-loop overhead for each instance is disproportionate to the complexity of the fix.

This raises an interesting systems design question: **can we build a pipeline that automates the diagnosis-to-fix workflow for CI failures — and does it get cheaper as it processes more builds?**

> **The thesis of this paper:** *"The quality of an autonomous CI remediation system is determined more by the quality of its context engineering than by the choice of LLM model."*

That thesis informed every design decision in this system. The LLM is the smallest part of the architecture — three of every four engineering hours went into the upstream context pipeline (log extraction, file ranking, memory retrieval) and the downstream learning loop (PR validation, chain continuation, knowledge capture). The result is a system where token cost decreases over time as the knowledge base grows, not a system that pays the same per-build cost forever.

This white paper covers the architecture of a three-stage remediation pipeline, the design patterns behind each stage, the concrete tradeoffs we navigated, and — critically — the approaches we tried and abandoned. The goal isn't to present a finished product but to share the engineering decisions and their outcomes.

---

## What Others Are Doing

We didn't build this in a vacuum. Several companies are tackling the same problem, each with a different philosophy.

**Google Jules** operates as a general-purpose asynchronous coding agent that also handles CI failures. When a build breaks, Jules can auto-detect the failure, generate a fix, and resubmit — tightly integrated with GitHub Actions and powered by Gemini. Its strength is deep model integration. Its gap, from our perspective: there's no public documentation on whether it learns from past fixes to avoid repeated work.

**Stripe's Minions** are production-proven at serious scale — over 1,000 PRs merged per week. Their architecture uses a three-tier feedback loop: local linters run in under 5 seconds, then selective CI runs only relevant tests, and if something still fails, the error goes back to the agent. They use "Blueprints" — structured patterns that act as domain-specific guardrails — and carefully curate ~15 relevant tools from a catalog of 400+. The tradeoff: Minions are deliberately one-shot. They attempt 1-2 fixes max and then hand back to a human. There's no iterative learning across builds.

**LogSage**, presented at ASE 2025, is the first end-to-end LLM-powered framework for CI/CD failure detection and remediation in academic literature. It uses RAG for historical fixes combined with LLM tool-calling, achieving 98% precision and 38%+ F1 improvement over baselines. It's rigorous research — but a prototype, not a production system.

We took a different path. Our system is purpose-built for CI remediation — not a general coding agent repurposed. It implements iterative learning, getting cheaper with every processed build. And when a fix fails, the system retries on the same PR with an escalation threshold, rather than creating a new PR or giving up after one attempt.

| Dimension | Google Jules | Stripe Minions | Our System |
|-----------|-------------|----------------|------------|
| Error Extraction | GitHub Actions native | Existing CI signals | Custom parser (handles 714MB logs in 3.9s) |
| Root Cause ID | LLM reasoning | Blueprint-guided | 12-signal weighted scoring engine |
| Fix Generation | Gemini model | Custom LLM pipeline | Planner-Executor (LLM plans, code editor executes) |
| Learning | Not documented | Blueprints (static) | Semantic cache in Milvus (dynamic, per-build) |
| Iteration Strategy | Auto-resubmit loop | 1-2 attempts max | PR chain (up to 5 attempts, then escalation) |
| Cost Optimization | API pricing | Tool subset curation | Cache hits + token circuit breakers |

---

## The Architecture

The system is structured as a pipeline with three stages, each handling a distinct responsibility:

```mermaid
graph LR
    A[CI Build Fails] --> B["Error Post Processor<br/><b>(Go)</b><br/>What went wrong?"]
    B --> C["Ranking Engine<br/><b>(Python)</b><br/>Which files caused this?"]
    C --> D["AI Cortex<br/><b>(Python / LangGraph)</b><br/>How do we fix it?"]
    D --> E[Pull Request Created]

    style B fill:#e8f4f8,stroke:#2196F3
    style C fill:#fff3e0,stroke:#FF9800
    style D fill:#f3e5f5,stroke:#9C27B0
```

This decomposition emerged from a practical constraint: **you can't send a 700MB build log to an LLM.** Even if you could, the cost would be absurd and the signal-to-noise ratio terrible. The log is mostly `[INFO]` lines — the actual error might be 50 lines buried in 5 million.

So the pipeline progressively distills signal:
- **Stage 1** reduces a 700MB log to a structured error payload (a few KB).
- **Stage 2** reduces a diff of hundreds of files to the 5 most probable culprits.
- **Stage 3** receives a focused, evidence-rich context and generates a fix.

This brings several tangible benefits:

**Cost isolation.** Only Stage 3 calls an LLM. Stages 1 and 2 run deterministic algorithms at near-zero marginal cost. Early prototypes that sent raw logs directly to an LLM burned through token budgets rapidly with poor fix quality — the model couldn't find the signal in the noise.

**Independent evolution.** We can add new language parsers (Gradle, npm) to Stage 1 without touching the AI agent. We can tune the scoring weights in Stage 2 without redeploying anything else. Each stage has its own test suite and deployment cadence.

**Technology fit.** Go's memory model and I/O primitives are ideal for processing 700MB files at 40MB constant memory. Python's ML ecosystem is where LangGraph, Milvus clients, and LLM SDKs live. Using the right tool for each job avoids compromise.

**The tradeoff is operational complexity.** Three services means three deployments, three monitoring dashboards, and a contract between them that must stay in sync. We mitigate this with well-defined API schemas and shared integration tests, but it's real overhead compared to a single service. For teams with smaller build volumes, a single-service design might be the pragmatic choice — the decomposition pays off at scale where the cost and performance benefits compound.

### Distinguishing Design Choices

Several decisions in this architecture are non-obvious. They are the choices that — taken together — define the system's character.

| # | Choice | Why It Matters |
|---|--------|----------------|
| 1 | **Collective intelligence flywheel.** Every successful fix is embedded and stored in a vector memory; every new build queries that memory first via an exact-match (hash) + semantic (vector) dual layer. | The marginal cost per remediation **decreases over time**. The 1,000th build of a recurring error pattern is essentially free — a cache hit returns the proven plan with zero LLM tokens. Traditional copilots pay full cost on every invocation. |
| 2 | **Token economics as a first-class constraint, not an afterthought.** A compact YAML-like format (Toon) for LLM context, prompt-cache-friendly section ordering, bounded context windows, and progressive memory stripping under token pressure. | At organizational build volume, even a 20% per-call token reduction translates to meaningful infrastructure cost. We measured ~50–70% token reduction from Toon alone on representative payloads. |
| 3 | **Feedback-driven disclosure, not speculative retrieval.** When a remediation attempt fails, the *evidence* of that failure (real CI build output) enriches the next attempt. We do not eagerly pull more raw logs "just in case" the context might be insufficient. | This is the opposite of a common LLM design instinct ("fetch more context to be safe"). Eager retrieval pays expensive tokens on the assumption of failure; evidence-driven disclosure pays only when a real failure proves more context is needed. |
| 4 | **Dual-layer memory: exact-match cache + semantic search.** A SHA-256 hash of the normalized error pattern hits a deterministic O(1) cache; a miss falls through to vector similarity in Milvus. | The exact-match layer handles the long tail of recurring errors at near-zero cost. The semantic layer handles novel-but-similar errors. Together they cover the spectrum from "I've seen this exact thing" to "I've seen something like this." |
| 5 | **PR chain continuation as the reflection loop.** Instead of running a local simulated build to validate fixes, the system uses the real PR build (triggered by GitOps) as the source of truth. If the PR build fails, the next pipeline invocation detects the chain, enriches context with the previous failed attempt, and pushes a new commit to the same PR — up to 4 iterations. | The validation signal is the actual CI build, not a synthetic check. Pod restarts don't lose state (PR state lives in GitHub + Milvus). The reviewer sees one PR with the full remediation history, not five orphan PRs. |
| 6 | **Bounded label cardinality for observability at scale.** Custom Prometheus metrics use bounded label dimensions (error category, repo org, error sub-category, LLM caller) — no UUIDs, no error hashes, no unbounded values. High-cardinality drill-downs go to the Milvus side. | The system runs at ~3,260 series per pod against a 10,000-series ceiling — sustainable as the system grows. The original metrics design would have hit millions of series within weeks. |

<!-- [PLACEHOLDER: End-to-end example #1 — a real Maven failure walked through all three stages, showing the input log size, the extracted error payload, the ranked top-5 files, the generated plan, and the resulting PR. To be added.] -->

<!-- [PLACEHOLDER: End-to-end example #2 — a cache-hit scenario showing how a recurring failure pattern is resolved at near-zero LLM cost from semantic memory. To be added.] -->

<!-- [PLACEHOLDER: Production metrics — cache hit rate, average tokens per remediation over time (the flywheel curve), success rate by error category, mean time to fix, PR chain depth distribution. To be added.] -->

---

## Component 1: Error Post Processor & Extractor

The first component answers a single question: **What went wrong?**

It receives raw CI build logs — sometimes tiny, sometimes exceeding 700MB — and extracts the actionable error information: stack traces, compilation errors, test failures.

### The Design Inspiration

The foundational design question was:

> *"How do modern IDEs like VS Code and IntelliJ highlight errors in massive log files instantly?"*

We studied two systems and adapted their core ideas:

**VS Code uses TextMate Grammars** — a line-by-line state machine with state preservation between lines. It doesn't load the entire file into memory. It processes each line, updates its state, and only renders what's in the viewport.

We applied this insight: process build logs line-by-line with a state machine, preserve state between lines, use compiled regex patterns.

**IntelliJ distinguishes between Lexers and Parsers.** For code files, it builds a full Abstract Syntax Tree — expensive but necessary for semantic understanding. For log files, it uses a lightweight lexer — cheap tokenization without tree construction.

We applied this insight: build logs need pattern-based tokenization, not AST construction. Use a lexer approach.

### How It Works

**Two-Phase Processing.** Phase 1 is synchronous and fast (10-50ms): categorize the failure by the CI task name alone and return immediately. This unblocks the CI pipeline. Phase 2 is asynchronous: a background goroutine performs the deep log parsing with full stack trace extraction. CI systems need immediate feedback — deep analysis shouldn't block the critical path.

**Parser Registry.** A single generic parser trying to handle Maven, Gradle, npm, Docker, and Python logs would drown in pattern conflicts. "ERROR" means different things in each ecosystem. A Java stack trace looks nothing like a Python traceback or an npm `ERR!` block.

Instead, we use a **registry of technology-specific parsers**. Each parser declares which build tools it can handle. The registry selects the right parser based on the CI task name — and falls back to content-based detection (sampling the first 16KB) when keywords aren't sufficient.

```go
// Registry pattern: each parser declares what it can handle
func (r *Registry) GetMatchingParsers(taskName string) []Parser {
    var matches []Parser
    for _, parser := range r.parsers {
        if parser.CanHandle(taskName) {
            matches = append(matches, parser)
        }
    }
    return matches
}

// Content-based fallback when keywords aren't enough
func (p *MavenParser) CanParse(logPath string) bool {
    sample := readFileSample(logPath, 16384) // 16KB
    indicators := []string{"[error]", "build failure", "maven", "mvn"}
    return countMatches(sample, indicators) >= 2
}
```

The architecture is designed for incremental parser rollout. Each build tool — Maven, Gradle, npm, Docker, Python, Go — gets its own parser that implements the `Parser` interface and registers with the registry. The parsers share a common base (composition over inheritance in Go) for cross-cutting concerns like line iteration and context windowing, while encapsulating technology-specific error patterns, stack trace formats, and false positive heuristics. We validated the architecture with a Maven parser against 5,000 production logs; additional tool parsers follow the same structure and are being added incrementally.

**3-State Machine for Stack Trace Extraction.** The parser maintains three states: `Normal`, `InStackTrace`, and `InTestOutput`. Each line is processed exactly once. A 20-line sliding context window enables backward lookups — when we see a stack frame like `at com.walmart.Service.method()`, we can look back to find the exception that preceded it.

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> InStackTrace: Exception pattern detected
    Normal --> InTestOutput: Test output header detected
    InStackTrace --> Normal: Non-continuation line (emit trace)
    InStackTrace --> InStackTrace: Stack frame / "Caused by" / "... N more"
    InTestOutput --> Normal: End of test output
    InTestOutput --> InStackTrace: Exception inside test output
```

**Adaptive Reverse Reading.** Here's a key insight about CI build logs: across most build tools, the most important information — failure summaries, final error messages, test result aggregations — lives in the *last 1%* of the file. A 700MB log might have 699MB of progress output and 1MB of actual error content at the end.

So we read from the end first. Start with the last 8KB. Found `BUILD FAILURE`? Check if we have enough context. If not, expand to 16KB, then 32KB, doubling up to a maximum of 256KB. In typical cases, this avoids scanning 99% of the file.

**Memory-Mapped I/O.** Files larger than 50MB use `mmap` — the OS kernel manages the page cache, loading only the pages we actually access. Files under 50MB use a standard buffered reader with a 1MB buffer. The result: consistent ~40MB memory usage regardless of file size.

### Validated Performance

We ran this against **5,000 real production build logs** totaling **32.7 GB**:

| Metric | Value |
|--------|-------|
| Largest File Handled | 714.25 MB |
| Stack Traces Extracted | 522,676 |
| Avg Processing Time | 59 ms/file |
| Max Processing Time | 3.9s (714MB file) |
| Avg Memory Usage | ~40 MB (constant) |
| Space Complexity | O(1) — mathematically proven |

The O(1) space claim isn't marketing — it's provable. Memory at any point = buffer (1MB) + context window (2KB) + current trace (5KB) + accumulated results (~100KB) ≈ 2MB constant, regardless of whether the input is 1MB or 714MB.

<!-- [PLACEHOLDER: Chart — Processing Time vs. File Size scatter plot showing linear time, constant memory] -->

### Tradeoffs

**Incremental tool coverage.** The parser registry makes adding new build tools straightforward in theory. In practice, each ecosystem (Maven, Gradle, npm, Docker, Python) has its own error formats, its own notion of "stack trace," and its own false positive patterns. Writing a parser is a week of work; *validating* it against thousands of real logs is a month. The deliberate choice is to go deep on one tool at a time, validate thoroughly, and roll out incrementally rather than ship shallow parsers for five ecosystems simultaneously.

**Two-phase complexity.** The async Phase 2 means the caller gets an immediate response but doesn't immediately get the full parsed output. This required designing a callback/polling mechanism for downstream components. A simpler synchronous design would have been easier to debug but would have blocked the CI pipeline on large files — an unacceptable tradeoff for build orchestration.

**False positive filtering is hard.** Build logs often contain *expected* exceptions — test assertions that deliberately throw errors, mock configurations that log stack traces. Distinguishing "real error in production code" from "expected exception in test output" requires technology-specific heuristics that must be calibrated per build tool.

The contribution here is the cross-domain synthesis: IDE text-processing concepts (TextMate-style stateful line parsing, IntelliJ-style lexer-over-parser tradeoff) adapted to CI log parsing, with O(1) space validated on 700MB+ production logs. The individual primitives are textbook; the combination, tuned for build-tool semantics at this scale, is what made the rest of the pipeline possible.

---

## Component 2: Ranking Engine

The second component answers: **Which files most likely caused this failure?**

The AI Cortex (Component 3) can't receive the entire codebase or even the full git diff. That would be too expensive and too noisy — the LLM would waste tokens reasoning about irrelevant files. The Ranking Engine narrows the search space to the 5 most probable culprit files with supporting evidence.

### Inputs

1. **Git Diff**: The code changes from the specific commit (`git show <commitID>`). What did the developer actually change?
2. **Processed Error Logs**: Stack traces and build failure details from Component 1. Where is the build breaking?

### Parsing & Identification

The engine parses both inputs to understand "What changed?" and "Where is the error?":

- **Diff parsing** (via the `unidiff` library): Identifies every modified, added, or deleted file with the specific line numbers changed. This layer is language-agnostic.
- **Error parsing**: Language-specific modules read stack traces and compiler errors. The Java module is in production today — it reads standard stack traces, Maven compiler output, and automatically maps class names to file paths (`com.walmart.service.UserService` becomes `src/main/java/com/walmart/service/UserService.java`). A Python parser — handling `Traceback` blocks and module-path-to-file mappings — is actively in development. Each language gets its own parser module; the scoring logic above the parsing layer is universal, so adding a language requires only a new parser, not changes to the scoring algorithm.

### Deep Repository Analysis

Since the repository is cloned locally, the engine goes beyond surface-level matching:

**Import Analysis.** It checks whether the file that's crashing *imports* any file the developer modified. Example: you changed `Util.java`. The error is in `OrderService.java`. The engine discovers that `OrderService.java` has `import com.walmart.Util;` — creating a strong causal link that wouldn't be visible from the stack trace alone.

**Symbol Matching.** It extracts function and class names from the error message using regex patterns, then searches for those symbols in the diff. If the error says `NullPointerException in calculateTotal` and you modified the `calculateTotal` method, that's a strong signal.

### The Scoring Algorithm

Each file receives a score from 0 to 200+ based on 12 weighted signals:

```mermaid
graph LR
    subgraph Positive Signals
        A[Direct Hit +50] --> S[Total Score]
        B[Symbol in Diff +40] --> S
        C[Primary Error +40] --> S
        D[In Diff +30] --> S
        E[Imports Modified +30] --> S
        F[Near Modified +25] --> S
        G[Caused By +25] --> S
        H[In Errors +20] --> S
        I[Proximity +10] --> S
        J[Mention Bonus +5 to +25] --> S
    end
    subgraph Penalties
        K[Entry Point -30] --> S
        L[Noise -20] --> S
    end

    style A fill:#c8e6c9
    style B fill:#c8e6c9
    style C fill:#c8e6c9
    style K fill:#ffcdd2
    style L fill:#ffcdd2
```

| Signal | Points | What It Means |
|--------|--------|---------------|
| Direct Hit | +50 | The error occurred on the exact line that was modified |
| Symbol in Diff | +40 | A function/class mentioned in the error was modified |
| Primary Error | +40 | The file is at the top of the stack trace (crash origin) |
| In Diff | +30 | The file was changed in this commit |
| Imports Modified | +30 | The crashing file imports a file that was modified |
| Near Modified | +25 | The error is within 5 lines of a modification |
| Caused By | +25 | The file appears in a "Caused by" exception chain |
| In Errors | +20 | The file appears anywhere in any stack trace |
| Proximity | +10 | The error is within 20 lines of a modification |
| Mention Bonus | +5 (max +25) | Extra points for each additional mention across traces |
| Entry Point | -30 | Penalty for generic entry points like `Main.java` |
| Noise | -20 | Penalty if the file appears in >70% of all traces (framework noise) |

### Classification

The final score maps to a classification:

| Tier | Score | Interpretation |
|------|-------|----------------|
| **ROOT_CAUSE** | ≥ 80 | Almost certainly the source of the bug |
| **HIGH_SUSPECT** | 50-79 | Strong correlation, likely related |
| **POSSIBLY_RELATED** | 20-49 | Weak connection, worth checking |
| **SYMPTOM** | <20, appears in errors | Crashing because of bad data passed to it |
| **CLEARED** | <20, appears in diff | Changed but unrelated to the error |

### A Concrete Example

Suppose a developer modifies `UserService.java` at lines 45-50 and `Config.java` at lines 10-12. The build fails with:

```
java.lang.NullPointerException
    at com.walmart.service.UserService.getUser(UserService.java:47)
    at com.walmart.controller.UserController.handleRequest(UserController.java:23)
Caused by: com.walmart.config.ConfigException: Missing key 'user.timeout'
    at com.walmart.config.Config.get(Config.java:11)
```

Scoring for `UserService.java`:
- In Diff: +30 (it was modified)
- Primary Error: +40 (top of stack trace)
- Direct Hit: +50 (error at line 47, modification at lines 45-50)
- **Total: 120 → ROOT_CAUSE**

Scoring for `Config.java`:
- In Diff: +30 (it was modified)
- Caused By: +25 (in the "Caused by" chain)
- Direct Hit: +50 (error at line 11, modification at lines 10-12)
- **Total: 105 → ROOT_CAUSE**

Scoring for `UserController.java`:
- Not in diff: +0
- In Errors: +20 (appears in stack trace)
- **Total: 20 → SYMPTOM** (it's crashing, but it wasn't changed)

The top 5 files — with their git hunks, error line numbers, and scores — are sent to the AI Cortex.

### Tradeoffs and Limitations

**Language-specific parsing beneath language-agnostic scoring.** The scoring algorithm (12 signals, weighted sum) is universal. But the parsing beneath it — path mapping, stack trace formats, import resolution — is language-specific. Each new language requires a dedicated parser module. This is the same incremental rollout strategy as the Error Post Processor: validate one language thoroughly before moving to the next.

**Static weights.** The signal weights (+50 for Direct Hit, +40 for Symbol in Diff, etc.) were determined through manual analysis of past build failures, not through ML training. They work well for the failure patterns we've seen, but they may need tuning for different ecosystems. We considered learning optimal weights from historical data, but the labeled dataset was too small to train reliably. Static weights with manual calibration was the pragmatic choice.

**Top-5 cutoff.** Sending 5 files to the LLM is a tradeoff. Too few and you risk missing the root cause. Too many and you dilute the context with noise. Five was chosen empirically from analyzing our failure dataset. But when the root cause is outside the top 5, the AI Cortex has no way to recover short of requesting more files (which it currently can't do).

**Requires a clone.** Deep repo analysis (import checking, symbol matching) requires a local clone of the repository. This adds ~30-60 seconds of latency and disk I/O. We considered working purely from the diff and error logs, but the quality of rankings degraded significantly without import and symbol analysis. The clone cost is worth the accuracy gain.

### Why This Matters

The Ranking Engine is the **cost gate** of the entire system. By narrowing from potentially hundreds of changed files to 5 focused candidates, it reduces the LLM's context window dramatically. The AI Cortex receives a precise, evidence-rich input instead of a sprawling diff. This makes it both cheaper (fewer tokens) and more accurate (less noise to reason through).

---

## Component 3: AI Cortex — The Remediation Agent

The third component is the "brain." It receives the ranked context — top 5 suspect files with evidence — and generates a code fix.

But "generate a code fix" glosses over the hard part. The AI Cortex is built around **seven named design patterns**, each solving a specific challenge in autonomous code remediation.

### Pattern 1: Planner-Executor

A single LLM call that both reasons about the fix AND edits code produces inconsistent results. It conflates two very different cognitive tasks.

We decouple them:

- **The Planner** (a frontier LLM — Claude) analyzes the failure context and generates a precise, step-by-step remediation plan: "Edit file X at line Y," "Update dependency Z to version W."
- **The Executor** (a headless AI code editor) takes that plan and autonomously applies the code changes on the cloned repository.

The Planner operates on a focused context (~5K tokens) with domain-specific grounding. The Executor has access to the full codebase on disk. Neither needs to do the other's job.

```mermaid
sequenceDiagram
    participant RE as Ranking Engine
    participant P as Planner (LLM)
    participant E as Executor (Code Editor)
    participant GH as GitHub

    RE->>P: Top 5 files + error context + memory
    P->>P: Analyze failure, generate remediation plan
    P->>E: Structured plan (files, changes, verification)
    E->>E: Apply code changes on cloned repo
    E->>E: Run verification command
    alt Verification passes
        E->>GH: git push + Create PR
    else Verification fails
        E->>P: Error feedback
        P->>E: Revised plan (retry, max 5x)
    end
```

### Pattern 2: Grounding

General-purpose LLMs hallucinate when asked to fix CI failures. They suggest packages that don't exist, APIs that are deprecated, or changes to the wrong files.

The system's defense — its "moat" — is engineered context that **grounds** the LLM before it reasons:

- **Domain prompts**: Loaded from `.md` files at startup. These encode CI/CD expert knowledge, build system patterns, and tool usage best practices. The LLM doesn't need to figure out how a build tool works from scratch every time.
- **Ranked input**: The top 5 files from the Ranking Engine, complete with git hunks and error line numbers. The LLM sees exactly what changed and exactly where it broke.
- **Historical memory**: Past successful remediations for similar failures, retrieved from a vector database (Milvus). The LLM sees what worked before.

The LLM never sees a blank slate. Every invocation starts with domain rules + evidence + precedent.

### Pattern 3: RAG & Iterative Learning

The same types of failures recur across builds. Dependency version conflicts. Missing null checks. Incorrect API usage. Paying full LLM cost every time is wasteful.

We implement Retrieval-Augmented Generation with a semantic cache that **improves over time**:

- Every remediation — success or failure — is vectorized and stored in Milvus.
- When a new failure arrives, we query the cache two ways:
  - **Exact match** (via `error_pattern_hash`): If a confirmed-success match exists, return the cached fix immediately. **Zero LLM cost.** The fix is free.
  - **Semantic match** (COSINE similarity search, top_k=10): Retrieve similar past failures and inject them as enrichment context for the LLM.
- Retrieved vectors are filtered by confidence:
  - ≤ 0.5 similarity → discard (too dissimilar to trust)
  - 0.5–0.7 → LOW confidence
  - 0.7–0.9 → MEDIUM confidence
  - \> 0.9 → HIGH confidence
- Capped at 2 vectors per workflow to control token usage.
- Deduplicated by `remediation_hash` — if two past fixes are essentially the same approach, only one is kept.

The result: the system gets cheaper with every build it processes. Recurring failure patterns migrate from "full LLM reasoning" to "semantic enrichment" to "free cache hit."

<!-- [PLACEHOLDER: Diagram — Cost decay curve showing per-remediation cost decreasing over time as cache builds up] -->

### Pattern 4: Intelligent Summarization

On the 2nd or 3rd fix attempt for the same failure, the agent needs to know what already failed — otherwise it repeats the same mistake.

We summarize the last 2 failed attempts to explicitly state *"what did NOT work"*:

- **Recent failures** (last 1-2): Full LLM summarization — high quality, extracts the approach taken and why it failed.
- **Older failures** (3+): Regex-based extraction of the `## Problem` and `## Changes` sections from previous plans — zero LLM cost.

This negative context is injected into the next planning prompt. "The previous attempt tried changing the dependency version in `pom.xml`, but the build still failed because the API signature changed in the new version. Do not repeat this approach."

Simple concept. Measurably effective at preventing regression loops.

### Pattern 5: Structured Planning

Unstructured LLM output leads to ambiguous or incomplete fixes. "You should probably update the config file" is not actionable for an automated executor.

The Planner generates structured, validated plans:

- **Required sections**: Problem Analysis, Files to Change, Specific Changes, Verification Command.
- **Forbidden patterns**: Git commands, risk assessments, PR descriptions. The Planner reasons about the fix — it doesn't do ops.
- **Validation with retry**: If the generated plan doesn't meet the template (missing sections, forbidden content), it's regenerated. Up to a configurable number of attempts.

### Pattern 6: ReAct & Reflection via PR Chain Continuation

A single-pass fix often doesn't compile or pass tests. The ReAct pattern (Reasoning + Action) provides iterative self-correction — but we implement it differently from the textbook approach.

**The textbook approach** runs a local validation loop: apply fix → run a verification command → if it fails, enhance the context and revise. We initially built it this way, but a synthetic local build is a poor proxy for the real CI environment (network access, secrets, agent images, test data, infrastructure). A local "pass" did not reliably predict a real CI "pass."

**Our approach** uses the *actual* CI build of the remediation PR as the source of truth, with reflection happening across pipeline invocations rather than within one:

1. **Propose** — Generate a plan based on the grounded context.
2. **Apply** — Execute the plan using the autonomous code editor.
3. **Push** — Commit changes and open (or update) a remediation PR.
4. **Real CI validates** — GitOps automatically triggers a PR build against the remediation branch. This is the real validation signal, not a simulation.
5. **Reflect on the next invocation** — If the PR build fails, the GitOps webhook re-triggers our pipeline with the *same* `pr_url`. The system detects this is a chain continuation (same PR, previous attempt failed), enriches the next attempt's context with a `FAILED_PR_ITERATION_ALERT` summarizing what was tried and why it failed, and generates a revised plan.
6. **Iterate on the same PR** — The new attempt pushes additional commits to the same PR branch. The reviewer sees one PR with the full remediation history, not five orphan PRs.
7. **Escalate after 4 attempts** — If the chain reaches the threshold without success, the PR is marked for human review.

> **Note**: A local validation node exists in the graph today as a placeholder — it currently passes through. The implemented reflection loop is the cross-build chain continuation described above, which is the more reliable signal because it uses real CI infrastructure. The local validation node is a future optimization to catch obvious failures pre-push without paying the cost of a full CI build.

```mermaid
graph TD
    A[Grounded Context] --> B[Generate Plan]
    B --> C[Apply Changes via<br/>Autonomous Code Editor]
    C --> D[Push to PR Branch]
    D --> E[GitOps Triggers<br/>Real PR Build]
    E -->|Pass| F[PR Validated]
    E -->|Fail| G[GitOps webhook<br/>re-triggers pipeline]
    G --> H{Chain attempt<br/>&lt; 4?}
    H -->|Yes| I[Enrich context with<br/>FAILED_PR_ITERATION_ALERT<br/>from previous attempts]
    I --> B
    H -->|No| J[Escalate to Human]

    style F fill:#c8e6c9,stroke:#4caf50
    style J fill:#ffcdd2,stroke:#f44336
    style E fill:#fff3e0,stroke:#FF9800
```

### Pattern 7: Knowledge Capture & Caching

Successful fixes shouldn't be ephemeral. Every completed remediation is stored in Milvus with:

- The error embedding (for future semantic recall)
- The remediation plan text (for cache hits)
- Computed hashes (`error_pattern_hash` for exact matching, `remediation_hash` for deduplication)
- Success/failure status, updated by a background validation worker

A background worker runs every 5 minutes: it checks the build status of every open remediation PR. If the PR's build passes, the remediation is marked as confirmed successful — and becomes a free cache hit for future identical failures.

### The LangGraph Workflow

We implement this as a custom LangGraph `StateGraph` rather than using LangChain's `create_react_agent()` helper. The reasons are specific:

- We need multiple system prompts loaded from separate `.md` files (domain expertise, build patterns, tool guides).
- Long-term memory integration requires preprocessing before the LLM ever sees the context.
- Conditional routing: a cache hit should skip the LLM entirely, not just reduce its work.
- Token counting at each node enables the circuit breakers described below.

```mermaid
graph TD
    START([Start]) --> G[Grounding Node<br/><i>Load domain prompts,<br/>format context</i>]
    G --> M[Memory Retrieval Node<br/><i>Query Milvus, check cache,<br/>detect previous attempts</i>]
    M -->|Cache HIT<br/>exact match + confirmed success| R[Return Cached Fix<br/><b>0 LLM tokens</b>]
    M -->|Cache MISS| A[Agent Reasoning Node<br/><i>LLM generates plan<br/>with grounded context</i>]
    A --> T[Tool Node<br/><i>Execute tools<br/>ReAct loop, max 5 iter</i>]
    T --> S[Memory Storage Node<br/><i>Store remediation with<br/>hashes and embeddings</i>]
    S --> END([End])
    R --> END

    style R fill:#c8e6c9,stroke:#4caf50
    style A fill:#f3e5f5,stroke:#9c27b0
```

### Token Circuit Breakers

To keep costs bounded, a token counter runs after each LangGraph node. If the accumulated context exceeds a configurable threshold (~5,000 tokens per workflow), the system prunes in a strict order:

1. Remove **LOW** confidence vectors from long-term memory
2. Remove vectors with lower `success_rate`
3. Summarize all remaining vectors into a single condensed response
4. Remove all long-term memory entirely (last resort)

This ordered degradation ensures the highest-value context survives. A confirmed-successful, high-confidence past fix will outlive a low-confidence, unvalidated one.

### PR Chain Continuation — The Operational View

The conceptual reflection loop described in Pattern 6 is implemented through this concrete mechanism. Where most CI fixers create a new pull request for each attempt, we keep all attempts on a single PR by detecting the chain and pushing additional commits rather than opening new pull requests.

When Build A fails on `main`, the system creates PR #123 on a remediation branch. If PR #123's own build also fails, the GitOps webhook re-triggers our pipeline. The system detects that this build's `pr_url` matches an in-flight chain, retrieves the prior attempts from memory, and pushes a revised commit to the *same* remediation branch — PR #123 auto-updates.

```mermaid
sequenceDiagram
    participant Main as main branch
    participant Agent as AI Cortex
    participant PR as PR #123
    participant CI as CI Build

    Main->>CI: Build fails
    CI->>Agent: Trigger remediation
    Agent->>PR: Create PR #123 (fix attempt 1)
    PR->>CI: Build PR #123
    CI-->>Agent: Build failed
    Agent->>PR: Push commit (fix attempt 2)
    PR->>CI: Build PR #123 (updated)
    CI-->>Agent: Build failed
    Agent->>PR: Push commit (fix attempt 3)
    PR->>CI: Build PR #123 (updated)
    CI-->>Agent: Build passed ✅
    Note over PR: PR ready for human review
```

After 5 failed attempts on the same chain, the system stops and escalates to a human. This prevents infinite loops and runaway costs. Reviewers see one clean PR with the full remediation history — not 5 separate PRs cluttering the repo.

---

## LLM Gating: When NOT to Call the LLM

Cost discipline is built into the architecture, not bolted on as an afterthought. Before the AI Cortex's LLM is invoked, failures pass through multiple gates. We'll be transparent about which are live and which are still planned.

### Live Gates

**Gate 0: Known-Cause Pruner.** If the `error_pattern_hash` matches a remediation that has been confirmed successful by the background validation worker — return the cached fix immediately. Zero LLM tokens. Zero cost. This gate alone makes recurring failures free.

**Gate 1: Novel Filter (Deduplication).** A hybrid TTLCache (local, sub-millisecond) + Milvus (cross-pod coordination) prevents duplicate remediation of the same failure. If Pod A is already processing this failure, Pod B skips it. The failure signature is marked as "attempted"; subsequent occurrences reuse the result within a configurable TTL window.

**Gate 2: Active PR Deduplication.** If an open pull request already exists for the same repository + branch + job combination, skip remediation entirely. Don't generate a second fix for something that already has one in review.

**Gate 3: Chain Escalation.** If a PR chain has accumulated ≥5 failed attempts, stop. Escalate to a human. The agent has exhausted its budget for this particular failure. Continuing would waste resources.

### Partially Implemented

**Flaky/Transient Filter.** A similarity threshold (0.50) filters out noise, and non-retryable errors are detected. Full flake scoring — tracking a per-test flake rate and skipping known-flaky failures — is designed but not yet implemented.

**Budget & Throttle.** The chain escalation threshold acts as a per-signature throttle. Per-organization and per-repository daily budgets (max expensive LLM runs per day) are designed but not yet enforced.

### Planned

**Impact Filter.** Prioritize trunk and release branches over feature branches. A failure on `main` is more urgent than a failure on `feature/experiment-xyz`. Designed, explicitly marked as TBD.

**Ownership Filter.** Only remediate failures that someone has actually looked at in the last N hours. If no one has opened the failure page, don't spend LLM tokens fixing something no one cares about. Designed, not yet implemented.

<!-- [PLACEHOLDER: Funnel diagram showing failure count at each gate stage, with implemented gates solid and planned gates dashed] -->

---

## Tradeoffs, Failures, and Hard-Won Lessons

Building this system was not a straight line. Several design choices that seemed obvious turned out to be wrong, and several "temporary hacks" turned out to be the right call. Here's what we learned.

### What Didn't Work: The Approaches We Abandoned

**Attempt 1: Send raw logs directly to the LLM.** Our earliest prototype did exactly this — dump the build log (or a large chunk of it) into a prompt and ask the LLM to diagnose and fix. Results:
- On small logs (<1MB), it worked surprisingly well for simple errors.
- On large logs (>10MB), the model drowned in noise. Most of the context window was filled with irrelevant `[INFO]` lines.
- Token costs were unsustainable: a single 50MB log chunk cost more than dozens of focused remediations.
- Fix quality was poor: the model would hallucinate file paths, suggest dependencies that didn't exist, or fix the wrong file.

This failure is what motivated the three-stage pipeline. **The LLM is powerful but expensive — it should only see pre-digested, high-signal context.**

**Attempt 2: Let the LLM identify root cause files.** Before building the Ranking Engine, we tried having the LLM analyze the diff and error logs together to identify which files to fix. The problem: without deep repo analysis (import graphs, symbol matching), the LLM relied on surface-level pattern matching. It frequently identified *symptom* files (where the exception was thrown) rather than *cause* files (where the bug was introduced). A deterministic scoring engine with access to the full repo consistently outperformed LLM reasoning for this specific subtask.

**Attempt 3: Single-shot LLM for both planning and code editing.** Before the Planner-Executor split, we had one LLM call that was expected to both diagnose the issue and output the code fix. The results were inconsistent — the model would often produce a correct diagnosis but botch the code edit (wrong indentation, partial file content, syntax errors). Separating "think about what to fix" from "apply the fix mechanically" was the single highest-impact quality improvement.

**Attempt 4: Unbounded Prometheus labels.** Our initial metrics design used `ci_job_id`, `error_pattern_hash`, and `repo_name` as Prometheus labels. In testing, this produced millions of time series — far exceeding monitoring system limits. We had to redesign with bounded categories (15 error categories, 50 repo orgs, 12 sub-categories) to bring cardinality under control. This is a well-known pitfall, but we learned it the hard way. The redesigned metrics use ~3,260 total series across 18 custom metrics — 32.6% of the per-pod limit, with headroom for the system to grow without re-engineering observability.

### Design Decisions We Debated

**Semantic cache vs. key-value cache.** A simple KV cache (error hash → fix) would be faster and simpler. We chose a vector database (Milvus) because CI errors are rarely *exactly* identical — they often have different line numbers, timestamps, or slightly different stack traces. Semantic similarity search catches these near-misses that exact matching would miss. The tradeoff: Milvus adds operational complexity (deployment, indexing, tuning) that a Redis cache wouldn't. For teams processing fewer than 100 failures/day, a KV cache might be the right starting point.

**Ephemeral agents vs. persistent state.** We considered spawning a fresh agent for every build failure (stateless, simple) vs. maintaining persistent state across remediations (complex, but enables learning). We chose persistent state — stored in Milvus — because the learning loop is the core value proposition. But it introduced challenges: stale vectors, deduplication complexity, and eventual consistency between pods. A Memory Manager component (planned) will handle vector lifecycle.

**Event-driven vs. tool-based architecture.** The AI Cortex uses event-driven communication (LangGraph state flow) rather than having the LLM invoke tools for database operations. This avoids DB update contention between the LLM's tool calls and background workers (like the PR validation worker) that also write to Milvus. The tradeoff: the workflow is more rigid — adding a new node requires modifying the graph, not just registering a new tool.

**Clone-and-fix vs. API-based editing.** We clone the full repository to a temp workspace before applying fixes. The alternative — using GitHub's API to create commits without a local clone — would be faster but limits what the code editor can do (no local compilation, no import resolution, no multi-file refactors that need file-system context). The clone adds 30-60 seconds of latency but enables the Executor to work with the full codebase.

### What Worked (and Why)

**The Planner-Executor split** was the single highest-impact design decision. When the LLM only has to reason about *what* to fix — not *how* to mechanically edit code — the quality of its analysis improves dramatically. The code editor handles indentation, syntax, multi-file edits with much higher reliability than inline LLM code generation.

**Grounding with domain prompts** cut hallucinations significantly. Without grounding, the LLM would frequently suggest build plugins that don't exist in the internal repository or API patterns from public libraries that differ from internal versions. The domain prompts encode "how things work here" — and the LLM doesn't have to rediscover it every invocation.

**Cache hits on recurring errors** are the system's best ROI story. Common failure patterns — dependency version conflicts, missing configuration keys, test setup issues — become free after the first successful remediation. The marginal cost of fixing a known error pattern is zero.

**Negative context injection** during retries was surprisingly effective. Simply telling the LLM "the previous attempt tried X and it failed because Y — do not repeat this approach" measurably reduced regression loops. Without it, the agent would repeat the same failed strategy 3-4 times before trying something different. With it, each attempt is genuinely novel.

**The Ranking Engine as a cost and quality gate.** Narrowing from hundreds of files to 5 focused candidates keeps the LLM's context small and precise. Less noise means better fixes *and* lower cost. This was validated by A/B comparison: sending all changed files vs. top-5 ranked files to the same LLM produced measurably different fix quality.

### What We'd Do Differently

**Parallelize parser rollout.** Validating parsers against production logs is the bottleneck — not writing them. Starting validation for multiple build tools in parallel (even if the parsers ship sequentially) would have accelerated coverage expansion.

**Invest in local pre-flight validation earlier.** The system today relies on the real PR CI build as the validation signal — which is the *correct* source of truth, but means a 5-15 minute round-trip per chain attempt. A lightweight local pre-flight step (compile the changed files, run directly affected tests) before pushing would catch obvious failures in seconds and reduce chain depth. We knowingly deferred this because real CI is the ground truth, but in retrospect, a pre-flight + chain-continuation combination would be ideal. The local validation node is wired into the graph today as a placeholder for exactly this future enhancement.

**Design the gating system from Day 1.** The gates were retrofitted after the core system was running. Without budget controls early on, initial testing consumed more LLM tokens than expected — especially on failures that turned out to be infrastructure issues (network timeouts, agent offline) that no code change can fix. Having the flaky/transient filter from the start would have saved meaningful cost.

**Track "fix correctness" vs. "build passes."** Our success metric is "did the subsequent build pass?" But a passing build doesn't always mean the fix is *correct* — it could mask the error, fix a symptom instead of the cause, or introduce a subtle regression. We're exploring ways to measure fix quality beyond build status, including code review feedback and long-term regression tracking.

### Closing the Loop

Returning to the thesis from the introduction: *the quality of an autonomous CI fixer is determined more by the quality of its context engineering than by the choice of LLM model.* Everything in this paper — the staged decomposition, the Ranking Engine, the dual-layer memory, the chain continuation, the token gates — exists in service of that principle. Swapping the underlying LLM is a configuration change. The context pipeline is what determines whether the fix is good, and the learning loop is what makes the cost per fix decrease over time.

<!-- [PLACEHOLDER: Dashboard screenshot or charts showing real metrics — cache hit rate, success rate by error category, token cost trends, PR chain depth distribution] -->

---

## Open Questions and Future Work

Several problems remain unsolved or partially solved. We present them here as open questions rather than roadmap promises.

**Expanding build tool coverage.** The parser registry and ranking engine are architecturally ready for Gradle, npm, Docker, Python, and Go. The work is in validation — each tool requires a corpus of production logs to test against, and false positive calibration is tool-specific. The question is how to parallelize this validation without compromising quality.

**Local validation before PR creation.** The current feedback loop (push → wait for CI build → check result) takes 5-15 minutes per iteration. A lightweight local validation step — compile the changed files, run directly affected tests — could tighten this to seconds. The challenge: reproducing the CI environment locally with sufficient fidelity. Build environments have dependencies, environment variables, and tool versions that differ from a bare clone.

**Memory lifecycle management.** The semantic cache grows indefinitely. Stale vectors (from deprecated code patterns, archived repos) accumulate and can pollute similarity search results. A Memory Manager that prunes stale entries, merges redundant insights, and detects drift in error patterns is needed. The open question: what's the right TTL policy when some error patterns recur weekly and others recur yearly?

**Fix correctness vs. build passes.** Our current success metric is binary: did the subsequent build pass? But a passing build doesn't guarantee the fix is correct — it could mask the error, address a symptom instead of the cause, or introduce a subtle regression. Measuring true fix quality likely requires integration with code review signals and long-term regression tracking.

**Runner-sidecar architecture.** Running the Ranking Engine as a sidecar on the CI agent and the Error Post Processor on the CI master would reduce network hops and enable tighter integration. The tradeoff is coupling the remediation system's lifecycle to the CI runner's lifecycle — which has different scaling and availability requirements.

**Cross-repository learning.** Currently, the semantic cache is per-deployment. Patterns learned from one repository's builds don't transfer to another. The question: can we build a shared knowledge base across repositories while respecting access boundaries and avoiding cross-contamination from repo-specific conventions?

---

*The hardest problems in AI-powered DevOps aren't the LLM calls — they're everything that happens before and after. If you're working on similar systems, we'd be interested to compare approaches.*

---

### References

- [Google Jules — Autonomous Coding Agent](https://jules.google/)
- [Jules CI Fixer & API Announcement](https://blog.google/technology/google-labs/jules-tools-jules-api/)
- [Stripe Minions: One-Shot End-to-End Coding Agents (Part 1)](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
- [Stripe Minions (Part 2)](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
- [LogSage: LLM Framework for CI/CD Remediation — ASE 2025](https://conf.researchr.org/details/ase-2025/ase-2025-industry-showcase/56/)
- [LangGraph Framework](https://github.com/langchain-ai/langgraph)
- [Self-Healing CI Pipelines with AI Agents — Dagger.io](https://dagger.io/blog/automate-your-ci-fixes-self-healing-pipelines-with-ai-agents)
- [ReAct: Synergizing Reasoning and Acting in Language Models — Yao et al., ICLR 2023](https://arxiv.org/abs/2210.03629)
