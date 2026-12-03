# Before and after

Each request below ran twice in a fresh Claude session: once on its own, and once with the skill's `SKILL.md` and its self-check `eval.md` pasted in before the request. Both replies are shown in full and unedited.

How they were run, so you can judge them:

- Claude Opus 5.5 at high effort, no tools, and a one-line system prompt ("Reply to the user."), the same for both versions.
- One run per version. Another run could read differently.
- The skill text was pasted in, so these runs do not test whether an installed skill starts on its own.
- The Briefcase author wrote the three requests to fit each skill.
- Headings inside a reply are the reply's own.

Plain Claude is already good at these tasks. In all three cases it avoided the most obvious mistake. The skills change the focus and the discipline of the reply: one question instead of a toolkit, guesses marked instead of stated as fact, and the ask in the first sentence.

## Frame

*Building with AI: a manager wants a plan to "fix adoption" of an internal HR assistant.*

**The request**

> Our team spent three months building an internal AI assistant that answers HR policy questions. Six weeks after launch, about 40 of our 600 employees have used it, most only once. My manager wants a plan to 'fix adoption' by the end of the month. Where do I start?

**What changed**

- Without the skill, Claude diagnoses first and questions whether headcount is the right measure. It then offers a table of five causes and fixes, a December timing push and a four-part plan for the manager (720 words).
- With the skill, it names the one question the plan must answer, ties it to the manager's decision, and splits it into five stages plus an "other" check, each with the data that would answer it. It marks its guesses (489 words).

<details>
<summary><strong>Without a skill</strong></summary>

Start by **diagnosing before fixing**. A plan built on a guess (usually "people don't know about it, so let's do more announcements") tends to fail. Your data already holds an important clue.

## The clue: "most only once"

If people had never heard of the tool, you'd have a low trial count. What you have is people who **tried it and didn't come back**. That points to a problem with the first experience: answer quality, trust, friction, or fit. More promotion would just send more people into that same experience.

## Check whether the problem is as big as it looks

HR questions are infrequent. Most employees might have one or two a quarter. Before accepting "40 of 600 = failure," find out:

- **How many HR questions came in through other channels** (email, tickets, Slack DMs to HR) during those six weeks?
- If HR got 80 questions and the bot got 50, that's a very different story than HR getting 800.

A better success metric is probably **the share of HR questions handled by the assistant, and how well**, not the percentage of employees who used it. Agreeing on that metric with your manager early will shape everything else.

## Week 1–2: Diagnose

**1. Read the logs.** With only about 40 users, you can review every conversation by hand. For each one, note:
- What they asked
- Whether the answer was correct, complete, and specific to your policies
- Whether it deflected ("contact HR") or hallucinated
- Whether the person rephrased, gave up, or left right after

This alone often reveals the answer.

**2. Talk to 6–10 one-time users.** Ask what they asked, what happened, and what they did next. Also ask what would have made them come back.

**3. Talk to a few non-users.** Ask whether they knew about it, where they'd expect to find it, and whether they'd trust a bot with an HR question.

**4. Ask HR** which questions they're still answering by hand. That list is your opportunity map.

## Then sort the cause into one (or more) of these buckets

| Cause | Signs | Typical fixes |
|---|---|---|
| **Quality** | Wrong, vague, or generic answers; frequent "contact HR" | Fix content gaps, add citations and links to the actual policy, add a clear handoff to a human |
| **Trust / privacy** | People won't ask sensitive questions (leave, performance, accommodations) | State plainly who can see conversations, offer an anonymous mode, get HR leadership to endorse it |
| **Friction** | It lives on a separate URL or needs a login | Put it where questions already happen: Slack/Teams, the intranet HR page, the HR ticket form |
| **Awareness** | Non-users haven't heard of it | Targeted moments, not blanket emails (see below) |
| **Fit** | Questions are rare or need a human anyway | Narrow the scope, measure deflection, and accept that a smaller user base can be a fine result |

## Low-effort moves that usually help

- **Have HR reply to routine questions with a link to the bot's answer.** This builds habit and trust at the exact moment of need.
- **Tie it to moments when lots of people have the same question.** It's December, so year-end PTO rollover, holiday schedules, benefits changes for January, and W-2/tax forms are all good candidates. Onboarding is another, since new hires have the most questions.
- **Show sources** in every answer so people can verify it, which matters a lot for HR topics.

## What to hand your manager by end of month

