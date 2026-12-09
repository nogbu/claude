# How Claude works for you: the readMe

This guide explains the rules Claude follows in your Claude projects, and the plugin that backs them. Each rule has its own section. It tells you what the rule is for, how you use it, what you'll see, what's good to know, and where the rule lives.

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
- When the cardinal rules disagree with Claude's built-in habits, a project's instructions, a tool's instructions or Claude's memory, the cardinal rules win.
- There are 15 cardinal rules. Each one has a short heading and a few bullet points, because the Claude Code docs say rules written that way are followed better. The sections below explain each one.

**What's behind it:** the rules live in your account settings, under Settings > Your Claude > Instructions. Only you can paste them there. The master copy, where Claude drafts changes first, is account-instructions.md in the admin project's files.

---

## Quality first (cardinal rule 1)

**What it's for:** deciding what matters most.

**How you use it:** nothing to do. Claude weighs every choice this way.

**What you'll see:**
- Getting the answer right always comes first.
- Next comes speed. Claude picks the faster way even if it uses more of your plan, unless the extra use is way out of line with the time it saves.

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

## Ask before extras (cardinal rule 3)

**What it's for:** stopping Claude from making things you didn't want.

**How you use it:** ask for a page, document, file, commit or anything else when you want one.

**What you'll see:** if Claude thinks something extra would help, it asks you on a card instead of making it.

**Good to know:**
- Claude can still make working files it needs to finish what you asked.
- Claude's normal habit is to publish finished work without being asked. This rule turns that habit off.

**What's behind it:** cardinal rule 3.

---

## Reading for the goal (cardinal rule 4)

**What it's for:** making Claude follow what you mean, not just the exact words.

**How you use it:** say what you want in your own words. You don't need to word it perfectly.

**What you'll see:**
- Claude builds a fix for the reason behind your request. For example, when you showed a picture of the quote format, the point was "a copy box means copy this." So it applies to drafts too, not just to quotes.
- Claude still keeps the details you asked for, like a name or a place. If a detail seems to get in the way, Claude asks.
- Claude doesn't add limits you never set. It only drops an idea because of a limit you clearly called firm. An offhand comment, or a guess about what you'd like, isn't a limit.
- Claude never follows a rule's exact words in a way that dodges its point. If a rule seems to work against its own goal, or two rules clash, Claude stops and asks.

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
- Or type your answer in words. Claude then closes the card with your answer. If your messages already settle the question, Claude closes it too.

**What you'll see:**
- Every question comes on a card with 2 to 4 options. Claude marks the option it recommends and says why.
- Only one card is open at a time. The next one comes after you answer, because answers often lead to new questions.
- The explanation goes in the message just before the card, not on the card itself. It gives you what you need to decide: the evidence, what each option costs and gains, and why Claude recommends one. Just saying what each option means isn't enough.
- While a card is open, Claude doesn't bring up anything new, even results from helpers working in parallel. They wait until you've answered. If one of them changes the open question, Claude tells you how, then asks again or takes the card down.
- Anything waiting on you, like a card or a step to do, is always the last thing in the thread. If you send a message about the card's task, Claude answers it, then posts the card or step again below the answer, with its explanation and any text to paste. If your message is about anything else, Claude takes the card or step down, handles the new thing, and brings it back once that's done. If Claude isn't sure which, it treats the message as new. You never have to scroll up to find something that's still open.
- Before asking, Claude checks whether anything you've already said answers the question. If it does, Claude tells you the answer instead of asking.

