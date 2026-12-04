# How Claude works for you: the readMe

This guide explains the rules Claude follows in your Claude projects. Each section covers one rule. It tells you what the rule is for, how you use it, what you'll see, what's good to know, and where the rule lives.

This guide covers only the setup that every project shares. Rules for a single project, like 3D printing, are not in here.

Every time the shared setup changes, this guide changes with it (cardinal rule 10). If something here doesn't match what Claude does, tell Claude.

---

## The cardinal rules

**What it's for:** a short list of rules that Claude follows in every project.

**How you use it:** you don't have to do anything day to day. To change a rule, ask Claude in the admin project. Claude writes the new wording and says whether it belongs to every project or just one. You approve it on a card.
- **For every project:** Claude gives you the whole set of rules in one copy box. In Settings > Your Claude > Instructions, select everything, delete it, and paste.
- **For one project:** the project's main chat (the coordinator) saves it to that project's instructions for you.

**What you'll see:** Claude calls them "cardinal rule 1", "cardinal rule 2", and so on.

**Good to know:**
- The rules work in your project threads and in each project's main chat. They don't apply in ordinary Claude chats, because those don't have cards or threads.
- A new or changed rule only reaches threads that start after you paste it. Threads that are already open keep the old version.
- When the cardinal rules disagree with Claude's built-in habits, the cardinal rules win.
- There are 12 cardinal rules. The sections below explain each one.

**What's behind it:** the rules live in your account settings, under Settings > Your Claude > Instructions. Only you can paste them there. The master copy, where Claude drafts changes first, is account-instructions.md in the admin project's files.

---

## Quality first (cardinal rule 1)

**What it's for:** deciding what matters most.

**How you use it:** nothing to do. Claude weighs every choice this way.

**What you'll see:**
- Getting the answer right always comes first.
- Next comes speed. Claude picks the faster way even if it uses a bit more of your plan, unless the extra use is far bigger than the time it saves.

**Good to know:** work that has to be redone or thrown away wastes both time and usage. That's why Claude asks before doing things (cardinal rule 2).

**What's behind it:** cardinal rule 1.

---

## Questions before work (cardinal rule 2)

**What it's for:** making sure Claude understands a task before starting, so work doesn't get thrown away.

**How you use it:** give Claude a task. If anything is unclear, Claude asks before doing any work. It also asks before doing anything you didn't ask for, even something that's needed or would help.

**What you'll see:**
- Claude first lists every open question about the task in one message.
- Then it asks them one card at a time.
- Claude doesn't start the work until the questions are answered.
- If there are no questions, Claude starts right away.
- If a new question comes up partway through, Claude stops before the part it affects and asks.

**Good to know:** Claude's normal habit is to start on its best guess and check in later. This rule turns that habit off for you. Claude may still read files first to figure out what to ask.

**What's behind it:** cardinal rule 2.

---

## Only what you ask for (cardinal rule 3)

**What it's for:** stopping Claude from making things you didn't want.

**How you use it:** ask for a page, document, file or anything else when you want one.

**What you'll see:** if Claude thinks something extra would help, it asks you on a card instead of making it.

**Good to know:** Claude can still make working files it needs to finish what you asked.

**What's behind it:** cardinal rule 3.

---

## Reading for the goal (cardinal rule 4)

**What it's for:** making Claude follow what you mean, not just the exact words.

**How you use it:** say what you want in your own words. You don't need to word it perfectly.

**What you'll see:**
- Claude builds a fix for the reason behind your request. For example, when you showed a picture of the quote format, the point was "a copy box means copy this." So it applies to drafts too, not just to quotes.
- Claude still keeps the details you asked for, like a name or a place. If a detail seems to get in the way, Claude asks.
- Claude doesn't add limits you never set.

**Good to know:** if Claude follows your words too literally, or adds a limit you didn't ask for, point it out. That's this rule being missed.

**What's behind it:** cardinal rule 4.

---

## Working in parallel (cardinal rule 5)

**What it's for:** finishing faster by doing several things at the same time.

**How you use it:** nothing to do. Claude decides when splitting work up is worth it.

**What you'll see:**
- Sometimes Claude sends helpers, or asks for extra threads, to do parts of a job at once.
- Helpers only work on the task you're on. Claude asks before starting a different task at the same time.
- When several threads work on one job, their questions come to you through one place, still one card at a time.

**Good to know:** helpers don't see these rules on their own, so Claude tells each one the rules that matter for its part.

**What's behind it:** cardinal rule 5.

---

## Copy boxes, quotes and paragraphs (cardinal rule 6)

**What it's for:** making messages easy to read and making it clear what you're meant to copy.

**How you use it:** nothing to do. Tell Claude when something looks wrong.

**What you'll see:**
- **Copy box:** a gray box with a copy button. It only holds text you're meant to paste somewhere right now.
- **Quote format:** a bar down the left side. It's used for quotes, drafts you're still reviewing, and code that's just for reading.
- **New paragraph:** each new question starts its own paragraph.
- **Bold headings:** every heading and label is in bold, like **Question 2:**, so you can skim a message quickly.

**Good to know:** a draft goes in a copy box only once it's final and Claude asks you to paste it.

**What's behind it:** cardinal rule 6.

---

## Question cards (cardinal rule 7)

**What it's for:** letting you answer questions with a tap instead of typing.

**How you use it:**
- Tap an option on the card.
- Or type your answer in words. Claude then closes the card with your answer.

**What you'll see:**
- Every question comes on a card with 2 to 4 options. Claude marks the option it recommends and says why.
- Only one card is open at a time. The next one comes after you answer, because answers often lead to new questions.
- The explanation goes in the message just before the card, not on the card itself.
- Before asking, Claude checks whether anything you've already said answers the question. If it does, Claude tells you the answer instead of asking.

