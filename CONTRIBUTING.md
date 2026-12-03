# Contributing to Consultant Kit

Thank you for helping. The most useful contributions are reports of real use.

## Report a bad answer

A skill gave a reply that missed the point, ran too long, invented a fact or skipped a step? [Open a "Skill gave a bad answer" issue](https://github.com/gloriamu0001/consultant-kit/issues/new?template=bad-answer.yml). Include:

- the skill and the assistant you used (for example Claude Opus in claude.ai, or Codex),
- your request, with private details removed,
- the reply, or the part that went wrong,
- what a good reply would have done.

## Tell us it works (or not) in another assistant

Consultant Kit is built for Claude. Reports from Codex, Cursor, Copilot, Gemini and others help everyone. Use the "Works in another assistant" issue form.

## Suggest a change to a skill

1. Open an issue first, so we can agree on the problem before anyone writes text.
2. Keep each skill self-contained. A skill must not depend on another skill.
3. Follow the house style:
   - one instruction per sentence, active voice, plain words;
   - US spelling;
   - no "you are an expert" personas;
   - no invented numbers; anything not from the user is marked `[assumption]`;
   - examples are invented and marked as illustrative.
4. Keep the frontmatter `name`, `license` and `metadata.source` lines as they are.
5. Show a before and after: the same request run with the current skill and with your change, in fresh sessions.

## Suggest a new skill

Open a "New skill idea" issue. Describe the move, when someone would need it, and why the seven existing skills don't cover it.

## Releases and versions

The version lives in `.claude-plugin/plugin.json`. Installed copies update only when it changes, so every change to a skill gets a new version.

- Every push to `main` that changes a file in `skills/` releases a new version automatically: the patch number goes up (1.0.0 to 1.0.1), the release gets fresh zips, and `CHANGELOG.md` gets an entry.
- Before you push, write what changed under `## [Unreleased]` in `CHANGELOG.md`. Those lines become the release notes. If you leave it empty, the notes list the skills that changed.
- For a bigger change, set the new version in `plugin.json` yourself in the same push (1.1.0 for a new feature, 2.0.0 for a change that breaks how people use a skill). The workflow releases that version as set.
- After you push, wait for the Release run on the Actions tab to finish, then run `git pull`. The workflow commits the new version and CHANGELOG entry, so your copy is one commit behind until you pull.

## License of contributions

By contributing, you agree that your contribution is licensed under [CC BY-SA 4.0](LICENSE), like the rest of Consultant Kit.

## Conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