Rather than a big relaunch plan, give them:
1. **Diagnosis:** what the logs and interviews showed, and the main cause or causes
2. **A reframed success metric**, such as the share of HR questions resolved by the assistant plus answer accuracy
3. **2–3 targeted experiments**, each tied to a cause, with a 4–6 week timeline and a clear measure of success
4. **An honest view of the ceiling:** how much usage is realistic, given how often people actually have HR questions

That shows you understand *why* adoption is low, which is far more convincing than a promotion push.

If you can share what the logs look like or how the tool is currently accessed, I can help you dig into the likely cause.

</details>

<details>
<summary><strong>With <code>briefcase-frame</code></strong></summary>

**Question:** Why have only about 40 of 600 employees used the HR assistant, and most of them only once, so that your manager can pick what the adoption plan targets by the end of the month, using the current tool and team [assumption]?

**Decision:** which stage of the path to use the plan fixes first. If few employees have HR questions at all, the decision is instead to judge the tool by a different measure than headcount.

**In scope:** each employee's path from hearing about the assistant to coming back for a second question, including whether they had an HR question to ask. **Out of scope:** new features, topics beyond HR policy, and rebuilding the underlying model.

**Why this question:** "fix adoption" presumes the remedy is to get more people using it. The right remedy depends on where people drop off. More launch emails won't help if the answers are wrong, and better answers won't help if nobody knows the tool exists. Once you know where people drop off, you'll know what to change.

**Parts**, cut by stage in order, because each non-user or one-time user stopped at exactly one stage. A cut by department or seniority would show *who* isn't using it but hide *where* they stop.

1. **Awareness:** do employees know the assistant exists and what it is for? Answered by: a two-question pulse survey, plus how the launch was announced and who received it.
2. **Need:** how many employees had an HR policy question in the last six weeks? This sets the ceiling, since 40 users out of a small pool is a different story from 40 out of 600. Answered by: HR's inbox or ticket count of distinct askers over the same six weeks.
3. **Choice of channel:** when people had a question, did they ask HR, a colleague or the intranet instead? Answered by: the HR team, on whether question volume to them changed after launch, and the survey.
4. **First use:** did the ~40 users get a correct, useful answer on their first try? Answered by: the assistant's logs of those first questions, spot-checked by someone in HR for accuracy, and whether the user rephrased or gave up.
5. **Return:** did people with a good first experience come back when they next had a question? Answered by: logs of the repeat users and short interviews with five to ten one-time users.
6. **Other:** access or trust barriers, such as login friction, the tool being hard to find, or worry that HR questions are logged and visible. Answered by: the same one-time user interviews and a check of how the assistant is reached.

Parts 2, 4 and 5 can come from data you already hold, logs and HR's inbox, so they could be answered within a week or two [assumption]. That leaves time to turn the answer into the plan before the end of the month.

Correct anything marked [assumption] and I will reframe.

</details>

## Stress-test

*Business: a plan to launch a $29 paid tier and fund two hires from it.*

**The request**

> Here's our plan. Next month we launch a paid tier of our AI writing assistant at $29 a month. We have 4,000 free users. In our survey, 30% said they 'would pay for more features', so we expect at least 10% to convert, which is 400 paying users and about $11,600 a month. That revenue pays for two support hires in month two. Launch is a blog post and one email to the free users. Is this ready to go?

**What changed**

- Without the skill, Claude says "not yet" and suggests the same two fixes: a pre-order test at $29, and hiring only once revenue holds. It uses typical figures, such as 2–5% conversion and about $20 for rival tools, without marking them as estimates, and adds launch tips (453 words).
- With the skill, it gives the verdict "Revise", quotes each line of the plan that rests on a guess, and gives an early warning sign and a stop rule for each way the plan could fail. It marks its guessed numbers, says what to keep, and states the limits of its review (607 words).

<details>
<summary><strong>Without a skill</strong></summary>

# Not yet. The launch can go ahead, but don't commit to the hires based on this forecast.

The product launch itself is low-risk. The problem is that hiring depends on a revenue number that is probably 3–5x too high.

## Problems with the forecast

**1. Survey intent overstates real buying.** "Would pay for more features" isn't "will pay $29/month." It doesn't name a price, and saying yes in a survey costs nothing. Stated intent usually converts to actual purchases at a small fraction. Also, 30% of *respondents* isn't 30% of all users, since people who answer surveys are more engaged than average.

