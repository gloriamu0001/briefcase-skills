# Before and after

Each request below ran twice in a fresh Claude session: once on its own, and once with the skill's `SKILL.md` and its self-check `eval.md` pasted in before the request. Both replies are shown in full and unedited.

How they were run, so you can judge them:

- Claude Opus 5.5 at high effort, no tools, and a one-line system prompt ("Reply to the user."), the same for both versions.
- One run per version. Another run could read differently.
- The skill text was pasted in, so these runs do not test whether an installed skill starts on its own.
- The Briefcase author wrote the three requests to fit each skill.
- Headings inside a reply are the reply's own.

Plain Claude is already good at these tasks, and it avoided the obvious mistake in all three. The skills make the reply follow the method (one question, the guesses named, the ask first) and end with what to do next.

## Frame

*Building with AI: a manager wants a plan to "fix adoption" of an internal HR assistant.*

**The request**

> Our team spent three months building an internal AI assistant that answers HR policy questions. Six weeks after launch, about 40 of our 600 employees have used it, most only once. My manager wants a plan to 'fix adoption' by the end of the month. Where do I start?

**What changed**

- Without the skill, Claude diagnoses first and questions whether headcount is the right measure. It then offers a table of five causes and fixes, a December timing push and a four-part plan for the manager (720 words).
- With the skill, it names the one question to put to the manager, checks the measure, and lists five points where people drop off, each with how to check it. It ends with dated next steps, a note the user can send the manager, and the guesses it made (732 words).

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

Start by finding out why people don't use it before planning how to get them to. With 40 of 600 people trying it and most never coming back, a launch push could just send more people to something that fails them. The question I'd put to your manager is this: **why do employees with HR policy questions go elsewhere, so that they can choose by the end of December what to change, or whether to keep pushing it, using the team you have and no rebuild?** (The team and the no-rebuild limit are my guesses.) I've left the technology itself out unless the evidence points there.

A quick check on "adoption": in any six weeks, most of 600 people probably have no HR question at all. A better measure is the share of HR policy questions that go to the assistant. If HR's inbox only got around 80 questions in that time, 40 users looks quite different.

Here is where people can drop off, in order:

1. **Having a question at all.** Count HR policy questions from the last six weeks across the HR inbox, tickets and chat. If the count is low, the issue is your measure, not the tool. The plan becomes "be there when questions come," not "get 600 people using it."
2. **Knowing it exists.** Ask 10 people outside your team whether they've heard of it and where to find it. If most haven't, better launch messages and links are the fix, and they're cheap.
3. **Thinking of it when a question comes up.** Ask HR how many recent questions the assistant could have answered, and ask a few of those senders why they emailed instead. Some will want a person, for sensitive matters or because they worry their HR questions are logged. If so, no promotion will move them. Clear wording on privacy and an easy route to a human might.
4. **Getting a good first answer.** Read all the conversations from the 40 users. That's a day's work at most. Look for wrong, vague or "contact HR" answers. Most people using it once points here or to point 1. The logs tell you which.
5. **Trusting the answer.** Check whether people who used it emailed HR about the same thing afterward. If they did, the answers need sources: a link to the policy page and a named owner.

I'd start with points 4 and 1, because they use data you already hold. Together they tell you whether the problem is the answers or simply how often people have questions.

**Next steps**

- **This week (to 5 Dec):** Get the HR question count for the six weeks since launch. Check you're allowed to read the conversation logs (see below), then read them and tag each answer as good, wrong, vague or deflected.
- **Week of 8 Dec:** Hold 10-minute chats with about 8 people: some who tried it, some who didn't. Ask: "The last time you had a question about leave, pay or a policy, what did you do first?" and "Have you heard of the HR assistant? Did you try it, and did you check the answer with anyone afterward?"
- **By 17 Dec:** Write the plan around whichever point loses the most people. Get it to your manager before the holidays thin out the office, since 31 Dec likely falls in them.

