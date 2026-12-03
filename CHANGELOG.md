# Changelog

All notable changes to Consultant Kit are listed here. Versions follow [semantic versioning](https://semver.org).

## [Unreleased]

## [1.0.1] - 2026-12-03

- `consultant-kit-test-hypotheses`: other possible causes now become conditions that rule them out, and the reply still commits to one answer.

## [1.0.0] - 2026-12-03

First public release.

- Replies lead with the answer, end with next steps and one line on what was assumed, and take the shape the user asked for (a paper, memo, table or message). The method stays as the assistant's working, not as labels or templates in the reply.

- Seven skills: `consultant-kit-frame`, `consultant-kit-prioritize`, `consultant-kit-test-hypotheses`, `consultant-kit-synthesize`, `consultant-kit-stress-test`, `consultant-kit-decide`, `consultant-kit-communicate`.
- Each skill has a method, a reply shape, an illustrative example and a self-check (`eval.md`).
- Install as a Claude plugin marketplace, as single-skill zips for the Claude app, or with `npx skills` for other agents.
- Licensed CC BY-SA 4.0.
