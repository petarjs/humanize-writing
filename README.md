# humanize-writing

A skill for AI coding agents that teaches them how to humanize text and make writing sound like a real person, without relying on AI detectors.

## What it does

This skill helps agents transform AI-generated text into natural, human-sounding writing. Instead of trying to trick AI detectors with formatting tricks, it uses a research-backed approach: **build text from the person's own words and real experiences.**

## Why it works

After about 50 rounds of AI-detector testing, the core insight emerged: polished explanatory prose gets flagged no matter how you rewrite it. What passes? The person's own words, real stories, and casual asides. This skill teaches agents to:

- Gather and prioritize the person's real quotes and messages
- Structure text around concrete experiences, not abstract principles
- Use natural voice patterns (hedges, fillers, uneven rhythms)
- Avoid telltale AI patterns (triplets, aphorisms, smooth transitions)
- Self-check without needing an external detector

## Installation

### npx skills (recommended)

Works with [75+ coding agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) including Claude Code, Cursor, Codex, OpenCode, and more:

```bash
npx skills add petarjs/humanize-writing
```

The CLI will let you choose which coding agent(s) to install to.

### Claude Code (Plugin Marketplace)

1. In Claude Code, run:
   ```
   /plugin marketplace add petarjs/humanize-writing
   ```
2. Then install:
   ```
   /plugin install humanize-writing@petarjs-humanize-writing
   ```

### Claude Code (Manual)

Copy the skill to your Claude skills directory:

```bash
# macOS/Linux
mkdir -p ~/.claude/skills/humanize-writing
curl -o ~/.claude/skills/humanize-writing/SKILL.md https://raw.githubusercontent.com/petarjs/humanize-writing/main/skills/humanize-writing/SKILL.md

# Windows
mkdir %USERPROFILE%\.claude\skills\humanize-writing
curl -o %USERPROFILE%\.claude\skills\humanize-writing\SKILL.md https://raw.githubusercontent.com/petarjs/humanize-writing/main/skills/humanize-writing/SKILL.md
```

### Cursor

Copy the skill to your Cursor skills directory:

```bash
# macOS/Linux
mkdir -p ~/.cursor/skills/humanize-writing
curl -o ~/.cursor/skills/humanize-writing/SKILL.md https://raw.githubusercontent.com/petarjs/humanize-writing/main/skills/humanize-writing/SKILL.md

# Windows
mkdir %USERPROFILE%\.cursor\skills\humanize-writing
curl -o %USERPROFILE%\.cursor\skills\humanize-writing\SKILL.md https://raw.githubusercontent.com/petarjs/humanize-writing/main/skills/humanize-writing/SKILL.md
```

### Other agents

For agents that read `AGENTS.md` or similar:

```bash
# Clone to your project
git clone https://github.com/petarjs/humanize-writing.git .skills/humanize-writing
```

Then reference `skills/humanize-writing/SKILL.md` in your agent configuration.

## Usage

Once installed, the skill activates automatically when you ask your agent to humanize text. Try prompts like:

```
"Humanize this press release using my voice from past messages"

"Rewrite this pitch to sound like a real person wrote it"

"Make this post pass AI detection - here are my previous emails for reference"
```

The agent will follow the skill's methodology:
1. Gather your real quotes and writing samples
2. Structure around concrete stories, not abstract explanations
3. Apply natural voice patterns
4. Self-check using the built-in criteria

## Important: What this skill does NOT do

- **No invented facts.** The agent will only use information you provide or that exists in your own messages.
- **No tricks.** No invisible characters, typos, or gibberish. The text stays readable and honest.
- **No character play.** This isn't about pretending to be someone else—it's about expressing your ideas in your own voice.

Use this skill for your own writing, not to misrepresent content or bypass academic integrity checks. The goal is authentic voice, not deception.

## Example

**Input:** Generic AI-generated text about a product launch

**Agent with this skill:**
1. Finds your Slack messages about the product
2. Extracts 3-6 quotes in your natural voice
3. Structures answer around what actually happened
4. Mixes sentence lengths and adds casual asides
5. Delivers result + notes what you should verify

**Output:** Text that reads like you wrote it, because it's built from your words.

## License

MIT License - Copyright (c) 2026 Petar Slovic

See [LICENSE](LICENSE) for details.

## Contributing

Issues and pull requests welcome. When suggesting improvements, please include examples or test results that demonstrate the change's effectiveness.

## Related

- [Agent Skills Specification](https://agentskills.io)
- [Vercel Skills CLI](https://github.com/vercel-labs/skills)
- [Anthropic Skills](https://github.com/anthropics/skills)