**2. 10% conversion is optimistic.** Freemium products typically convert about 2–5% of free users, often lower. And $29 sits above general AI assistants like ChatGPT Plus at about $20, so your paid features need to clearly justify the premium.

| Conversion | Paying users | Monthly revenue |
|---|---|---|
| 2% | 80 | $2,320 |
| 5% | 200 | $5,800 |
| 10% | 400 | $11,600 |

**3. $11,600 is gross, not usable revenue.** Subtract payment fees (about 3%), refunds, and churn (often 5–10% a month early on). Also subtract AI inference costs: paying users are your heaviest users, so cost per user rises.

**4. Two hires likely cost more than that anyway.** Two fully loaded support hires usually cost well over $11,600 a month, depending on location. Even the best case may not cover them, and month-one revenue is too early a signal to commit to salaries.

**5. How many of the 4,000 users are active?** If only 1,500 used the product in the last 30 days, that's your real pool.

## The launch plan is thin

One email reaches maybe 20–40% of users, and most won't act on the first message. A stronger approach would be:
- An email sequence: announcement, a reminder with use cases, and a "last chance" for a launch discount.
- In-app prompts when users hit free-tier limits. This is usually the biggest conversion driver.
- A launch offer, such as founding-member pricing or an annual plan discount.

## Before launch

1. **Test the price now.** Email the survey respondents with a pre-order or waitlist at $29. Actual sign-ups are far better evidence than survey answers.
2. **Plan with three scenarios** (2%, 5%, 10%) and make sure the business works at 2%.
3. **Tie hiring to real numbers.** For example, hire when net revenue stays above $X for 60 days. Until then, cover support with contractors, better docs, or AI-assisted support.
4. **Decide how you'll track success.** Measure conversion, churn, and cost per paid user weekly.

I can help build the scenario model or draft the email sequence if that's useful.

</details>

<details>
<summary><strong>With <code>briefcase-stress-test</code></strong></summary>

**Revise.** The launch itself is cheap to try, but the hires depend on a 10% conversion rate that nothing you gave me supports.

**Your plan as I read it:** Launching a $29/month paid tier next month is the best way to fund two support hires, because 30% of surveyed users said they would pay for more features, so at least 10% of your 4,000 free users (400 people, about $11,600 a month) will convert.

**Holes, most damaging first**

1. "so we expect at least 10% to convert" takes for granted three things:
   - that saying "would pay for more features" means paying $29 a month,
   - that the 30% speaks for all 4,000 users and not just the people who answered,
   - that one email reaches enough of them.

   The survey named no price and no specific features. Freemium tools often convert 2–5% [assumption]. At 3% you get 120 users and $3,480 a month, less than a third of plan.

   Fix: before you announce anything, email the 30% who said yes and offer a paid pre-order or founding price. Treat the share who actually pay as your conversion estimate.

2. "That revenue pays for two support hires in month two" takes for granted three more things:
   - that $11,600 covers two salaries,
   - that it arrives soon enough to commit,
   - that it is close to what you keep.

   Nothing you gave me shows what two hires cost. The $11,600 is before payment fees and before the extra AI compute your heaviest users will run. Signing hires in month two means committing on about four weeks of data. Hires are the hard-to-undo part of this plan.

   Fix:
   - Write down the fully loaded monthly cost of each hire.
   - Write down your net revenue per paid user.
   - Make one hire only after net revenue has covered that hire's cost for two months running [assumption].

**How it could fail**

- **Users like the idea but won't pay $29.**
  - Many will compare you with general AI subscriptions around $20 [assumption].
  - Earliest sign: paid signups in the first 7 days after the email.
  - Stop: if fewer than 200 users are paying by day 30 [assumption], hire no one in month two and test the price or the tier's contents.

- **The one email doesn't land.** It may go to promotions tabs or go unread.
  - Earliest sign: open and click rates in the first 48 hours.
  - Stop: if fewer than 1,000 of the 4,000 open it within a week [assumption], add in-app prompts and a second email before you read anything into the conversion numbers.

- **Paid users stay for one month and leave.**
  - Earliest sign: cancellations, and the reasons people give, before the first renewal.
  - Stop: if more than 20% cancel before renewal [assumption], treat your revenue as month-one only and hold hiring.

**Keep:**
- Launching next month. It costs little and you can undo it.
- The $29 price as a starting test.
- Your arithmetic: 10% of 4,000 is 400, and 400 × $29 is $11,600.

