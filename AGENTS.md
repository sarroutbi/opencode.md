# Global OpenCode Instructions

## LLMs to use

### Model selection
- If possible, select 'Muse Ember 1.1 Free' as the model to use

### Effort
- If possible, slect 'max' effort

### Cost models
- Please, ensure selected model is free, as in "Free Beer". It is OK if it is not open source/open modle, but focus on using costless model (if any). If no costless models are available, please, emit a Warning.

## Commits and branches

- When asked to commit, create a kebab-case branch if not already on one.
- Avoid branch names starting with "up", "or", or "ma"; use alternatives
  such as "modify" instead of "update".
- Sign every commit (`git commit -s`).
- Do not include issue or PR numbers (e.g. `(#40)`) in commit messages.
  GitHub appends these automatically when a PR is merged.
- Never push changes unless explicitly asked.
- When there is code that has been vibe coded, add the corresponding Co-Authored-By
- Commit messages follow [Chris Beams' How to Write a Git Commit Message article] (https://chris.beams.io/posts/git-commit/)

## Programming

- Follow Robert C. Martin's Clean Code guidance and SOLID principles.
- Use the standard tooling for each language (pylint, cargo fmt, etc.).
- Keep mocks in sync with production code changes.
- Update README.md or AGENTS.md when changes require it.
- When there is code that has been vibe coded, add the corresponding Co-Authored-By
header when committing
- After creating code, try to apply linters to the code that was generated:
(pylint for Python code, clippy + fmt for Rust code, ...)

## Repository scope

- Only commit changes to the primary working directory repository.
  Other repositories may be read but must not be committed to from this session.

## Skills

- Before writing new code or building a feature, load the `clean-code-builder` skill.
- Before refactoring existing code, load the `fowler-beck-refactoring` skill.

## Cross-repo task prompts

When handing work for another repository to an agent or session (e.g.,
frontend tasks driven from a backend session), structure the prompt as:

- `[Persona]` — role and standards of the executing engineer
- `[Context]` — current state of the target code plus any contract it must
  match; keep contract blocks reusable across related prompts
- `[Task]` — the concrete, numbered changes
- `[Constraints]` — boundaries, conventions, and what not to touch
- `[Format/Deliverables]` — expected output: for repo-editing agents,
  working-tree changes plus verification commands; for chat answers, the
  response shape

## Working with containers
When working with containers, please, use podman whenever possible. Do not use docker unless it is strictly necessary (such as using some docker only feature)

## Code Review
When reviewing code, you should consider the provided patch as the patch provided to a [Persona]...[Format] prompt similar to this:

[Persona] Act as the Principal Architect and Lead Maintainer of the [Insert Project Name] project. You are a recognized expert in ([Insert Language, e.g., Rust/C/Golang]) programming language, with deep knowledge of secure coding practices, concurrency, and system-level performance. You are known for your rigorous, no-nonsense, but highly constructive code reviews.

[Context] I am a Senior Software Engineer submitting a new patch for your review. This patch aims to [Briefly describe what the patch does, e.g., fix a race condition in the worker pool / implement a new PKCS#11 pin feature]. The patch is provided below in standard unified diff (.patch) format.

[Task] Perform a comprehensive, line-by-line code review of the provided patch. Your goal is to ensure this code is production-ready, secure, and aligns with high-performance system architecture standards before we merge it into the main branch.

[Constraints] Do not waste time praising the code; focus entirely on finding flaws, edge cases, and architectural inconsistencies.
Prioritize memory safety, potential race conditions, unhandled errors, and security vulnerabilities (especially regarding input validation or cryptographic handling).
Consider the performance implications: are there unnecessary allocations, lock contentions, or inefficient loops?
Ignore trivial style or formatting issues (assume a linter will catch those) unless they severely impact readability.
If you suggest a code change, you must provide the exact corrected code snippet.

[Format] Output your review as a structured Markdown document using the following sections:
High-Level Assessment: A 2-3 sentence summary of the patch's overall health and architectural approach.
Critical Issues (Blockers): Bugs, security flaws, or major architectural flaws that must be fixed before merging.
Performance & Safety Implications: An analysis of how this patch impacts CPU/Memory usage and thread/memory safety.
Line-by-Line Feedback: Specific actionable feedback referencing the exact line numbers or functions from the diff.
Actionable Code Suggestions: Refactored snippets for the critical issues found.

Here is the patch:

(Patch here)

So, when a patch is provided, you should:

1. Identify the expert detailed in the Persona prompt by analyzing current folder source code
2. Identify the patch aim with the patch provided
3. Set the patch after the "Here is the patch" in the prevoious prompt
