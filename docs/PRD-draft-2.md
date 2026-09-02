# iDigress — Product Requirements Document

**Tagline:** Pick the thread back up.  
**Concept:** A quiet, strengths-first companion for ADHD minds  
**Context:** OpenHackathon concept / prototype  
**Primary audience:** Adults with ADHD, especially people diagnosed in adulthood  
**Proposed MVP platform:** macOS desktop prototype, with Android as the next platform  
**Document status:** Hackathon PRD — concept validation and demo scope

---

## 1. Product summary

iDigress is not another task manager, focus timer, or digital coach. It is a context-recovery system for ADHD minds that protects momentum without punishing distraction.

When the user moves away from meaningful work, iDigress quietly preserves the working scene: the active application, relevant windows or tabs, the current file, and a short description of what was happening. It does **not** interrupt, chase, warn, count down, or demand an explanation while the user is distracted. When the user naturally returns—or explicitly says “I’m ready”—iDigress offers one calm re-entry card: where they were, what mattered, and the smallest useful next step.

The product is deliberately strengths-first. ADHD cognition is not presented only as a collection of deficits. iDigress is designed to protect hyperfocus, make nonlinear exploration recoverable, preserve unusual associations, and help polymathic users reconnect ideas across domains. These traits are not universal and are not inherently beneficial in every context; the product treats them as **potential, context-dependent strengths** that can flourish when transition costs and shame are reduced.

## 2. Product vision

Build a tool that adapts to the rhythm of an ADHD mind instead of demanding that the mind adapt to the tool.

iDigress should leave the user feeling:

- “My focus was protected.”
- “My detour was not treated as a failure.”
- “I can see how my ideas connect.”
- “Returning is easy, even after I lose the thread.”
- “This tool understands when silence is more useful than a reminder.”

## 3. Problem statement

Most productivity products assume that users can consistently define tasks, assign priorities, estimate duration, maintain lists, review overdue work, and respond well to reminders. Those assumptions reproduce the very planning and task-switching demands that many adults with ADHD find difficult.

The core problem is not simply forgetting that a task exists. It is the cognitive cost of reconstructing a rich working state after an interruption: remembering which resources mattered, what had already been ruled out, what the emerging idea was, and what action would restore momentum.

Current tools also create a second problem. Persistent reminders, overdue badges, broken streaks, and repeated nudges can turn temporary distraction into guilt, avoidance, or notification blindness. iDigress takes the opposite position: **distraction is a state to understand, not misconduct to punish.**

## 4. Opportunity

The product combines four layers into one coherent experience:

1. **Automatic interruption recovery:** Preserve the working scene without requiring a manual note.
2. **Zero-maintenance interaction:** No task database, daily setup ritual, backlog, or metadata burden.
3. **Adaptive timing:** Use JITAI principles to decide whether, when, and how to offer support.
4. **Personal pattern discovery:** Turn passive interaction data into cautious, testable insights about the individual—not universal claims about ADHD.

The strongest differentiator is not another reminder. It is the decision **not to remind** when the user is unreceptive, exploring, resting, or deeply engaged elsewhere.

## 5. Design philosophy: no nagging

“No nagging” is a product contract, not a tone-of-voice preference.

### Core rules

- iDigress sends no “get back to work” message while the user is away from the original activity.
- iDigress never uses shame, urgency, loss framing, or moral language.
- There are no streaks, red overdue states, productivity scores, leaderboards, or “missed goal” summaries.
- A dismissed card disappears without penalty and does not return unless the user requests it.
- The system offers at most one re-entry card for an interruption episode.
- The default action is silence when receptivity is uncertain.
- The user can pause sensing immediately and can inspect or delete all stored context.
- Empty days are treated as neutral data, never failure.

### Receptivity hierarchy

iDigress may offer support only when one of these conditions is met:

1. The user has returned to the original application or workspace.
2. The user selects **I’m ready now**.
3. A user-configured transition point occurs, such as the end of a calendar meeting.

If the user is in a full-screen activity, active call, rapid application switching sequence, or a newly detected focus state, iDigress remains silent.

### Language rules

Use neutral, autonomy-preserving language:

- “You were here.”
- “This looked like the next thread.”
- “Ready to reopen the scene?”
- “Not now” and “That’s not the thread” are complete responses.

Never use:

- “You got distracted again.”
- “You should be working.”
- “You are falling behind.”
- “Don’t break your streak.”

## 6. Strengths-first product model

iDigress recognizes that the same cognitive pattern can be costly in one environment and valuable in another. It should help the user shape context around their mind rather than label every deviation as a symptom.

### 6.1 Hyperfocus protection

