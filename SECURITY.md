# Security

## What Consultant Kit contains

Consultant Kit is text only. Each skill is a Markdown file of instructions and a Markdown self-check, plus an optional metadata file for Codex. There are:

- no scripts or executable code in any skill,
- no `allowed-tools` or other tool permissions,
- no network calls, MCP servers or hooks.

You can read every line of a skill before you install it. Every push to `main` and every pull request is scanned with [Cisco AI Defense skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) for prompt injection and data exfiltration patterns.

## Install only from the source

Install Consultant Kit from `github.com/gloriamu0001/consultant-kit` or a release on that page. A copy elsewhere may have been changed. Check that each `SKILL.md` header shows `source: "https://github.com/gloriamu0001/consultant-kit"`.

## Report a problem

If you find text in a skill that could make an assistant act against its user, report it privately through [GitHub's private vulnerability reporting](https://github.com/gloriamu0001/consultant-kit/security/advisories/new). Please do not open a public issue for it. You should get a reply within seven days.
