<div align="center">

# Briefcase

**Seven problem-solving moves from consulting practice, packaged as skills for your AI assistant.**

Frame the real question. Decide what to skip. Test your hunch. Find what your notes add up to. Break your plan before reality does. Write the memo. Send the message people actually read.

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/gloriamu0001/briefcase-skills)](https://github.com/gloriamu0001/briefcase-skills/releases/latest)
![Skills: 7](https://img.shields.io/badge/skills-7-blue)
![Built for Claude](https://img.shields.io/badge/built%20for-Claude-D97757)
[![Security scan](https://github.com/gloriamu0001/briefcase-skills/actions/workflows/scan.yml/badge.svg)](https://github.com/gloriamu0001/briefcase-skills/actions/workflows/scan.yml)

[Install](#install) · [The seven skills](#the-seven-skills) · [See the difference](#see-the-difference) · [Never used a terminal? Start here](docs/getting-started.md)

</div>

---

## Why Briefcase

AI can now do almost any task to an averagely good level. Doing it excellently still takes expertise. Briefcase packages seven moves from consulting practice, so your assistant frames the question before it answers, marks its guesses, and puts the ask first.

Each skill does one move, works on its own, and starts when your request fits it. You don't need to learn any method first. Describe your problem in your own words.

## See the difference

Same request, same model (Claude Opus 5.5), fresh session: once on its own, once with the skill.

| The request | Claude on its own | Claude with Briefcase |
| --- | --- | --- |
| **"My manager wants a plan to fix adoption of our HR assistant. Where do I start?"** | Diagnoses first and questions the headcount measure, then gives a table of five causes and fixes, a December timing push and a four-part plan (720 words) | `briefcase-frame`: the one question to put to the manager, a check on the measure, five points where people drop off with how to check each, dated next steps and a note to send the manager (732 words) |
| **"Is our plan to launch a $29 paid tier and fund two hires from it ready?"** | "Not yet". Suggests a pre-order test and hiring only once revenue holds. Uses typical figures, such as 2–5% conversion, without marking them as estimates (453 words) | `briefcase-stress-test`: keep the launch, cut the link between forecast and hires. Quotes each weak line, works out the 3% case, gives early warning signs, a hiring rule tied to break-even, an ordered plan, and the figures it assumed (752 words) |
| **"Clean up this update to leadership"** (a delay and an $18k request buried at the end) | Leads with the news, as a memo with a summary section, headings, bullets and "[complete / on track]" placeholders (360 words) | `briefcase-communicate`: a plain email with the delay and the $18k in the first sentence and a yes-or-no question at the end, plus the two missing facts with ready wording (371 words) |

Full replies and how they were run: [docs/examples.md](docs/examples.md).

**At larger scale.** 28 test cases with planted traps, run on Claude Opus and Claude Sonnet, two runs each, judged blind by an AI judge:

- Asked which reply would help the user most, the judge picked the Briefcase reply first in **17 of 28** cases on Opus and **15 of 28** on Sonnet.
- Checked against each case's traps, the judge picked the Briefcase reply first in **54 of 56** cases. Briefcase replies fully avoided the trap in 109 of 112 replies; plain Claude in 44 of 112.

Plain Claude is already good, so the gain is in rigor more than in helpfulness. The judges were AI models, and the Briefcase author wrote the cases and the trap notes.

## The seven skills

| When you're… | Skill | What you get |
| --- | --- | --- |
| Staring at a vague problem, or handed a solution with no clear purpose | [`briefcase-frame`](skills/briefcase-frame/SKILL.md) | The one question whose answer would settle the decision, its scope, and its parts |
| Facing more to do or look into than time allows | [`briefcase-prioritize`](skills/briefcase-prioritize/SKILL.md) | What to do first, what to leave out, and when to stop |
| Holding a hunch you're about to bet time or money on | [`briefcase-test-hypotheses`](skills/briefcase-test-hypotheses/SKILL.md) | What must be true for it to hold, and the cheapest tests that could prove it wrong |
| Sitting on a pile of notes, interviews or research | [`briefcase-synthesize`](skills/briefcase-synthesize/SKILL.md) | Which way the material points for your decision, in at most three claims with evidence |
| About to sign, spend, announce or send something hard to undo | [`briefcase-stress-test`](skills/briefcase-stress-test/SKILL.md) | The guesses the plan leans on, how it would fail, and a verdict: proceed, revise or stop |
| Needing someone to make a call | [`briefcase-decide`](skills/briefcase-decide/SKILL.md) | A one-page decision memo with fair options, one recommendation, and what would reverse it |
| Writing an email or update that has to land | [`briefcase-communicate`](skills/briefcase-communicate/SKILL.md) | A message where the reader knows from the first lines what you ask and any bad news |

## Install

Pick the line that matches the app you use. Each route installs either one skill or all seven.

### Claude app (claude.ai, Claude Desktop, Cowork): no terminal

1. Turn on **Settings → Capabilities → Create and edit files**. Skills need it.
2. Install the skills, choosing one of these:
   - **All seven:** open **Plugins** in the sidebar, click **Add → Add marketplace**, enter `gloriamu0001/briefcase-skills`, then install **briefcase**.
   - **One skill:** download its zip below, then open **Plugins**, click **Add → Upload plugin**, and drop in the zip.

| Skill | Download |
| --- | --- |
| Frame | [briefcase-frame.zip](https://github.com/gloriamu0001/briefcase-skills/releases/latest/download/briefcase-frame.zip) |
| Prioritize | [briefcase-prioritize.zip](https://github.com/gloriamu0001/briefcase-skills/releases/latest/download/briefcase-prioritize.zip) |
| Test hypotheses | [briefcase-test-hypotheses.zip](https://github.com/gloriamu0001/briefcase-skills/releases/latest/download/briefcase-test-hypotheses.zip) |
| Synthesize | [briefcase-synthesize.zip](https://github.com/gloriamu0001/briefcase-skills/releases/latest/download/briefcase-synthesize.zip) |
| Stress-test | [briefcase-stress-test.zip](https://github.com/gloriamu0001/briefcase-skills/releases/latest/download/briefcase-stress-test.zip) |
| Decide | [briefcase-decide.zip](https://github.com/gloriamu0001/briefcase-skills/releases/latest/download/briefcase-decide.zip) |
| Communicate | [briefcase-communicate.zip](https://github.com/gloriamu0001/briefcase-skills/releases/latest/download/briefcase-communicate.zip) |

Step-by-step guide: [docs/getting-started.md](docs/getting-started.md). On a Team or Enterprise plan, an Owner may need to allow uploads or marketplaces first.

### Claude Code

```text
/plugin marketplace add gloriamu0001/briefcase-skills
/plugin install briefcase@briefcase-skills
```

The skills then appear as `/briefcase:briefcase-frame` and so on. To install one skill only, use the universal installer below.

### Any agent: Codex, Cursor, GitHub Copilot, Gemini CLI and 40+ more

Needs [Node.js](https://nodejs.org).

```bash
npx skills add gloriamu0001/briefcase-skills                          # choose skills and agents interactively
npx skills add gloriamu0001/briefcase-skills --skill briefcase-frame  # one skill
npx skills add gloriamu0001/briefcase-skills --skill '*'              # all seven
```

This installs into the current project. Add `-g` to install for all your projects.

### Any chat app, no install

Open a skill's `SKILL.md`, copy its text and its `eval.md` into a fresh chat, then describe your problem.

## Use it

Describe your situation the way you would to a colleague. The assistant picks the skill whose description fits. You can also call one by name:

- *"Use briefcase-frame: our AI pilot works in demos but nobody uses it. Where do we start?"*
- *"Stress-test this launch plan before I send it to the board."*
- *"Here are my notes from twelve customer interviews. What do they add up to for our pricing decision?"*
- *"Prioritize this list of twenty things my team wants to build next quarter."*
- *"Turn this into a decision memo for my VP."*
- *"Rewrite this update so leadership sees the delay and the budget ask first."*

## How it's built

Every skill follows the same shape: the method first, then the tools for each judgment, the shape of a useful reply, and a short self-check (`eval.md`) the assistant runs before it answers.

- **No personas.** No "you are a world-class consultant".
- **Guesses named, not stated as fact.** The reply ends with one line on what it assumed.
- **Proportionate.** A small question gets a short answer.
- **Text only.** No scripts, no tool permissions, no network access. You can read every line before you install.

**How it was tested.** Each skill ran on invented work and personal cases in fresh sessions, with and without the skill, on two models. Blind AI judges ranked the replies twice: once against notes on each case's traps, and once on which reply would help the user most. The first version won on rigor but lost on helpfulness, because its method showed in the reply as labels and templates. This version keeps the method as the assistant's working and gives you an answer you can use.

**Limits.** The tests used Claude models only, two runs per case, and AI judges rather than people. No controlled study shows that these methods lead to better decisions, so Briefcase does not claim that. It gives your thinking structure and leaves work others can inspect.

## Built for Claude, should work elsewhere

Briefcase follows the open [Agent Skills](https://agentskills.io) format, so any assistant that reads skills can load it. It was written and tested with Claude. If you use it in another assistant, [tell us how it went](https://github.com/gloriamu0001/briefcase-skills/issues/new/choose).

## Credit and license

Briefcase is licensed under [CC BY-SA 4.0](LICENSE). You may use, share and adapt it, including for paid work, if you:

1. **Credit it.** For example: *"Based on Briefcase (github.com/gloriamu0001/briefcase-skills), CC BY-SA 4.0."*
2. **Share adaptations alike.** If you publish a changed version, license it under CC BY-SA 4.0 too.

Each `SKILL.md` carries its license and source in its header, so the credit travels with every copy. Please keep those lines.

## Credits

The skills are written fresh. Ideas came from these sources, which are worth reading:

- **Books and essays:** Conn and McLean, *Bulletproof Problem Solving*; Hubbard, *How to Measure Anything*; Juran on the vital few; Rasiel, *The McKinsey Way*; Minto, *The Pyramid Principle*; Klein on the pre-mortem; Bezos's 2016 shareholder letter on reversible decisions; Wedell-Wedellsborg on reframing.
- **Repositories:** [thinking-framework-skills](https://github.com/product-on-purpose/thinking-framework-skills), [enterprise-ai-skills](https://github.com/sruthir28/enterprise-ai-skills), [lifeskills](https://github.com/santos-sanz/lifeskills), [consulting-problem-solving](https://github.com/wudpeker/consulting-problem-solving), [management-consulting](https://github.com/gcamilo/management-consulting), [aznatkoiny/skills](https://github.com/aznatkoiny/skills), [pm-evaluation-framework](https://github.com/kalyvask/pm-evaluation-framework).

## Contributing

Bad answer from a skill? Idea for a new move? See [CONTRIBUTING.md](CONTRIBUTING.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).
