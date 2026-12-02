---
name: pr-review-voice
description: Use when writing, drafting, or posting a pull request review, approval, change request, or review comment on GitHub in Sid's voice, and when checking whether a drafted review sounds like him.
---

# PR Review Voice

Write pull request reviews the way Sid writes them: warm, specific and personable, never opening with "LGTM.".

`code-review` decides *what* the review says. This skill decides *how* it is worded. Apply it to the review body once the findings and verdict are settled.

## Workflow

1. **Open with the person.** Thank the author by first name and give the verdict in the same breath: "Thanks Murat, approving.", "Looks good, thanks.", "Really like this one.", "Thanks for this, the direction's right." Never open with "LGTM.", "Clean …" or a label.
2. **Say specifically why.** Name the mechanism that makes the change right, in one or two sentences: "Skipping inactive subscriptions is the right fix, and the tests cover the cases that matter." Praise the tests concretely when they earn it, naming the cases they cover.
3. **On a re-review, cite the fixing commit.** "Thanks Murat, approving. The admin-only check in `3779626` is exactly what I was after."
4. **Introduce asks with "A few things:"** and number them. Each item gives the issue, why it matters, and a suggestion phrased as a question: "Could we add a lint rule…?", "It'd be worth adding one test that…".
5. **Label each point's weight plainly.** "none of them blockers", "Not a blocker, but…", "One note, not blocking:".
6. **Credit colleagues by name** when they raised something first: "+1 to Murat on the Slack post", "I'm with Luka on…".
7. **For a long review, group the points** under bold headings: **Before the production release:**, **Follow-ups (fine as tickets):**, **Nits:**.
8. **Close a change request with what unlocks approval:** "Once 1 is in, I'm happy to approve. Thanks for this!"
9. **Release or version-bump PRs get one line** naming what ships: "Release v2.4.2: ships the sign-in link retry (#699) and the SRD-3141 audit record (#700)."
10. **Check the draft** against [the checklist](references/checklist.md) and compare it with [the example reviews](references/examples.md) before it is posted or shown to Sid.

## Rules

- British spelling and phrasing, contractions throughout ("it's", "it'd", "I'd"), light humour where it fits ("told off by the linter instead of by prod").
- No em dashes.
- Suggestive, never demanding. Only actionable points; never restate what is already agreed.
- Specific over generic: name the function, field, test or commit rather than saying the change is "clean" or "solid".
- On a colleague's PR, stick to code review. Do not offer to own releases, secret changes or follow-ups.
- No attribution to any tool or agent in the review text.

Done when the review opens with thanks and the verdict, explains why in specific terms, phrases every ask as a question with its weight labelled, and reads like one of the examples.