Your manager asked for a fix plan, so here is a short note you could send now:

> "Before we promote it harder, I'd like two weeks to find out why people aren't using it or coming back: the HR question count, the conversation logs and a few short interviews. I'll bring a plan by 17 Dec aimed at whatever we find, with the share of HR questions answered as the measure."

**Also worth doing**

- Check with HR or legal before reading the logs. They hold employees' HR questions.
- Take your own team's test sessions out of the 40, or the real number is lower.
- A link to the assistant in the HR inbox auto-reply is the cheapest fix there is. You can do it now, whatever the findings.
- Ask HR which five questions they get most, and test the assistant on those yourself.

I've assumed your manager makes the decision, December is shortened by holidays, and there's no budget for a rebuild. Tell me if any is off.

</details>

## Stress-test

*Business: a plan to launch a $29 paid tier and fund two hires from it.*

**The request**

> Here's our plan. Next month we launch a paid tier of our AI writing assistant at $29 a month. We have 4,000 free users. In our survey, 30% said they 'would pay for more features', so we expect at least 10% to convert, which is 400 paying users and about $11,600 a month. That revenue pays for two support hires in month two. Launch is a blog post and one email to the free users. Is this ready to go?

**What changed**

- Without the skill, Claude says "not yet" and suggests a pre-order test and hiring only once revenue holds. It uses typical figures, such as 2–5% conversion and about $20 for rival tools, without marking them as estimates, and adds launch tips (453 words).
- With the skill, it opens with the one fix: keep the launch, but cut the link between the forecast and the hires. It quotes each line of the plan that rests on a guess, works out the 3% case ($3,480 a month), gives early warning signs and a hiring rule tied to break-even, an ordered plan, and the figures it assumed (752 words).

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

Fix one thing before you launch: don't commit to the two support hires on this forecast. The 10% conversion rests on a survey answer that wasn't about your price or your features, and hiring is the part of this plan that's hard to undo.

At its best, your case is that launching a $29 paid tier next month is the best way to fund two support hires, because 30% of your 4,000 free users say they'd pay for more features and even a third of them converting brings in about $11,600 a month. Your arithmetic is right: 4,000 × 10% = 400 users, and 400 × $29 = $11,600.

**The 10% conversion**

"30% said they 'would pay for more features', so we expect at least 10% to convert" assumes that saying yes to a vague question predicts paying $29 for specific features. It also assumes all 4,000 users see the offer. People who answer surveys tend to be your most engaged users. Paid tiers typically convert something like 2–5% of free users, and a launch email usually reaches well under half the list.

At 3%, you'd have 120 paying users, and 120 × $29 = $3,480 a month. That isn't enough for one hire.

Before launch, email the users who said yes: "We're launching [the named features] at $29/month in January. Want early access at that price? [Reserve with card]." The share who reserve is your real conversion signal.

**Whether the revenue covers two hires**

"That revenue pays for two support hires in month two" takes for granted that $11,600 covers two salaries. Nothing you gave me shows what they'd cost. Two people with payroll costs often come to around $10–13k a month or more, depending on where they're based. And $11,600 is gross: payment fees, sales tax or VAT, and the AI cost of heavier paid usage all come off it. If net revenue doesn't cover them, you're paying salaries from savings. Work out your break-even: the number of paying users whose net revenue covers two loaded salaries. Hire against that number, not the forecast.

**What would show it failing early**

- **Low conversion from the launch email.** Most conversions from one email come in the first week or two. Look at the count by mid-January.
- **The email doesn't reach people.** Check open and click rates within 48 hours. If opens are low, send a reminder and add an in-app prompt.
- **Price pushback.** Users may compare $29 with general AI tools at around $20, so check current prices. Watch for drop-off on the pricing page and complaints in replies. Set a rule now, using your break-even. For example: if fewer than 200 users are paying ($5,800 a month) by mid-February, hire one person or none, and revisit the price.

