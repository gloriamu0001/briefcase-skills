# Getting started: no terminal needed

This guide is for people who use Claude in a browser or the desktop app and have never installed anything from GitHub. It takes about five minutes.

## What you need

- A Claude account. Which features you see can depend on your plan.
- On a Team or Enterprise plan, your workspace Owner may need to allow skill uploads or plugin marketplaces.

## Step 1: Turn on file creation

Skills need Claude's code execution feature.

1. Open **Settings**.
2. Open **Capabilities**.
3. Turn on **Create and edit files**.

## Step 2: Choose how much to install

### Option A: all seven skills, in one go

1. Open **Plugins** in the left sidebar. In some versions this is called **Customize**.
2. Click **Add**, then **Add marketplace**.
3. Enter `gloriamu0001/consultant-kit` and confirm.
4. Find **consultant-kit** in the list and install it.

To get updates automatically, turn on **Sync automatically** for the marketplace if your app shows that option.

### Option B: one skill at a time

1. Download the zip for the skill you want from the [table in the README](../README.md#claude-app-claudeai-claude-desktop-cowork-no-terminal). Don't unzip it.
2. Open **Plugins** in the left sidebar.
3. Click **Add**, then **Upload plugin**.
4. Drop the zip file into the box, or click it to browse. A preview shows the skill's name and description.
5. Click **Upload**. The skill page opens and shows **Added**.

Repeat for each skill you want. You can drop several zips at once.

## Step 3: Use it

Start a new chat and describe your problem in your own words. You don't need to name the skill. Claude uses it when your request fits.

To be sure a skill runs, name it: *"Use consultant-kit-stress-test on this plan: …"*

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
| You can't find **Add marketplace** | Your plan or workspace settings may not allow marketplaces. Use Option B instead. |
| You can't find **Plugins** or **Upload plugin** | Ask your workspace Owner to allow skills, or use the copy-and-paste route in the [README](../README.md#any-chat-app-no-install). |
| Claude doesn't seem to use the skill | Start a new chat and name the skill in your request. |
| The answer missed the point | [Tell us](https://github.com/gloriamu0001/consultant-kit/issues/new/choose). Paste your request and the reply, with private details removed. |
