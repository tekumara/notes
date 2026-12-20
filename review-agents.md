# Review-agent strategy dimensions

A review strategy has several independent dimensions. “Hunk vs full diff” is only one of them.

| Dimension | Choices | Trade-off |
|---|---|---|
| **Review target** | Hunk, whole file, commit, semantic change group, commit range, whole PR | Smaller targets focus attention; larger targets reveal interactions. |
| **Context supplied** | Diff only; changed files; imports/callers; repo search; schemas/tests; task/PR discussion; history | More context reduces speculation, but increases cost and distracts from changed code. |
| **Context acquisition** | Eagerly include it in prompt; agent retrieves it with tools; a planner selects it first | Retrieval is cheaper and more targeted; preloading is simpler and more predictable. |
| **Granularity rule** | Raw Git hunks; file boundaries; commits; symbols/AST; semantic clusters | Syntax-based units are cheap; semantic units match intent but need planning and evaluation. |
| **Temporal scope** | One-shot fresh session; reuse context across commits; periodically run full-branch pass | Session reuse reduces repeated exploration, but can preserve stale assumptions. |
| **Cadence** | Pre-commit/dirty tree; per commit; batched commits; draft PR; PR update; final pre-merge | Earlier review keeps author context fresh; later review sees the integrated outcome. |
| **Reviewer topology** | One generalist; specialist passes; independent panel; synthesiser | Specialists improve coverage; panels improve diversity but multiply cost and noise. |
| **Review instruction source** | Built-in prompt; repository/global template; named skill; custom review type; policy documents | Built-ins are predictable but generic; templates and skills encode local expertise but need ownership, versioning, and evaluation. |
| **Reasoning order** | Review directly; map/plan then review; review then verify/dedupe/synthesise | A planning pass can expose cross-file intent; verification stops weak claims reaching people. |
| **Finding boundary** | Any code; changed lines only; changed line with context-derived evidence | Changed-line anchoring makes feedback actionable and avoids commentary on unrelated legacy code. |
| **Output policy** | All observations; ranked top N; severity/confidence threshold; only verified findings | Tight output limits reduce bot noise, but risk dropping useful lower-confidence leads. |
| **Human role** | Advisory local output; draft-PR triage; inline PR comments; blocking merge gate | Agent output is usually best as evidence for a human, not automatic approval. |
| **Validation** | LLM self-check; second agent verifier; deterministic tests/linters; human confirmation | Deterministic checks should own rules they can express; agents cover contextual judgement. |
| **Cost and latency budget** | Prompt size; tool-call budget; turns; parallelism; retry policy | The budget determines whether “whole PR” is sensible or whether retrieval/chunking is needed. |
| **Trust boundary** | Trusted local branch; untrusted PR/commit messages; sandboxed tools | Diffs, PR text, and commit messages must be treated as data, not instructions. |

## Examples

- **Warden**: hunk/file target, repository retrieval, specialist skills, changed-line anchoring, verification and synthesis.
- **Roborev**: commit target by default, per-commit cadence, a built-in prompt or custom review template, optional range/branch final pass, optional session reuse, and panel synthesis.
- The promising middle is usually **semantic change groups plus selective retrieval**, rather than a single agent blindly reading the entire PR.

## Case study: Alibaba OpenCodeReview

OpenCodeReview is a CLI and CI reviewer whose normal review unit is a bounded
semantic file group. It is a useful example of a hybrid design: deterministic
code owns coverage, grouping limits, prompt budgets, location handling and run
state; the model owns review judgement and selective context retrieval.

