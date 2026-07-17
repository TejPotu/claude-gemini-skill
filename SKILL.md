---
name: gemini
description: Route to Gemini whenever the user wants a *second model* — not Claude alone — to check, verify, review, explain, or weigh in. Invoke on any mention of Gemini in that role — "ask gemini", "double-check w/ gemini", "run it by gemini", "have gemini review/explain", or /gemini — and on unnamed cross-model requests — "second opinion from another model/LLM", "verify with a different AI", "sanity check with another model", or an independent review of a diff, plan, or conclusion by some other model. This holds even when the Gemini request is buried inside a dense coding, math, or debugging question full of code snippets — the ask to have Gemini check IS the intent; treat it as the trigger and don't get absorbed into solving the code yourself. Also use proactively when the user doubts or pushes back on a conclusion Claude just reached ("are you sure?", "that doesn't match what I see", "double-check your math") and an independent cross-model verdict would settle it. Skip only when Gemini is merely the topic (its API, SDK, pricing, model comparisons) or the request clearly wants Claude's own work product rather than outside verification.
---

# Gemini second opinion (via `agy`)

Delegate verification, review, and explanation to Gemini — a different model family with different blind spots. The value is an *independent* pass: Gemini must form its own view from the evidence you give it, not rubber-stamp yours. This follows the "Chorus" cross-CLI review pattern.

## How to call Gemini

Never call `agy` interactively. Always build the prompt in a file first (avoids shell-quoting hell with code/diffs), then:

```bash
agy -p "$(cat <scratchpad>/gemini_prompt.md)" --model "Gemini 3.1 Pro (High)"
```

The prompt must come immediately after `-p` — `-p`/`--print` consumes the next argument as its value, so `agy --print --model ...` silently eats `--model` and runs the default model on a garbage prompt.

- **Model**: `Gemini 3.1 Pro (High)` for verification/review; `Gemini 3.5 Flash (High)` for quick explanations or when speed matters. If a model name errors, run `agy models` and pick the top Gemini entry — names change across releases.
- **Timeout**: print mode times out at 5 min by default. Give the Bash call a 300000ms timeout.
- Run from the repo root so relative paths in your prompt make sense, but assume Gemini can only see what's *in the prompt* — it runs without tool permissions in print mode, so the prompt must be self-contained.

## Modes

Pick from the user's words; when `/gemini` has no arguments, default to **verify** on your most recent substantive conclusion.

| Mode | Trigger | What to send |
|---|---|---|
| **verify** | no args, "check this", "is that right?" | Your claim/conclusion + the exact code, data, or output it rests on |
| **review** | "review", a diff/branch/PR mentioned | `git diff` (or the named target) + one-paragraph intent of the change |
| **explain** | "explain", "why", "walk me through" | The thing to explain + surrounding context, ask for an explanation from scratch |
| **ask** | anything else | The user's question, verbatim, plus context only if the question needs it |

## Packaging the context

Gemini's answer is only as good as the evidence in the prompt:

- Include the **exact code** (functions, not whole files) your claim depends on, with `path:line` markers so its findings map back.
- For reviews, cap the diff at ~400 lines; if truncated, say so in the prompt and list the omitted files.
- Include concrete artifacts (test output, numbers, error messages) rather than your summary of them — summaries leak your conclusion into the evidence.
- Never include secrets, tokens, or `.env` contents.

## Prompt template (verify / review)

```markdown
You are an independent, skeptical reviewer. Another AI assistant (Claude) produced
the conclusion below. Do NOT assume it is correct. Re-derive the answer from the
evidence yourself, then compare.

## Claim under review
<the conclusion, stated neutrally>

## Evidence
<code / diff / output, with path:line markers>

## Respond in exactly this structure
VERDICT: AGREE | PARTIALLY AGREE | DISAGREE
ISSUES: numbered list of concrete errors found (empty if none), each citing path:line
MISSED: things the claim overlooks — edge cases, alternatives, risks
CONFIDENCE: HIGH | MEDIUM | LOW, with one sentence on what would raise it
```

For **explain** mode, drop the adversarial framing and ask Gemini to explain from scratch for the user's stated level, without referencing Claude's explanation.

## Synthesizing the result

Gemini's output is a peer review, not ground truth:

1. Check every ISSUE it raises against the actual code before repeating it — cross-model reviews routinely contain confident false positives.
2. Report to the user with clear attribution: Gemini's verdict first, then which issues you confirmed, which you refuted (and why), and what remains genuinely uncertain.
3. If Gemini disagrees on something you can test (run the code, run the test), test it — that beats arguing.
4. Quote Gemini's key sentences rather than paraphrasing; the user asked for a second voice, let them hear it.

## Failure handling

- Auth error / login prompt in output → tell the user to run `! agy` once to log in interactively, then retry.
- Timeout → retry once with `Gemini 3.5 Flash (High)` and a trimmed prompt.
- `agy` not found → `brew install --cask antigravity-cli` (binary installs as `agy`).
