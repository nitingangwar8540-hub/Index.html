# 🚀 ESCAPE THE GRID — Build Process Documentation

## 🧠 Overview

**ESCAPE THE GRID** is a cinematic 2D side-scrolling browser game built during Prompt-a-thon 2026.
It transforms a simple Mario-style template into a **story-driven, meta-browser experience** using AI-assisted development.

This project was built using a combination of:

* **Claude (Opus 4.6)** → Core implementation & code generation
* **ChatGPT** → System design, mechanics, narrative, debugging strategy
* **Gemini** → Refinement ideas, validation, and alternative approaches

---

# 🧩 STEP-BY-STEP BUILD PROCESS

---

## 🟢 Step 1: Understanding the Base Template

We started with a provided HTML canvas-based game containing:

* Player movement (jump + left/right)
* Gravity physics
* Particle effects
* Cloud system
* Continuous side-scrolling illusion

Goal:
👉 **Do NOT rebuild — extend this system**

---

## 🧠 Step 2: Designing the Core Concept (ChatGPT)

We defined the core idea:

> A player trapped in a simulation becomes self-aware and escapes.

Key pillars:

* 🎮 Continuous side-scrolling (required constraint)
* 🧠 Story-driven progression
* 🌐 Meta-browser mechanics (dark mode, resize)
* ⚡ Advanced systems (rewind, audio-reactive world)

---

## 🧱 Step 3: System Architecture Planning (ChatGPT)

We broke the game into modular systems:

* PhaseManager
* GameStateManager
* ObstacleManager
* CoinManager
* AudioManager
* TimeRewindSystem
* NarrativeManager
* HintSystem

👉 This step ensured **Claude could build cleanly without confusion**

---

## ⚙️ Step 4: Initial Code Generation (Claude)

Using a structured prompt, Claude:

* Extended the base HTML
* Added new systems
* Integrated logic into existing game loop
* Maintained performance (60fps target)

Key additions:

* Obstacles + collisions
* Score system
* Coins
* Phase transitions

---

## 🎮 Step 5: Feature Expansion (Claude + ChatGPT)

We incrementally added advanced mechanics:

### ⏱️ Time Rewind System

* Circular buffer storing last 300 frames
* Reverse playback using `Z` key
* Ghost trail effect

### 🎵 Audio-Reactive Environment

* Web Audio API
* Bass-driven animations (ground, clouds)

### 🌙 Dark Mode Mechanic

* Detect system theme
* Change entire game visibility + logic

### 🖥️ Browser Resize Mechanic

* Window resize directly affects gameplay
* Firewall obstacle scales dynamically

---

## 🎭 Step 6: Narrative Integration (ChatGPT)

We structured the story into **4 phases**:

| Phase | Theme            | Mechanic             |
| ----- | ---------------- | -------------------- |
| 1     | Awakening        | Audio-reactive world |
| 2     | Breaking Rules   | Time rewind          |
| 3     | Perception Shift | Dark mode            |
| 4     | Control          | Browser resize       |

Each phase:

* Introduces ONE mechanic
* Matches emotional tone
* Builds toward escape

---

## ⚠️ Step 7: Fixing “Feature Dump” Problem (ChatGPT)

Initial issue:
👉 Game had features, but no story flow

Solution:

* Introduced **Cinematic Interrupts**

  * slow motion
  * freeze frames
  * zoom effects
* Forced player attention during key moments

---

## 🎨 Step 8: UI/UX Refinement (Claude + ChatGPT)

We improved immersion:

* Typewriter text system
* Smooth transitions (color lerp)
* Screen effects:

  * glitch
  * shake
  * distortion

Rule followed:

> Visual → Audio → Text → Mechanic

---

## 🧬 Step 9: Obstacle Redesign (ChatGPT + Claude)

Replaced basic shapes with:

* ❌ triangles/squares
* ✅ **System Error Entities**

Examples:

* Error blocks (`ERR_404`)
* Glitch beams (stack overflow)
* Seeker virus (AI enemy)
* Popup error windows

👉 This aligned gameplay with story

---

## 🧪 Step 10: Testing & Iteration (Claude + Gemini)

We refined:

* Performance issues (memory limits)
* Rewind optimization (no particle storage)
* Collision bugs
* UI scaling (mobile support)

Gemini helped:

* Suggest alternative UI improvements
* Validate logic clarity
* Improve readability

---

## 🎬 Step 11: Final Sequence + IEEE Integration

We added a cinematic ending:

* Slow motion
* Screen crack animation
* Terminal-style narrative

Final message:

> “For 80 years… Engineers didn’t escape systems. They built them.”

Integrated theme:
👉 **IEEE Computer Society — 80 Years of Computing Innovation**

---

## 🏁 Step 12: Final Polish

* Screen shake on impact
* Particle bursts
* Glow effects
* Smooth transitions
* Hint system for usability

---

# 🏆 FINAL RESULT

We transformed:

> A simple platformer

Into:

> A cinematic, interactive experience combining
> gameplay + narrative + system-level interaction

---

# 🧠 KEY LEARNINGS

* AI works best with **structured prompts**
* Build in **layers (systems → features → polish)**
* Story must be **felt, not just shown**
* UX is as important as mechanics

---

# 🚀 TECH STACK

* HTML5 Canvas
* Vanilla JavaScript
* Web Audio API
* Browser APIs (resize, dark mode detection)

---

# 🎯 CONCLUSION

This project demonstrates how AI tools can be used not just for coding,
but for **designing experiences**.

We didn’t just build a game.

👉 We built a **system… that the player escapes from.**

---