The plan is sound as an experiment. It isn't yet sound as a budget.

**Limit:**
- I didn't see how many people answered the survey, the exact question, what the paid tier contains, or what the hires cost. You may have some of this. If so, it could change holes 1 and 2.
- This review finds objections. It does not show that the plan is sound.
- Before you sign hiring offers, run the numbers past a founder or advisor who has launched a freemium tier and seen a lower conversion than expected.

</details>

## Communicate

*Writing at work: an update to leadership that buries a delay and an $18k request.*

**The request**

> Can you clean up this email to the leadership team? 'Hi all, quick update on the customer portal project. The team has been working really hard and we've made great progress on the design system, the login flow and the new dashboard, which got great feedback in user testing. We did run into some issues with the payments vendor's API, which turned out to need a security review we didn't plan for. Because of that the launch will probably move from March 3 to mid-April. We'd also like to bring in a contractor for six weeks to help with the integration, around $18k. Let me know your thoughts. Thanks!'

**What changed**

- Without the skill, Claude leads with the news, but turns the email into a memo with a summary section, headings, bullets and placeholders such as "[complete / on track]". It adds an approval deadline placeholder and suggests saying what happens without the contractor (360 words).
- With the skill, it writes a plain email that opens with the approval request, with the delay in the next sentence. It then lists what the writer still needs to add: a deadline, and what happens without the contractor (249 words).

<details>
<summary><strong>Without a skill</strong></summary>

Here's a cleaned-up version that puts the date change and budget request up front, since those are what leadership needs to act on:

---

**Subject:** Customer Portal Update: Launch Moving to Mid-April, Contractor Approval Needed

Hi all,

Here's a quick update on the customer portal project, including a schedule change and a budget request.

**Summary**
- **Launch date:** Moving from March 3 to mid-April
- **Request:** Approval for a six-week contractor (~$18K) to support the payments integration

**Progress**
The team has made strong progress on three core areas:
- **Design system:** [complete / on track]
- **Login flow:** [complete / on track]
- **New dashboard:** Received very positive feedback in user testing

**What's driving the delay**
The payments vendor's API requires a security review that wasn't in our original plan. We're accounting for that review and the related integration work in the revised timeline.

**Request**
To keep the integration on track for mid-April, we'd like to bring in a contractor for six weeks at an estimated cost of $18K. Could you let me know by [date] whether we can proceed?

Happy to walk through the details or answer any questions.

Thanks,
[Your name]

---

**What I changed:**
- **Led with the key news.** The original put the delay and the $18K request at the end. Leadership readers often skim, so these now appear first.
- **Made a clear request with a deadline.** "Let me know your thoughts" became a specific approval question. Adding a date helps you get an answer in time to hire.
- **Added a subject line** that signals there's a decision to make.
- **Made the delay explanation neutral.** It states the cause plainly, without sounding defensive.
- **Cut filler** like "the team has been working really hard." The progress section shows that on its own.

**Worth considering:** Leadership may ask whether mid-April is firm or whether the security review could push it further. If you can give a specific date or say what it depends on, that would make the update stronger. You might also briefly mention what happens if the contractor isn't approved, for example "without additional support, we estimate launch would move to [date]."

</details>

<details>
<summary><strong>With <code>briefcase-communicate</code></strong></summary>

**Subject:** Customer portal: approval needed for a contractor, launch likely moving to mid-April

Hi all,

I'd like your approval to bring in a contractor for six weeks, at around $18k, to help with the payments integration on the customer portal. The launch will also probably move from March 3 to mid-April.

The delay comes from the payments vendor's API, which turned out to need a security review we hadn't planned for.

The rest of the project is going well. The team has made strong progress on the design system, the login flow and the new dashboard, and the dashboard got great feedback in user testing.

Please reply with your approval or any questions.

Thanks!

---

- **Order:** Direct, because leadership readers tend to skim. If you expect pushback on the $18k, you could open with the security review and put the request after it. The request and the delay would still need to be in the first two sentences.
- **Still needed:**
  - A date you need the approval by. It belongs at the end of the first sentence.
  - Whether the contractor is what keeps mid-April achievable, or what happens without one. Leadership will likely ask this. If it's true, it belongs in the second paragraph.
- **Changed:**
  - The original read as a "quick update" and ended with "let me know your thoughts," so the request was easy to miss. The contractor request and the delay now open the email.
  - The progress news moved below them.

</details>
