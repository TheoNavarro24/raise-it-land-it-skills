# Frame and Trace

Two prototypes for **Raise It, Land It**, my MDOE407 course-design project.

**Frame** helps a learner prepare for a difficult conversation. It asks four questions, then puts the learner's own answers into a preparation card.

**Trace** helps someone look back at a conversation transcript: a learner reviewing their own course role-play or real workplace meeting, or a tutor reviewing a learner's run. It points to what the learner actually said and identifies where the evidence is missing or unclear. For assessed runs, the tutor still makes the assessment decision.

## Try them

1. [Download and install the skills](INSTALL.md).
2. Open [the Frame example](examples/frame-cycle1.md). It has five short messages to send, one at a time.
3. Open [the Trace example](examples/trace-demo.md). It has one conversation to copy into a new chat.

The examples are made up. You can use the supplied text or try your own fictional case. Once a skill is installed, you don't need to paste its instructions into the chat.

## Try the other test cases

[Browse all 36 tests](tests/README.md). Each has its own page with copyable messages and instructions on when to send them. The checks are on a separate page so you can review the response afterward.

You don't need to read JSON or write code to run these tests.

## Before you start

These are prototypes, not finished teaching tools. Frame is for the first practice round, not assessed preparation. Trace reviews a conversation after it has ended; it doesn't give grades or write a better answer for the learner. Use on real workplace meetings is supported but hasn't been tested with real transcripts. Only use a transcript if everyone who speaks in it has agreed to AI review, and replace real names first.

They need an app that supports custom Agent Skills. A GitHub link lets you download the files; it doesn't open a ready-to-use chatbot in ChatGPT. [The installation guide](INSTALL.md) explains the available routes.

Version 0.1.4 was tested in ChatGPT, Claude and Gemini. Version 0.1.5 hasn't been run yet, and no version has been tested in a recipient's account. [Testing notes](VALIDATION.md) explain what we know so far.

## Setup notes

- **Gemini:** select the skill with "@". Skills aren't available in temporary chats. If the first reply doesn't open as described below, start a fresh chat and select the skill again.
- **ChatGPT:** check which model is selected before you start.
- **Claude:** run Trace in a standard chat. In an incognito chat it can't read its files.
- **Learners:** Frame's first reply starts "Frame asks the four prep card questions"; Trace's starts "Trace codes a transcript" (or, if you pasted a transcript straight away, identifies itself as an advisory prototype). If it doesn't, the skill hasn't loaded: start a fresh chat and select it again.

[Download version 0.1.5](https://github.com/TheoNavarro24/raise-it-land-it-skills/releases/tag/v0.1.5) · [Changes](CHANGELOG.md)