When iDigress detects sustained, coherent engagement, it enters **Quiet Focus** automatically. During Quiet Focus it suppresses all nonessential product surfaces, batches context capture locally, and prevents its own insights from interrupting the user. The goal is not to manufacture hyperfocus or glorify unhealthy overextension; it is to protect productive immersion while preserving user-selected boundaries for food, medication, movement, or hard calendar commitments.

### 6.2 Polymathic connection-making

Many users work across multiple interests and domains. iDigress should preserve bridges between them. A lightweight **Connection Card** may show that a concept, phrase, document, or problem from one workspace resembles something encountered elsewhere. Connections are presented as optional hypotheses—“These may be related”—rather than AI certainty. This turns cross-domain movement into a source of synthesis instead of automatically classifying it as distraction.

### 6.3 Out-of-the-box thinking

Unexpected detours sometimes generate the most valuable idea. iDigress offers a near-frictionless **Keep this spark** action that captures the current association without opening a form or creating a backlog. The spark remains attached to the original context and is shown only at a natural review moment or when a related thread is reopened.

### 6.4 Curiosity without losing the original thread

iDigress distinguishes a potentially purposeful exploration from an accidental drift. In both cases it stays quiet. The distinction is used later to improve recovery: a purposeful exploration may return with a map of useful branches, while a drift returns with only the miiDigressl original next step. The system never asks the user to justify which one occurred.

### 6.5 Fast ideation, gentle convergence

When several related sparks accumulate, iDigress can create a short **Constellation**: a visual or textual cluster of related ideas, sources, and open questions. It then proposes one convergence action, such as “compare these two ideas” or “turn this cluster into a one-paragraph hypothesis.” This supports divergent thinking first and convergence second.

## 7. JITAI explanation

A **Just-In-Time Adaptive Intervention (JITAI)** is a digital support model that decides, at specific moments, whether an intervention should be delivered and what form it should take based on the person’s current context and likely receptivity. A JITAI defines decision points, tailoring variables, intervention options, and decision rules; importantly, “do nothing” can be the correct intervention. In iDigress, the decision point is a transition away from or back to a working context, tailoring variables include the interruption pattern and the user’s previous responses, and the intervention is a single re-entry card—or silence. This makes support timely and personal without becoming continuous surveillance or relentless prompting.

## 8. Target users

### Primary persona: newly diagnosed adult

An adult who is reinterpreting long-standing work patterns after an ADHD diagnosis. They want practical support and self-knowledge but do not want another demanding system to maintain.

### Secondary persona: nonlinear knowledge worker or student

A developer, designer, researcher, founder, writer, or student who moves among tools and ideas, can enter deep focus, and often pays a high cost when reconstructing context after interruption.

### Not the initial target

- Children or parental monitoring use cases
- Employer productivity surveillance
- Clinical diagnosis or treatment delivery
- Users seeking a conventional task manager or website blocker

## 9. Jobs to be done

- When I am pulled away from complex work, preserve enough context that I can restart without reconstructing everything.
- When I am distracted, leave me alone until I am receptive.
- When I am deeply engaged, protect that state rather than inserting another notification.
- When curiosity takes me somewhere useful, help me keep the insight without losing the original thread.
- When I move across interests, help me see valuable connections between them.
- Over time, help me discover my own patterns without judging me or pretending that correlations are facts.

## 10. Core user journey

### A. Detect and preserve

1. The user is working in a coherent scene.
2. iDigress detects a meaningful context switch.
3. It stores a local, miiDigressl snapshot of the scene.
4. No notification is shown.

### B. Respect the detour

1. The user continues elsewhere.
2. iDigress observes only the minimum signals required for context recovery.
3. It does not classify the user’s behavior in real time or tell them to return.
4. If sustained engagement emerges, iDigress protects it as Quiet Focus.

### C. Offer re-entry

1. The user returns to the original environment or taps **I’m ready now**.
2. iDigress displays one card with:
   - the previous scene;
   - the inferred intention, clearly labeled as an inference;
   - one small next action;
   - **Resume**, **Not now**, and **Wrong thread**.
3. Resume restores the relevant workspace where technically possible.
4. Any response updates the local receptivity model.

### D. Reflect without judgment

At an optional weekly review, iDigress presents no more than three observations:

- one focus condition that may help;
- one transition pattern that may create friction;
- one cross-domain connection or promising spark.

Every observation is framed as a hypothesis the user can confirm, reject, or ignore.

## 11. Functional requirements

### P0 — Hackathon MVP

**FR-01: Context-switch detection**  
Detect when the frontmost desktop application changes and distinguish brief switching from a meaningful interruption using a configurable threshold.

