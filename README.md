# claude-gemini-skill

A [Claude Code](https://claude.com/claude-code) skill that gives Claude a second pair of eyes from a **different model family**: it delegates verification, code review, and explanations to Google Gemini via the [Antigravity CLI](https://formulae.brew.sh/cask/antigravity-cli) (`agy`), then cross-checks Gemini's findings before reporting back.

Inspired by the [Chorus pattern](https://dev.to/valpere/chorus-letting-ai-coding-clis-review-each-other-503g) — AI coding CLIs reviewing each other's work. Different models have different blind spots; an independent adversarial pass catches what a self-review rubber-stamps.

## What it does

- **`/gemini`** — adversarially verify Claude's most recent conclusion
- **`/gemini review`** — independent Gemini review of your working diff
- **`/gemini explain <thing>`** — a fresh explanation from Gemini, not a rehash of Claude's
- **`/gemini <question>`** — freeform question to Gemini

It also auto-triggers on natural phrasing: "ask gemini …", "second opinion from another model", "sanity check with a different LLM", or when you push back on a conclusion ("are you sure?").

Gemini is forced into a structured skeptical-reviewer format (`VERDICT / ISSUES / MISSED / CONFIDENCE`) and must re-derive the answer from evidence packaged into the prompt — it never sees Claude's reasoning, only the claim and the raw code/data. Claude then verifies each issue Gemini raises against the actual code before repeating it, so cross-model false positives get filtered instead of parroted.

On its first live test, this skill caught a real bug: a DBE (double bond equivalent) calculator whose `if/elif` chain silently dropped all but one halogen species — plus a second unplanted edge case Gemini found on its own.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- Antigravity CLI: `brew install --cask antigravity-cli` (installs the `agy` binary)
- One interactive `agy` run to log in with your Google account

## Install

User-level (available in every project):

```bash
git clone https://github.com/TejPotu/claude-gemini-skill.git ~/.claude/skills/gemini
```

Or project-level: clone into `<project>/.claude/skills/gemini`.

## Notes

- Verification uses `Gemini 3.1 Pro (High)` (~50 s per pass); explanations use `Gemini 3.5 Flash (High)`. Model names drift across Antigravity releases — `agy models` lists what's current.
- The trigger description was tuned with [skill-creator](https://github.com/anthropics/claude-code) trigger evals: 100% precision / 100% recall on an 18-query benchmark of realistic prompts and near-miss negatives (e.g. "how do I call the Gemini API" correctly does *not* trigger).
- Gemini runs in non-interactive print mode with no tool access: nothing is sent anywhere except the prompt Claude packages, and the skill explicitly excludes secrets and `.env` contents.

## License

MIT