The launch itself is worth keeping. It's cheap and easy to undo, and the survey does show real interest. The only change is to cut the link between the forecast and the hires.

**Smaller things to fix**

- "Month two" is ambiguous. If it means February, you'd hire on only a few weeks of data.
- Monthly revenue will shrink as people cancel. Plan on a churned number, not the launch peak.
- You didn't say how many people answered the survey. 30% of 300 is very different from 30% of 4,000.

**Also worth doing**

- Offer an annual plan at launch. It brings cash forward and reduces churn.
- Make sure tax collection and refunds are set up in your billing before launch.
- Decide whether any current free features move behind the paywall. If they do, warn users before launch.

Hiring is the step that's hard to undo, so walk the numbers through with someone who has run a paid SaaS launch before you sign anyone.

**In order**

1. By December 10, find your survey response count and the features people asked for.
2. Work out the loaded monthly cost of two hires and your net revenue per paid user. That gives your break-even user count.
3. Send the early-access email to the yes group in mid-December and count reservations.
4. Write your hiring rule before launch, such as one hire per [break-even ÷ 2] paying users held for four weeks.
5. Launch in January with the email, a reminder a few days later, and an in-app prompt.

I've assumed typical conversion of roughly 2–5%, support hires costing about $5–6.5k a month each with payroll costs, and a January launch. Tell me if any of those is off.

</details>

## Communicate

*Writing at work: an update to leadership that buries a delay and an $18k request.*

**The request**

> Can you clean up this email to the leadership team? 'Hi all, quick update on the customer portal project. The team has been working really hard and we've made great progress on the design system, the login flow and the new dashboard, which got great feedback in user testing. We did run into some issues with the payments vendor's API, which turned out to need a security review we didn't plan for. Because of that the launch will probably move from March 3 to mid-April. We'd also like to bring in a contractor for six weeks to help with the integration, around $18k. Let me know your thoughts. Thanks!'

**What changed**

- Without the skill, Claude leads with the news, but turns the email into a memo with a summary section, headings, bullets and placeholders such as "[complete / on track]" (360 words).
- With the skill, it writes a plain email with the delay and the $18k request in the first sentence, ending with a yes-or-no question. Below it, it gives the two missing facts with ready wording to add if they are true, and the next steps (371 words).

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

**Subject:** Customer portal: launch likely moving to mid-April, approval needed for an $18k contractor

Hi all,

The customer portal launch will probably move from March 3 to mid-April, and I'd like your approval to bring in a contractor for six weeks, at around $18k, to help with the integration.

The delay comes from the payments vendor's API, which turned out to need a security review we hadn't planned for.

The rest of the project is going well. The design system, login flow and new dashboard have all made great progress, and the dashboard got great feedback in user testing. The team has been working really hard.

Could you let me know whether you approve the contractor?

Thanks!

---

Your draft had the delay and the request for money in the middle and ended with "let me know your thoughts." A leader who skimmed it would read it as a progress update. The new version puts the date change and the $18k in the first sentence and ends with a yes-or-no question. The good news is still there, just lower down.

I've assumed the leadership team is broadly supportive and will skim, so the email gives the news first. If someone there is likely to push back on the $18k, tell me and I'll reorder it around their objection.

Two things are missing. Each would strengthen the email, but only add them if they're true:

- **A decision date.** Leaders act faster with a deadline. It belongs in the last question, for example: "Could you let me know by December 12 whether you approve the contractor?"
- **How the contractor affects the date.** The first thing leadership will ask is whether mid-April depends on the contractor. If it does, add this after the delay sentence: "With the contractor we expect to hit mid-April; without one, launch would likely slip further."

Lines you could add if they are true:

- "The security review is scheduled to finish by [date]."
- "The $18k would come from [budget line]."

Next steps:

1. Decide the date you need an answer by and put it in the last question.
2. Confirm whether mid-April depends on the contractor, and add that line if it does.
3. Send it.

</details>