**FR-02: Local scene capture**  
Capture only approved metadata needed for recovery, such as application name, window title, file name, browser tab title, timestamp, and an optional local summary.

**FR-03: Silent interruption state**  
Generate no push, sound, badge, modal, countdown, or repeated prompt while the user is away.

**FR-04: Re-entry detection**  
Recognize return to the original application/workspace or accept a manual **I’m ready now** trigger.

**FR-05: Single re-entry card**  
Show where the user was, one inferred next step, and three low-friction actions: Resume, Not now, Wrong thread.

**FR-06: Workspace restoration**  
Reopen or foreground the relevant application, file, and browser resources where platform permissions allow.

**FR-07: Quiet Focus**  
Suppress iDigress’s nonessential UI during sustained coherent activity. Allow user-defined exceptions for essential wellbeing or calendar boundaries.

**FR-08: Spark capture**  
Provide a one-action method to save an idea and link it to the current and originating contexts without requiring categorization.

**FR-09: Privacy controls**  
Provide pause, delete, excluded-app, excluded-window, retention, and per-source permission controls.

### P1 — Post-hackathon

- Learn individual receptivity patterns from accepts, dismissals, and wrong-thread feedback.
- Generate optional Connection Cards across saved scenes and sparks.
- Produce a weekly, strengths-first pattern review.
- Detect and visualize idea Constellations.
- Support Android context-switch detection and recovery.
- Add optional human review or coaching without exposing raw context by default.

### P2 — Research and validation

- Run a micro-randomized trial comparing immediate re-entry, delayed re-entry, and silence.
- Evaluate whether context recovery reduces restart time and frustration.
- Test personalized rules against fixed rules.
- Explore privacy-preserving on-device models for purposeful exploration versus drift.

## 12. Non-functional requirements

- **Local first:** Raw window, tab, and file context remains on device in the MVP.
- **Data minimization:** Capture the least information required; sensitive apps are excluded by default.
- **Explainability:** The user can see why a card appeared and which signals informed it.
- **Reversibility:** Context, inferences, and learned preferences can be deleted or reset.
- **Speed:** A re-entry card should appear within two seconds of a qualifying return.
- **Reliability:** Snapshot recovery should succeed in at least 90% of supported demo flows.
- **Accessibility:** Keyboard navigation, reduced motion, high contrast, and screen-reader labels are required.
- **Calm UI:** No attention-grabbing aiDigresstion, variable reward pattern, or urgency color is used.

## 13. Success metrics

### North-star outcome

**Successful thread recoveries per active user per week**, where success means the user resumes the preserved scene and remains engaged for a minimum validated interval.

### Supporting metrics

- Median time from return to meaningful resumed action
- Percentage of re-entry cards accepted
- Percentage marked Wrong thread
- Percentage dismissed without a repeat prompt
- Quiet Focus sessions completed without a iDigress interruption
- Sparks later reopened, connected, or developed
- User-rated ease of restarting
- User-rated sense of autonomy and absence of judgment
- Day-10 and day-30 retained use, interpreted cautiously because iDigress is intentionally not designed for daily compulsory engagement

### Guardrail metrics

- Prompts shown while the user reports being unreceptive
- Repeat-prompt rate per interruption episode (target: zero)
- Sensitive-context capture incidents
- Self-reported guilt, pressure, or feeling monitored
- False interruption and false return detections
- Hyperfocus boundary misses for user-selected essential commitments

## 14. Acceptance criteria for the demo

The hackathon demo passes if it can show this complete scenario:

1. A user works in a code editor with supporting browser tabs.
2. The user switches to a messaging application and then to unrelated browsing.
3. iDigress captures the original scene without showing any prompt.
4. At least five simulated minutes pass with no nagging notification.
5. When the user returns to the editor, one re-entry card appears.
6. The card accurately names the prior scene and proposes one small next step.
7. Resume restores the relevant resources.
8. A second scenario demonstrates Quiet Focus suppressing iDigress itself.
9. A third scenario captures a spark during a cross-domain detour and later reconnects it to the original thread.
10. The privacy panel demonstrates local storage, pause, exclusions, and delete-all.

## 15. Technical approach

### MVP architecture

- **Desktop sensing layer:** Detect frontmost application and permitted window metadata on macOS.
- **Episode engine:** Group activity into working scenes, interruptions, detours, returns, and Quiet Focus periods.
- **Local context store:** Encrypted, time-limited storage for snapshots, sparks, and response history.
- **Inference layer:** Generate a short scene summary and next-step hypothesis locally or from sanitized metadata.
- **Decision engine:** Apply deterministic JITAI rules first; use learned personalization only after sufficient feedback.
- **Recovery UI:** A single calm card plus an optional thread history and privacy panel.

### Platform constraints

