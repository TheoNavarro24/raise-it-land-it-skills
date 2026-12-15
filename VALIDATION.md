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

Not run yet. None of the 36 cases is presented as a passed test of the current release. The planned rerun, on each of ChatGPT, Claude and Gemini, is:

- Frame: the core 5 (F01, F02, F06, F08, F12), plus F09, F11, F13 and F14.
- Trace: the core 7 (T01, T04, T11, T13, T18, V01_feasible, V03_infeasible), plus T14, T15 and T19. T14 and T15 test the pause rules the learner route relies on, in a tutor's framing; T19 is the only case written as a learner's own raw transcript.

That makes 57 runs. No test case covers a real workplace meeting transcript, so that use remains untested. No recipient-account test has been completed. These results don't show that the skills will work reliably with other models or accounts.

## When you try a case

Keep a note of the case number, app/model and what happened. Save the response if you want someone else to review it. A loading error means you couldn't check the behaviour; it doesn't count as a pass or a failure of the teaching rules.

The [test pages](tests/README.md) link to checks you can use after each run. These are intended outcomes, not prerecorded model answers. Don't send the checks to the tool you're testing.

This project hasn't been evaluated for learning effectiveness or assessment reliability. When Frame is used in the session, the facilitator still controls preparation time; the tutor still checks the evidence and makes assessment decisions.
