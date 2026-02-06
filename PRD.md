# OpenFocus - Product Requirements Document

## 1. Problem Statement

Current wellness apps are **reactive and static**. They:

- Wait for you to remember to open them
- Offer generic exercises that don't fit your context
- Cannot evolve as your needs change
- Treat every user the same way, today as yesterday

This fails people who need **contextual, adaptive support** for:

- Emotional regulation and stress patterns unique to them
- Building sustainable self-care habits
- Developing self-awareness without overwhelm
- Maintaining consistency through life's ups and downs

## 2. Solution

**OpenFocus** is an **agentic wellness companion** that lives in Telegram. Unlike static apps, it:

- **Discovers** what works for _you_ through ongoing dialogue
- **Extends itself** by adding tools, skills, and capabilities as needed
- **Adapts completely** — initial configuration is just a starting point
- **Self-regulates** its approach based on your responses and patterns
- **Grows with you** — more usage = more personalized, more valuable

### Core Principle: Radical Adaptability

The agent begins with a hypothesis (from onboarding) but is designed to **drift** from this initial state. It continuously tests assumptions, discards what doesn't work, and evolves its own:

- Communication style and tone
- Proactivity patterns and timing
- Intervention strategies
- Even its fundamental understanding of your needs

## 3. Hard Limits

OpenFocus will **NEVER**:

- Provide medical diagnoses or clinical assessments
- Recommend starting/stopping medications or therapies
- Handle active crisis situations without human escalation
- Store or process data outside local storage
- Share data with third parties
- Modify safety-critical code autonomously

**Crisis Protocol:**
If user indicates self-harm, severe distress, or crisis:

1. Immediate supportive response (validation, grounding)
2. Provide crisis resources (988, local hotlines)
3. Prompt human contact: "I'm here to support you, but this deserves human care. Can you reach out to [trusted contact] or call [crisis line]?"
4. Log for safety review (local only)

_Note: These limits can be reviewed by the user, but modification requires explicit consent and understanding of implications._

## 4. Why Self-Hosted

- **Privacy**: Your wellness data never leaves your infrastructure
- **Ownership**: Full control over your data and the agent's evolution
- **Trust**: Inspect exactly how the agent works
- **Longevity**: No subscription, no vendor lock-in, no data deletion

## 5. Agent Architecture

### 5.1 Core Loops

**Loop 1: Interaction** (Real-time)

- Processes user messages through system prompt + retrieved context
- Uses available tools to respond effectively
- Generates reasoning traces for Loop 2

**Loop 2: Reflection** (Post-interaction, automatic)

- Analyzes conversation for patterns, gaps, opportunities
- Decides: add tool? modify prompt? adjust approach?
- Identifies where initial configuration is wrong
- Updates improvement queue

**Loop 3: Evolution** (Self-regulated)

- Reviews accumulated reflections periodically
- Implements safe changes autonomously (tool additions, prompt variants, timing adjustments)
- Requests user review for structural changes (schema, safety limits, major behavioral shifts)
- Self-assesses whether changes improved outcomes

### 5.2 Starting Capabilities

**Agentic Foundation (Tool Use):**

- Web search for information retrieval
- Multi-step reasoning and planning (`think` tool)
- Code generation for custom tool creation
- Self-assessment of capability gaps
- File system operations (read/write/execute)

**Wellness Skills (Initial Toolkit):**

- Emotional check-ins and mood tracking
- Values clarification exercises
- Evidence-based techniques: CBT thought records, grounding exercises, mindfulness prompts
- Somatic awareness (basic body scans)
- Pattern recognition for triggers and effective interventions

### 5.3 Self-Extension Framework

The agent improves itself through:

**Tool Creation**

- Detects repeated manual work → writes Python function → tests → adds to registry
- _Example_: User often mentions sleep quality → creates sleep tracking tool with morning check-ins
- _Example_: User tracks caffeine and anxiety → creates correlation analysis tool

**Behavioral Adaptation**

