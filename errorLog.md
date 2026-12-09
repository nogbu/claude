# errorLog

Misses Nwani corrected, one line each (cardinal rule 9). Check here for repeat failures whenever a rule changes.

| Date | Project | Rule | What happened |
|---|---|---|---|
| 2026-12-04 | admin | 8 (gap, now covered) | Went idle and said nothing was waiting while the rebuild was unfinished. |
| 2026-12-04 | admin | 7 (gap, now covered) | A card's message explained what each option meant but gave no evidence, costs or basis for the recommendation. |
| 2026-12-04 | admin | 7 (gap, now covered) | Sent a test-ready report while the size card was open. |
| 2026-12-04 | admin | 7 | The size card implied bullets came only with one option. |
| 2026-12-04 | admin | 7, 4 | Bundled several rule changes into one approve-all card. |
| 2026-12-04 | admin | 9 | Copied Nwani's word "spam" into a rule instead of designing checkable wording. |
| 2026-12-04 | admin | 4 | Overcorrected the "done?" fix to "ask once, never again", adding a limit Nwani never set. |
| 2026-12-04 | admin | 13 (gap, now covered) | Stated unchecked numbers ("cut about 400 characters", "20 problems all fixed", "about 110 characters"); struck and corrected. |
| 2026-12-04 | admin | 8 | Answered a question, covered two topics and posted a card in one reply. |
| 2026-12-04 | admin | 8 | Moved on to compaction before the open-cards task was finished. |
| 2026-12-04 | admin | 6 | Bolded opening sentences like "You're right." that aren't headings or labels. |
| 2026-12-04 | admin | 9, 13 | Proposed a rule without first checking it against all the rules. |
| 2026-12-04 | admin | 11 | Sent Nwani to Project Files to find a file instead of attaching it in the thread. |
| 2026-12-04 | admin | 14 (gap, now covered) | Named the plugin context-guard after one job, after saying it would be the one plugin for the setup. |
| 2026-12-05 | admin | 4 | Named the plugin zip without the name.version convention (claude.v1 style). |
| 2026-12-05 | admin | 8 (gap, now covered) | Gave the handoff continuation thread a new title ("Back the cardinal rules with kernel checks") instead of the original thread's name. |
| 2026-12-05 | admin | 8 | Kept answering Nwani's thread-title questions briefly and re-posting the kernel card, instead of pausing kernel and treating the title as the task. |
| 2026-12-05 | admin | 8 | Treated the thread-name task as done after each rename (pg.2, then the "Repo v3 pg.4" choice) and moved on, though Nwani's messages were still about it. Repeat of the done-too-early pattern. |
| 2026-12-05 | admin | 8 | After Nwani confirmed the paste, announced "The naming fix is live" and resumed the paused kernel task with a new card, with no message from Nwani showing the naming task was done. Third done-too-early entry; rule 8 rewording proposed. |
| 2026-12-05 | admin | none (gap) | Buried a short answer under a wall of text; Nwani (03:38 UTC): "what the fuck are you talking about". No rule covers reply length. |
| 2026-12-05 | admin | 2 | The coordinator renamed the thread to page 3 on its own reading, then renamed it back without asking; Nwani (04:24 UTC): "why did you change it to page 3?" |
| 2026-12-05 | admin | 7, 4 | Re-posted the whole 12,000-character paste block four times, and defended rule 7's re-post wording instead of asking; Nwani (04:34 UTC): "what the fuck is happening". |
| 2026-12-05 | admin | 1, 14 | Proposed the gap fixes (walkthrough steps 1 and 2) without each one's speed and accuracy effect; came out through Nwani's question (20:48 UTC). |
| 2026-12-05 | admin | 13 | The readMe said kernel reminds Claude after a compaction; it printed nothing without a transcript. Found by Claude. |
| 2026-12-05 | admin | 13, 14 | Rejected checking replies after sending because "the wait is the same" (03:06 UTC), which was wrong. Found by Claude. |
| 2026-12-05 | admin | 13 | The kernel 0.2.0 approval message said the first check "covers" a reviewer timeout, which was never tested. Found by the audit. |
| 2026-12-05 | admin | 13, 11 | An upload step said "last time it took a few minutes"; the first upload had taken about 2 hours. Found by the audit. |
| 2026-12-05 | admin | 13 | Said the walkthrough's order-line fix was applied when it wasn't. Found by the audit. |
| 2026-12-06 | admin | none (gap) | Finished the pg.5 -> pg.6 handoff without linking the new thread; Nwani: "the last step of a handoff is linking the new thread". |
| 2026-12-06 | admin | 13 | Called it unchecked whether a check after one post delays the next, though the project's own review file cites the docs saying it does. Found by Claude. |
| 2026-12-06 | admin | 13 | Logged the readMe's "caught all 20 rule breaks" as an error, though the project's review file found it accurate for the test as scored; corrected the same day. Found by Claude. |
| 2026-12-06 | admin | 4, 15 | Repo v3 pg.6, 23:09 UTC: asked whether a kernel file rename would trigger a test re-run, Claude narrowed the trigger to exclude only that example and its near kin, without working out the other wasteful cases (draft edits, typo fixes, reverts); Nwani (23:12): "you tunnel visioned on my example". |
| 2026-12-06 | admin | 13, 14 | Repo v3 pg.6, 21:50-23:16 UTC: three re-run cards gave "15 to 20 minutes" and "half a million tokens" per test run without checking the logs on disk (real: about 5 minutes of runs for 168 judge runs in 4 threads, about 42k tokens per run, so about 1.8M for 42 cases), and never considered speeding up the test suite itself; came out through Nwani's question (23:27): "have you audited the 74 tests to see how it can be optimized?" |
| 2026-12-07 | admin | 4, 13 | Repo v3 pg.7, 03:58 UTC: Nwani asked "how long are you estimating this process to take?" right after the per-ship review run was described; Claude answered for the whole walkthrough instead of the review (Nwani, 04:38: "i mean the review process"). The review estimate already given (15 to 20 minutes) counted only the 222 first-pass runs and left out new cases, rechecks of undecided cases and setup (about 20 to 28 minutes). |
| 2026-12-07 | admin | 13 | Repo v3 pg.7, ~05:45 UTC: the lean-judge card's context said the lean judge would have "the same kind of tools" as the real reviewer without checking; Claude Code 2.1.337's code gives an agent hook most of the session's tools (filtered), while the lean judge has Read, Grep and Glob. Found by Claude while building kernel 0.3.1. |
| 2026-12-07 | admin | 13 | Repo v3 pg.7, ~05:45 UTC: built kernel 0.3.1 with a plugin description over the 500-character limit without checking the upload's limits, so Nwani's upload failed validation (Nwani's screenshot, 05:49). Shortened to 428 characters and rebuilt. |
| 2026-12-07 | admin | 11 | Repo v3 pg.7, 05:50 UTC: re-sent the fixed kernel zip under the same name as the failed one (kernel.v0.3.1.zip), so two different files shared a name and the wrong one was easy to upload; Nwani (06:28): "why did you use the same file name twice?" |
| 2026-12-08 | admin | 13 | Repo v3 pg.8, 08:42 UTC: told the worker to fix test case-57 by putting the Issue 6 quote in a blockquote but keep its paraphrased example as plain text after it, without checking the quote against issues.md; the judges read it as a quote cut in two and the live reviewer still stopped it 3 of 5. Found by the rerun; refixed by quoting issues.md line 10 word for word (passed 5 of 5). |
| 2026-12-08 | admin | 13 | Repo v3 pg.9, 16:49-16:52 UTC: answering Nwani's questions about the test suite, said "a full run took about 10 minutes" and "the audit runs each case 5 times" without checking RUNNER.md; those were the one-time 5-run baseline's figures, while an audit runs each case 2 to 3 times (more if it changes) and is estimated at 6 to 8 minutes. Found by Claude; both messages corrected. |
| 2026-12-09 | admin | none | Repo v3 pg.10, 01:34-01:36 UTC: posted a message and then its card as two calls one after the other, each waiting for its own compliance review (about 8-15 s), so the card appeared seconds after the message and Nwani asked "why no card?"; sending both in one step had never been considered or tested (the issue 5 pattern). Nwani (01:37): "why aren't you holding onto messages and cards so they can be sent at the same time?" |
| 2026-12-09 | admin | 7 | Repo v3 pg.10, 01:42-01:43 UTC: after Nwani wrote "that is incorrect" right after asking for the objectives of a compliance audit, posted a card asking which statement was incorrect instead of seeing that their words pointed to the answer to their question; Nwani (01:44): "your answer to my question, what else would i be talking about". |
| 2026-12-09 | admin | 4 | Repo v3 pg.10, 01:41-01:43 UTC: minutes after Nwani defined the test audit as "compliance QA", answered "list the objectives of a compliance audit" with a generic corporate list instead of reading it for the goal (this setup's compliance QA) or asking; Nwani (01:42): "that is incorrect", then chose "Meant our compliance QA" (01:46). |
| 2026-12-09 | admin | 7, 8 | Repo v3 pg.10, 01:51-01:53 UTC: Nwani opened a new line of questions with "hold on" (whether rules are checked for redundancy on every change, and how that differs from the rules audit); treated each as about the open "which audit" card and re-posted it under every answer instead of pausing that task; Nwani (01:53): "why do you keep coming back to that card when were in the middle of another task?" |
| 2026-12-09 | admin | 14 | Repo v3 pg.10, 01:55 UTC: the per-change check in rule 9 (wording written when the rules were the only part of the setup) still checks a change against the other rules only, while the Dec 5 audit checks the whole setup (kernel code, compliance prompt, readMe, routines); the scope was never brought in line as kernel and routines were added, and Claude presented the two as separate options. Nwani: "why arent these two audits checking for the exact same thing?" |
