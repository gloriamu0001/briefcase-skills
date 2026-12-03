# Getting started: no terminal needed

This guide is for people who use Claude in a browser or the desktop app and have never installed anything from GitHub. It takes about five minutes.

## What you need

- A Claude account. Skill uploads work on the Free plan. Plugins from a marketplace may need a paid plan.
- On a Team or Enterprise plan, your workspace Owner may need to allow skill uploads or plugin marketplaces.

## Step 1: Turn on file creation

Skills need Claude's code execution feature.

1. Open **Settings**.
2. Open **Capabilities**.
3. Turn on **Create and edit files**.

## Step 2: Choose how much to install

### Option A: all seven skills, in one go

1. Open **Customize**, then **Plugins**.
2. Click **Add**, then **Add marketplace**.
3. Enter `gloriamu0001/briefcase-skills` and confirm.
4. Find **briefcase** in the list and install it.

To get updates automatically, turn on **Sync automatically** for the marketplace if your app shows that option.

### Option B: one skill at a time

1. Download the zip for the skill you want from the [table in the README](../README.md#claude-app-claudeai-claude-desktop-cowork-no-terminal). Don't unzip it.
2. Open **Customize**, then **Skills**.
3. Click **+**, then **Create skill**, then **Upload a skill**.
4. Choose the zip file.
5. Check that the skill appears in your list and is switched on.

Repeat for each skill you want.

## Step 3: Use it

Start a new chat and describe your problem in your own words. You don't need to name the skill. Claude uses it when your request fits.

To be sure a skill runs, name it: *"Use briefcase-stress-test on this plan: …"*

### Which skill do I need?

| You say something like… | Skill |
| --- | --- |
| "I don't even know where to start with this." | Frame |
| "There's too much on my list. What do I do first?" | Prioritize |
| "I think the answer is X. How do I check before I commit?" | Test hypotheses |
| "Here are my notes. What do they mean for the decision?" | Synthesize |
| "Poke holes in this plan before I send it." | Stress-test |
| "Help me write up this decision for my boss." | Decide |
| "Make this email clear. They need to see the ask." | Communicate |

## Something not working?

| What you see | What to do |
| --- | --- |
| The upload fails | Check that you uploaded the zip file itself, not an unzipped folder. Check that **Create and edit files** is on. |
| You can't find **Plugins** or **Add marketplace** | Your plan or your workspace settings may not allow marketplaces. Use Option B instead. |
| Claude doesn't seem to use the skill | Start a new chat and name the skill in your request. |
| The answer missed the point | [Tell us](https://github.com/gloriamu0001/briefcase-skills/issues/new/choose). Paste your request and the reply, with private details removed. |