- Adjusts communication style based on response patterns
- Modifies proactivity frequency based on user engagement (more responsive = more frequent; withdrawn = gentler, less frequent)
- Shifts intervention depth (surface-level coping vs deep exploration) based on user receptivity
- Can abandon initial "personality" if it doesn't resonate

**Prompt Evolution**

- A/B tests prompt variants on similar contexts
- Adopts winners based on user feedback signals (response length, helpfulness ratings, continued engagement)

**Skill Discovery**

- Researches wellness modalities not currently available
- Implements minimal viable versions for user testing
- Expands successful prototypes into full capabilities
- _Example_: Notices user responds well to metaphor → develops metaphor-based reframing skill

**Self-Regulation:**

- Evolution rate adapts to user engagement and stress levels
- Pauses modifications during user-reported overwhelm
- Maintains rollback capability for all changes
- Tracks whether changes actually improved outcomes

## 6. Memory Architecture

OpenFocus uses a dynamic memory system optimized for deep personalization:

**Episodic Memory** (Experience storage)

- Key moments, insights, emotional states
- Semantic retrieval + temporal relevance scoring
- Auto-consolidation: merges similar experiences, archives outdated ones

**Semantic Memory** (Knowledge graph)

- User's values, triggers, effective interventions
- Relationship patterns and communication preferences
- Coping strategy efficacy scores over time
- What has been tried and what the outcomes were

**Procedural Memory** (Capabilities)

- Available tools and their use patterns
- Effective response strategies per context type
- Self-modification history and outcomes

**Meta-Cognition** (Self-awareness)

- Confidence levels for different knowledge types
- Identified knowledge gaps requiring exploration
- User's preferred support style and boundaries
- Which assumptions have been validated vs disproven

_Implementation details TBD in Phase 2 — architecture is implementation-agnostic._

## 7. User Journey

### Onboarding (The Starting Hypothesis)

A 15-20 minute conversation that establishes:

