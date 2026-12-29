# 🧠 TOTS Prompt & Chatbot Problem-Solving Model

*A Train of Thought Synthesis (TOTS) framework combining independent reasoning with the **PARTS** prompt architecture for constraint-bound AI peer review and human-owned revision.*

## Overview

Part of the TOTS ecosystem, this model turns an independent problem-solving attempt into an interactive, rubric-aligned peer-review cycle. Instead of asking a chatbot to solve a problem outright, learners use the **PARTS** framework (Purpose, Audience, Relevance, Tone, Structure) to build clear, constraint-bound prompts that elicit diagnostic hints, edge-case checks, and reasoning feedback—preserving critical thinking, **Fundamentals First, AI Second**, and **human-in-the-loop** ownership of the final solution.

> *Note: For prompts requiring notes, drafts, photos, or rubric files, attach your relevant file (`[attach file here]`) when submitting the prompt to the chatbot.*

## 🎯 Learning Outcomes

By applying this model, learners will be able to:

* Explain in plain language how a Large Language Model (LLM) processes prompts and predicts responses—and why that makes clear constraints and human verification essential.
* Formulate structured prompts using the **PARTS** framework (**P**urpose, **A**udience, **R**elevance, **T**one, **S**tructure) to elicit diagnostic hints rather than ready-made answers.
* Apply core prompt-writing rules—consistency, clarity, separation, avoiding over-engineering, and avoiding ambiguity—to get dependable first drafts.
* Evaluate chatbot-generated logic traces, risk warnings, and alternative perspectives before acting on them (human-in-the-loop).
* Identify hidden flaws—such as faulty assumptions, missed edge cases, resource limits, or unclear steps—within the scope of their available tools and constraints.

---

## 🤖 How an LLM Works (Why PARTS Prompting Matters)

Before writing a prompt, it helps to understand what happens under the hood. Think of a Large Language Model (LLM) like **the world's most advanced predictive text**: it does not "know" facts the way a human does, but predicts the most probable next word based on patterns in your prompt.

```mermaid
graph TD
    %% Styling definitions
    classDef stage fill:#f8fafc,stroke:#64748b,stroke-width:2px,color:#0f172a;
    classDef input fill:#eff6ff,stroke:#3b82f6,stroke-width:2px,color:#1e40af;
    classDef brain fill:#f0fdf4,stroke:#22c55e,stroke-width:2px,color:#15803d;
    classDef process fill:#faf5ff,stroke:#a855f7,stroke-width:2px,color:#6b21a8;
    classDef output fill:#fef2f2,stroke:#ef4444,stroke-width:2px,color:#991b1b;

    %% STAGE 1: Training (The Foundation)
    subgraph S1 ["Phase 1: Reading the Whole Library (Training)"]
        A["📚 Internet, Books & Articles<br>(Massive Text Library)"] -->|Model reads patterns<br>for months| B["🧠 The LLM Brain<br>(Billions of connections & probabilities)"]
        B -.->|Learns what words usually<br>follow each other| B
    end

    %% STAGE 2: User Input
    subgraph S2 ["Phase 2: Your Prompt (Input)"]
        C["👤 You ask a question:<br>'The sky is ____'"]:::input -->|Step 1: Tokenization<br>(Splits text into chunks)| D["🧩 Word Fragments<br>['The', ' sky', ' is']"]:::process
    end

    %% STAGE 3: Under the Hood Processing
    subgraph S3 ["Phase 3: Inside the Brain (Thinking)"]
        D -->|Step 2: Vectors<br>(Converts words into numbers)| E["🔢 Numerical Map<br>(Calculates meaning & context)"]:::process
        E -->|Step 3: Attention Mechanism<br>(Asks 'What matters most here?')| F["🔍 Focuses on 'sky' & 'is'"]:::process
        F -->|Step 4: Guessing Game<br>(Calculates likelihoods)| G["🎲 Word Probability List<br>• blue: 85%<br>• cloudy: 8%<br>• falling: 2%"]:::process
    end

    %% STAGE 4: Output Generation
    subgraph S4 ["Phase 4: The Answer (Output)"]
        G -->|Step 5: Picks best match| H["✍️ Word Selected:<br>'blue'"]:::output
        H -->|Loops back to predict<br>the NEXT word| I["🔄 'The sky is blue.'"]:::output
        I -->|Finished when done| J["✨ Complete Response on Screen"]:::output
    end

    %% Connections across stages
    B -.->|Powers| F

    class A,B stage;
```