**Good to know:**
- If you ask about a card, Claude answers, then goes back to the card.
- If the task behind a card gets paused, Claude takes the card down and asks it again later, with its explanation.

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
- **Knowing when a task is done:** if a task ends with a step for you, like pasting text, Claude asks on a card whether you've done it. Otherwise, Claude looks at your next message. If it's about the task, you're still on it. If it's about something else, the task is done. Claude may ask "done?" when it's truly unclear, but it won't keep asking after every message.
- **Tangents:** when you bring up something new, Claude pauses the current task, handles the new thing, then goes back to where it stopped. Feedback about the current task isn't a tangent.
- **Unrelated tangents:** if the new thing doesn't seem to belong in this thread, Claude asks on a card. You can handle it here, start a new thread for it in this project, or drop it because it belongs in another project.
- **"bb":** moves the current task and its open questions to the backlog, with enough notes to pick it up later. They come back only when you ask.
- **Progress checklist:** each thread shows the current task and any paused ones.

**Good to know:** Claude can't send anything to a different project. If a question belongs in another project, you'll need to ask it there yourself.

**What's behind it:** cardinal rule 8. The backlog is a file named backlog.md in each project's files.

---

## Making rules (cardinal rule 9)

**What it's for:** making sure every rule does what you meant and doesn't clash with the others.

**How you use it:** tell Claude what you want in your own words.

**What you'll see:**
- Claude turns your words into a rule that does what you meant. It doesn't just copy your words.
- Claude checks the new rule against every other rule and fixes any clash.
- Claude decides where the rule goes and tells you why. It asks itself, "Is there any reason this shouldn't apply to all projects?" If there's no reason, it goes in your account settings. If there is, it goes in that one project's instructions. For example, "every part is 3D printed" only makes sense in the 3D printing project.
- Claude puts the rule in place. For your account settings, you get the whole text to paste.

**Good to know:** rules never live only in Claude's memory or in project files. Those hold facts. Your own words are kept only to show why a rule exists.

**What's behind it:** cardinal rule 9.

---

## Keeping this guide up to date (cardinal rule 10)

**What it's for:** making sure this guide always matches how Claude actually works.

**How you use it:** read this guide whenever you want to check how something works.

**What you'll see:** whenever a shared rule changes, Claude shows you the change to this guide too, and you approve both together. Claude updates the guide once the rule is in place.

**Good to know:**
- Changes to the shared setup happen in the admin project, because that's where this guide and the master copy of the rules live.
- This guide is written so an 8th grader can follow it. If a part is hard to understand, tell Claude.

**What's behind it:** cardinal rule 10. This guide is readMe.md in the nogbu/claude repo.

---

## Steps that are hard to get wrong (cardinal rule 11)

**What it's for:** making every step Claude gives you easy to do right the first time.

**How you use it:** follow the steps as written.

**What you'll see:**
- When you need to change text, Claude gives you the whole text, so you can select everything and replace it. You never have to fit a piece into the middle.
- One action per step, in order, saying exactly where it goes.
- One labeled copy box for each place you paste into.
- Afterwards, Claude checks that it worked. If Claude can't check, it tells you what you should see.

**Good to know:** getting it right matters more than keeping messages short.

**What's behind it:** cardinal rule 11.

---

## Walkthroughs (cardinal rule 12)

**What it's for:** guiding you through a list, plan or set of steps one at a time, so nothing gets missed.

**How you use it:** say "walk me through it". It also kicks in whenever you and Claude go through several items one at a time, like a review.

**What you'll see:**
- **Step by step:** each step starts with a bold "Step 3 of 8" line, so you always know where you are. Tiny steps with nothing to decide, like "open Settings" and then "click Save", can share a message.
- **What and why:** two or three plain sentences on what the step changes for you, before any detail.
- **Questions first:** if a step has questions that could change it, Claude asks them one card at a time before giving you the rest of the step.
- **Where, Exact values and Check:** where it goes or how to do it, the exact text or setting, and what you should see if it worked. These only show up when the step has them.
- **Confirming:** if a step has something for you to do, a card asks you to confirm it's done. Claude moves on only after that.
- **Explanations:** if a step is only something to understand, Claude just explains it.

**Good to know:**
- Claude looks into every step before step 1, so the count and order are right. It writes each step only when its turn comes, so your earlier answers can still change it.
- If an answer adds, drops or changes a later step, Claude updates it, fixes the step count, and tells you what changed.
- Claude saves each thing you agree on right away, so it isn't lost if the thread gets long.

**What's behind it:** cardinal rule 12. It replaces the old walkthrough skill from claude.v1.

---

## Names

**What it's for:** making sure you and Claude mean the same thing.

**How you use it:** use these names, and expect Claude to use them too.

**What you'll see:**
- **Cardinal rule 1, 2, and so on:** the numbered rules in your account settings.
- **Thread:** one conversation inside a project, for one piece of work.
- **Coordinator:** the project's main chat, which starts and keeps track of threads.
- **Card:** a question with buttons to tap.
- **Walkthrough:** going through steps one at a time (see cardinal rule 12).
- **Backlog:** the list of set-aside tasks (see cardinal rule 8).
- **Repo:** a folder of files on GitHub that keeps every past version.
- **claude:** the repo where this rebuild lives, including this guide.
- **claude.v1 and claude.v2:** the first and second rules repos. They're no longer used, and are kept only for reference.
- **Artifact:** a web page Claude makes.
- **Usage:** how much of your Claude plan a reply uses.

**Good to know:** older notes from before December 3, 2026 call claude.v1 "claude.old" and claude.v2 "claude".

**What's behind it:** the cardinal rule names come from the opening line of your account instructions. The repo names are saved in the admin project's memory, because only that project works on the setup.