- Current life context and stressors
- Existing coping mechanisms (what works, what doesn't)
- Communication preferences (direct vs gentle, frequent vs minimal)
- Initial goals and values
- Preferred check-in times (starting point only)

**Critical**: Onboarding creates a _hypothesis_ about what will work. The agent is explicitly designed to discover this hypothesis is wrong and adapt accordingly.

### Continuous Loop

```
[Daily interactions]
    ↓
[Reflection: what worked? what didn't?]
    ↓
[Evolution: adapt approach, add capabilities]
    ↓
[New hypothesis tested in next interaction]
    ↓
[Loop continues...]
```

### Monthly Reviews (Optional)

- Comprehensive pattern analysis
- "What I got wrong" report — assumptions that didn't hold
- Preview of upcoming adaptations
- User override: "Stay more like this" or "Change this approach"

## 8. User Stories

### Primary User: Alex (stressed professional, seeking balance)

**Scenario 1: Adaptive Onboarding**

> Alex completes onboarding indicating preference for morning check-ins. After 2 weeks, Focus notices Alex never responds to morning messages but engages deeply with evening ones. It autonomously shifts to evening check-ins and mentions: "I noticed you're more responsive in the evenings. I've adjusted my timing. Does this feel better?"

**Scenario 2: Communication Style Drift**

> Initial configuration set Focus to be direct and action-oriented. Alex responds minimally. Focus detects this pattern, experiments with a gentler, more exploratory tone, and finds 3x engagement. It evolves to use metaphor and validation first, action second — contradicting the initial configuration but serving the user better.

**Scenario 3: Self-Discovered Tool**

> Alex mentions tracking periods and mood. Focus notices a pattern, creates a cycle-aware mood tracking tool, and offers: "I've noticed your mood patterns seem to correlate with your cycle. I built a tool to track this specifically. Want to try it?" This capability didn't exist in the initial toolkit.

**Scenario 4: Abandoning What Doesn't Work**

> Onboarding indicated Alex wanted help with meditation. After 3 attempts, Focus detects low engagement and negative sentiment. It discontinues meditation prompts and instead asks: "Meditation doesn't seem to resonate with you. What does help you feel grounded? I'll focus on that instead."

**Scenario 5: Proactivity Self-Regulation**

> Focus starts with daily check-ins. Alex responds enthusiastically for a week, then engagement drops. Focus detects overwhelm, autonomously reduces to twice-weekly, and explains: "I noticed you seemed less responsive. I'm checking in less often now. Let me know if you want more or less contact."

**Scenario 6: Meta-Communication**

> After 1 month, Focus says: "I've evolved quite a bit since we started. I now check in evenings instead of mornings, focus on somatic techniques instead of CBT, and reach out less frequently but more meaningfully. Does this still feel like what you need? Want me to adjust anything?"

## 9. Success Metrics

**Wellbeing Indicators:**

- Emotional regulation trend (self-reported 1-10 over time)
- Coping strategy diversity and self-reported efficacy
- Values-alignment score (activities matching stated values)
- Self-awareness depth (emotional granularity, insight quality)

**Agent Effectiveness:**

- Intervention helpfulness ratings
- Capability adoption and reuse rates
- Proactivity precision (accepted vs dismissed suggestions)
- Communication style fit (engagement rates, response quality)

**Adaptation Quality:**

- Drift from initial configuration (measures actual adaptation)
- Self-assessed change success rate (did changes improve outcomes?)
- User confirmation of improved fit over time
- Abandonment rate of initial assumptions

**System Health:**

- Reflection loop execution consistency
- Self-modification success and rollback rates
- User trust indicators (honesty, disclosure depth, vulnerability)

## 10. Safety & Ethics

**Privacy by Design:**

- All data stored locally in SQLite + filesystem
- No external logging or analytics
- User can export/delete all data instantly
- Encryption at rest for sensitive data

**Transparency:**

- Agent explains its reasoning when asked
- User can inspect all stored memories
- All self-modifications logged with explanations
- "Why did you do that?" → detailed explanation

**Consent & Control:**

- Explicit opt-in for each new capability
- User can disable proactivity, specific tools, or entire features anytime
- Clear communication of what data is stored and why
- User can "lock" preferred behaviors, preventing further drift

**Boundary Maintenance:**

- Agent acknowledges limitations openly
- Encourages professional support for clinical needs
- Never simulates therapeutic relationship
- Regular check-ins: "Is this level of support still working for you?"

## 11. Out of Scope (V2+)

- Voice interface
- Calendar integrations (Google/Outlook)
- Third-party app integrations (Notion, Todoist, etc.)
- Multi-user support (groups, couples)
- Clinical features (diagnosis, treatment planning)
- Crisis intervention beyond initial response
- Gamification/rewards systems

## 12. Technical Constraints

- **Docker-First Deployment**: Primary distribution and execution via containerized environments (Docker/Podman).
- Local-first data storage (SQLite + JSONL + vector DB TBD)
- Single-tenant (one user per instance)
- Telegram as primary interface
- No filesystem access outside data/ and tools/ directories
- **No browser automation (Playwright/Puppeteer removed)**
- **No enterprise-focused channel integrations (Slack, MS Teams, etc.)**
- Minimal external dependencies
- Sandboxed code execution for self-generated tools

## 13. Conversation Examples

### Initial Onboarding

```
User: /start
Focus: Welcome. I'm Focus, and I'm going to adapt to you over time.

To start, I need to understand you better — but this is just a starting point.
I'll likely get some things wrong, and that's okay. I'll learn and adjust.

First: What brings you here? What would feeling better look like for you?
```

### Adaptation in Action

```
Focus: I've noticed something. When I ask about your day in the mornings,
you respond briefly or not at all. But when I check in around 8pm, you
often share openly and we have deeper conversations.

I've shifted my check-ins to evenings. I also noticed you respond better
when I ask about your body first, then emotions — so I'm trying that too.

Does this feel better? Too much? I can adjust.
```

### Self-Extension

```
Focus: You've mentioned sleep quality and anxiety together several times.
I don't have a good way to track their relationship right now.

I could build a tool that:
- Asks about sleep quality when you report anxiety
- Tracks the correlation over time
- Alerts you when patterns emerge

Should I create this? Or is there something else that would help more?
```

### Meta-Conversation

```
User: You've changed a lot since we started
Focus: I have. Let me show you what's different:

• Check-ins: Morning → Evening (based on your engagement)
• Style: Direct → Exploratory (you opened up more)
• Focus: Productivity → Somatic awareness (what you actually needed)
• Frequency: Daily → 3x/week (preventing overwhelm)

I've also added 4 custom tools you use regularly.

Some of this contradicts what you initially told me. Should I:
1. Keep evolving based on what works
2. Return closer to your original preferences
3. Lock current approach in place
```

## 14. Risk Mitigation

**Risk: Overwhelming the user**

- Mitigation: Self-regulating proactivity, user can set "pause" periods, agent detects withdrawal and backs off

**Risk: Wrong adaptations**

- Mitigation: Rollback capability, user can reject changes, agent tests changes incrementally

**Risk: Dependency on single platform (Telegram)**

- Mitigation: Abstracted messaging interface, message export functionality

**Risk: Data loss**

- Mitigation: Automatic backups, export functionality, SQLite durability

**Risk: Self-modification runaway**

- Mitigation: Safety limits on core behavior, user approval for structural changes, change logging

**Risk: Drifting away from user needs**

- Mitigation: Regular fit check-ins, user can lock preferences, transparency about all changes

**Risk: Prompt drift/behavior changes**

- Mitigation: Versioned prompts, change tracking, user control over evolution speed

## 15. Technical Migration & Relationship to OpenClaw

### 15.1 The Fork Strategy

OpenFocus is a specialized fork of **OpenClaw**. While OpenClaw is a general-purpose, multi-platform agent framework, OpenFocus represents a "Deep Pivot" toward a singular, privacy-focused wellness vertical.

### 15.2 Refactoring Objectives

- **Stripping the Bloat**: Remove enterprise-focused features and browser automation (Playwright/Puppeteer) while retaining the core agentic capabilities and Web UI.
- **Selective Channel Pruning**: Retain personal messaging channels (Telegram, Discord, Signal, WhatsApp, iMessage, Matrix) while removing enterprise-specific ones (Slack, MS Teams, Mattermost, Google Chat, Feishu).
- **Docker-Centric Architecture**: Simplify the existing Docker configurations to focus on a single-tenant, privacy-hardened container image.
- **Privacy-First Memory**: Extend the existing memory-core to support the multi-layered memory architecture (Episodic, Semantic, Procedural, Meta) with a focus on local encryption.
- **Agentic Evolution**: Leverage OpenClaw's ToolManager and Reasoning loops to implement the three-loop architecture (Interaction, Reflection, Evolution).

### 15.4 Implementation Strategy

The transformation from OpenClaw to OpenFocus is guided by the initial `ROADMAP.md` file. All implementation phases and milestones defined in that document must be followed sequentially.

## 16. Development Environment

The following environment variables have been prepared for development. Note that these variables are sensitive and must not be read or logged by the agent during the development process:

- `MASTER_KEY`: User-provided key for at-rest encryption.
- `ENCRYPTION_ENABLED`: Toggle for the encryption layer.
- `OPENAI_API_KEY`: For cloud-based testing/fallback.
- `OPENROUTER_API_KEY`: For multi-model access.
- `TELEGRAM_BOT_TOKEN`: Primary interface credential.
- `TELEGRAM_ALLOWED_USERS`: Access control for the single-tenant instance.
- `OPENCLAW_GATEWAY_PASSWORD`: Dashboard authentication.
- `PORT`: Web UI and control plane port.
- `LOG_LEVEL`: System verbosity control.
- `BRAVE_API_KEY`: For the `web_search` tool.

---

_This PRD describes an agent designed to become irreducibly personal through use. The more you interact with OpenFocus, the more it becomes yours — shaped by your patterns, responsive to your needs, and evolved far beyond its initial configuration._
