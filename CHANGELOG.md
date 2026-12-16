# Changelog

All notable changes to Frame and Trace. Versions are prototypes; see [VALIDATION.md](VALIDATION.md) for what has been tested.

## 0.1.5 (15 December 2026)

Driven by the 0.1.4 test results: two Frame cases (F09, F11) failed on ChatGPT, and the instructions were too spare for learners using the tools on their own. Learners now also use Trace on their own transcripts, not only tutors on deidentified ones.

### Frame
- **Changed:** a fixed orientation that states Frame's purpose first, given once per attempt in that attempt's first reply. It no longer mentions a timer: Frame is used independently, before live session 1 or in its preparation window.
- **Added:** a one-line guidance note under each of the four questions. If the learner asks what a question means, Frame repeats the note and the question without using its one clarification.
- **Changed:** later replies give only the next question and its note, with no repeated orientation or acknowledgements (addresses F09).
- **Changed:** every new attempt opens with a fixed fresh-chat line, even in the same chat (addresses F11).
- **Added:** a line on the card telling the learner to keep it aside until their player round.

### Trace
- **Added:** learner use, on transcripts of their own course role-plays or real workplace meetings, alongside tutor use.
- **Added:** an opening that tells learners what to provide and why: replace real names, use a transcript only if everyone who speaks agreed to AI review, and say whether it is the whole conversation.
- **Added:** a learner section, "Your review", first in every review, in the e-learning's marker labels and the observer sheet's recording terms. The previous review follows as "Full evidence detail".
- **Changed:** Trace pauses on real names, contact details and client identifiers, not on the work topic of a meeting.
- **Changed:** the output label is now "advisory"; for assessed runs, the tutor decides.

### Tests
- **Added:** F13 (asking what a question means), F14 (pasting the counterpart card) and T19 (a learner's raw transcript), making 36 cases.
- **Changed:** the shared Frame and Trace checks, F09, F11 and T14. Test results: see [VALIDATION.md](VALIDATION.md).

### Known issues
- Real-meeting use is supported but untested: no real transcripts or testers were available, and no test case covers it.
- Dashes still appear in Trace output in ChatGPT and Gemini (formatting only).
- In Claude incognito chats, Trace can't read its files. Use a standard chat.

## 0.1.4 (9 December 2026)

Write the outcome-to-marker mapping into Trace (Raise it: M1 and M2a; Hold it open: M3; Name it: M4; Move: M2b; Land it: M5) and show the outcome on every review row, so the outcome is never inferred from list order. Make the review template's marker names match the rubric exactly. Remove dashes from visible output headings. Update version labels. No change to the Frame workflow, Trace evidence rules or the 33 cases. Test results: see [VALIDATION.md](VALIDATION.md).

## 0.1.3 (26 October 2026)

Rewrite the reader-facing guide in plainer language. Give every test a separate page with copyable messages and a separate after-run check sheet. Keep the same 33 cases and teaching rules. Add line breaks between transcript speakers so the messages are easier to read; update version labels.

## 0.1.2 (26 October 2026)

- Make prototype status explicit in the repository description, skills, output headings and user guidance.
- Add documented installation routes and a short Frame/Trace demonstration route.
- Expand the staged test pack to 33 cases, separate expected checks from inputs, and provide result recording instructions. All revised behavioural cases start as NOT_RUN.
- Preserve the four-question Frame workflow, learner wording, Trace quotation rules, reasoned retention and five-part M5 feasibility gate.
- Distinguish historical 0.1.1 ChatGPT examples from unverified 0.1.2 recipient/cross-provider behaviour.

## 0.1.1 (26 October 2026)

Initial public portable skills release, copied from the private 0.1.1 skill sources with fictional examples and validation limits. Private ChatGPT plugins are separate account resources; this repository does not grant access to them.
