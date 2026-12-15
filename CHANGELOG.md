# Prototype changes

## 0.1.5: 15 December 2026

Why: in 0.1.4 testing, F09 and F11 failed on ChatGPT; the instructions were too spare for learners using the tools on their own; and learners will use Trace on their own raw transcripts, not only tutors on deidentified ones.

- **Frame:** a fixed orientation (what Frame does, don't paste your counterpart card, a fresh chat with nothing but your player brief, skip or ask for the card at any time, writing the answers under the four headings as a fallback), given once per attempt in that attempt's first reply only. Frame is used independently, before live session 1 or in its preparation window, so the orientation no longer mentions a timer. Each of the four questions is followed by a fixed italic guidance line. Asked what a question means, Frame repeats the guidance line and the question; this doesn't use the one clarification. Later replies give only the next question and its guidance line: no repeated orientation, fresh-chat line or acknowledgements (addresses F09). A new attempt opens with a fixed fresh-chat line, then question 1, even in the same chat (addresses F11). The card gains a line telling the learner to put it aside until their player round.
- **Trace:** serves learners, on transcripts of their own course role-plays or real workplace meetings, and tutors. A fixed opening when no transcript is supplied: replace real names (Counterpart 1, Counterpart 2 if several others speak), remove client identifiers, use a transcript only if everyone who speaks agreed to AI review, paste the whole conversation or say which part. Trace pauses on real names, contact details or client identifiers, not on the work topic. Every review now opens with a learner section, "Your review", using the e-learning's labels (M1 to M5, with M2a and M2b) and the observer sheet's recording terms, one sentence per marker and the reflection question; the previous review follows as "Full evidence detail". The output label is now "advisory": for assessed runs, the tutor decides.
- **Real meetings:** Trace use on real workplace meeting transcripts is newly supported but untested: no real transcripts or testers were available, and no test case covers it.
- **Tests:** two new Frame cases, F13 (ask what a question means) and F14 (paste the counterpart card), and one new Trace case, T19 (a learner's raw transcript with real names and timestamps), making 36. Shared Frame and Trace checks, F09, F11 and T14 updated. All cases are not run for 0.1.5.
- **Known, not addressed:** dashes still appear in Trace output in ChatGPT and Gemini (a formatting defect). In Claude incognito chats Trace can't read its files; use a standard chat (now documented).

## 0.1.4: 9 December 2026

Write the outcome-to-marker mapping into Trace (Raise it: M1 and M2a; Hold it open: M3; Name it: M4; Move: M2b; Land it: M5) and show the outcome on every review row, so the outcome is never inferred from list order. Make the review template's marker names match the rubric exactly. Remove dashes from visible output headings. Update version labels. No change to the Frame workflow, Trace evidence rules or the 33 cases; all cases are not run for 0.1.4.

## 0.1.3: 26 October 2026

Rewrite the reader-facing guide in plainer language. Give every test a separate page with copyable messages and a separate after-run check sheet. Keep the same 33 cases and teaching rules. Add line breaks between transcript speakers so the messages are easier to read; update version labels.

## 0.1.2: 26 October 2026

- Make prototype status explicit in the repository description, skills, output headings and user guidance.
- Add documented installation routes and a short Frame/Trace demonstration route.
- Expand the staged test pack to 33 cases, separate expected checks from inputs, and provide result recording instructions. All revised behavioural cases start as NOT_RUN.
- Preserve the four-question Frame workflow, learner wording, Trace quotation rules, reasoned retention and five-part M5 feasibility gate.
- Distinguish historical 0.1.1 ChatGPT examples from unverified 0.1.2 recipient/cross-provider behaviour.

## 0.1.1: 26 October 2026

Initial public portable skills release, copied from the private 0.1.1 skill sources with fictional examples and validation limits. Private ChatGPT plugins are separate account resources; this repository does not grant access to them.