| Dimension | OpenCodeReview choice |
|---|---|
| Review target | Workspace diff, commit, merge-base branch range, or full-file/repository scan. |
| Granularity | A small change set is bundled or handled per file. Larger sets get an initial model grouping pass over file metadata, then groups are capped at ten files and split if they exceed a prompt-token limit. Omitted or invalid grouping results fall back to single-file groups. |
| Context | Group diffs, a list of other changed files, matched rules, optional requirement background, a planning result and prior confirmed findings are supplied. The reviewer can retrieve full files, repository search results and diffs of other changed files. |
| Reasoning order | Group → optional plan → reviewer tool loop → deterministic comment positioning/re-filing → narrow comment filter. A second review round is possible and stops when it adds no finding. |
| Topology | One model in a hierarchy, not an independent specialist panel: a planner and one isolated reviewer per concurrent group, with a filter pass afterwards. Path/language rules provide its main form of specialisation. |
| Finding boundary | Comments must target a file in the current review group, although other changed files and repository context may support the claim. The prompts focus on added code. |
| Cadence and memory | Local workspace, commit and branch review; resumable sessions reuse only content-fingerprinted completed items. The GitHub Action runs on PR updates and can safely narrow later runs to a recorded checkpoint range. |
| Cost and latency | Bounded group size, tool/round limits, per-task timeout, configurable concurrency, token accounting, pre-run estimates and a run-wide token budget. |
| Human role | Advisory local output or PR comments with a sticky summary; not a merge gate by default. |
| Trust boundary | Repository inputs are semi-trusted. The agent has a narrow, root-confined tool set rather than arbitrary shell access; CI documentation warns against reading untrusted PR rules when secrets are available. |

### Distinctive features

- **Semantic grouping with deterministic coverage guards.** The grouping model only sees file metadata, while the program guarantees every selected file is ultimately assigned, limits group size and falls back safely on grouping errors.
- **Engineered comment placement.** A comment is positioned by matching its quoted code against diff/new-file content; on failure OCR first attempts deterministic cross-file relocation, then uses a specialised re-location prompt.
- **Asymmetric reflection/filtering.** The post-review filter may remove a finding only when the diff proves it is wrong. It protects findings about memory safety, concurrency, linkage, behavioural compatibility and unused parameters from removal. This favours not discarding real findings rather than generic self-critique.
- **Provenance and coverage manifests.** A review records frozen Git endpoints, source-artifact and configuration hashes, provider/model and coverage outcome. Resume therefore reuses output only where the input identity still matches.
- **Fail-open CI checkpoints.** Incremental CI ranges advance only after a complete review and successful publication; changed base, ancestry, model/config/rules or untrusted checkpoint author make it widen back to a full merge-base review.
- **Managed and delegated execution.** OCR can run a configured LLM itself, or supply deterministic selection and rule resolution while the host coding agent performs the review.
- **A separately designed full scan.** `ocr scan` has its own templates and optional planning, de-duplication and project-summary phases; it is not merely diff review with an empty diff.

### Custom review rubrics

Review rules are JSON configurations layered by precedence:

1. a file supplied with `ocr review --rule custom.json`
2. `<repo>/.opencodereview/rule.json`
3. `~/.opencodereview/rule.json`
4. embedded language/path-specific system rules

Rules are ordered `{ path, rule }` glob entries. They replace the matching
system rule by default, or add to it with `merge_system_rule: true`. The same
configuration can include or exclude file paths, and `ocr rules check <path>`
shows which rule and layer would actually apply. The rule text feeds the plan
and main-review prompts; the grouping, tool set, location pipeline and filter
prompts are embedded implementation behaviour rather than documented
project-level template overrides.

```json
{
  "rules": [
    {
      "path": "src/api/**/*.ts",
      "rule": "Check authentication, input validation, error mapping and pagination bounds."
    },
    {
      "path": "server/db/**/*",
      "rule": "Check transaction boundaries, bounded queries and tenant isolation.",
      "merge_system_rule": true
    }
  ]
}
```

### Limits

- Its semantic grouping is model classification over paths, status and churn, not a dependency- or AST-aware change graph.
- It has no independent security/API/database/test reviewer panel and does not natively retrieve ticket discussion, PR rationale, ownership, commit history or test results.
- The final filter removes only plainly disproven comments, not speculative, redundant or poorly prioritised ones.
- Its published benchmark claims higher precision and F1 at lower token cost but explicitly lower recall; treat that as a stated optimisation target, not a guarantee for another codebase or model.

Sources: <https://github.com/alibaba/open-code-review>, particularly
`internal/agent/grouping.go`, `internal/diff/resolver.go`,
`internal/diff/relocation.go`, `internal/agent/agent.go`, and
`pages/src/content/docs/en/review-rules.md`.
