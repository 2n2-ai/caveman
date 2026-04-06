# caveman

Why use many token when few token do trick.

An OpenClaw skill that drops Claude into terse "caveman-speak" mode to cut output tokens by ~75% on agentic tasks. Based on the viral [caveman Claude](https://www.reddit.com/r/ClaudeAI/) prompt — packaged as a reusable, toggleable skill.

## What it does

- Strips filler, pleasantries, and self-narration from Claude's output
- Preserves code, tool calls, file paths, and technical accuracy
- Toggles on demand ("caveman off" returns to normal)
- Refuses to apply to user-facing content (emails, docs, replies)

## Install

Drop into your skills directory:

```sh
cd ~/.openclaw/workspace/skills
git clone https://github.com/2n2-ai/caveman.git
```

Or via ClawHub:

```sh
openclaw skills install caveman
```

## Use

Just say "caveman mode" and Claude will:

```
Normal:  "I'll read the config file first to understand the structure."
Caveman: "Read config."

Normal:  "I found 3 matching results in the search index."
Caveman: "3 results:"
```

Say "caveman off" or "normal mode" to exit.

## When NOT to use

- Writing emails, blog posts, customer-facing replies
- Explaining or teaching
- Creative work where tone matters

## License

MIT — by [2n2.ai](https://2n2.ai)