**Good to know:**
- If the task behind a card goes to the backlog, Claude takes the card down and posts it again when the task comes back.
- The kernel plugin backs two of these with code: it stops a second card while one is open, and it catches a card that isn't the last thing posted.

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
- **Knowing when a task is done:** a task is done only when you say so on a "done?" card, or when your next message after Claude's last step is about something else. Claude finishing its steps doesn't count, and neither does you confirming a step like pasting text. Until then, Claude doesn't call the task done or start anything else. If Claude needs to move on sooner, it asks "done?" on a card, sometimes the same card that asks you to confirm a step. It doesn't ask again after every message.
- **Tangents:** when you bring up something new, Claude pauses the current task, handles the new thing, then goes back to where it stopped. Feedback about the current task isn't a tangent.
- **Unrelated tangents:** if the new thing doesn't seem to belong in this thread, Claude asks on a card. You can handle it here, start a new thread for it in this project, or drop it because it belongs in another project.
- **When the tasks run out:** if the bigger goal still isn't done, Claude lists what's left, including backlog items by name, and asks what to do next on a card. Backlog items still come back only if you pick one. If you reply with something else, that's your answer, and Claude doesn't ask again until the tasks run out again. Claude never sits idle or says nothing is waiting while there's work left toward the goal.
- **"bb":** moves the current task and its open questions to the backlog, with enough notes to pick it up later. They come back only when you ask.
- **Handoffs:** a thread can only hold so much. Near its limit, it gets "compacted", meaning squeezed into a summary that loses exact wording.
  - Before that, the kernel plugin warns Claude. Claude hands off at the next good stopping point, or right away if kernel says so.
  - Claude takes down any open card, saves a handoff file with everything needed to pick up the work, and has a fresh helper check it against the thread's saved messages. The platform keeps every message and card answer in a thread, even after Claude's own copy gets squeezed.
  - Then Claude asks on a card to move. The project's main chat starts the fresh thread from the file. The new thread keeps the first thread's name with a page number added, like "Trip plan", then "Trip plan pg.2", then "Trip plan pg.3". It also gets the latest rules.
  - The main chat itself can't move to a new chat, so it saves its own handoff file and points its memory to it.
  - After a compaction or a handoff, Claude takes your exact words from the saved messages (the old thread's, for anything said before the handoff), not from a summary.
- **Progress checklist:** each thread shows the current task and any paused ones.

**Good to know:** Claude can't send anything to a different project. If a question belongs in another project, you'll need to ask it there yourself.

**What's behind it:** cardinal rule 8. The backlog is a file named backlog.md in each project's files.

---

## Making or changing rules (cardinal rule 9)

**What it's for:** making sure every rule does what you meant and doesn't clash with the others.

**How you use it:** tell Claude what you want in your own words.

**What you'll see:**
- Claude turns your words into a rule that does what you meant. It doesn't just copy your words.
- Claude checks the new rule against every other rule and fixes any clash.
- Claude decides where the rule goes and tells you why. It asks itself, "Is there any reason this shouldn't apply to all projects?" If there's no reason, it goes in your account settings. If there is, it goes in that one project's instructions. For example, "every part is 3D printed" only makes sense in the 3D printing project.
- Claude puts the rule in place. For your account settings, you get the whole text to paste.
- Claude keeps the rules short. It would rather reword, remove, or back a rule with code than add a new one. Before the rules get longer, it cuts anything repeated, then tells you how much they grew and why.
- When you correct a mistake, Claude says which rule it broke, or that no rule covers it, and adds a line to the error log. When a rule changes, Claude checks the log for rules that keep failing.

**Good to know:**
- Rules never live only in Claude's memory or in project files. Those hold facts. Your own words are kept only to show why a rule exists.
- The error log is a file named errorLog.md in the nogbu/claude repo. Every project writes to the same log, so a rule failing in several projects shows up in one place.

**What's behind it:** cardinal rule 9.

---

## Keeping this guide up to date (cardinal rule 10)

**What it's for:** making sure this guide always matches how Claude actually works.

**How you use it:** read this guide whenever you want to check how something works.

**What you'll see:** whenever the shared setup changes (the rules, the kernel plugin, or anything else every project uses), Claude shows you the change to this guide too, and you approve both together. Claude updates the guide once the rule is in place.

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

**Good to know:** getting a step right counts as accuracy, so it matters more than saving usage (cardinal rule 1).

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

## Checked answers (cardinal rule 13)

**What it's for:** making sure what Claude tells you is true.

**How you use it:** nothing to do.

**What you'll see:**
- Claude checks each fact against where it came from (a file, a command, the docs, the web, or your own words) before telling you. If something can be tested by running it, Claude runs it.
- Claude only calls something "unchecked" when nothing could settle it, and it labels its own reasoning as reasoning.
- For rules, designs, and decisions that are hard to undo or shape later work, a fresh helper that hasn't seen Claude's thinking reviews the work before you're asked to approve it. It runs alongside Claude's other work, so you don't wait for it.

**Good to know:** this is "checking scaled to the stakes", which you chose on Dec 4. Every fact gets checked at its source, and big things also get the outside review.

**What's behind it:** cardinal rule 13.

---

## Big picture and depth (cardinal rule 14)

**What it's for:** stopping fixes that solve one problem but break something else, and stopping quick fixes when a better answer exists.

**How you use it:** nothing to do.

**What you'll see:**
- Claude checks each design or fix against the bigger goal and against earlier decisions and fixes, and tells you what else it changes.
- Before recommending something, Claude works out several really different ways to do it. The message names the ones it turned down and why.

**Good to know:** fixes that solve the problem in front of Claude but break an earlier fix are what this rule is meant to stop.

**What's behind it:** cardinal rule 14.

---

## How Claude works (cardinal rule 15)

**What it's for:** making sure plans fit how Claude and the Claude app really behave.

**How you use it:** nothing to do.

**What you'll see:**
- Claude designs around how Claude and the app actually behave, checked in the docs or with a test, including Claude's own habits.
- Claude mentions a feature or a limit the first time it matters, not weeks later.
- Claude explains how things work behind the scenes only when that explains a choice, or why something didn't or can't work.

**Good to know:** the tests on Dec 4 showed that rules can be backed by code in your threads. That's an example of checking how things actually behave before building on it.

**What's behind it:** cardinal rule 15.

---

## The kernel plugin

**What it's for:** backing the cardinal rules with code, so they work even when Claude would forget them. It's the one plugin for the whole setup. New checks get added to it as new versions, not as new plugins.

**How you use it:** nothing day to day. When there's a new version, Claude attaches the file in the thread and gives you the steps:
- Download the file. It's named like kernel.v0.2.0.zip, with the version in the name.
- On claude.ai/customize/plugins, delete the old kernel plugin.
- Upload the new file, and turn it on.
- Check that kernel shows the new version. A new upload can take a few minutes to reach Claude.

**What you'll see:** mostly nothing, because kernel talks to Claude, not to you. What it does right now (version 0.4.0):
- **Thread size:** every time you send a message, it tells Claude how full the thread is. Threads and the main chat no longer keep a copy of the conversation where kernel can read it, so kernel keeps its own count and calls it an estimate. Compaction starts at about 400k tokens (a token is about three quarters of a word). At about 300k it tells Claude to hand off to a fresh thread at the next good stopping point. At about 350k it tells Claude to hand off right away (cardinal rule 8). The count is an estimate, so these can come early or late.
- **One card at a time:** if Claude tries to post a second card while one is still open, kernel stops it. Claude has to close the first card before it can post another.
- **Cards stay last:** if Claude posts something after an open card and then tries to stop, kernel sends it back, once, to take the card down and post it again below.
- **The reviewer:** before each reply reaches you, Claude Opus checks it against all 15 cardinal rules, using your recent messages and Claude's recent replies and cards. It doesn't see the work behind them, like files Claude read or commands it ran. If it finds a break, the reply doesn't go out. Claude gets the reason and fixes the reply first. Each check adds about 8 seconds, and up to about 15.
- **A card and its message are checked together:** before posting the message that explains a card, Claude saves the card for kernel, and the reviewer checks both in one go. Kernel then lets through only that exact card, and only if it's the next thing Claude posts. So the card shows up right after its message instead of 8 to 15 seconds later. If the message sets up a card but no card was saved, the reviewer stops the message, and Claude saves the card and tries again. If a card still doesn't match what was checked (it wasn't saved, it was changed, or something else was posted in between), kernel stops it, and Claude saves it and posts the message again. So once in a while you may see the same message twice.
- **Compaction:** just before a compaction, it tells the step that writes the summary to keep your words, wordings waiting for approval, and open cards exactly as they were, and to end by saying where the saved messages are. Right after, it reminds Claude to take exact wording from the thread's saved messages, not the summary, and lists any open card. So this step relies on Claude following the reminder. None of these compaction steps has been seen working in a thread yet.
- **Test judge:** a small helper that Claude uses only to test the reviewer before a kernel change ships (Claude calls it kernel:judge). It does nothing during normal work. Each test run should use about two thirds fewer tokens than with a general-purpose helper; that's an estimate until its first test run.

**Good to know:**
- It works in every project, in threads and in each project's main chat.
- If one of its checks breaks, kernel lets the reply or card through and Claude tells you in one line. If kernel's size line is missing, Claude tells you too, because that usually means the plugin is off.
- The reviewer uses your plan: one Opus check for each reply, and a card is checked along with its message. The other checks are a small script and use almost none.
- In testing, the reviewer caught all 20 rule breaks and stopped no good replies. Most of those test cases were rebuilt from past misses, so this first version is a trial. If it stops a good reply, kernel tells Claude to tell you which rule it misread. Before 0.4.0 shipped, the check of a card along with its message caught all 5 card mistakes in its tests.
- If the checks ever get in the way in a thread, you can ask Claude to turn them off there.

**What's behind it:** cardinal rule 7 (cards), cardinal rule 8 (handoffs) and cardinal rule 9 (backing rules with code). The plugin lives on your account at claude.ai/customize/plugins. Its code, tests and test results are in the admin project's files, in repo-redesign/kernel/. Each version since 0.2.0 has its own folder there (0.3.0 is in kernel/v0.3/, 0.3.1 in kernel/v0.3.1/, 0.4.0 in kernel/v0.4/), and kernel/README.md says what each version changed.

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
- **Error log:** the list of mistakes you've corrected, kept as errorLog.md in the nogbu/claude repo (see cardinal rule 9).
- **Plugin:** an add-on on your claude.ai account that runs code alongside Claude in every project.
- **Compaction:** squeezing a full thread into a summary (see cardinal rule 8).
- **Helper:** another Claude that Claude starts to do part of a job (Claude may call it a subagent).
- **Kernel:** the one plugin on your account that backs the cardinal rules with code (see "The kernel plugin").
- **Handoff:** moving work to a fresh thread before the old one gets compacted (see cardinal rule 8).
- **Repo:** a folder of files on GitHub that keeps every past version.
- **claude:** the repo where this rebuild lives, including this guide.
- **claude.v1 and claude.v2:** the first and second rules repos. They're no longer used, and are kept only for reference.
- **Artifact:** a web page Claude makes.
- **Usage:** how much of your Claude plan a reply uses.

**Good to know:** older notes from before December 3, 2026 call claude.v1 "claude.old" and claude.v2 "claude".

**What's behind it:** the cardinal rule names come from the opening line of your account instructions. The repo names are saved in the admin project's memory, because only that project works on the setup.
