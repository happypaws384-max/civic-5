# Project memory

## Product intent & audience

- Civic complaint-reporting app (issues like potholes, garbage), verified against real servers.
- Supports hands-free (voice-style) input simulation and multi-lingual UI (English and Tamil strings present).
- Work is organized in staged batches ("Batch 3", "Batch 4"); Batch 3 is complete and verified; Batch 4 not yet started.
- Quality gates per batch: full test suites, TypeScript, ESLint, production build.

## Brand personality & voice

- Honest, transparent reporting of status ("honest limitations" explicitly documented).
- Conversational, polite follow-up prompts in hands-free mode (e.g., asks "Where is it?" for bare-category answers, offers to file a second related complaint).

## Visual design & UX direction

- Has an Insights page with a "Field accuracy" metric based on user corrections of drafts.
- Confirmation screens exist per filed complaint; multi-issue input ("pothole and garbage on Anna Nagar 5th Street") files separate complaints, each with its own confirmation.
- Clarifying-question flow: unclear *category* prompts a question; Tamil supported in this flow.
- Localization file sections matter: strings must live in the correct section or wrong literal keys get spoken (e.g., "hf.followUpAsk" bug).

## Decisions, constraints & rationale

- Project root is nested at `project/project` relative to the shell start (`/home/project`) — commands must target the inner directory explicitly.
- Minimal-change policy: fix real bugs with the smallest edit; don't rebuild completed features; don't repeat finished edits.
- Test failures from stale expectations are fixed by updating test scripts, not product code, when product behavior is correct.
- Known accepted miss in held-out test set: "Mount Road near Thousand Lights" location; overall suite still reports all passed (29/29 in that suite).
- Ambiguous *location* clarification (two similar area names) intentionally not implemented in Batch 3 — only category clarification exists.
- Analytics events include `draft_corrected` (fires when a field is edited on the confirm screen); events system validates event names, modes, and metadata (rejects oversized/nested metadata).
- ESLint tolerance: 0 errors required; 3 minor warnings currently accepted.

## Open questions & assumptions

- Tamil strings (including new follow-up text) need native-speaker review.
- Hands-free was verified via scripted text against real servers, not a real microphone or manual browser pass — real-voice UX unvalidated.
- Batch 4 scope not yet defined in memory; user confirmed readiness to start it.