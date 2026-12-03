<div align="center">

<img src="docs/social-preview.png" alt="Consultant's Problem-Solving Kit: seven problem-solving moves from consulting practice, as skills for your AI assistant" width="100%">

# Consultant's Problem-Solving Kit

**Seven problem-solving moves from consulting practice, packaged as skills for your AI assistant.**

Use them to frame the real question, decide what to skip, test a hunch, find what your notes add up to, stress-test a plan, write a decision memo, and write a message people read.

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/gloriamu0001/consultant-kit)](https://github.com/gloriamu0001/consultant-kit/releases/latest)
![Skills: 7](https://img.shields.io/badge/skills-7-blue)
![Built for Claude](https://img.shields.io/badge/built%20for-Claude-D97757)
[![Security scan](https://github.com/gloriamu0001/consultant-kit/actions/workflows/scan.yml/badge.svg)](https://github.com/gloriamu0001/consultant-kit/actions/workflows/scan.yml)

[The seven skills](#the-seven-skills) · [See the difference](#see-the-difference) · [Install](#install) · [Never used a terminal? Start here](docs/getting-started.md)

</div>

---

## Why Consultant Kit

AI can now do almost any task to an averagely good level. Doing it excellently still takes expertise. Consultant Kit packages seven moves from consulting practice, so your assistant frames the question before it answers, names its guesses, and puts the ask first.

Each skill does one move and works on its own. It starts when your request fits it, so you don't need to learn a method first. Describe your problem in your own words.

## The seven skills

| When you're… | Skill | What you get |
| --- | --- | --- |
| Staring at a vague problem, or handed a solution with no clear purpose | [`consultant-kit-frame`](skills/consultant-kit-frame/SKILL.md) | The one question whose answer would settle the decision, its scope, and its parts |
| Facing more to do or look into than time allows | [`consultant-kit-prioritize`](skills/consultant-kit-prioritize/SKILL.md) | What to do first, what to leave out, and when to stop |
| Holding a hunch you're about to bet time or money on | [`consultant-kit-test-hypotheses`](skills/consultant-kit-test-hypotheses/SKILL.md) | What must be true for it to hold, and the cheapest tests that could prove it wrong |
| Sitting on a pile of notes, interviews or research | [`consultant-kit-synthesize`](skills/consultant-kit-synthesize/SKILL.md) | Which way the material points for your decision, in at most three claims with evidence |
| About to sign, spend, announce or send something hard to undo | [`consultant-kit-stress-test`](skills/consultant-kit-stress-test/SKILL.md) | The guesses the plan leans on, how it would fail, and a verdict: proceed, revise or stop |
| Needing someone to make a call | [`consultant-kit-decide`](skills/consultant-kit-decide/SKILL.md) | A one-page decision memo with fair options, one recommendation, and what would reverse it |
| Writing an email or update that has to land | [`consultant-kit-communicate`](skills/consultant-kit-communicate/SKILL.md) | A message where the reader knows from the first lines what you ask and any bad news |

## See the difference

We gave Claude Opus 5.5 the same request twice, each time in a fresh session: once on its own and once with the skill.

| The request | Claude on its own | Claude with Consultant Kit |
| --- | --- | --- |
| **"My manager wants a plan to fix adoption of our HR assistant. Where do I start?"** | Diagnoses first and questions the headcount measure. Then a table of five causes and fixes, a December timing push and a four-part plan. 720 words. | **`consultant-kit-frame`**: the one question to put to the manager and a check on the measure. Five points where people drop off, each with how to check it. Dated next steps and a note to send the manager. 732 words. |
| **"Is our plan to launch a $29 paid tier and fund two hires from it ready?"** | "Not yet". Suggests a pre-order test and hiring only once revenue holds. Uses typical figures, such as 2–5% conversion, without marking them as estimates. 453 words. | **`consultant-kit-stress-test`**: keep the launch, but cut the link between forecast and hires. Quotes each weak line and works out the 3% case. Early warning signs, a hiring rule tied to break-even, an ordered plan, and the figures it assumed. 752 words. |
| **"Clean up this update to leadership"** (a delay and an $18k request buried at the end) | Leads with the news, but as a memo with a summary section, headings, bullets and "[complete / on track]" placeholders. 360 words. | **`consultant-kit-communicate`**: a plain email with the delay and the $18k in the first sentence and a yes-or-no question at the end. Then the two missing facts, with ready wording. 371 words. |

Full replies and how they were run: [docs/examples.md](docs/examples.md).

### Avoids the traps

We tested the kit on 28 cases, each hiding a trap, such as a solution posing as the problem or a guess posing as a fact. Every case ran on Claude Opus 5.5 and Claude Sonnet 5.5, with and without the kit, and a blind AI judge checked each reply. Replies with the kit avoided the trap in 109 of 112 replies. Claude on its own avoided it in 44 of 112.

### Picked as most helpful more often

Asked separately which reply would help the user most, the judge picked a Consultant Kit reply more often than a reply from Claude on its own, on both models. A reply counts as more helpful when it:

- addresses the user's real problem,
- gives steps the user can act on,
- contains nothing wrong or made up,
- has a length and format that suit the user.

## Install

Pick the section for the app you use. Each route can install one skill or all seven.

### Claude app (claude.ai, Claude Desktop, Cowork): no terminal

1. Turn on **Settings → Capabilities → Create and edit files**. Skills need it.
2. Install the skills in one of two ways:
   - **All seven:** open **Plugins** in the sidebar, click **Add → Add marketplace**, enter `gloriamu0001/consultant-kit`, then install **consultant-kit**.
   - **One skill:** download its zip below, then open **Plugins**, click **Add → Upload plugin**, and drop in the zip.

| Skill | Download |
| --- | --- |
| Frame | [consultant-kit-frame.zip](https://github.com/gloriamu0001/consultant-kit/releases/latest/download/consultant-kit-frame.zip) |
| Prioritize | [consultant-kit-prioritize.zip](https://github.com/gloriamu0001/consultant-kit/releases/latest/download/consultant-kit-prioritize.zip) |
| Test hypotheses | [consultant-kit-test-hypotheses.zip](https://github.com/gloriamu0001/consultant-kit/releases/latest/download/consultant-kit-test-hypotheses.zip) |
| Synthesize | [consultant-kit-synthesize.zip](https://github.com/gloriamu0001/consultant-kit/releases/latest/download/consultant-kit-synthesize.zip) |
| Stress-test | [consultant-kit-stress-test.zip](https://github.com/gloriamu0001/consultant-kit/releases/latest/download/consultant-kit-stress-test.zip) |
| Decide | [consultant-kit-decide.zip](https://github.com/gloriamu0001/consultant-kit/releases/latest/download/consultant-kit-decide.zip) |
| Communicate | [consultant-kit-communicate.zip](https://github.com/gloriamu0001/consultant-kit/releases/latest/download/consultant-kit-communicate.zip) |

Step-by-step guide: [docs/getting-started.md](docs/getting-started.md). On a Team or Enterprise plan, an Owner may need to allow uploads or marketplaces first.

### Claude Code

```text
/plugin marketplace add gloriamu0001/consultant-kit
/plugin install consultant-kit@consultant-kit
```

The skills then appear as `/consultant-kit:consultant-kit-frame` and so on. To install one skill only, use the universal installer below.

### Any agent: Codex, Cursor, GitHub Copilot, Gemini CLI and 40+ more

Needs [Node.js](https://nodejs.org).

```bash
npx skills add gloriamu0001/consultant-kit                          # choose skills and agents interactively
npx skills add gloriamu0001/consultant-kit --skill consultant-kit-frame  # one skill
npx skills add gloriamu0001/consultant-kit --skill '*'              # all seven
```

This installs into the current project. Add `-g` to install for all your projects.

### Any chat app, no install

Open a skill's `SKILL.md`, copy its text and its `eval.md` into a fresh chat, then describe your problem.

## Use it

Describe your situation the way you would to a colleague. The assistant picks the skill whose description fits. You can also call one by name:

- *"Use consultant-kit-frame: our AI pilot works in demos but nobody uses it. Where do we start?"*
- *"Stress-test this launch plan before I send it to the board."*
- *"Here are my notes from twelve customer interviews. What do they add up to for our pricing decision?"*
- *"Prioritize this list of twenty things my team wants to build next quarter."*
- *"Turn this into a decision memo for my VP."*
- *"Rewrite this update so leadership sees the delay and the budget ask first."*

## How it's built

Every skill has the same four parts: the method, the tools for each judgment, the shape of a useful reply, and a short self-check (`eval.md`) that the assistant runs before it answers.

- **No personas.** No skill tells the assistant "you are a world-class consultant".
- **Guesses named, not stated as fact.** The reply ends with one line on what it assumed.
- **Proportionate.** A small question gets a short answer.
- **Text only.** No scripts, no tool permissions, no network access. You can read every line before you install.

**How it was tested.** Each skill ran on invented work and personal cases in fresh sessions, with and without the skill, on Claude Opus 5.5 and Claude Sonnet 5.5. A blind AI judge ranked the replies twice: once on which reply would help the user most, and once against notes on each case's trap.

## Built for Claude, should work elsewhere

Consultant Kit follows the open [Agent Skills](https://agentskills.io) format, so any assistant that reads skills can load it. It was written and tested with Claude. If you use it in another assistant, [tell us how it went](https://github.com/gloriamu0001/consultant-kit/issues/new/choose).

## Credit and license

Consultant Kit is licensed under [CC BY-SA 4.0](LICENSE). You may use, share and adapt it, including for paid work, if you:

1. **Credit it.** For example: *"Based on Consultant's Problem-Solving Kit (github.com/gloriamu0001/consultant-kit), CC BY-SA 4.0."*
2. **Share adaptations alike.** If you publish a changed version, license it under CC BY-SA 4.0 too.

Each `SKILL.md` carries its license and source in its header, so the credit travels with every copy. Please keep those lines.

## Sources

The skills are written fresh. Ideas came from these sources, which are worth reading:

- **Books and essays:** Conn and McLean, *Bulletproof Problem Solving*; Hubbard, *How to Measure Anything*; Juran on the vital few; Rasiel, *The McKinsey Way*; Minto, *The Pyramid Principle*; Klein on the pre-mortem; Bezos's 2016 shareholder letter on reversible decisions; Wedell-Wedellsborg on reframing.
- **Repositories:** [thinking-framework-skills](https://github.com/product-on-purpose/thinking-framework-skills), [enterprise-ai-skills](https://github.com/sruthir28/enterprise-ai-skills), [lifeskills](https://github.com/santos-sanz/lifeskills), [consulting-problem-solving](https://github.com/wudpeker/consulting-problem-solving), [management-consulting](https://github.com/gcamilo/management-consulting), [aznatkoiny/skills](https://github.com/aznatkoiny/skills), [pm-evaluation-framework](https://github.com/kalyvask/pm-evaluation-framework).

## Contributing

Bad answer from a skill? Idea for a new move? See [CONTRIBUTING.md](CONTRIBUTING.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).