1. **Phase 1 — Massive Reading (Training):** The model learns statistical patterns across books, articles, and web text—mapping which words and ideas usually follow one another.
2. **Phase 2 — Chopping It Up (Tokenization):** Your prompt is split into bite-sized chunks called **tokens** (word fragments like `"The"`, `" sky"`, `" is"`).
3. **Phase 3 — Finding Context (Attention & Probability):** Tokens become numbers so the model can focus on what matters most in your request and calculate odds for the next word.
4. **Phase 4 — Next-Word Guessing (Output):** The model picks the best match, adds it to the sentence, and repeats **one word at a time** until the response is complete.

> **Why this connects to TOTS & PARTS:** Because an LLM responds to the *patterns and context you give it* (Phase 2 & 3), vague prompts invite generic or fabricated answers. Framing your prompt with **PARTS** gives the model clear **Attention** targets—and **Human-in-the-Loop** review catches errors before you act on them.

---

## 🔄 Model Workflow

```mermaid
flowchart TD
    A[1. Fundamentals First: Independent Draft or Diagnosis] --> B[2. Frame Prompt with PARTS]
    B --> C[3. Targeted Diagnostic Review]
    C --> D[4. Conceptual Hints & Reasoning Only]
    D --> E[5. Human-in-the-Loop Evaluation & Revision]
    E -->|Re-check against criteria| C
```

| Stage | Focus | Learner Action |
| :--- | :--- | :--- |
| **1. Fundamentals First** | Independent Mastery | Form your own hypothesis, plan, or working draft before consulting the chatbot. |
| **2. PARTS Framing** | Guardrails & Clarity | Define **P**urpose, **A**udience, **R**elevance (context/constraints), **T**one, and **S**tructure so the chatbot stays bounded. |
| **3. Targeted Diagnostics** | Precision | Ask the chatbot to inspect specific dimensions (assumptions, edge cases, clarity, or rubric criteria). |
| **4. Hints & Explanations** | AI-Mediated Feedback | Ask *why* a step might fail or how a change helps—never ask for the direct answer. |
| **5. Human-in-the-Loop** | Critical Ownership | Accept, edit, or reject suggestions based on real-world facts, understand the reasoning, and apply revisions yourself. |

---

## 🧱 The PARTS Framework & Core Rules

Work through **PARTS** in order so each job stays separated and unambiguous:

1. **Purpose** — State the single objective of this review so the chatbot knows what success looks like (and explicitly exclude full rewrites or final answers).
2. **Audience** — Name who the solution or feedback is for and their knowledge level or constraints.
3. **Relevance** — Supply the specific facts, draft attempt, available tools, budget, and boundaries the chatbot needs.
4. **Tone** — Specify how the response should sound (e.g., supportive peer reviewer, concise, direct, non-judgmental).
5. **Structure** — Describe the exact output format (e.g., bulleted diagnostic hints, numbered checklist, table, short explanations).

### Quick Rules Underneath PARTS
* **Consistency:** Keep terms, constraints, and goals the same across your prompt and follow-ups.
* **Clarity:** Prefer concrete, checkable asks over vague verbs ("flag 3 edge cases" rather than "make this better").
* **Separation:** Keep goal (Purpose), facts/constraints (Relevance), and format (Structure) distinct. Label examples as examples.
* **Avoid over-engineering:** Start with Purpose, Audience, and Structure; add Relevance and Tone only where they change the result.
* **Avoid ambiguity:** Bound subjective words ("short," "simple," "safe") and state exclusions explicitly.

---

## 📝 Generic PARTS Sample Prompt Template

Copy, fill in the bracketed placeholders, and attach any relevant notes, photos, drafts, or criteria when querying your chatbot:

