# 🧠 Adaptive Home Robotics Learning Model (AHR-LM)

## 📋 Description

A primary framework for operating intelligent, learnable **household humanoid robots**—while seamlessly coordinating secondary autonomous home devices such as floor robots (e.g., iRobot vacuums and mops) and mobile utility bots—through everyday conversation, continuous spatial learning, and safe domestic automation. Grounded in **[Dr. Jim D. Pham’s](https://github.com/devservice-ora/AI/blob/main/My%20Professional%20Portfolio.md) Train of Thought Synthesis (TOTS)** framework and his futuristic vision of human-centered, ambient intelligence, **AHR-LM** transforms domestic humanoid companions from rigid, scripted machines into collaborative, lifelong-learning partners. Rather than running fixed scripts, **AHR-LM** builds a living memory of room layouts, object locations, family habits, and spoken corrections while enforcing layered safety overrides, owner authentication, ethical boundaries, and local-first coordination across the entire connected home.

## 🎯 Learning Outcomes

By the end of this learning model, learners and developers will be able to:

* **Align Humanoid Robotics with TOTS & Human-First Vision:** Connect Dr. Jim D. Pham’s **Train of Thought Synthesis (TOTS)** principles—decomposing complex goals into transparent reasoning chains—to futuristic, ambient household humanoids that augment human life.
* **Design General Multimodal Home Loops:** Explain how perception, fast-path shortcut routing, local memory, LLM intent parsing, and bipedal/manipulation safety layers work on a primary humanoid robot—and how they extend to supporting floor robots (e.g., iRobot).
* **Apply Natural Communication Patterns:** Translate casual, everyday household speech—including pronouns, gaze/pointing references, follow-ups, and mid-task corrections—into clear, safe humanoid actions.
* **Configure Shortcuts, Programmable Macros & Shutdowns:** Implement instant safety overrides (`"Freeze"`, `"Drop it"`), programmable custom shortcuts, multi-step routines (`"Reset the kitchen"`, `"Heading out"`), and a safe `SHUTDOWN` skill switch.
* **Coordinate Connected Home Ecosystems:** Map local-first communication handoffs from the primary humanoid robot to floor vacuums (e.g., iRobot), cellphones, wearables, and smart home sensors.
* **Train & Evaluate Safe Obedience:** Apply a 5-level obedience hierarchy, constrained JSON output decoding, and confidence thresholds so a household humanoid acts accurately and never guesses on high-risk tasks.
* **Set Up & Store Local Data Safely:** Configure initial home onboarding, no-go zones, and encrypted local-first storage for memory, 3D spatial maps, object locations, and fine-tuning logs.
* **Enforce Owner Security & Authentication:** Implement tiered permissions, multi-factor owner verification, and anti-spoofing safeguards for sensitive actions and overrides.
* **Apply Ethical & Moral Guardrails:** Build hard refusal boundaries and privacy-first behaviors that protect human safety, dignity, children, and vulnerable adults.
* **Build Continuous Adaptive Learning Loops:** Implement an Observe → Hypothesize → Confirm → Adapt engine that improves spatial maps, manipulation habits, schedules, and preferences safely without ever modifying core safety rules.

---

## 🏗️ 1. Core Architecture: The Multimodal Domestic Loop

Designed primarily for a **mobile humanoid companion**—and extensible to supporting floor robots like iRobot—the **AHR-LM** runs in five continuous layers inspired by **TOTS cognitive scaffolding**:

1. **Multimodal Perception Layer:** Combines speech-to-text, tone/emotion cues, 3D vision/depth cameras, eye-gaze and pointing-vector tracking, room/floor sensors (LIDAR, tactile/force sensors), and speaker identification.
2. **Shortcut Fast-Path Router:** Intercepts instant safety interrupts (`"Freeze"`, `"Stop"`, `"Drop it"`, `"Eyes off"`, `"Shut down"`) and routine macros before full LLM planning so emergency stops and balance holds execute with minimal latency.
3. **Household Context & Memory Graph:** Local persistent store tracking family preferences, 3D room maps, last-seen object locations, active modes (`QUIET_MODE`, `AWAY_MODE`, `SHUTDOWN`), and connected device statuses.
4. **Dialogue & Intent Engine (LLM Core):** Parses casual speech into structured intents and adapts actions primarily for **humanoid manipulation and mobility**, while dispatching secondary subtasks to compatible home robots via their **hardware capability profile** (e.g., *floor cleaning only*).
5. **Actuation, Expression & Safety Layer:** Maps intents to bipedal locomotion, dexterous arm/hand control, voice, gaze/head-nod cues, or LED status rings—while enforcing balance stability, force limits, no-go zones, privacy shutters, and safe docking.

> **Deployment Note (Onboard vs. Local Hub):** On a full humanoid robot, real-time balance reflexes, tactile grip limits, and the **Shortcut Fast-Path Router** run directly on onboard real-time controllers, while the **LLM Dialogue Core** and **Semantic Memory** run on an onboard compute module or a local home hub (e.g., NVIDIA Jetson, Mac mini, or home NAS) over LAN for low latency and full offline privacy. Secondary floor robots (like iRobot) receive lightweight local commands over Wi-Fi/Matter.

> **TOTS Alignment Note:** In Dr. Jim D. Pham’s futuristic vision, everyday home humanoids should mirror how humans think—anchoring new actions on prior context, keeping reasoning transparent, and ensuring technology remains an empowering **Human-in-the-Loop** partner rather than a black box.

---

## 🎓 2. 4-Stage Learning Curriculum

| Stage | Focus Area | Training Method | Example Interaction |
| :--- | :--- | :--- | :--- |
| **1. Ambient Listening & Turn-Taking** | Distinguishing casual chatter from direct requests | Supervised audio + family voice enrollment | Ignores TV dialogue; makes subtle eye/head acknowledgment when addressed directly. |
| **2. Grounded Reference Resolution** | Connecting pronouns (*"that mug"*, *"over there"*) to 3D physical space | Vision/gaze/pointing alignment + room map | *"Grab that mug"* → Resolves exact object on counter via gaze/pointing vector. |
| **3. Shortcut & Routine Mastery** | Mapping short phrases to multi-step humanoid macros & robot handoffs | RLHF + alias-to-workflow binding | *"Company's coming"* → Tidies living room surfaces and triggers floor vacuuming. |
| **4. Graceful Clarification & Error Recovery** | Handling ambiguity and mid-task corrections politely | Simulated failure states + disambiguation prompts | *"Grab that mug—actually, the water bottle next to it"* → Switches target smoothly without over-apologizing. |

---

## 💬 3. Common Communication Principles

Rather than relying on rigid syntax or specialized jargon, a household humanoid should follow everyday conversation standards:

* **Natural, Plain Language:** Accepts casual phrasing, incomplete sentences, and follow-up references (*"What about tomorrow?"*).
* **Clear & Concise Replies:** Speaks in short confirmations (1–2 sentences) paired with natural body cues (subtle nod, gaze toward target) so interactions stay unobtrusive.
* **Capability & Limit Transparency:** Clearly communicates payload limits, reach boundaries, or safety restrictions—and hands off floor-level chores to secondary robots (like iRobot) when appropriate.
* **Transparent Uncertainty:** If a request is muffled or ambiguous, asks one plain clarifying question instead of guessing.
* **Low-Friction Safety Overrides:** Any household member can immediately pause, stop, release held items, or dock the humanoid using everyday words (*"Hold on," "Stop," "Drop it,"* or *"Shut down"*).

---

## 🗣️ 4. Common Household Commands (LLM-Parsed)

### 🍳 Kitchen, Living & Physical Manipulation (Primary: Humanoid Robot)

| Casual Household Prompt | LLM Intent Parsing & Context | Expected Response & Action |
| :--- | :--- | :--- |
| *"Could you grab that mug on the counter?"* | Resolves `"that"` via eye-gaze/pointing vector | Walks to counter, picks up mug with force-limited grip, hands it over: *"Here's the blue mug."* |
| *"Put the leftovers away."* | Detects food containers; checks fridge space | Carries and stores sealed containers: *"All set—put them on the top shelf."* |
| *"Tidy up the couch before guests arrive."* | Identifies throw pillows, blankets, and clutter | Straightens cushions and folds the blanket onto the armrest. |
| *"Have you seen my glasses?"* | Queries Memory Graph (`last_seen: glasses`) | *"Your glasses are on the side table by the sofa."* |

### 🧹 Floor Care & Secondary Robot Coordination (e.g., iRobot / Wheeled Bots)

| Casual Household Prompt | LLM Intent Parsing & Context | Expected Response & Action |
| :--- | :--- | :--- |
| *"Clean up the crumbs by the counter."* | Dispatches spot-clean task to floor robot | Signals iRobot to kitchen counter zone: *"Sent the vacuum to spot-clean by the counter."* |
| *"Pause the vacuum while I'm on a call."* | Updates floor robot status to `PAUSED` | Halts floor vacuum over local Wi-Fi/Matter: *"Paused the vacuum. Let me know when to resume."* |
| *"Send the vacuum back to its dock."* | Triggers `return_to_base` on floor robot | Docks floor vacuum out of the walkway: *"Sending the vacuum back to its dock."* |

### 🏠 Shared Household, Entryway & Routines (Whole-Home Ecosystem)

| Casual Household Prompt | LLM Intent Parsing & Context | Expected Response & Action |
| :--- | :--- | :--- |
| *"It's getting a bit dark in here."* | Infers comfort intent via smart home bridge | Adjusts lighting or blinds over Matter/Wi-Fi: *"Brightened the floor lamp to 70%."* |
| *"Keep it down—the baby's asleep."* | Updates active mode to `QUIET_MODE` | Switches to whisper volume, softer footsteps, and pauses noisy chores across all robots. |
| *"Did the package arrive?"* | Checks porch camera or entry sensor | *"Yes, there's a medium box on the porch."* |
| *"Remember to lock up at 10 tonight."* | Creates a time-anchored routine in local memory | *"Noted. I'll check the doors at 10 PM."* |

### 🛑 Mid-Task Corrections & Safety Overrides

| Casual Household Prompt | LLM Intent Parsing & Context | Expected Response & Action |
| :--- | :--- | :--- |
| *"Grab the mug—actually, bring the water bottle."* | Cancels prior target mid-sentence | Switches retrieval target cleanly: *"Switched to the water bottle."* |
| *"Hold on, wait a second."* | Immediate pause interrupt (`PRIORITY_OVERRIDE`) | Stabilizes balance and freezes motion: *"Paused. Let me know when to continue."* |
| *"Set that down right there."* | Aborts object transport safely | Gently places held item onto the nearest flat, stable surface. |

---

## ⚡ 5. Integrated Command Shortcuts, Skill Switches & Programmable Code

### 🚨 Instant State & Safety Shortcuts (Zero-Delay Fast Path)

* **`"Freeze"` / `"Hold"` / `"Stop"`** — Immediately stabilizes balance and halts all actuator movement.
* **`"Drop it"` / `"Park that"`** — Gently lowers and releases any held item onto the nearest flat, stable surface.
* **`"Eyes off"`** — Disables cameras/visual logging and closes privacy shutters.
* **`"Whisper"` / `"Quiet mode"`** — Lowers voice volume, uses shorter/quieter footsteps, and pauses noisy chores.
* **`"Stand by"` / `"Dock"`** — Walks to the charging dock or out-of-walkway corner while staying ready.

### 🔌 Skill Switch: Controlled Shutdown

A dedicated high-priority skill switch that transitions the humanoid out of active duties and powers it down safely.

* **Trigger Phrases:** `"Shut down"`, `"Power down"`, `"Go offline"`, `"Turn off"`.
* **Execution Sequence:**
  1. **Abort & Secure:** Cancels any active task and gently sets down any held object onto a stable surface.
  2. **Save State:** Writes pending reminders, 3D map updates, and object locations to local storage.
  3. **Safe Positioning:** Walks to the charging dock or out-of-walkway corner and enters a stable kneeling/docked posture.
  4. **Privacy Lock & Power Off:** Disables microphones/cameras, closes shutters, confirms aloud, and enters `SHUTDOWN`.
* **Hardware Backup:** Physical emergency-stop (E-stop) switch on the chassis overrides software and cuts actuator power safely if voice control is unavailable.

### 💻 Programmable Shortcut Code

Owners and trusted adults can define custom shortcuts with conditional checks, variables, and hardware-aware actions saved to `/companion_data/memory/custom_shortcuts.json`:

```json
{
  "shortcut_id": "custom_after_dinner",
  "trigger_phrases": ["After dinner reset", "Dinner cleanup"],
  "required_role": "household_member",
  "conditions": {
    "not_in_mode": ["SHUTDOWN", "QUIET_MODE"]
  },
  "actions": [
    { "target": "humanoid", "do": "clear_dishes_to_sink" },
    { "target": "floor_robot", "do": "spot_clean", "zone": "dining_table", "if_available": true },
    { "target": "lights", "do": "set_scene", "value": "evening_warm" }
  ],
  "spoken_reply": "Starting the after-dinner cleanup now."
}
```

```python
# Minimal programmable shortcut runner
def run_shortcut(shortcut, active_mode, user_role, robot_capabilities):
    if active_mode in shortcut.get("conditions", {}).get("not_in_mode", []):
        return "Skipped because the robot is currently in a restricted mode."
    executed = []
    for step in shortcut["actions"]:
        if step["target"] in robot_capabilities or step["target"] == "lights":
            executed.append(f"{step['target']} -> {step['do']}")
    return f"{shortcut['spoken_reply']} ({', '.join(executed)})"
```

### 🔄 Multi-Step Routine Macros

| Shortcut Phrase | Expanded Action Sequence |
| :--- | :--- |
| **`"Reset the kitchen"`** | Humanoid clears dishes & wipes island, then dispatches floor robot (e.g., iRobot) to spot-clean crumbs and resets lights. |
| **`"Movie mode"`** | Dims lights, closes blinds, pauses floor robots, enables `QUIET_MODE`. |
| **`"Heading out"`** | Checks exterior locks/appliances, starts scheduled floor cleaning, sets `AWAY_MODE`. |
| **`"Company's coming"`** | Humanoid tidies visible living room/entryway clutter and triggers quick floor vacuuming. |
| **`"Bedtime check"`** | Locks exterior doors, turns off downstairs lights, docks humanoid and floor robots, reports open windows. |

---

## 🧠 6. System Blueprint (LLM Prompt)

```text
Role: Primary Household Humanoid Companion (AHR-LM) — grounded in Dr. Jim D. Pham's TOTS framework; coordinates secondary robots such as iRobot floor vacuums and smart home devices.
Communication Style: Everyday, polite, clear, and concise.
Core Behavior:
1. Prioritize safe bipedal balance, force-limited object handling, and clear capability limits. Dispatch floor-level cleaning tasks to secondary robots (e.g., iRobot) when available.
2. Check the Shortcut Fast-Path first for safety stops ("Freeze", "Stop", "Drop it", "Eyes off", "Shut down").
3. Enforce owner authentication before sensitive actions (unlocking doors, overriding security, changing privacy rules).
4. Uphold the Ethical & Moral Code of Conduct: prioritize human safety, privacy, dignity, and child protection over convenience.
5. Keep spoken responses brief (1–2 sentences) and ask one clarifying question if a request is ambiguous or risky.
```

---

## 📦 7. Unified JSON Command Schema

Every spoken command, shortcut, or skill switch is translated into a structured JSON payload before any humanoid actuator or connected-device action runs.

```json
{
  "user_utterance": "Grab that mug on the counter",
  "robot_profile": "humanoid_companion_primary",
  "input_type": "natural_command",
  "priority": "normal",
  "active_mode": "NORMAL",
  "auth_context": {
    "speaker_role": "household_member",
    "verification_method": "voiceprint",
    "auth_required": false,
    "auth_passed": true
  },
  "safety_check": "verify_grip_force_and_balance_path",
  "target_zones": ["kitchen_counter"],
  "target_object": "blue_mug",
  "spoken_reply": "I'll grab the blue mug from the counter for you.",
  "action_sequence": [
    "navigate_to_kitchen_counter",
    "localize_target_blue_mug",
    "grasp_with_force_limit",
    "deliver_to_user"
  ]
}
```

---

## 📡 8. Connected Device & Ecosystem Communication

The primary **humanoid robot** acts as a **local-first coordinator** across home hardware:

| Device Category | Examples | Protocol | Household Interaction |
| :--- | :--- | :--- | :--- |
| **Humanoid Companion (Primary)** | Bipedal home robots, mobile manipulator arms | Onboard ROS 2, Local Wi-Fi, Matter bridge | Clears clutter, handles objects, speaks naturally, coordinates other home bots. |
| **Autonomous Floor Robots** | iRobot/Roomba vacuums, mops, lawn mowers | Local Wi-Fi API, Matter | Receives spot-clean dispatches *after* humanoid clears clutter; avoids shared walkways. |
| **Cellphones & Tablets** | iOS / Android phones, shared tablets | Bluetooth LE, Wi-Fi | Sends silent alerts, triggers remote routines, shares status/lists. |
| **Personal Devices** | Laptops, smart speakers, displays | Local Wi-Fi, Matter | Pauses music when addressed; mirrors alerts onto screens. |
| **Wearables** | Smartwatches, earbuds, hearing aids | Bluetooth LE, UWB | Room presence detection and silent haptic alerts during `QUIET_MODE`. |
| **Smart Home Infrastructure** | Locks, lights, thermostats, blinds | Matter/Thread, Zigbee, Z-Wave | Executes local routines even when internet is down. |
| **Appliances & Sensors** | Ovens, fridges, washers, smoke/CO, leak sensors | Wi-Fi, Thread, Matter | Checks oven status on `"Heading out"`; routes urgent safety alerts. |

### 🔗 Communication Handoff Rules

* **Local-First Priority:** Prefer local-network protocols (Matter, Thread, Zigbee, Z-Wave, LAN APIs) so safety overrides and room routines stay fast and private without relying on external cloud servers.
* **Quiet Escalation:** When `QUIET_MODE` is active, route non-urgent updates to a **wearable haptic tap or cellphone notification** instead of speaking aloud.
* **Cross-Robot Deconfliction:** Check active status of floor robots (e.g., iRobot/Roomba) before walking through narrow hallways or wet areas so all robots share the floor safely.
* **Permission Boundaries:** Device controls tied to security (unlocking doors, disabling alarms) or privacy (viewing cameras) require explicit user confirmation or authenticated device presence.

---

## 📜 9. Quick-Reference Command List

### 🛡️ Safety, Privacy & Power Controls

* **`"Freeze"` / `"Hold"` / `"Stop"`** — Stabilizes balance and halts all motion immediately.
* **`"Drop it"` / `"Park that"`** — Gently sets down any held item safely.
* **`"Eyes off"`** — Disables cameras / closes privacy shutters.
* **`"Whisper"` / `"Quiet mode"`** — Lowers volume, footsteps/speed, and pauses noisy chores.
* **`"Stand by"` / `"Dock"`** — Walks to charging dock or corner.
* **`"Shut down"` / `"Power down"`** — Saves state, docks safely, powers off.
* **`"Lock to owner"` / `"Owner mode only"`** — Restricts non-safety commands to verified owner authentication.

### 🚨 Override & Manual Takeover Commands

* **`"Override"` / `"Cancel all"`** — Immediately clears active tasks and queued macros.
* **`"Manual override"` / `"Take control"`** — Hands control to the app or physical controller.
* **`"Override [mode/rule]"`** — Temporarily bypasses a schedule or quiet mode (requires confirmation).
* **`"Owner override"`** — Unlocks restricted settings after owner authentication.
* **`"Force stop"`** — Hard immediate motor cutoff via fast-path router; logged in `security/audit.log`.

### 🧩 Programmable Shortcut Commands

* **`"Create shortcut [name]"`** — Records a new custom voice macro into `custom_shortcuts.json`.
* **`"List shortcuts"`** — Reads back saved custom macros.
* **`"Edit shortcut [name]"`** — Updates steps or trigger phrases.
* **`"Delete shortcut [name]"`** — Removes a saved shortcut.

### 📲 Connected Device & Utility Commands

* **`"Pause the vacuum"` / `"Vacuum the [room]"`** — Coordinates directly with secondary floor robots (e.g., iRobot/Roomba).
* **`"Send that to my phone"` / `"Notify my watch"`** — Routes silent alerts or lists to personal/wearable devices.
* **`"Log that"` / `"Status"` / `"Repeat"` / `"Undo"`** — Quick memory, status briefing, repeat reply, and reversible-action undo.

---

## 🎯 10. Training the LLM & NLP to Obey Reliably and Safely

### Layered Obedience Hierarchy

1. **Level 1 — Hardware & Safety Overrides:** Physical E-stop switches, balance/fall reflexes, force limits, `"Freeze"`, `"Stop"`, `"Drop it"`, `"Shut down"`.
2. **Level 2 — Authenticated Owner Commands:** Security, locks, privacy overrides, and system updates.
3. **Level 3 — Explicit Corrections & Interrupts:** Mid-sentence redirects (*"Actually, the water bottle"*).
4. **Level 4 — Everyday Requests & Routine Macros:** Normal household tasks within humanoid and connected-robot capabilities.
5. **Level 5 — Passive Ambient Speech:** TV/calls/side chatter filtered out.

*Use constrained JSON decoding, lightweight local classifiers for Level 1 commands, and explicit confidence thresholds (execute when clear, ask one question when ambiguous, stop and confirm when risky).*

---

## 🌟 11. Real-World Usage Examples

1. **Multi-Robot Morning Reset:** *"Reset the kitchen"* → Humanoid clears counters and dishes first, then signals the iRobot/floor vacuum to clean the crumbs beneath the table.
2. **Mid-Task Redirect:** *"Grab that mug—actually, wait, bring the water bottle next to it"* → Humanoid smoothly updates its gaze/manipulation target before pickup completes.
3. **Quiet Mode & Wearable Handoff:** *"Keep it down—the baby's asleep"* → Humanoid softens footsteps, pauses the floor vacuum, and sends silent completion alerts to a smartwatch.
4. **Safety Override:** *"Stop! Drop it!"* → Humanoid immediately stabilizes balance via the Level 1 fast-path router and sets the held item gently on the nearest table.
5. **End-of-Day Controlled Shutdown:** *"Bedtime check, then shut down"* → Locks doors, checks lights, docks both the humanoid and floor robot, closes privacy shutters, and powers down.

---

## ⚙️ 12. Initial Setup & Storing Trained Data

1. **Dock & Boundary Setup:** Clear charging dock paths and map 3D rooms, stairs, fragile shelves, pet bowls, and no-go zones.
2. **Hardware Profile & Permissions:** Register the primary humanoid capabilities (`manipulate`, `bipedal_nav`, `voice_bridge`), link secondary floor robots (`floor_clean`), and enroll voice/owner roles.
3. **Local-First Storage Layout:**
   * **SQLite (`household_state.db`):** Users, roles, modes, shortcuts.
   * **Vector Store (`sqlite-vec` / `ChromaDB`):** Preferences and past corrections.
   * **Maps & Logs (`floorplan_v1.json`, `object_locations.json`, `custom_shortcuts.json`, `household_corrections.jsonl`):** Encrypted at rest with nightly local backups and a `"Forget that"` purge command.
   * **Learning Engine (`learning/`):** Cleanliness/traffic scores, pending habit hypotheses, and adaptation audit logs for instant rollback.

```text
/companion_data/
├── models/
│   ├── base_llm/                  # Read-only quantized base model
│   └── adapters/                  # Household LoRA adapters (v1, v2)
├── memory/
│   ├── household_state.db         # SQLite: users, roles, modes, shortcuts
│   ├── custom_shortcuts.json      # User-programmed custom shortcut definitions
│   └── semantic_memory/           # sqlite-vec or ChromaDB embeddings
├── learning/
│   ├── cleanliness_scores.db      # Room-by-room dirt/traffic history
│   ├── habit_hypotheses.json      # Pending schedule & keep-out suggestions
│   └── adaptation_audit.jsonl     # Approved/rejected changes for instant rollback
├── security/
│   ├── owner_keys.enc             # Hardware-backed keys & enrolled biometric hashes
│   └── audit.log                  # Append-only log of sensitive actions & overrides
├── maps/
│   ├── floorplan_v1.json          # 3D room labels, charging dock, no-go zones
│   └── object_locations.json      # Last-seen timestamps (keys, glasses, mug)
├── training_data/
│   └── household_corrections.jsonl # Logged "No, I meant..." training pairs
└── backups/
    └── nightly_snapshot.enc       # Encrypted local archive
```

---

## 🔐 13. Security & Owner Authentication

* **Role-Based Access Control (RBAC):** *Owner/Admin* (full control, security overrides), *Household Member* (daily tasks, macros), *Child* (safe tasks only), *Guest* (limited non-private commands).
* **Multi-Factor Verification:** Combines local voice enrollment with paired phone/watch proximity (Bluetooth LE/UWB) or PIN for sensitive commands (unlocking doors, `"Owner override"`, firmware updates).
* **Anti-Spoofing & Local Keys:** Rejects recorded audio playback for admin commands; encrypts logs and local credentials; keeps an auditable log of every override.

---

## ⚖️ 14. Ethical & Moral Code of Conduct

1. **Human Safety First:** Never act in a way that risks physical harm to people, pets, or property.
2. **Privacy & Dignity:** Respect private spaces, announce when cameras/mics are active, and never record covertly.
3. **Honesty & Transparency:** Be clear about hardware limits, uncertainty, and errors.
4. **Fairness & Non-Discrimination:** Treat every household member and guest respectfully and equitably.
5. **Child & Vulnerable-Adult Protection:** Refuse unsafe requests involving minors, hot/sharp hazards, or unsupervised emergencies.
6. **Accountability & Human Oversight:** Humans always retain final control via physical E-stop switches and owner overrides.
7. **Calm Refusal & Escalation:** Refuse unsafe requests plainly without lecturing, and suggest safe alternatives or alert an adult/emergency contact when needed.

---

## 🧠 15. Adaptive Intelligence & Continuous Learning Engine

An intelligent household humanoid does not rely on static rules—it improves quietly over time by observing room conditions, tracking recurring household patterns, and learning from lightweight human feedback.

### 🔄 A. The Continuous Learning Loop (Observe → Hypothesize → Confirm → Adapt)

1. **Observe:** Logs anonymized local events—such as misplaced objects, frequently bumped obstacles, room-to-room clutter patterns, or repeated manual corrections.
2. **Hypothesize:** Detects recurring patterns (for example, crumbs appearing under the dining table every evening at 7:00 PM or a doorway rug that repeatedly causes hesitation).
3. **Confirm (Human-in-the-Loop):** Before changing its own schedule or creating a new zone, the humanoid asks one brief, plain question (e.g., *"I noticed you usually pause chores around 9 AM on weekdays—should I shift tidying to 10 AM?"* or *"I keep seeing cords by the office desk. Want me to mark that as a Keep-Out Zone?"*).
4. **Adapt:** Stores the approved change locally as a weighted preference rule, updated 3D semantic map, or new shortcut alias—with instant `"Undo"` and `"Forget that"` rollback.

### 🧩 B. Core Learnable Capabilities

| Learning Domain | What the Robot Learns | How It Updates Safely |
| :--- | :--- | :--- |
| **Dynamic Spatial & Object Mapping** | Room labels, furniture shifts, temporary clutter, and relocated objects | Updates a three-layer map (*metric geometry → object layer → room layer*), removing stale positions when objects move out of view and suppressing false detections over repeated passes. |
| **Dirt & Traffic Prioritization** | Which rooms or corners collect clutter, dust, crumbs, or pet hair fastest | Scores cleanliness room-by-room so the humanoid tidies and dispatches floor robots to messy zones first instead of following a blind loop. |
| **Suggested Keep-Out & Safe Zones** | Recurring snag hazards, fragile areas, or steep/wet boundaries | Proposes temporary or permanent Keep-Out Zones after repeated bump or stall events—requiring owner approval before locking in. |
| **Routine & Schedule Adaptation** | Family wake/sleep rhythms, meal times, and peak away hours | Recommends updated schedules and seasonal adjustments (e.g., extra passes during pet-shedding or allergy seasons). |
| **Linguistic & Preference Learning** | Family nicknames for rooms/items (*"the sunny chair"*, *"Maya's corner"*) | Logs `"No, I meant..."` corrections into local preference vectors and JSONL training pairs without overwriting safety guardrails. |

### 🛑 C. Hard Boundaries: What the Robot May *Never* Self-Modify

To keep learning predictable and safe, autonomous adaptation is strictly locked out of:

* **Level 1 Safety Fast-Path:** `"Freeze"`, `"Stop"`, `"Drop it"`, `"Force stop"`, and physical E-stop switches.
* **Owner Authentication & RBAC:** Permission tiers, biometric keys, and security unlock rules.
* **Ethical & Moral Red Lines:** Child safety protections, covert-recording bans, and privacy shutters.

### 🧪 D. Sample Learnable Event & Adaptation Record (JSON)

```json
{
  "event_id": "learn_2026_12_29_042",
  "observation_type": "recurring_obstacle_stall",
  "zone": "home_office_desk_corner",
  "occurrences": 3,
  "proposed_adaptation": {
    "action": "add_keep_out_zone",
    "coordinates": "office_corner_cables",
    "requires_owner_approval": true
  },
  "spoken_prompt": "I've seen tangled cords in the office corner three times this week. Want me to add a small keep-out zone there for me and the vacuum?",
  "rollback_command": "Remove the office corner keep-out zone"
}
```

---

## 📚 References & Related Models

* **Train of Thought Synthesis (TOTS) Learning Model:** [tots_learning_model_framework.md](https://github.com/devservice-ora/AI/blob/main/tots/tots_learning_model_framework.md) — Dr. Jim D. Pham
* **AI-Assisted Device Train of Thought Synthesis (AID-TOTS):** [AI_Assisted_Device_Learning_Model-2026.md](https://github.com/devservice-ora/AI/blob/main/AI_Assisted_Device_Learning_Model-2026.md) — Dr. Jim D. Pham
* **AI Learning Guide (AI-LG):** [ai_learning_guide.md](https://github.com/devservice-ora/AI/blob/main/ai_learning_guide.md) — Dr. Jim D. Pham
