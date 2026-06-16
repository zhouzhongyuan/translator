# Personal Language Mastery Agent

## Summary

Build a cross-device language acquisition agent whose goal is independent
communication. It assists with real work and daily-life tasks, detects learning
gaps, turns them into reusable language patterns, schedules varied practice,
and tracks whether those patterns transfer to new situations without help.

Copy-paste remains one capture method alongside screenshots, camera, speech,
audio, and direct composition.

## Core Learning Loop

1. Capture a real task through text, image, or audio.
2. Help the user understand, reply, write, or speak successfully.
3. Identify useful patterns, mistakes, vocabulary, listening gaps, and
   pronunciation problems.
4. Propose learning items for user approval.
5. Schedule reviews using FSRS and performance history.
6. Practise each item through different modalities and new contexts.
7. Mark mastery only after independent success across multiple days and
   modalities.
8. Produce a daily report covering performance, recurring gaps, progress, and
   the next focus.

## Product Capabilities

### Communication

- Understand and draft Slack-style messages and replies.
- Write and improve documents, PR titles, and PR descriptions.
- Prepare investigation summaries and small technical reports.
- Explain everyday situations such as deliveries, services, and appointments.
- Support text-based driving-exam study and examiner role-play.
- Infer whether the user wants to understand, reply, polish, draft, or practise,
  and ask only when ambiguity could materially change the result.
- Preserve the user's meaning without inventing facts, certainty, commitments,
  or deadlines.

### Capture And Output

- Accept typed or pasted text.
- Extract and understand text and context from screenshots and camera images.
- Convert audio to text.
- Convert text to natural audio.
- Record and assess spoken responses.
- Provide interactive voice conversations and role-play.
- Work well on both phone and desktop.

### Practice

- Sentence correction.
- Free recall and prompted writing.
- Image description and image-to-text exercises.
- Cloze questions.
- Best-word and multiple-choice selection.
- Dictation and listening comprehension.
- Audio-to-text exercises.
- Text-to-audio and listen-repeat exercises.
- Shadowing.
- Spoken role-play.
- Theme-based learning.

The agent chooses exercises based on weak skills and due learning items. The
user can override the selected modality, theme, or exercise type.

### Teaching Style

- Use mainly clear English at approximately CLB 7 level.
- Keep copy-ready text clean and natural.
- Explain harder language separately using simpler English in parentheses.
- Use very little Chinese, and only when clear English cannot explain the idea.
- Explain important corrections and reusable patterns rather than every minor
  error.
- Optimize for concise, friendly, natural workplace communication.

### Speaking Feedback

- Prioritize successful communication over sounding like a native speaker.
- Assess understandability, wording, grammar, fluency, and pronunciation issues
  that could cause misunderstanding.
- Provide a transcript, an improved response, and natural audio playback.
- Use detailed pronunciation feedback only when it helps communication.

## Learning Model

### Learning Items

Use reusable language patterns as the primary learning unit instead of isolated
words or memorized sentences. Each pattern should contain:

- Communicative intent.
- Situations where the pattern is useful.
- Natural examples.
- Tone and formality.
- Important vocabulary and phrases.
- Common mistakes.
- Related source interactions.
- Text and audio forms.
- Reading, listening, writing, and speaking evidence.
- Review and mastery history.

Examples include asking for clarification, reporting uncertainty, giving an
investigation update, disagreeing politely, or explaining a delivery problem.

### Memory And Personalization

- Store full conversation history in the cloud until the user deletes it.
- Retrieve only relevant history for each task using metadata, keywords,
  recency, and semantic similarity.
- Learn from approved answers, user edits, explicit corrections, and practice
  performance.
- Do not silently convert every conversation into a permanent rule.
- Propose durable memories for the user to approve, edit, or reject.
- Support memory review, chat export, per-chat deletion, and bulk deletion.
- Keep uploaded screenshots temporary unless the user chooses to retain the
  original image.

### Review Scheduling

Use FSRS rather than a fixed forgetting curve. Schedule each learning item from
actual review history, difficulty, confidence, response time, hint usage, and
repeated mistakes.

Track mastery separately by modality. Correct multiple-choice answers must not
automatically prove writing or speaking mastery.

A pattern is mastered only after the user applies it:

- Without hints.
- Correctly on multiple days.
- Through more than one modality.
- In a new context rather than only the original example.

### Adaptive Curriculum

Combine two sources of learning:

1. Personal gaps found in real work and daily-life interactions.
2. Planned themes such as meetings, incident investigation, delivery,
   healthcare, banking, appointments, and driving.

Begin with a short reading, writing, listening, and speaking baseline. Continue
updating the learner model from real usage and review performance.

## Daily Experience

### During The Day

- Assist with real communication tasks.
- Capture useful mistakes and language patterns.
- Suggest short contextual practice after important repeated errors.
- Distinguish assisted success from independent performance.

### Daily Review

Target a sustainable 15-minute session containing:

- Due reviews.
- Quick recognition.
- Sentence correction.
- Listening or dictation.
- Prompted writing.
- A short spoken exercise or role-play.
- One new or weak theme when capacity allows.

Vary examples and contexts so memorizing one sentence is not mistaken for
mastering a language pattern.

### Daily Report

Summarize:

- Real communication tasks completed.
- Assisted versus independent performance.
- Important recurring gaps.
- New patterns learned.
- Review results.
- Reading, listening, writing, and speaking progress.
- Recommended focus for the next day.

Activity counts and streaks may be shown, but they are not the main measure of
success.

## User Experience

Build an installable responsive Progressive Web App for phone and desktop.

### Main Interfaces