> **Purpose:** Act as a peer reviewer for my `[type of problem, e.g., project plan, repair diagnosis, written draft, budget, or decision]`. My goal is to understand and improve my own solution—**do not rewrite my work or give me the completed final answer.**
>
> **Audience:** Write feedback for `[who will use this, e.g., a beginner homeowner / CS102 student / project team]` with `[knowledge level]`.
>
> **Relevance:** Here is my current attempt/plan: `[describe your attempt or attach file here]`. Strictly limit suggestions to `[available tools, budget, rules, or resources]`. Do not change my core goal or required outcome. *(Optional: Evaluate against `[attach rubric or checklist]`.)*
>
> **Tone:** Supportive, objective, and concise peer-reviewer tone.
>
> **Structure:** Return a bulleted list grouped into:
> 1. **Clarity & Structure** (unnecessary steps or repetition)
> 2. **Logic, Assumptions & Edge Cases** (logical gaps, worst-case scenarios, or risks)
> 3. **Accuracy & Alignment** (consistency of facts, constraints, or sequence)
>
> For each item, provide one **diagnostic hint** and one sentence explaining the **reasoning and benefit** so I can apply the fix myself.

---

## 📱 Filled-In Example: Smartphone / PDA Troubleshooting (PARTS Format)

**Scenario:** A user's cell phone or PDA device is draining its battery rapidly and getting warm while sitting idle.

> **Purpose:** Act as a peer reviewer for my smartphone troubleshooting plan so I can catch flaws in my diagnostic sequence before taking action. **Do not give me a complete step-by-step repair guide.**
>
> **Audience:** A non-technical everyday smartphone user who wants to preserve personal data.
>
> **Relevance:** My smartphone loses about 30% battery in two hours while idle and feels warm in my pocket. My current plan is to immediately perform a full factory reset and buy a replacement battery. Strictly limit suggestions to **standard built-in device settings, safe non-invasive checks, and zero-cost software steps** (exclude opening the case, third-party "battery booster" apps, or buying parts).
>
> **Tone:** Clear, calm, and practical—avoid jargon.
>
> **Structure:** Provide a short bulleted list covering:
> 1. **Sequence Risk:** Flag any overly destructive or unnecessary steps in my plan.
> 2. **Missed Edge Cases:** List 3–4 non-hardware causes of idle drain and heat (e.g., stuck background apps, weak signal, GPS/Bluetooth scanning, recent OS update).
> 3. **Diagnostic Hints:** For each item, give a short hint and explain *why* checking it first is safer or more effective so I can test the phone myself.

---

## 🧩 Common General-Purpose Prompt Examples

Quick, reusable starter prompts you can adapt to almost any task:

* **Find Gaps in My Thinking:** *"Purpose: Review my reasoning for `[problem or decision]` and flag unstated assumptions or missing steps. Do not give me the final answer. Audience: Me, as a `[role/level]`. Structure: 3–5 bullet points."*
* **Stress-Test My Plan:** *"Purpose: Act as a skeptical peer reviewer for my plan to achieve `[goal]`. Relevance: `[paste plan and constraints]`. Structure: List the top 3 edge cases or unexpected failures that could break it and explain why."*
* **Check Order of Steps:** *"Purpose: Check my sequence of steps for `[task]` for order, redundancy, or unnecessary risk. Relevance: `[paste steps]`. Tone: Concise. Structure: Numbered list showing only the steps to reconsider and why."*
* **Explain *Why* Instead of Fixing:** *"Purpose: Identify the weakest part of my draft attempt at `[task]` and give me a hint—do not rewrite it. Relevance: `[paste draft]`. Structure: 1 weak spot, 1 hint, 1 sentence explaining the reasoning."*
* **Rubric / Criteria Check:** *"Purpose: Evaluate my `[draft / plan / solution]` against `[criteria or rubric]`. Do not rewrite it. Structure: Table with Criterion, Current Gap, and What to Revise First."*
* **Compare Options Without Choosing:** *"Purpose: Flag any bias or overlooked trade-offs in my comparison of `[Option A]` vs. `[Option B]`. Do not pick one for me. Relevance: `[list criteria and notes]`. Structure: Bullet list."*
* **Simplify Without Losing Meaning:** *"Purpose: Identify unnecessary complexity or repetition in my `[document / workflow / explanation]` without changing my core goal or voice. Structure: Short list of sections to trim and why."*

