# The Tiebreaker — AI-Powered Decision Analysis App

**From Concrete to Corporate** | [GitHub](https://github.com/Sgt0daycodes) | [LinkedIn](https://linkedin.com/in/YOURHANDLE)

> *The environment changed. The standard didn't.*

---

## Overview

Built a fully functional AI-powered decision analysis application using Google AI Studio and Gemini. The Tiebreaker takes any decision a user is facing, generates a structured multi-view analysis, and delivers a synthesized AI recommendation — not just information, but a verdict.

This is not a tutorial completion. This is a working application built from a prompt, iterated in real time, and tested against a live decision scenario.

---

## The Problem

Most people stuck on a decision don't need more information — they need structured analysis and a clear recommendation. Generic pros/cons lists exist everywhere. What they don't provide is an AI-synthesized verdict that accounts for all factors simultaneously and tells you which path to take and why.

The Tiebreaker closes that gap.

---

## Build Environment

| | |
|---|---|
| **Platform** | Google AI Studio |
| **Model** | Gemini 2 Flash Preview |
| **Build Method** | Natural language prompt → Gemini app generation |
| **Files Generated** | `src/index.css` · `src/App.js` · `src/components/DecisionInput.js` · `src/components/AnalysisView.js` |
| **Design** | Bento grid layout · Dark mode · Indigo accent |

---

## App Features

**Intelligent Analysis**
Leverages Gemini AI to break down complex decisions into structured insights across multiple analytical frameworks.

**Multiple View Modes**
- **Pros/Cons** — Side-by-side breakdown of major advantages and disadvantages
- **Comparison Matrix** — Structured comparison of options highlighting key differences
- **SWOT Analysis** — Strengths, Weaknesses, Opportunities, and Threats across decision paths

**AI Recommendation**
Synthesized verdict delivered after analysis — not a summary of the pros/cons, but a direct recommendation with reasoning. The app tells you what to do and why.

**Options Input**
Users can add specific options to compare directly — not just a general decision, but a structured head-to-head between defined paths.

---

## Build Process

### Step 1 — Navigate Google AI Studio

Accessed Google AI Studio Playground. Navigated to the Build section to initiate app generation via Gemini.

![Step 1 - Google AI Studio Playground](step1-ai-studio-playground.png)

---

### Step 2 — Prompt Engineering: Define the App

Submitted the following natural language prompt to Gemini:

> *"I want an app called The Tiebreaker that helps me make decisions. I want to provide a decision that I need to make, and I'd love AI's help in showing me different pros and cons. This can be through a pros and cons list, a comparison table, or even a SWOT analysis. I should also be able to generate creative solutions that I might not have thought of on my own."*

The prompt was intentionally constructed to give Gemini multiple output format options rather than locking it into a single view — allowing the model to determine the most useful analytical structure.

![Step 2 - Build Prompt Submitted](step2-build-prompt.png)

---

### Step 3 — App Generation in Real Time

Gemini processed the prompt and began generating the application. Package installation and component files were built automatically. Generation completed in under 75 seconds.

Files created:
- `src/index.css`
- `src/App.js`
- `src/components/DecisionInput.js`
- `src/components/AnalysisView.js`

![Step 3 - App Generating](step3-app-generating.png)

---

### Step 4 — Working App Interface

The Tiebreaker loaded with a complete, functional interface. The app presented:
- A primary decision input field — *"What's weighing on you?"*
- An options comparison section for head-to-head analysis
- A **Break the Tie** action button
- Toggle controls for switching between analysis views

Design: Dark mode bento grid with indigo accents — clean, modern, productivity-focused.

![Step 4 - App Interface](step4-app-interface.png)

---

### Step 5 — Live Decision Test: Pros/Cons Analysis

Tested the app against a real business decision:

> *"Should I offer my software for free with paid features, or charge a flat $20/month premium plan?"*

The app generated a structured Pros/Cons analysis with major pros and cons clearly separated. Analysis was specific to the decision — not generic output.

**Sample output:**
- *Freemium lowers the barrier to entry, allowing for faster user acquisition and brand awareness*
- *A $20 flat fee creates a high barrier to entry that may deter users who are not yet sure of the value*

![Step 5 - Pros/Cons Analysis Output](step5-pros-cons-output.png)

---

### Step 6 — AI Recommendation Verdict

After generating the full analysis, The Tiebreaker delivered a synthesized AI recommendation:

> *"Choose Freemium if your product relies on network effects or virality to grow; choose the $20 flat rate if you have high marginal costs per user and want to focus on a high-quality, sustainable customer base from day one."*

This is the core differentiator — the app doesn't just present information, it makes a call. The recommendation accounts for all analyzed factors simultaneously and delivers a decision-ready verdict with conditional reasoning.

![Step 6 - AI Recommendation](step6-ai-recommendation.png)

---

## Key Technical Decisions

| Decision | Rationale |
|---|---|
| Multiple analysis views (Pros/Cons, Comparison, SWOT) | Different decisions benefit from different frameworks — flexibility increases utility |
| Natural language prompt over template | Allows Gemini to determine optimal output structure based on decision context |
| AI Recommendation as final output | Moves the app from information tool to decision tool — closes the gap between analysis and action |
| Options input field | Enables structured head-to-head comparison, not just general decision analysis |

---

## Skills Demonstrated

`Google AI Studio` `Gemini API` `AI App Development` `Prompt Engineering` `Natural Language Interface Design` `Decision Analysis Frameworks` `Pros/Cons Analysis` `SWOT Analysis` `Rapid Prototyping` `React Components`

---

## Part of the Google AI Professional Certificate Portfolio

This project was built as part of the Google AI Professional Certificate program, demonstrating applied AI development using Google's Gemini model and AI Studio platform.

---

*From Concrete to Corporate — "The environment changed. The standard didn't."*
*[github.com/Sgt0daycodes](https://github.com/Sgt0daycodes)*
