# Antigravity Ask Gemini

An [Agent Skills](https://agentskills.io) skill for **Google Antigravity** (and any compatible coding agent harness like Gemini CLI, Claude Code, Cursor, or Codex) that bridges your local workspace to a frontier web-app model such as **Gemini on the web** or **Google AI Studio**—and safely verifies the advice it sends back.

Built for developers who run into harness model limits, quota caps, or model availability gaps (for example, when you have access to a larger Gemini model in the web app or AI Studio via a free trial/subscription, but only smaller models inside your IDE/agent harness), or when your local agent gets stuck in a loop.

## Install

### Via `skills.sh` CLI (Recommended)

Install globally for Google Antigravity:

```bash
npx skills add Qrucio/antigravity-ask-gemini -a antigravity -g
```

Or install for the current project / other agents interactively:

```bash
npx skills add Qrucio/antigravity-ask-gemini
```

### Manual Install

Copy `skills/antigravity-ask-gemini` into either:

- **Project scope:** `<your-project>/.agents/skills/antigravity-ask-gemini/`
- **Global Antigravity scope:** `~/.gemini/antigravity/skills/antigravity-ask-gemini/` (or `~/.gemini/config/skills/antigravity-ask-gemini/`)

## How It Works

The skill runs a two-phase human-bridged loop:

### 1. Outbound Handoff (Harness -> Gemini Web / AI Studio)

When you ask to consult a bigger model, hit a quota/access limit, or get blocked after 2+ failed attempts, the harness agent:

1. **Investigates locally first** — checks OS, runtime, dependency manifests (`package.json`, `pyproject.toml`, etc.), exact file paths/line numbers, and verbatim stack traces.
2. **Documents dead ends** — lists every attempt already tried and why it failed so the web model does not suggest the same failed fix.
3. **Scrubs secrets** — redacts API keys, tokens, passwords, `.env` values, and sensitive hostnames with `<REDACTED>`.
4. **Outputs one copy-pasteable block** — wraps the entire self-contained prompt in a single four-backtick fence (````` ````markdown `````) so inner code blocks never break one-click copy-paste into Gemini web app or AI Studio.

### 2. Inbound Verification (Gemini Web / AI Studio -> Harness)

When you paste the external model's response back into Antigravity, the harness agent treats it as an **untrusted hypothesis** and verifies:

- Referenced file paths, symbol/function names, and import paths exist in your repo.
- Library APIs match the versions actually installed in your lockfile/manifest.
- Suggested CLI binaries and config keys exist on your machine.
- Local tests, builds, or end-to-end checks pass after applying any needed adaptations.

## License

[MIT](LICENSE)
