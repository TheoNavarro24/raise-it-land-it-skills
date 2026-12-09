# What has been tested?

These are still prototypes. There are two different things to check: whether the files are packaged correctly, and whether the tools behave as intended in a real conversation.

## The files

The earlier release passed file-format checks and an independent review. The published files and ZIP downloads were checked against the local copies.

Version 0.1.3 makes the documentation and all 33 tests easier to read and use. It doesn't change the teaching workflow. The JSON files remain available for automated testing, but a human can use the individual test pages instead.

Version 0.1.4 writes the outcome-to-marker mapping into Trace and shows the outcome on every review row. It fixes a case where an earlier Trace review labelled M2a with the wrong outcome. The teaching rules and the 33 cases are unchanged, and none has been run against 0.1.4 yet.

## The conversations

Earlier private ChatGPT plugins, version 0.1.1, produced a complete Frame preparation card and a Trace review that correctly recognised missing feasibility evidence. Some other attempts failed to load. Frame also missed its short opening explanation on one recorded run.

Those observations belong to that version and account. They don't show that these skills will work reliably in another app or with another model. No recipient-account or cross-provider test has been completed. None of the 33 cases is presented as a passed test of the current release.

## When you try a case

Keep a note of the case number, app/model and what happened. Save the response if you want someone else to review it. A loading error means you couldn't check the behaviour; it doesn't count as a pass or a failure of the teaching rules.

The [test pages](tests/README.md) link to checks you can use after each run. These are intended outcomes, not prerecorded model answers. Don't send the checks to the tool you're testing.

This project hasn't been evaluated for learning effectiveness or assessment reliability. The facilitator still controls preparation time, and the tutor still checks the evidence and makes assessment decisions.