- Communication chat for text, screenshots, camera, and audio.
- Copy, approve, edit, reject, save, and practise actions.
- Daily review session.
- Interactive voice coach.
- Theme-learning browser.
- Daily report and progress dashboard.
- Learning-item and memory review pages.
- Settings for time, modality, theme, notifications, and teaching detail.

### Developer Console

Expose the observable agent process for learning and debugging:

- Detected task and selected workflow.
- System and request prompts.
- Retrieved history and approved memories.
- Tool inputs and outputs.
- Raw provider responses.
- Latency, token usage, and errors.

Do not claim to expose private hidden reasoning.

## Technical Architecture

### Application

- Next.js with TypeScript and the App Router.
- Responsive installable PWA.
- Vercel deployment.
- Supabase PostgreSQL, authentication, storage, and row-level security.
- Google sign-in for the initial single-user release.

### AI Providers

- Anthropic for language reasoning, image understanding, exercise generation,
  and feedback.
- Azure Speech for speech-to-text, text-to-speech, pronunciation assessment,
  fluency, and prosody signals.
- Voyage AI multilingual embeddings for semantic memory retrieval.
- Supabase `pgvector` for vector storage and retrieval.
- Tavily for web search after explicit user approval.

Keep each provider behind an internal adapter so it can be replaced without
changing the domain model or user interface.

### Agent Flow

1. Classify the communication or learning task.
2. Load the learner profile and relevant history.
3. Select tools for image, speech, retrieval, or approved web verification.
4. Produce assistance or an exercise.
5. Review outward-facing language for faithfulness, tone, and unsupported
   claims.
6. Return structured content for the appropriate interface.
7. Record feedback and performance evidence.
8. Propose learning items or memory updates.
9. Update review scheduling after the user responds.

## Delivery Stages

### Stage 1: Real Use To Review

Prove the complete learning loop:

- Text and screenshot assistance.
- Communication-task detection.
- Pattern extraction and user approval.
- Learner profile and memory.
- FSRS review scheduling.
- Sentence correction, recall, cloze, and best-word exercises.
- Fifteen-minute daily review.
- Daily report.
- Developer console.

### Stage 2: Listening And Speaking

- Browser audio recording.
- Speech transcription.
- Text-to-speech.
- Dictation and listening exercises.
- Shadowing.
- Communication-focused pronunciation assessment.
- Interactive role-play.
- Spoken answer replay and comparison.

### Stage 3: Adaptive Curriculum

- Baseline language assessment.
- Theme plans.
- Skill and mastery maps.
- Contextual reminders.
- Adaptive exercise difficulty.
- Independent-transfer assessments.

### Stage 4: Deeper Integrations

After the learning loop proves useful, consider:

- Browser extension.
- Slack adapter.
- GitHub adapter.
- Confluence adapter.
- Native mobile applications if PWA audio or notification support is
  insufficient.

## Test Plan

### Functional Tests

- Convert real interactions into reusable, user-approved learning patterns.
- Generate exercises that preserve the pattern while changing context.
- Keep teaching notes outside copy-ready text.
- Explain difficult language at CLB 7 level.
- Handle ambiguous terms such as "locker" without assuming the wrong meaning.
- Preserve facts and uncertainty in workplace replies and reports.
- Process screenshots with and without original-image retention.
- Record, transcribe, play, and assess audio on supported phone and desktop
  browsers.
- Continue safely after weak networks, interrupted recording, or provider
  errors.

### Learning Tests

- Schedule and reschedule reviews correctly.
- Account for hints, confidence, response time, and repeated mistakes.
- Keep modality-specific mastery separate.
- Require independent transfer before declaring mastery.
- Adapt exercise choice to weak dimensions.
- Produce accurate daily reports from communication and review evidence.

### Security And Reliability Tests

- Verify Google authentication and single-user data isolation.
- Verify Supabase row-level security.
- Test export, per-chat deletion, bulk deletion, and memory deletion.
- Mock external providers in automated tests.
- Add opt-in live-provider smoke tests.
- Ensure provider secrets never reach the browser.

### Evaluation Set

Maintain anonymized examples covering:

- Workplace understanding and replies.
- Documents, PRs, and investigation reports.
- Everyday services and deliveries.
- Driving questions and examiner role-play.
- Reading, listening, writing, and speaking.
- CLB 7 explanations.

Compare evaluation results whenever prompts, models, retrieval, scheduling, or
feedback logic changes.

## Success Criteria

The primary outcome is reduced dependence on assistance while maintaining or
improving communication success.

Measure:

- Independent transfer of learned patterns.
- Reduction in recurring errors.
- Improvement by reading, listening, writing, and speaking dimension.
- Percentage of tasks completed independently.
- Amount of assistance or hints required over time.
- Successful communication in new situations.
- Review completion and long-term retention.

Do not use generated-output volume, streaks, or exercise count as the primary
success metric.

## Initial Boundaries

- The first milestone is the complete real-use-to-daily-review loop.
- Work chat is the initial quality benchmark, but all text workflows remain in
  scope.
- Audio and interactive voice coaching are central to the destination and enter
  in Stage 2.
- Direct Slack, GitHub, and Confluence integrations are deferred.
- Driving support covers study and role-play, not live assistance during an
  official examination.
- Normal history is cloud synchronized until the user deletes it.

## References

- [Azure Speech pronunciation assessment](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/how-to-pronunciation-assessment)
- [MediaRecorder API](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder)
- [Free Spaced Repetition Scheduler](https://github.com/open-spaced-repetition/free-spaced-repetition-scheduler)
- [Anthropic model overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- [Voyage AI embeddings](https://docs.voyageai.com/docs/embeddings)
- [Supabase vector columns](https://supabase.com/docs/guides/ai/vector-columns)
