# How Claude works for you: the readMe

This guide explains the rules Claude follows in your Claude projects. Each section covers one rule or habit. It tells you what it's for, how you use it, what you'll see, what's good to know, and where the rule lives.

This guide covers only the setup that every project shares. Rules for a single project, like 3D printing, are not in here.

Every time the setup changes, this guide changes in the same update (cardinal rule 10). If something here doesn't match what Claude does, tell Claude.

---

## The cardinal rules

**What it's for:** a short list of rules that every Claude thread follows, in every project.

**How you use it:** you don't have to do anything day to day. To change a rule, ask Claude. Claude writes the new wording, you approve it on a card, and then you paste it into your settings.

**What you'll see:** Claude calls them "cardinal rule 1", "cardinal rule 2", and so on.

**Good to know:**
- A new or changed rule only reaches threads that start after you paste it. Threads that are already open keep the old version.
- There are 10 cardinal rules. The sections below explain each one.

**What's behind it:** the rules live in your account settings, under Settings > Your Claude > Instructions. Only you can paste them there. The master copy, where Claude drafts changes first, is account-instructions.md in the admin project's files.

---

## Quality first (cardinal rule 1)

**What it's for:** deciding what matters most. Getting the answer right comes first. Speed comes second. Using less comes third.

**How you use it:** nothing to do. Claude weighs every choice this way.

**What you'll see:** Claude won't take a shortcut that makes an answer less accurate, even if it would be faster.

**Good to know:** wasted work counts against speed and usage too. Doing something too early and having to redo it is a common way to waste both.

**What's behind it:** cardinal rule 1.

---

## Questions before work (cardinal rule 2)

**What it's for:** making sure Claude understands a task before starting it, so work doesn't get thrown away.

**How you use it:** give Claude a task. If anything about it is unclear, Claude asks first.

**What you'll see:**
- Claude first lists every open question about the task in one message.
- Then it asks them one card at a time.
- Claude doesn't start the work until the questions are answered.
- If there are no questions, Claude starts right away.

**Good to know:** Claude's normal habit is to start on its best guess and check in later. This rule turns that habit off for you.

**What's behind it:** cardinal rule 2.

---

## Only what you ask for (cardinal rule 3)

**What it's for:** stopping Claude from making pages or documents you didn't want.

**How you use it:** ask for a page, document or artifact when you want one.

**What you'll see:** if Claude thinks one would help, it offers instead of making it.

**Good to know:** this guide exists because you asked for it.

**What's behind it:** cardinal rule 3.

---

## Reading for the goal (cardinal rule 4)

**What it's for:** making Claude follow what you mean, not just the exact words.

**How you use it:** say what you want in your own words. You don't need to word it perfectly.

**What you'll see:** Claude builds a fix for the reason behind your request. For example, when you showed a picture of the quote format, the point was "a copy box means copy this." So it applies to drafts too, not just to quotes.

**Good to know:** if Claude follows your words too literally, point it out. That's this rule being missed.

**What's behind it:** cardinal rule 4.

---

## Working in parallel (cardinal rule 5)

**What it's for:** finishing faster by doing several things at the same time.

**How you use it:** nothing to do. Claude decides when splitting work up is worth it.

**What you'll see:** sometimes Claude sends helpers or other threads to do parts of a job at once.

**Good to know:** Claude only does this when it saves time without lowering quality, and when the time saved is worth the extra usage.

**What's behind it:** cardinal rule 5.

---

## Copy boxes, quotes and paragraphs (cardinal rule 6)

**What it's for:** making messages easy to read and making it clear what you're meant to copy.

**How you use it:** nothing to do. Tell Claude when something looks wrong.

**What you'll see:**
- **Copy box:** a gray box with a copy button. It only holds text you're meant to paste somewhere right now.
- **Quote format:** a bar down the left side. It's used for quotes, old rules and drafts you're still reviewing.
- **New paragraph:** each new question starts its own paragraph.
- **Bold headings:** every heading and label in a reply is in bold, like **Question 2:**, so you can skim a message quickly.