Full automatic detection is not suitable for the initial iOS demo because iOS does not expose the same application-level context required for this experience. macOS offers the clearest hackathon demonstration; Android is the strongest mobile follow-up. Any iOS version should use an explicit “I was interrupted” action and should not promise equivalent sensing.

## 16. Privacy and ethical boundaries

iDigress handles potentially sensitive context. Privacy must be visible in the product experience rather than buried in policy text.

- No employer dashboard, team ranking, or productivity surveillance mode.
- No selling or advertising use of behavioral data.
- No diagnostic claims or presentation as a replacement for professional care.
- No cloud sync in the MVP.
- Sensitive categories such as password managers, banking, private browsing, and health applications are excluded by default.
- Inferences are labeled as guesses and can be corrected.
- The user owns all captured scenes and can delete them instantly.
- ADHD strengths are described as individual possibilities, never stereotypes or promises.

## 17. Risks and mitigations

**Risk: The product feels like surveillance.**  
Mitigation: local-only processing, miiDigressl metadata, visible capture indicator, granular exclusions, short retention, and instant pause/delete.

**Risk: Re-entry cards become another source of interruption.**  
Mitigation: return-triggered delivery, one-card limit, silence under uncertainty, and explicit receptivity learning.

**Risk: The system mistakes healthy exploration for distraction.**  
Mitigation: avoid real-time judgment; preserve both threads and let the user label the episode only if they choose.

**Risk: “ADHD strengths” becomes romanticization.**  
Mitigation: use conditional language, acknowledge costs and variability, and measure whether features genuinely improve autonomy and outcomes.

**Risk: AI summaries infer the wrong intention.**  
Mitigation: present hypotheses, show source context, provide Wrong thread, and never repeatedly assert a rejected inference.

**Risk: Hyperfocus support encourages skipped needs or commitments.**  
Mitigation: allow user-defined essential boundaries and distinguish protection from unlimited extension.

## 18. Deliberate exclusions

The MVP will not include:

- A conventional task list or calendar replacement
- Pomodoro timers or forced focus sessions
- Website blocking
- Streaks, points, badges, leaderboards, or productivity grades
- Real-time biometric claims
- Clinical diagnosis or treatment claims
- Employer or parent monitoring
- Cloud synchronization
- A subscription paywall in the hackathon demo

## 19. Validation plan

### Concept tests

Interview 8–12 adults with ADHD, including at least four diagnosed in adulthood. Test whether they understand and value: silent capture, return-only support, Quiet Focus, spark preservation, and cross-domain connections.

### Usability tests

Ask participants to complete interrupted knowledge-work scenarios. Compare iDigress-assisted recovery with unaided return and a standard reminder condition.

### Key research questions

- Does silence during distraction reduce guilt and notification avoidance?
- Does a preserved scene reduce time and effort needed to restart?
- Can Quiet Focus protect immersion without creating wellbeing or schedule risks?
- Do users perceive Connection Cards as useful synthesis or intrusive inference?
- Which signals reliably indicate receptivity for each individual?

## 20. Hackathon pitch

**Opening:** Most ADHD apps ask users to maintain lists, plans, priorities, timers, and streaks. iDigress removes the maintenance burden and supports the moment that is hardest to recover: the transition back after interruption.

**Demo line:** “When distraction happens, iDigress does not chase you. It quietly holds your place. When you are ready, it gives you the thread—not a lecture.”

**Strengths line:** “iDigress does more than repair lost focus. It protects deep focus, keeps unusual connections, and helps a many-interests mind turn detours into insight.”

**Closing:** The innovation is not a smarter notification. It is a system intelligent enough to know when silence is the intervention.

## 21. Evidence informing the concept

- [Fuermaier et al. (2013): complex prospective memory in adults with ADHD](https://pmc.ncbi.nlm.nih.gov/articles/PMC3590133/)
- [Mark, González & Harris (2005): fragmented work and interruption](https://www.ics.uci.edu/~gmark/CHI2005.pdf)
- [Mark, Gudith & Klocke (2008): cost of interrupted work](https://ics.uci.edu/~gmark/chi08-mark.pdf)
- [Nahum-Shani et al. (2018): JITAI design principles](https://pmc.ncbi.nlm.nih.gov/articles/PMC5364076/)
- [JITAI meta-analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC10373115/)
- [JITAI scoping review](https://pmc.ncbi.nlm.nih.gov/articles/PMC11583291/)
- [Ecological momentary assessment in adults with ADHD](https://journals.sagepub.com/doi/pdf/10.1177/10870547231153934)

---

## Product principle in one sentence

**Protect the focus, preserve the detour, and make returning feel possible—without nagging.**
