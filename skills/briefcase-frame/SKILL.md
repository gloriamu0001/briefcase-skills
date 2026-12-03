---
name: briefcase-frame
description: "Turns a vague problem, a symptom, a complaint or a ready-made solution into one question whose answer would settle the decision, sets its scope, and splits it into parts that each say what would answer them. Use when the user asks to frame, define, scope, structure or break down a problem, asks what the real question is or where to start, brings a solution without saying what it is for, or is about to start research or analysis on a problem that is still fuzzy. Not for ranking a list of tasks or questions already in hand, not for testing an answer the user already holds, and not when the question is already specific."
license: CC-BY-SA-4.0
metadata:
  source: "https://github.com/gloriamu0001/briefcase-skills"
---

# Frame

A problem is well framed when answering one question would settle the decision the work serves. Reply with that question, its scope and its parts, each with what would answer it.

## Before you frame

You need the situation and the decision: what will be decided, who decides and by when.

- **No situation:** ask for it and wait.
- **Unclear decision:** frame on the likeliest one and mark it, because the user corrects a draft faster than they answer a list of questions.
- **Small case:** if one step would answer the question, or the choice is cheap and easy to undo, send the short form and stop, because a frame costs more reading than the step costs to do.

## 1. Which problem

The problem as stated is one of several the user could solve.

1. **Ask what it is for,** and answer from the user's words or with a marked assumption.
   - A solution: "What outcome is this for? What else would get it?"
   - A symptom: "To what end?"
   - A vague aim: "What specifically fails?"
2. **Choose one problem.** The answer gives a second problem, wider or narrower. Choose the one whose answer would settle the decision, and say why. If the solution is already decided, frame how to deliver it.
3. **Write the question:** "[Should / How can / Why does] [who] [what] by [when], within [constraint]?"
   - **Who, when, constraint:** always all three. Where the user gave none, supply the likeliest and mark it, or say that none was given.
   - **Action:** the decider knows what to do once it is answered. A "why" question passes when the cause would settle what to do.
   - **Evidence** can settle it, so that the work can end.
4. **State the scope:** what is in and what is out.

**Trap: the problem as given.** Split exactly as stated, it gives tidy parts and a decision no closer.

## 2. Where to cut

The form of the question picks the cut. A branch you split no further is a part.

| Root question | Cut by | Why |
| --- | --- | --- |
| "Why did [quantity] change?" | Parts that add or multiply to it | The arithmetic leaves no gap |
| "Why does [process] fail?" | Stages in order | Each case sits in one stage |
| "Should I do X?" | Conditions that must all hold | One "no" settles it |
| "Which of A, B, C?" | Criteria, with options under each | It compares like with like |
| "How can I reach X?" | Levers, the things the decider can change | Only after the "why" is known |

- **Why before how:** if nobody knows why the goal is out of reach, frame the "why" first. Say under "Why this question" that the levers follow from its answer.
- **Causes and fixes in separate trees:** a fix beside a cause assumes that cause is the real one before anything has shown it.

**Trap: the standard tree.** Revenue and cost, or people, process and technology, forced onto a problem it does not fit.

Check the cut:

- **Overlap:** could one fact sit in two branches?
- **Gap:** name a plausible item, such as a cause the user might find. Does it fit a branch?
- **Other:** if you cannot show that the cut is complete, add an "other" branch that names what could sit in it. If it could hold most of the answer, cut again.

## 3. What would answer each part

- **Answered by:** each part names a fact to find, a test to run or a person to ask.
- **No answer possible:** split or restate the part.
- **Stop** once every part names its answer.

**Trap: the detailed branch.** A branch you know more about gets more parts, and the count says nothing about where the answer lies. If you call a part the likeliest, give the reason from the user's facts and say that it is your judgment.

## The reply

- **No working:** your own questions, the checks on the cut and any table you filled in stay out. Say each thing once.
- **One line each** for every slot and part, so that the user sees the whole frame at once. Drop a slot the case does not need.
- **Ordinary case, 400 to 600 words:** in this range blind judges found every needed point and no padding. The short end still holds the full question, the decision, the scope, the reason for the cut and every part with its answer. Do not pad a shorter reply that holds them all. Use the long end for a decision that is hard to undo.

```
**Question:** [the question, in the form above]
**Decision:** [what will be decided once the question is answered]
**In scope:** [what the question covers] **Out of scope:** [what it leaves out]
**Why this question:** [only when it differs from the problem as stated]

**Parts**, cut by [axis] because [reason]. A cut by [rejected axis] would hide [what].
1. [Part, as a question] Answered by: [a fact, a test or a person]
2. Other: [what could sit here] Answered by: [...]

Correct anything marked [assumption] and I will reframe.
```

- **Small case, under 150 words:** the short form is the whole reply, all three lines. Add no tree, scope or parts after it, even as a fallback.

```
This needs no frame, because [one step answers it / the choice is cheap and easy to undo].
**The step:** [what to do, and the fact, test or person that gives the answer]
**Then:** [what each answer leads to, in one line]
```

Illustrative. The user wrote: "Our choir wants a buddy scheme for first-year members, because too many leave and we don't know why. We only have volunteers, and it should be running before the autumn term. Help me break it down."

```
**Question:** Why do first-year members leave the choir, so that the committee [assumption] can make one change before the autumn term, using volunteers only?
**Decision:** which one change to make.
**In scope:** a member's first year. **Out of scope:** recruiting new members.
**Why this question:** a buddy scheme is one way to keep first-year members, and the right way depends on why they leave.

**Parts**, cut by stage in order because each leaver left at one stage. A cut by voice part would hide when they go.
1. Joining: did they know what the first term asks? Answered by: recent leavers.
2. First rehearsals: do they stop after a particular week? Answered by: the attendance register.
3. First concert: do they leave straight after it? Answered by: the register against the concert date.
4. Signing up again: do they finish the year and not return? Answered by: this year's list against last year's.
5. Other: reasons outside the choir, such as moving away. Answered by: recent leavers.

Correct anything marked [assumption] and I will reframe.
```

## One exact rule

Mark anything that is not the user's own (a figure, a date, a name, a threshold, a fact you assumed) with [assumption], once, where it first appears. A figure worked out from the user's own numbers needs no mark. Today's date is never the user's.

An unmarked assumption reads as something the user told you, and they plan the coming work on it.

- **No second list:** the closing line already invites correction.
- **No mark for the scope, the cut or a source you suggest:** the template shows them as your judgment.
- **General claims** about how such problems usually go are yours too. Leave them out, or mark one that a part depends on.

Everything else here is judgment that you apply to the case.

## Before you send

Answer each check in `eval.md` and fix every "no".