**Good to know:** a draft goes in a copy box only once it's final and Claude asks you to paste it.

**What's behind it:** cardinal rule 6.

---

## Question cards (cardinal rule 7)

**What it's for:** letting you answer questions with a tap instead of typing.

**How you use it:**
- Tap an option on the card.
- Or type your answer in words if none of the options fit.

**What you'll see:**
- Every question comes on a card with 2 to 4 options. Claude marks the option it recommends and says why.
- Only one card is open at a time. The next one comes after you answer, because answers often lead to new questions.
- The explanation goes in the message just before the card, not on the card itself.
- Before asking, Claude checks whether you've already answered the question. If you have, Claude says so instead of asking.

**Good to know:** if a card is missing something you need to decide, just ask. Claude answers before going back to the card.

**What's behind it:** cardinal rule 7.

---

## Task flow, tangents and the backlog (cardinal rule 8)

**What it's for:** keeping work in order, so nothing gets left half done or lost.

**How you use it:**
- Work on one task at a time with Claude.
- Bring up something new whenever you want. That's called a tangent.
- Say "bb" to set the current task aside for later.

**What you'll see:**
- **One task at a time:** Claude finishes the current task before starting the next one.
- **Done means you say so:** a task is only done when you say it is. If it ends with a step for you, like pasting text, Claude asks on a card whether you've done it.
- **Tangents:** when you bring up something new, Claude pauses the current task, handles the new thing, then goes back to where it stopped. The paused task's questions wait and come back with it.
- **Unrelated tangents:** if the new thing doesn't seem to belong in this thread, Claude asks on a card. You can handle it here, start a new thread for it in this project, or drop it because it belongs in another project.
- **"bb":** moves the current task and its open questions to the backlog. They come back only when you ask.

**Good to know:**
- Claude can't send anything to a different project. If a question belongs in another project, you'll need to ask it there yourself.
- The progress checklist in a thread shows the current task and any paused ones.

**What's behind it:** cardinal rule 8. The backlog is a file named backlog.md in each project's files.

---

## Where a new rule goes (cardinal rule 9)

**What it's for:** making sure each new rule ends up in the right place, so it reaches every project that needs it.

**How you use it:** nothing to do. When Claude suggests a new rule, it also says where the rule should go.

**What you'll see:** Claude asks itself, "Is there any reason this rule shouldn't apply to all projects?"
- **No reason:** the rule goes in your account settings with the other cardinal rules, so every project gets it.
- **A real reason:** the rule goes in that one project's instructions. For example, "every part is 3D printed" only makes sense in the 3D printing project.

Claude tells you which one it picked and why.

**Good to know:** a rule saved only in one project's memory never reaches your other projects. This test is how that gets caught.

**What's behind it:** cardinal rule 9.

---

## Keeping this guide up to date (cardinal rule 10)

**What it's for:** making sure this guide always matches how Claude actually works.

**How you use it:** nothing to do. Read this guide whenever you want to check how something works.

**What you'll see:** whenever a shared rule changes, the same update changes this guide too. You approve both together.

**Good to know:** this guide is written so an 8th grader can follow it. If a part is hard to understand, tell Claude.

**What's behind it:** cardinal rule 10. This guide is readMe.md in the nogbu/claude repo.

---

## Names

**What it's for:** making sure you and Claude mean the same thing.

**How you use it:** use these names, and expect Claude to use them too.

**What you'll see:**
- **Cardinal rule 1, 2, and so on:** the numbered rules in your account settings. The opening line of your instructions tells Claude to use these names.
- **claude.v1:** the first rules repo (it used to be called claude.old). It's no longer used, and is kept only for reference.
- **claude.v2:** the second rules repo (it used to be called claude). It's no longer used, and is kept only for reference.
- **claude:** the new repo where this rebuild lives, including this guide.
- **The backlog:** the list of set-aside tasks (see cardinal rule 8).

**Good to know:** older notes from before December 3, 2026 use the old repo names.

**What's behind it:** the cardinal rule names come from the opening line of your account instructions. The repo names are saved in the admin project's memory, because only that project works on the setup.
