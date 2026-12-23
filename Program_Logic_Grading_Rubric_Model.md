# AI-Assisted Programming Rubric: The DIFF Evaluation Model

**Model Name:** **The Dual-Instructor Fundamentals-First (DIFF) Evaluation Model**

> **Model Origin:** Developed by **[Dr. Jim D. Pham](https://github.com/devservice-ora/AI/blob/main/My%20Professional%20Portfolio.md)** in early 2026 and used in his programming classes at **Ohlone College**.

**Live Online Class Pilot:**

* **Summer 2026:** CS-102 — Introduction to C++ Programming
* **Fall 2026:** CS-142 & CNET-142 — Introduction to Python Programming
* **Pilot Outcomes:** The pilot programs were successful—students' test scores improved, and students seemed more eager to learn. *(Metrics summary below.)*

> **Quick Jump:** [🧠 Model Alignment](#-model-alignment-tots-place-less-ai-university--the-diff-model) • [🎯 Learning Objective](#-learning-objective) • [📋 100-Point Rubric](#-100-point-rubric--learning-outcomes) • [📦 Submission Checklist](#-submission-checklist) • [🤝 Dual-Instructor Workflow](#-dual-instructor-grading-workflow-ai-instructor--human-instructor) • [💻 Worked Sample](#-worked-sample-overtime-pay-calculator) • [📊 Calibration Example](#-calibration-example-mid-tier--flagged-submission) • [🔄 Cross-Course & CSV](#-cross-course--lms-adaptability) • [📚 References](#-references)

## 🧠 Model Alignment: TOTS, Place-Less AI University & the DIFF Model

Within the **Place-Less AI University** architecture, learning shifts from static knowledge transmission to a **Data-Centered AI University** supported by cognitive scaffolding. Named **The Dual-Instructor Fundamentals-First (DIFF) Evaluation Model**—a nod to both the dual-evaluator structure and the code `diff` between the student's `Original` and `AI-Improved` deliverables—this framework applies **Train of Thought Synthesis (TOTS)** by positioning the AI assistant as an active *MindTool* and technical peer reviewer rather than an answer generator:

* **Fundamentals First (Independent Synthesis):** Students first construct and verify a working baseline (`Lab-Jim_Pham-Original.cpp`) independently.

* **AI Second (Cognitive Scaffolding):** Students engage the AI assistant to critique, refactor, and harden their logic into `Lab-Jim_Pham-AI-Improved.cpp`.

* **Human-in-the-Loop Governance:** Both the learning process and final grading pair automated **AI-Instructor** diagnostics with **Human-Instructor** oversight to verify authentic comprehension.

> **Live Classroom Pilot:** This model underwent live classroom validation in **Summer 2026 CS-102 (Introduction to C++ Programming)** and **Fall 2026 CS-142 and CNET-142 (Introduction to Python Programming)**. The pilot programs were successful; students' test scores improved, and students seemed more eager to learn.

### 📈 Pilot Outcomes Summary *(Template for Institutional Reporting)*

| Metric | Baseline Cohort (Pre-DIFF) | Pilot Cohort (DIFF Model) | Delta / Observation |
| :--- | :---: | :---: | :--- |
| **Courses / Terms** | Prior offerings | Summer 2026 (CS-102), Fall 2026 (CS-142, CNET-142) | Multi-language validation (C++ & Python) |
| **Sample Size ($n$)** | `[Insert n]` | `[Insert n]` | Anonymized roster totals |
| **Avg. Exam / Test Score** | `[Insert %]` | `[Insert %]` | **Improved** (`+[Insert Δ]%` gain) |
| **Student Engagement / Eagerness** | `[Insert baseline]` | `[Insert % positive]` | Students reported higher eagerness to learn |
| **Authenticity Flag Rate** | N/A | `[Insert %]` | Share requiring 2-minute walkthrough |

```mermaid
flowchart LR
    A[Student Baseline<br/>Original] --> B[AI Peer Review<br/>Critique & Audit]
    B --> C[Refined Code<br/>AI-Improved]
    C --> D[AI-Instructor<br/>Provisional Audit]
    D --> E[Human-Instructor<br/>Final Sign-Off]
```

## 🎯 Learning Objective

Guided by the **DIFF / TOTS / Place-Less AI University** learning model, students will independently design, implement, and validate a functional C++ program before engaging an artificial intelligence (AI) assistant as a technical peer reviewer to refine code architecture, defensive programming, and maintainability—demonstrating mastery through a **"Fundamentals First, AI Second"** engineering workflow.

## 📋 100-Point Rubric & Learning Outcomes

| Category | Criterion & Learning Outcome | Max Pts | Full-Credit Standard | 
| :--- | :--- | :---: | :--- | 
| **1. ⚙️ Program Logic & Functional Correctness** *(40 pts)* | **Core Requirements Implementation** | 15 | Translates prompt specifications, business rules, and formulas into working code that executes all required tasks accurately. | 
|  | **Conditional Logic & Flow** | 15 | Control structures (`if`/`else`, loops, `switch`) evaluate accurately with no structural bugs, infinite loops, or logical dead ends. | 
|  | **Boundary & Edge-Case Stability** | 10 | Handles unexpected inputs, critical thresholds, and extreme data limits without crashing or miscalculating. | 
| **2. 🛡️ Defensive Programming & Data Validation** *(20 pts)* | **Input Validation Structures** | 10 | Explicit error-checking mechanisms (e.g., `std::cin` state checks) catch out-of-bounds, illegal data types, or logically impossible inputs before calculation. | 
|  | **Error Handling & Communication** | 10 | Displays clear, actionable error messages and **either** halts cleanly (e.g., `return 1` with `std::cerr`) **or** re-prompts safely on invalid data. Both earn full credit unless a retry loop is explicitly required by the prompt. | 
| **3. 🏗️ Architecture, Formatting & Maintainability** *(20 pts)* | **Elimination of Hardcoded Magic Values** | 10 | Abstracts configurable elements, static rates, and system thresholds into descriptive, scoped constants. | 
|  | **Console Representation & Formatting** | 5 | Clean, consistent terminal output with uniform alignment, fixed decimal precision, and clean line breaks. | 
|  | **Code Styling & Documentation** | 5 | Semantic naming (`camelCase` or `snake_case`), uniform indentation, proper bracket placement, and comments explaining complex logic. | 
| **4. 📦 Final Submission & Analysis** *(20 pts)* | **Original Deliverable** (`Lab-Jim_Pham-Original.cpp`) | 5 | Independent, unoptimized, yet fully functional source code that builds and compiles without syntax errors. | 
|  | **AI-Improved Deliverable** (`Lab-Jim_Pham-AI-Improved.cpp`) | 5 | Refined source code incorporating concrete structural optimizations (e.g., input stream checking, constant abstraction, algorithmic cleanups) that builds cleanly. | 
|  | **Visual Execution Evidence** | 5 | Clear, legible terminal screenshots demonstrating successful, bug-free execution runs for both versions. | 
|  | **Technical Reflection Paragraph** | 5 | Concise 3–5 sentence analytical summary explaining mechanics, logical condition evaluation, and specific improvements adopted from peer/AI review. | 

## 📦 Submission Checklist

Before uploading to the LMS, verify you have included:

* [ ] `Lab-Jim_Pham-Original.cpp` (independent baseline — compiles cleanly)
* [ ] `Lab-Jim_Pham-AI-Improved.cpp` (AI peer-reviewed & refactored — compiles cleanly)
* [ ] Clear terminal screenshots showing successful runs for **both** versions
* [ ] 3–5 sentence **Technical Reflection Paragraph** explaining logic and improvements
* [ ] 4-line **AI Interaction Log** header comment at the top of `Lab-Jim_Pham-AI-Improved.cpp`:

```cpp
/* === AI INTERACTION LOG ===
 * Tool / Model : [e.g., Gemini, ChatGPT, Claude]
 * Prompt Used  : "Review my logic for edge cases and suggest validation without rewriting my file."
 * Adopted Fix  : [What specific improvement you kept and why]
 * Rejected Fix : [What AI suggestion you skipped or modified yourself]
 * ========================== */
```

> **Authenticity Policy:** *The Human-Instructor may request a 2-minute walkthrough of any line in either submitted file; credit for Section 4 depends on explaining your own code.*
>
> See also: [**Programming Assignment Checklist**](https://github.com/devservice-ora/AI/blob/main/AI%20Programming%20Assignment%20Checklist.md) • [**Course Policy: AI Acceptable Use & The Engineering Mindset**](https://github.com/devservice-ora/AI/blob/main/AI%20Acceptable%20Use%20Policy%3A%20Fundamentals%20First.md)

## 🤝 Dual-Instructor Grading Workflow: AI-Instructor & Human-Instructor

Grounded in the **Place-Less AI University** governance structure, evaluation is divided between the **AI-Instructor** (data-centered structural audit and preliminary scoring) and the **Human-Instructor** (**Human-in-the-Loop** validation, contextual judgment, and final credentialing).

| Rubric Area | 🤖 AI-Instructor (First-Pass Audit) | 👨‍🏫 Human-Instructor (Final Authority) | 
| :--- | :--- | :--- | 
| **1. Program Logic & Functional Correctness** *(40 pts)* | Checks control flow, infinite loops, and boundary/edge-case test inputs. | Calibrates partial credit and reviews creative alternative solutions. | 
| **2. Defensive Programming & Data Validation** *(20 pts)* | Scans for `std::cin` / type checks, range guards, and error messages. | Verifies clarity, usability, and prompt-specific validation requirements. | 
| **3. Architecture, Formatting & Maintainability** *(20 pts)* | Flags magic values, checks formatting, naming, comments, and `Original` vs. `AI-Improved` diff. | Evaluates readability, design intent, and code quality. | 
| **4. Final Submission & Analysis** *(20 pts)* | Confirms required files compile and runs the 3 objective authenticity checks below. | Inspects screenshots, grades the reflection, runs any 2-minute walkthroughs, and signs off on the final score. | 

### 🔍 AI-Instructor Authenticity Signals

During first-pass review, the AI-Instructor flags submissions for Human-Instructor attention if any of these three signals trigger:

1. **Style Jump Flag:** Expected progression is beginner idioms in `Original` → refined idioms in `AI-Improved`. Flag if `Original` already contains polished boilerplate (e.g., Doxygen headers, `constexpr` guards) that suggests pre-refactored AI output.
2. **Prompt-to-Diff Match:** Confirm the `AI-Improved` diff aligns with the logged prompt (e.g., flag if the prompt only requested formatting while the entire algorithm changed).
3. **Reflection Alignment:** Confirm the 3–5 sentence reflection references at least one concrete change visible in the `Original` vs. `AI-Improved` code diff.

## 💻 Worked Sample: Overtime Pay Calculator

### 1. Student Deliverable A: `Lab-Jim_Pham-Original.cpp` (Baseline)

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    double hours, rate, total;
    cout << "Enter hours worked: ";
    cin >> hours;
    cout << "Enter hourly rate: ";
    cin >> rate;

    if (hours > 40) {
        total = (40 * rate) + ((hours - 40) * rate * 1.5);
    } else {
        total = hours * rate;
    }

    cout << fixed << setprecision(2);
    cout << "Gross Pay: $" << total << endl;
    return 0;
}
```

### 2. Student Deliverable B: `Lab-Jim_Pham-AI-Improved.cpp` (Refined)

```cpp
/* === AI INTERACTION LOG ===
 * Tool / Model : Gemini
 * Prompt Used  : "Review my overtime logic for edge cases and suggest std::cin validation without rewriting my file."
 * Adopted Fix  : Added range check (0-168), replaced magic numbers with constexpr, removed using namespace std.
 * Rejected Fix : Did not use AI's suggested while-loop retry because a clean return 1 meets spec.
 * ========================== */

#include <iostream>
#include <iomanip>

int main() {
    constexpr double STANDARD_HOURS = 40.0;
    constexpr double OVERTIME_MULTIPLIER = 1.5;

    double hours = 0.0;
    double rate = 0.0;

    // Validate hours input
    std::cout << "Enter hours worked (0 - 168): ";
    if (!(std::cin >> hours) || hours < 0.0 || hours > 168.0) {
        std::cerr << "Error: Please enter a valid number of hours between 0 and 168.\n";
        return 1;
    }

    // Validate hourly rate input
    std::cout << "Enter hourly rate ($): ";
    if (!(std::cin >> rate) || rate < 0.0) {
        std::cerr << "Error: Please enter a non-negative hourly rate.\n";
        return 1;
    }

    // Calculate regular and overtime pay
    double grossPay = 0.0;
    if (hours > STANDARD_HOURS) {
        double overtimeHours = hours - STANDARD_HOURS;
        grossPay = (STANDARD_HOURS * rate) + (overtimeHours * rate * OVERTIME_MULTIPLIER);
    } else {
        grossPay = hours * rate;
    }

    std::cout << std::fixed << std::setprecision(2);
    std::cout << "\n--- Payroll Summary ---\n";
    std::cout << "Hours Worked : " << hours << "\n";
    std::cout << "Hourly Rate  : $" << rate << "\n";
    std::cout << "Gross Pay    : $" << grossPay << "\n";
    return 0;
}
```

### 3. Visual Execution Evidence

* **Screenshot 1 (`Original`):** `hours = 45`, `rate = 20` → `Gross Pay: $950.00`
* **Screenshot 2 (`AI-Improved`):** `hours = 45`, `rate = 20` → formatted Payroll Summary (`$950.00`); `hours = -5` → clean error message and safe exit (`return 1`).

### 4. Technical Reflection Paragraph

> My original program calculates gross pay by using an `if`/`else` branch to check whether `hours` exceeds 40, applying a `1.5` overtime multiplier only to the hours above that threshold. It worked for valid inputs, but during peer/AI review I noticed that entering negative numbers or text broke the calculation silently because there was no `std::cin` validation. In the AI-improved version, I abstracted `STANDARD_HOURS` and `OVERTIME_MULTIPLIER` into `constexpr` constants to remove magic numbers, added explicit stream and range checks with clear error messages, and replaced `using namespace std;` with scoped `std::` prefixes. These changes keep the core payroll logic intact while making the program safer and easier to maintain.

### 5. Dual-Instructor Grading Result

* **AI-Instructor Provisional Score:** **90 / 90** on automated checks (Sections 1–3 + diff check; Section 2 receives full 10/10 for clean exit with `std::cerr`). Authenticity signals: **Pass** (natural style progression, prompt matches diff, reflection references adopted fixes).
* **Human-Instructor Final Review:** Authenticity approved, screenshots verified (5/5), reflection demonstrates clear comprehension (5/5).
* **Final Authorized Score:** **100 / 100**

## 📊 Calibration Example: Mid-Tier & Flagged Submission

To help instructors and TAs calibrate partial credit and authenticity review, below is a typical **76 / 100** submission profile on the same Overtime Pay Calculator assignment:

| Rubric Section | Score | Observed Issue | Grading Rationale |
| :--- | :---: | :--- | :--- |
| **1. Program Logic** *(40 pts)* | **34 / 40** | Core overtime formula works (`15/15`, `15/15`), but `hours = 40` triggers overtime branch due to `>=` instead of `>` (`4/10`). | Minor boundary error does not break typical inputs but loses edge-case credit. |
| **2. Defensive Programming** *(20 pts)* | **12 / 20** | Checks `hours < 0` (`6/10`), prints `"Bad input"` without checking `std::cin` stream state or non-numeric input (`6/10`). | Partial credit for range guard; lacks type-failure protection and actionable error messaging. |
| **3. Architecture & Style** *(20 pts)* | **14 / 20** | `40` and `1.5` remain hardcoded magic numbers (`4/10`), clean decimal formatting (`5/5`), consistent naming/indentation (`5/5`). | Readable output and style, but missed constant abstraction. |
| **4. Submission & Analysis** *(20 pts)* | **16 / 20** | Both files compile (`5/5`, `5/5`), screenshots included (`5/5`), reflection only says *"AI made my code better"* (`1/5`). | Triggers **Authenticity Signal #3 (Reflection Alignment)**—fails to reference a concrete diff change. |

* **AI-Instructor Note:** `Flagged — Reflection Alignment` (generic reflection does not cite specific `Original` vs. `AI-Improved` edits).
* **Human-Instructor Action:** Confirms partial credit (`76 / 100`) and leaves a coaching comment asking the student to revise the reflection next lab—or conducts a brief 2-minute walkthrough if needed.

## 🔄 Cross-Course & LMS Adaptability

### Language-Agnostic Course Tracks

| Assessment Dimension | Track A: Compiled Foundations | Track B: Scripting Foundations | Track C: Data Structures & Complexity |
| :--- | :--- | :--- | :--- |
| **Deliverable Filenames** | `Lab-Name-Original.<ext>`<br>`Lab-Name-AI-Improved.<ext>` | `lab_name_original.<ext>`<br>`lab_name_ai_improved.<ext>` | `Lab-Name-Original.<ext>`<br>`Lab-Name-AI-Improved.<ext>` |
| **Input Validation** *(Sec. 2)* | Stream/type state checks, error output | Exception handling (`try`/`except`, `raise`) | Boundary, null, and empty-structure guards |
| **Constants & Style** *(Sec. 3)* | Typed constants, scoped identifiers, style guide | `UPPER_SNAKE_CASE`, linter/PEP conventions, type hints | Scoped constants, API doc comments, modular headers |
| **Optional Focus Shift** | Core control flow & branching | Clean functions & idiomatic patterns | **Time/Space Complexity (Big-O)** evaluation |

### Canvas-Compatible / Spreadsheet Rubric Matrix

```csv
Criterion,Description,Max Points,Exemplary (100%),Proficient (80%),Developing (60%),Needs Work (0-40%)
Core Requirements Implementation,Executes all fundamental tasks business rules and formulas defined in the prompt.,15,15,12,9,0-6
Conditional Logic & Flow,Control structures evaluate accurately with no structural bugs infinite loops or dead ends.,15,15,12,9,0-6
Boundary & Edge-Case Stability,Handles unexpected inputs critical thresholds and extreme limits without crashing.,10,10,8,6,0-4
Input Validation Structures,Explicit error-checking catches out-of-bounds illegal types or impossible inputs prior to calculation.,10,10,8,6,0-4
Error Handling & Communication,Provides clear actionable error messages and halts or restarts processing gracefully.,10,10,8,6,0-4
Elimination of Hardcoded Magic Values,Abstracts configurable elements static rates and thresholds into descriptive scoped constants.,10,10,8,6,0-4
Console Representation & Formatting,Clean consistent terminal output with uniform alignment fixed decimal precision and line breaks.,5,5,4,3,0-2
Code Styling & Documentation,Semantic naming uniform indentation proper bracket placement and comments for complex logic.,5,5,4,3,0-2
Original Deliverable,Independent unoptimized yet fully functional baseline source file that builds without syntax errors.,5,5,4,3,0-2
AI-Improved Deliverable,Refined source file incorporating concrete structural optimizations that builds cleanly.,5,5,4,3,0-2
Visual Execution Evidence,Clear legible terminal screenshots verifying successful bug-free runs for both versions.,5,5,4,3,0-2
Technical Reflection Paragraph,Concise 3-5 sentence analytical summary of mechanics logical conditions and adopted improvements.,5,5,4,3,0-2
```

## 📚 References

* **Train of Thought Synthesis (TOTS) Learning Model & TOTS Solutions, LLC:** [totsllc.com](https://totsllc.com)
* **Place-Less AI University Learning Model:** [`The_Place_Less_AI_University_Learning_Model.jpeg`](https://github.com/devservice-ora/AI/blob/main/The_Place_Less_AI_University_Learning_Model.jpeg) — *devservice-ora/AI Repository*
* **AI Acceptable Use Policy (Fundamentals First):** [`AI Acceptable Use Policy: Fundamentals First.md`](https://github.com/devservice-ora/AI/blob/main/AI%20Acceptable%20Use%20Policy%3A%20Fundamentals%20First.md) — *devservice-ora/AI Repository*
* **Programming Assignment Checklist:** [`AI Programming Assignment Checklist.md`](https://github.com/devservice-ora/AI/blob/main/AI%20Programming%20Assignment%20Checklist.md) — *devservice-ora/AI Repository*
* **Live Classroom Pilot Courses (Ohlone College):**
  * *Summer 2026:* CS-102 — Introduction to C++ Programming
  * *Fall 2026:* CS-142 & CNET-142 — Introduction to Python Programming
