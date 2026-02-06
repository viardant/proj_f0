# OpenFocus Roadmap: From Framework to Companion

This roadmap outlines the systematic transformation of **OpenClaw** (Point A) into **OpenFocus** (Point B) — a specialized, privacy-hardened wellness companion.

## Phase 1: The Great Pruning (Slimming & Stabilization)

_Goal: Remove enterprise bloat and browser-heavy code to create a lean foundation._

- [ ] **1.1 Extension Cleanup (Enterprise)**
  - Remove enterprise-only channel extensions: `feishu`, `googlechat`, `mattermost`, `msteams`, `slack`.
  - Remove enterprise auth/portal proxies: `google-antigravity-auth`, `minimax-portal-auth`, `qwen-portal-auth`.
- [ ] **1.2 Browser Automation Removal**
  - Delete `src/browser/` directory and all associated logic.
  - Remove `playwright` and `puppeteer` dependencies from `package.json`.
  - Remove browser-centric tools (e.g., `browser-tool.ts`).
- [ ] **1.3 Platform Cleanup**
  - Remove mobile and desktop-specific app code: `apps/android`, `apps/ios`, `apps/macos`.
  - Retain `ui/` (Web Dashboard) for chatting and maybe data exploration (dedicated section).
- [ ] **1.4 Dependency & Docker Audit**
  - Prune `package.json` of all unused libraries following the purge.
  - Simplify Dockerfiles into a single-tenant, privacy-hardened `Dockerfile.openfocus`.

## Phase 2: Privacy-First Foundation (Infrastructure)

_Goal: Establish the local-first, encrypted data layer._

- [ ] **2.1 Encrypted Storage Engine**
  - Implement transparent at-rest encryption for SQLite (application-layer or SQLCipher).
  - Implement encryption for local VectorDB storage.
  - Create a secure "Master Key" derivation flow (User-provided during initial setup).
- [ ] **2.2 Local Inference Optimization**
  - Set **Ollama** or **Llama.cpp** as the default inference provider.
  - Implement a "Privacy Guard" that warns/blocks external API calls for wellness-tagged data.
- [ ] **2.3 Memory Architecture v1**
  - Refactor `memory-core` into the four-layer structure:
    - **Episodic**: Log of recent interactions and emotional states.
    - **Semantic**: User values, triggers, and insight graph.
    - **Procedural**: Tool use patterns and effective intervention history.
    - **Meta**: Confidence scores and behavioral style preferences.

## Phase 3: The Three-Loop Architecture (Intelligence)

_Goal: Implement the core agentic "brain" that allows for radical adaptation._

- [ ] **3.1 Loop 1: Interaction Loop**
  - Update the core reasoning loop to generate "Reflection Traces" (internal reasoning about the interaction quality).
- [ ] **3.2 Loop 2: Reflection Engine**
  - Create a post-interaction process that analyzes traces for "Fit/Unfit" signals.
  - Decide when the initial configuration (from onboarding) should be abandoned.
- [ ] **3.3 Loop 3: Evolution Engine**
  - Implement the periodic "Self-Modification" routine.
  - **Self-Extension**: Enable the agent to write and test its own Python functions/tools to address specific user needs discovered during reflection.
- [ ] **3.4 Behavioral Safety & Rollback**
  - Implement system-wide versioning for prompts and tools to allow 1-click rollback of failed adaptations.

## Phase 4: Wellness Intelligence (Skills & Proactivity)

_Goal: Add the specialized "Soul" of the wellness companion._

- [ ] **4.1 The Wellness Toolkit**
  - Implement base skills: CBT Thought Records, Grounding Exercises, Somatic Body Scans.
  - Build the "Intervention Registry" to match emotional contexts to specific techniques.
- [ ] **4.2 Adaptive Proactivity Logic**
  - Create an engagement-aware scheduler (adjusts check-in frequency and timing based on user response patterns).
  - Implement "Style Drift": Shift between Direct, Exploratory, and Gentle tones based on user receptivity.
- [ ] **4.3 Crisis Guardrails**
  - Implement the **Crisis Protocol**: Immutable, hard-coded triggers that bypass the Evolution loop to provide human resources.

## Phase 5: Refined Interfaces (The User Journey)

_Goal: Polish the Telegram and Web experiences for the wellness context._

- [ ] **5.1 Telegram Experience 2.0**
  - Implement rich menus for mood tracking and check-ins.
  - Build "Deep Reflection" modes for longer, structured therapeutic dialogues.
- [ ] **5.3 Transparency Dashboard**
  - Build the "Evolution Report": A summary for the user showing what the agent has learned and how it has changed its own behavior.

## Phase 6: Final Hardening (Safety & Deployment)

_Goal: Ensure the system is secure, immutable in its safety, and ready for self-hosting._

- [ ] **6.1 Immutable Safety Layer**
  - Implement a "Pre-Flight" validator: All self-generated modifications must pass a safety check against the Hard Limits defined in the PRD.
- [ ] **6.2 Deployment Optimization**
  - Optimize the Docker image for low-resource environments (VPS/Home Labs).
  - Implement automated "Privacy Audits" that verify encryption status and local-only routing.
- [ ] **6.3 Final UX Audit**
  - "Hypothesis Testing": Verify the agent's ability to successfully drift from its initial state to better serve a simulated user.
