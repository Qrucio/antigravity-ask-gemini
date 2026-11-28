---
name: antigravity-ask-gemini
description: Package self-contained prompts from Antigravity or any agent harness to consult Gemini (web app or AI Studio) or another larger external model via copy-paste, and verify returned advice locally. Use when hitting harness model quotas or access limits, blocked after 2+ failed local attempts on a complex bug or architectural trade-off, asked to consult a bigger model, or pasting back external model advice to apply.
license: MIT
---

# Antigravity Ask Gemini

Two-phase human-bridged loop: package verified local context for an external or web-app model (such as Gemini on the web or Google AI Studio) with no workspace access, then audit and apply the returned advice against the real codebase and system.

## Phase 1: Outbound Handoff

Run when preparing a prompt for the user to paste into an external or web-app model.

1. **Investigate locally first.** Gather primary evidence before writing the prompt:
   * OS, runtime, and exact versions of relevant tools or dependencies (from manifests/lockfiles like `package.json` or `pyproject.toml`, or `--version` output).
   * Relevant source files, config files, and exact file paths/line numbers (plus running services/processes if applicable).
   * Verbatim error logs, failing test output, or stack traces.
   * Separate verified facts from untested hypotheses.
2. **Draft the self-contained prompt.** Open with a one-line scope note telling the external model it has no filesystem or terminal access, should base recommendations strictly on the context below, and should state any assumptions. Then include these five sections, omitting a section only if genuinely empty:
   * **Environment & Stack:** OS, runtime, language/framework versions, key dependency versions, and relevant running services.
   * **Goal & Constraints:** Target outcome plus existing behavior, APIs, workflows, or setups that must remain intact.
   * **Attempts & Changes Already Made:** Exact files edited, commands run, and what each attempt produced or why it failed so the external model skips dead ends.
   * **Code, Configs & Observed Failures:** Relevant source excerpts (with file paths and line numbers), config snippets, and verbatim logs, stack traces, or test failures inlined directly. Keep enough surrounding context for a repo-less model while trimming unrelated log spam or boilerplate so the prompt pastes cleanly into web UIs. Explicitly note anything not yet checked.
   * **Specific Questions:** Concrete architectural options (A/B/C) or targeted questions to answer. End by asking the external model to call out any assumptions it is making and provide local verification or diagnostic commands if it needs more context first.
3. **Scrub secrets.** Redact API keys, tokens, passwords, `.env` values, and private credentials or sensitive hostnames with `<REDACTED>` before outputting the prompt.
4. **Format for one-click copy-paste.**
   * Wrap the entire prompt in a single outer code fence. Use four backticks (````` ````markdown `````) whenever the prompt contains inner three-backtick code blocks so the UI copy button captures the whole prompt cleanly.
   * Inline all relevant code, config snippets, and file paths. Replace relative references ("see above", "the file we edited") with the actual text.
   * Output the block in chat by default. Copy via the host OS clipboard tool (`pbcopy` on macOS, `wl-copy`/`xclip` on Linux, `clip` on Windows) only when the user explicitly asks.

**Phase 1 Completion Criteria:**
* Every technical claim in the prompt cites an observed file, command output, or log line (or is explicitly marked unchecked).
* No secrets, tokens, or credentials appear in the prompt.
* The prompt is 100% readable by a model with zero access to this chat, repository, or filesystem.
* The entire prompt sits inside one unbroken fenced block.

## Phase 2: Inbound Verification

Run when the user pastes back advice, code, commands, or a plan from the external model.

1. **Treat advice as a hypothesis.** Audit every external assumption against the actual workspace and local machine before editing files or running destructive commands.
2. **Verify concrete code & system dependencies.**
   * Verify every referenced file path, symbol/function name, import path, and library API signature against the local codebase and installed package versions (web models without repo access frequently guess slightly wrong paths or outdated APIs).
   * Check that suggested CLI tools and binaries exist (`command -v <bin>` on Unix or `Get-Command <bin>` on Windows).
   * Check config file paths, section headers, key names, and active services (when applicable) against the installed version's schema or existing files.
3. **Adapt and apply.** Report any mismatches found between the advice and the local codebase or system, substitute the working local equivalent, apply the changes, and run the relevant tests, build, or live end-to-end check to confirm the fix.

**Phase 2 Completion Criteria:**
* All referenced file paths, symbol names, APIs, binaries, and config keys from the external advice were verified locally before execution.
* Any divergence from the external plan was surfaced to the user with the local substitute used.
* The final state passed a relevant test, build, or live verification check.
