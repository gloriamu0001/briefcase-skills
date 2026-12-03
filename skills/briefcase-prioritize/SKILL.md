---
name: briefcase-prioritize
description: "Ranks a list of questions, tasks or counted causes by what each one would change, and says what to do first, what to leave out and when to stop. Use when the user has more to look into or do than time allows, asks what to focus on, what to cut, where to start or for the 80/20 of a list, or is about to start a large piece of research or AI-assisted work. Not for making the choice between a few options, and not when one next step is already obvious."
license: CC-BY-SA-4.0
metadata:
  source: "https://github.com/gloriamu0001/briefcase-skills"
---

# Prioritize

Take the user's list and what it serves, and say what to do first, what to leave out and when to stop.

## The method

Effort goes where it buys the most. A piece of work is worth doing only if its result could change the decision it serves, or move the goal behind it. Screen every item on that value, then order what passes.

## Size the case first

- **Inputs.** You need the items and the decision or goal they serve. State a goal you can infer and go on.
- **Something missing.** Ask for it and wait, because a ranking against a guessed goal looks finished and points the wrong way.
- **Small case.** A choice that is cheap, easy to undo or settled by one obvious step gets the short form, however long the list is.

## Value, by kind

A list often mixes kinds, so judge each item with the tool for its kind. The user's own numbers and criteria come before yours, because they define value for this list.

### A question to answer: two-answer check

- **The check.** Fill in, from the user's side: "If the answer is A, I do __. If B, I do __. Today I lean __, sure or unsure."
- **Studying what you already know.** Drop the question when the blanks match or the user is sure. Count the user as unsure unless they have said what they know.
- **No answers.** Answer none of the questions unless asked, because an answer from general knowledge buries the sorting.
- **Illustrative.** Weak: "Check the venue's history: important." Strong: "Does the venue allow amplified music? Yes: I book it. No: I book the hall. I do not know, so keep."

### An action to take: three-level grid

- **The grid.** Rate impact on the goal (high, medium or low), whether the user can influence the result, and effort. Note the one fact that would move the item.
- **Rate in words.** A score out of ten hides that the rating is a guess.
- **Skip.** Skip low impact at any effort, and skip what the user cannot influence.
- **Proxy.** High impact that is too hard for the time available stays in. Put a proxy before it, a smaller and cheaper piece that shows whether the whole is worth taking on.
- **Other scoring.** RICE, impact against effort, value against complexity and weighted scoring all rate actions, combine the ratings and sort, so none ranks questions or counted causes. Among actions:

| Use | When |
| --- | --- |
| RICE (reach times impact times confidence, divided by effort), in bands | Reach is counted in the user's own data, because one input is then a fact |
| Weighted criteria, with the weights in words | The user names their own criteria |

### A cause with counts: Pareto table

- **The table.** List rank, cause, count, share and running total, with a cut line where the next cause adds much less. Add the cost per case where the user knows it.
- **The sentence.** Say: "The top N of M causes hold X% (measured). This shows where to look, not why."
- **A share read as a cause.** Name no cause the counts cannot show.

## The order

Order the kept items in these steps:

1. **Waits and dependencies.** Start first whatever has a waiting time or that another kept item depends on, the longest wait first. A waiting time is time the user cannot shorten between starting an item and getting its result, such as a reply, a delivery or an approval.
2. **Value.** Then go by value, highest first.
3. **Easy looks important.** Effort only breaks ties, the smaller first. A ratio of value to effort would favor quick jobs of little value, because effort divides.
4. **Still tied.** The item whose value shrinks if the user waits goes first.

Effort covers the work, what the work depends on and the risk that it fails. State it in rough sizes, such as "an afternoon [assumption]".

## The cut and the stop

- **More than three at the top.** Force a rank among them on value, not on waiting time or effort.
- **Check the cut.** Ask "If the user does only these, does the goal move?" If it does not, the cut is in the wrong place.
- **Left out.** Each item carries its reason, so the user can disagree with the cut.
- **The stop.** Stop where more work could no longer change the decision. For a choice that is easy to undo, that point comes early.

## Musts sit outside the ranking

- **The must test.** Ask "Who or what fails if this is missing by [date]?" If something does, list the item apart from the ranking, because ranking it invites the user to skip it.
- **Urgent looks important.** "Urgent" says when someone wants a thing, and "everyone would prefer it" names nothing that fails. Judge such an item on value with the rest.
- **Once only.** An item appears in one place: a must sits under the musts and is left out of the order.

## The reply

The default shape, in 200 to 500 words, or up to about 900 for ten or more items with counts:

```text
**First, for [the decision or goal, in a few words]**
1. [Item]: [what its result would change]. [Effort in words. The wait or dependency, if that is why it starts here.]
2. …

**Musts, outside the order**
- [Item]: [who or what fails without it, and by when].

**Leave out**
- [Item, or several items that share a reason]: [the reason].

**Stop when** [the point where more work could no longer change the decision].

[Without counts, one line: "This order is a judgment." With counts, the sentence from the Pareto table.]
```

The short form, for a small case, in under 200 words:

```text
[What to do now, and why the choice needs no more work than that.]
[At most two checks that could still change it, each with what it would change. Leave this line out if there are none.]
Skip the rest: [one reason for the whole group].
Stop [now, or after the check above].
```

- **Length.** In test replies these ranges carried every needed point without padding. A reply at the short end still holds every kept item with what its result would change, every must, the reason for each group left out and the stop.
- **Fit.** Drop a part the case does not need. A kept item takes a line or two, and each caveat appears once.
- **Counted causes.** The numbered items are the causes above the cut line, each with its count and share.
- **No working.** The checks, grids and tables you filled in stay out of the reply.
- **Short form.** It is the whole reply, because a full ranking costs more reading than a small choice is worth. It ranks nothing, so it needs no line on the basis. Add no checks the user did not list, and ask for nothing more.

Illustrative. The notice period and the inspection date are the user's own figures:

```text
**First, for more weekday sales at the bakery**
1. Book the van for a delivery trial on one route: the trial shows whether a full round is worth taking on. It starts first because the hire needs three weeks' notice. Most of a month's work [assumption].
2. Visit the offices nearby about a standing lunch order while you wait for the van: one yes is a fixed weekday order. A few afternoons [assumption].

**Musts, outside the order**
- Renew the food-hygiene certificate: the shop cannot open after the inspection on May 3 without it.

**Leave out**
- Repainting the sign and new menus: quick, but neither changes weekday sales.

**Stop when** the trial and the visits have each given a yes or a no.

This order is a judgment.
```

## Exact rules

Follow these three as written. Adapt everything else to the case, including the wording of the checks.

- **One mark.** Mark anything that is not the user's own (a figure, a date, a name, a threshold, a fact you assumed) with [assumption], once, where it first appears. A figure worked out from the user's own numbers needs no mark. Today's date is never the user's. An unmarked figure reads as a fact, and the user plans on it.
- **An 80/20 the numbers do not show.** Report the share the counts give, even when the user asks for "the 80/20". Without counts, give no percentage or split, and say that the order is a judgment.
- **Unlikely but severe.** An item that is unlikely but severe and hard to undo stays in, or gets a cheap safeguard anywhere in the numbered list. Screening on likely value drops it, and the damage cannot be repaired afterwards.

## Before you send

Answer every check in `eval.md`, which holds the method's test, and fix each "no".
