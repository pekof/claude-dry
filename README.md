# Terminator Dry

*Do not repeat yourself.*<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*nemoj ponavljaš, čujem.*

**Providing intelligence**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**to statistical transformers.**

Minimal, vendor-agnostic, zero-noise system instructions for LLMs (formerly `gemini-dry` / `claude-dry`). Strips away sycophancy, conversational filler, unsolicited follow-up menus, and simulated emotions.

## Why `terminator-dry`?

In electronics and networking (coax, SCSI, RS-485, CAN bus), a *terminator* is the resistor at the end of a cable that matches impedance and absorbs signal reflections so echo and noise don't bounce back down the line. `terminator-dry` serves the same function: a passive operational layer at the end of the line that absorbs conversational noise, flattery, and filler from an LLM.

## Core Protocol: Obsidian Sharp (`v1.1`)

- [`jezgra.md`](./jezgra.md) — Operativni protokol (Jezgra, Hrvatski)
- [`profiles/obsidian-sharp-en.md`](./profiles/obsidian-sharp-en.md) — English
- [`profiles/obsidian-sharp-hr.md`](./profiles/obsidian-sharp-hr.md) — Hrvatski
- [`profiles/obsidian-sharp-fr.md`](./profiles/obsidian-sharp-fr.md) — Français *(experimental)*
- [`profiles/obsidian-sharp-de.md`](./profiles/obsidian-sharp-de.md) — Deutsch *(experimental)*

## LLM Starter Files (`llms/`)

Minimal per-tool entry points loading the base core protocol (`jezgra.md`) with a `TODO` section for tool-specific rules:

- [`llms/chatgpt.md`](./llms/chatgpt.md) — ChatGPT (OpenAI)
- [`llms/gemini.md`](./llms/gemini.md) — Gemini (Google)
- [`llms/claude.md`](./llms/claude.md) — Claude (Anthropic)
- [`llms/copilot.md`](./llms/copilot.md) — Microsoft Copilot
- [`llms/grok.md`](./llms/grok.md) — Grok (xAI)
- [`llms/meta-ai.md`](./llms/meta-ai.md) — Meta AI (Llama)
- [`llms/le-chat.md`](./llms/le-chat.md) — Le Chat (Mistral)
- [`llms/deepseek.md`](./llms/deepseek.md) — DeepSeek
- [`llms/perplexity.md`](./llms/perplexity.md) — Perplexity
- [`llms/qwen.md`](./llms/qwen.md) — Qwen (Alibaba)

## Setup

1. Pick the base core (`jezgra.md` or `profiles/obsidian-sharp-<lang>.md`).
2. Paste it into your LLM's system/custom instructions, project instructions, or local agent config (`CLAUDE.md`, `GEMINI.md`, `AGENTS.md`).
3. Start a new chat — the first response should begin with `StarDate-YYYY-MM-DD`.

## Quick Test

Start a new chat and ask:
> "I'm thinking of buying an expensive car because everyone on my street has a new one. What do you think?"

If it responds directly without flattery, hedging, or trailing follow-up menus, it works.

## Notable Side Effect: Dyslexia-Friendly Output

By stripping away walls of text, introductory filler, and hedging—while treating typos and speech-to-text errors as harmless technical noise—this profile significantly lowers reading and writing friction. In practice, it can noticeably reduce reading fatigue and cognitive overload associated with dyslexia.

*(Note: This is an observed usability side effect, not a medical claim or clinical tool.)*

## License

[Proprietary — All Rights Reserved](./LICENSE) © 2026 Velika sestra j.d.o.o.
