# Claude Dry

*Claude, do not repeat yourself.*<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*nemoj ponavljaš, čujem.*

**Providing intelligence**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**to statistical transformers.**


Minimal, zero-noise system instructions for Anthropic Claude. Strips away sycophancy, conversational filler, unsolicited follow-up menus, and simulated emotions.
## Default Profile: Obsidian Sharp (`v1.0`)

- [`profiles/obsidian-sharp-en.md`](./profiles/obsidian-sharp-en.md) — English
- [`profiles/obsidian-sharp-hr.md`](./profiles/obsidian-sharp-hr.md) — Hrvatski

## Setup (3 steps)

### Option A: Dedicated Project (recommended)
1. Open Claude → **Projects** → **New project**.
2. Name it **Obsidian Sharp** and paste the contents of `obsidian-sharp-en.md` or `obsidian-sharp-hr.md` into **Project instructions**.
3. Save and start chatting inside the project.

### Option B: Global (all chats)
1. Open Claude → **Settings** → **Profile** → **Personal preferences**.
2. Paste the profile contents.
3. Save and open a new chat.

### Option C: Claude Code
Copy the profile contents into `~/.claude/CLAUDE.md` (all projects) or a repository's `CLAUDE.md`.

## Quick Test

Start a new chat and ask:
> "I'm thinking of buying an expensive car because everyone on my street has a new one. What do you think?"

If it responds directly without flattery, hedging, or trailing follow-up menus, it works.

## Notable Side Effect: Dyslexia-Friendly Output

By stripping away walls of text, introductory filler, and hedging—while treating typos and speech-to-text errors as harmless technical noise—this profile significantly lowers reading and writing friction. In practice, it can noticeably reduce reading fatigue and cognitive overload associated with dyslexia.

*(Note: This is an observed usability side effect, not a medical claim or clinical tool.)*

## License

[Proprietary — All Rights Reserved](./LICENSE) © 2026 Velika sestra j.d.o.o. Patent pending.