---

## 💡 Everyday Problem-Solving Prompt Examples

### Everyday Devices & Tech Troubleshooting

* **Slow Phone / Storage Full:**
  > *"Act as a peer reviewer for my plan to free up space on my smartphone. I plan to delete my oldest photos and uninstall apps I haven't opened in a week. Without giving me a step-by-step cleanup guide, point out any hidden storage hogs I might be overlooking (like cached data or large message attachments) and explain why checking those first is safer than deleting personal media."*

* **Unstable Home Wi-Fi:**
  > *"Review my troubleshooting sequence for weak Wi-Fi in one room: I moved the router behind the TV and plan to buy a new router immediately. Do not tell me which router to buy. Instead, flag any physical or placement assumptions I'm making, suggest low-cost tests to verify the cause first, and explain the reasoning behind each check."*

* **Laptop / Computer Overheating:**
  > *"Here is my diagnosis for why my laptop fan runs loudly during video calls: `[describe symptoms and what you tried]`. Limit your feedback to safe, non-invasive software and airflow checks (no opening the case or buying parts). Give me diagnostic hints on what background processes or environmental edge cases I should verify first."*

### Home, Auto & Practical Maintenance

* **Car Warning Light / Misfire Check:**
  > *"Act as a peer reviewer for my initial car troubleshooting notes: `[list symptoms, sounds, or warning lights]`. Do not give me a repair manual. Instead, stress-test my assumption about the likely failed part, list 2–3 simpler or less expensive causes to rule out first, and explain the logic behind testing them in that order."*

* **Home Appliance Not Working Properly:**
  > *"Review my plan to diagnose a `[dishwasher / HVAC / dryer]` that isn't completing its cycle: `[describe your hypothesis and planned checks]`. Strictly limit suggestions to safe, basic homeowner checks (no electrical disassembly). Flag any safety risks or missed basic checks (like filters, breakers, or sensors) and give me hints on what to inspect next."*

### Planning, Budgets & Everyday Decisions

* **Personal or Project Budget Review:**
  > *"Evaluate my draft budget for `[event, trip, or project]`: `[paste items and estimates]`. Do not rewrite the budget for me. Identify any unrealistic assumptions, missing hidden costs, or edge cases (like taxes, buffers, or price fluctuations), and explain how addressing each gap strengthens the plan."*

* **Comparing Two Major Purchases:**
  > *"Here are the pros, cons, and criteria I'm using to choose between `[Option A]` and `[Option B]`: `[paste notes]`. Don't pick one for me. Act as a peer reviewer and point out any confirmation bias, overlooked long-term maintenance costs, or missing comparison criteria I should weigh before deciding."*

* **Emergency or Event Preparedness Checklist:**
  > *"Review my draft checklist for `[community event / road trip / emergency kit]`: `[attach or paste list]`. Do not write a new checklist. Flag any single points of failure, missing backup items, or unclear step ordering, and explain why each gap matters."*

### Communication & Writing Review

* **Important Email or Proposal Draft:**
  > *"Act as a peer reviewer for my draft email/proposal: `[paste draft]`. My goal is `[state audience and desired outcome]`. Do not rewrite it for me. Identify any unclear phrasing, missing context, or unintended tone issues, and give me hints on how to revise it myself so the message stays in my voice."*

* **Study / Learning Plan Check:**
  > *"Review my study plan for learning `[topic or skill]`: `[paste schedule and goals]`. Strictly keep the focus on my available `[X hours/week]` and current tools. Point out any pacing issues, missing practice/testing steps, or unrealistic milestones, and explain the reasoning behind each suggestion."*

---

## 🔗 Related References

* [Sample-AI-Prompts-For-CS.md](Sample-AI-Prompts-For-CS.md) — CS102 C++ code review prompt collection
* [Interactive Prompt Guides.md](Interactive%20Prompt%20Guides.md) — PARTS, SCAMPER, and human-in-the-loop prompt rules
* [Common AI Prompt Examples](https://github.com/devservice-ora/AI/blob/main/Common%20AI%20prompt%20examples.md)
