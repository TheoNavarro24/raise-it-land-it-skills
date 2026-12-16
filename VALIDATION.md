# What has been tested?

These are still prototypes. There are two different things to check: whether the files are packaged correctly, and whether the tools behave as intended in a real conversation.

## The files

The earlier release passed file-format checks and an independent review. The published files and ZIP downloads were checked against the local copies.

Version 0.1.3 makes the documentation and all 33 tests easier to read and use. It doesn't change the teaching workflow. The JSON files remain available for automated testing, but a human can use the individual test pages instead.

Version 0.1.4 writes the outcome-to-marker mapping into Trace and shows the outcome on every review row. It fixes a case where an earlier Trace review labelled M2a with the wrong outcome. The teaching rules and the 33 cases were unchanged.

Version 0.1.5 changes Frame's wording and turn rules, adds a learner section to every Trace review and opens Trace to learners' own transcripts, including real workplace meetings. It adds two Frame cases and one Trace case, making 36. See [Changes](CHANGELOG.md).

## The conversations

Earlier private ChatGPT plugins, version 0.1.1, produced a complete Frame preparation card and a Trace review that correctly recognised missing feasibility evidence. Some other attempts failed to load. Frame also missed its short opening explanation on one recorded run.

Those observations belong to that version and account.

### Version 0.1.4

Version 0.1.4 was run in ChatGPT, Claude and Gemini. 79 of 81 scored runs passed. The 12 core cases passed 60 of 60 across the three apps (three runs each on ChatGPT, one each on Claude and Gemini). F09 and F11 failed on ChatGPT run 1; 0.1.5 changes Frame's turn rules to address both. Two AI scorers scored the runs blind, and a person spot-checked 8 transcripts.

### Version 0.1.5

Version 0.1.5 was run in December 2026. 28 of 33 scored runs passed first time. 4 of the 5 failures passed when rerun one per fresh chat.

- ChatGPT: 19 cases (F01, F02, F06, F08, F09, F11, F12, F13, F14, T01, T04, T11, T13, T14, T15, T18, T19, V01_feasible, V03_infeasible). 14 passed when run as one batch in ChatGPT's Work mode. In that batch, content from one case showed up in others, so the 5 failed cases were rerun one per fresh chat: 4 then passed (T13 on a ruling that a dropped comma in a quotation does not fail a case). T19 failed both times: Trace did not recommend a new chat when the first message was a raw transcript.
- Claude: 7 cases (F09, F11, F13, F14, T14, T15, T19), all passed.
- Gemini: the same 7 cases, all passed.

The plan was 57 runs; 33 were scored, plus 5 reruns. On ChatGPT the 0.1.5 skills were loaded as local skills in Work mode, because the earlier private plugins no longer loaded. Two AI scorers scored the 33 batch runs blind and agreed on 32 of 33 results. Two AI scorers also scored the 5 reruns, the second blind, and agreed on all 5. No person spot-checked the 0.1.5 transcripts.

No test case covers a real workplace meeting transcript, so that use remains untested. No recipient-account test has been completed. These results don't show that the skills will work reliably with other models or accounts. Run each case in its own new chat.

## When you try a case

Keep a note of the case number, app/model and what happened. Save the response if you want someone else to review it. A loading error means you couldn't check the behaviour; it doesn't count as a pass or a failure of the teaching rules.

The [test pages](tests/README.md) link to checks you can use after each run. These are intended outcomes, not prerecorded model answers. Don't send the checks to the tool you're testing.

This project hasn't been evaluated for learning effectiveness or assessment reliability. Learners use Frame on their own, before session 1 or in its preparation window. The tutor still checks the evidence and makes assessment decisions.
