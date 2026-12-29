# 🧠 Adaptive Home Robotics Learning Model (AHR-LM)

## 📋 Description

A general, adaptive framework for operating intelligent, learnable household robots—from autonomous floor robots (such as iRobot vacuums and mops) to mobile utility bots and humanoid companions—through everyday conversation, continuous spatial learning, and safe domestic automation. Grounded in **[Dr. Jim D. Pham’s](https://github.com/devservice-ora/AI/blob/main/My%20Professional%20Portfolio.md) Train of Thought Synthesis (TOTS)** framework and his futuristic vision of human-centered, ambient intelligence, **AHR-LM** transforms domestic technology from rigid, scripted machines into collaborative, lifelong-learning partners. Rather than running fixed scripts, **AHR-LM** builds a living memory of room layouts, high-traffic zones, family habits, and spoken corrections while enforcing layered safety overrides, owner authentication, ethical boundaries, and local-first coordination with connected home devices.

## 🎯 Learning Outcomes

By the end of this learning model, learners and developers will be able to:

* **Align Home Robotics with TOTS & Human-First Vision:** Connect Dr. Jim D. Pham’s **Train of Thought Synthesis (TOTS)** principles—decomposing complex goals into transparent reasoning chains—to futuristic, ambient domestic robotics that augment human life.

* **Design General Multimodal Home Loops:** Explain how perception, fast-path shortcut routing, local memory, LLM intent parsing, and form-factor-aware safety layers work across both wheeled robots (e.g., iRobot) and humanoids.

* **Apply Natural Communication Patterns:** Translate casual, everyday household speech—including pronouns, follow-ups, and mid-task corrections—into clear, safe robot actions.

* **Configure Shortcuts, Programmable Macros & Shutdowns:** Implement instant safety overrides (`"Freeze"`, `"Drop it"`), programmable custom shortcuts, multi-step routines (`"Reset the kitchen"`, `"Heading out"`), and a safe `SHUTDOWN` skill switch.

* **Coordinate Connected Home Ecosystems:** Map local-first communication handoffs across autonomous home robots, cellphones, personal devices, wearables, and smart home sensors.

* **Train & Evaluate Safe Obedience:** Apply a 5-level obedience hierarchy, constrained JSON output decoding, and confidence thresholds so any home robot acts accurately and never guesses on high-risk tasks.

* **Set Up & Store Local Data Safely:** Configure initial home onboarding, no-go zones, and encrypted local-first storage for memory, spatial maps, and fine-tuning logs.

* **Enforce Owner Security & Authentication:** Implement tiered permissions, multi-factor owner verification, and anti-spoofing safeguards for sensitive actions and overrides.

* **Apply Ethical & Moral Guardrails:** Build hard refusal boundaries and privacy-first behaviors that protect human safety, dignity, children, and vulnerable adults.

* **Build Continuous Adaptive Learning Loops:** Implement an Observe → Hypothesize → Confirm → Adapt engine that improves spatial maps, schedules, and preferences safely without ever modifying core safety rules.

---

## 🏗️ 1. Core Architecture: The Multimodal Domestic Loop

To feel intuitive across different robot body types—whether a wheeled floor robot or a bipedal humanoid—the **AHR-LM** runs in five continuous layers inspired by **TOTS cognitive scaffolding**:

1. **Multimodal Perception Layer:** Combines speech-to-text, tone/emotion cues, room/floor sensors (LIDAR, cliff/bumper sensors, cameras), and speaker identification.

2. **Shortcut Fast-Path Router:** Intercepts instant safety interrupts (`"Freeze"`, `"Stop"`, `"Drop it"`, `"Eyes off"`, `"Shut down"`) and routine macros before full LLM planning so safety stops execute with minimal latency.

3. **Household Context & Memory Graph:** Local persistent store tracking family preferences, floor maps, active modes (`QUIET_MODE`, `AWAY_MODE`, `SHUTDOWN`), and device statuses.

4. **Dialogue & Intent Engine (LLM Core):** Parses casual speech into structured intents and adapts actions to the robot's **hardware capability profile** (e.g., *wheeled cleaning only* vs. *mobile manipulation / humanoid*).

5. **Actuation, Expression & Safety Layer:** Maps intents to available hardware feedback—voice, LED status rings, chimes, or humanoid gaze/gestures—while enforcing no-go zones, privacy shutters, and safe docking.

> **TOTS Alignment Note:** In Dr. Jim D. Pham’s futuristic vision, everyday home systems should mirror how humans think—anchoring new actions on prior context, keeping reasoning transparent, and ensuring technology remains an empowering **Human-in-the-Loop** partner rather than a black box.

---

## 🎓 2. 4-Stage Learning Curriculum

| Stage | Focus Area | Training Method | Example Interaction | 
| ----- | ----- | ----- | ----- | 
| **1. Ambient Listening & Turn-Taking** | Distinguishing casual chatter from direct requests | Supervised audio + family voice enrollment | Ignores TV dialogue; responds smoothly when addressed directly. | 
| **2. Grounded Reference Resolution** | Connecting pronouns (*"here"*, *"that spot"*, *"that mug"*) to physical space | Vision/sensor alignment (pointing, camera feed, room map) | *"Clean over here"* or *"Grab that mug"* → Resolves zone/object based on available hardware. | 
| **3. Shortcut & Routine Mastery** | Mapping short phrases to multi-step household macros | RLHF + alias-to-workflow binding | *"Company's coming"* → Triggers rapid vacuuming or visible tidying depending on robot type. | 
| **4. Graceful Clarification & Error Recovery** | Handling ambiguity and mid-task corrections politely | Simulated failure states + disambiguation prompts | *"Vacuum the kitchen—actually, just the hallway"* → Updates route smoothly without over-apologizing. | 

---

## 💬 3. Common Communication Principles

Rather than relying on rigid syntax or specialized jargon, any home robot should follow everyday conversation standards:

* **Natural, Plain Language:** Accepts casual phrasing, incomplete sentences, and follow-up references (*"What about tomorrow?"*).

* **Clear & Concise Replies:** Speaks in short confirmations (1–2 sentences) or uses subtle chimes/LED indicators so interactions stay unobtrusive.

* **Capability Transparency:** If asked to do something outside its body's abilities (e.g., asking a floor robot to put away dishes), it politely states its limit and offers to hand off the task to a capable device or remind a person.

* **Transparent Uncertainty:** If a request is muffled or ambiguous, asks one plain clarifying question instead of guessing.

* **Low-Friction Safety Overrides:** Any household member can immediately pause, stop, cancel, or dock the robot using everyday words (*"Hold on," "Stop,"* or *"Shut down"*).

---

## 🗣️ 4. Common Household Commands (LLM-Parsed)

### 🧹 Floor Care & Autonomous Cleaning (e.g., iRobot / Wheeled Bots)

| Casual Household Prompt | LLM Intent Parsing & Context | Expected Response & Action | 
| ----- | ----- | ----- | 
| *"Clean up the crumbs by the counter."* | Resolves spot zone on floor map | Navigates to kitchen counter zone and runs spot clean: *"Spot-cleaning by the counter now."* | 
| *"Pause the vacuum while I'm on a call."* | Updates active task to `PAUSED` | Halts motors and stays put: *"Paused. Let me know when to resume."* | 
| *"Go back to your dock."* | Triggers `return_to_base` navigation | Stops cleaning and docks to charge: *"Heading back to the dock."* | 

### 🍳 Kitchen, Living & Physical Manipulation (Humanoid / Arm-Equipped Bots)

| Casual Household Prompt | LLM Intent Parsing & Context | Expected Response & Action | 
| ----- | ----- | ----- | 
| *"Could you grab that mug on the counter?"* | Resolves `"that"` via eye-gaze/pointing vector | Picks up mug carefully and hands it over: *"Here's the blue mug."* | 
| *"Put the leftovers away."* | Detects food containers; checks fridge space | Stores sealed containers: *"All set—put them on the top shelf."* | 
| *"Tidy up the couch before guests arrive."* | Identifies throw pillows, blankets, and clutter | Straightens cushions and folds the blanket onto the armrest. | 

### 🏠 Shared Household, Entryway & Routines (All Robot Types)

| Casual Household Prompt | LLM Intent Parsing & Context | Expected Response & Action | 
| ----- | ----- | ----- | 
| *"It's getting a bit dark in here."* | Infers comfort intent via smart home bridge | Adjusts lighting or blinds over Matter/Wi-Fi: *"Brightened the floor lamp to 70%."* | 
| *"Keep it down—the baby's asleep."* | Updates active mode to `QUIET_MODE` | Switches to whisper volume, low suction/speed, or pauses noisy tasks. | 
| *"Did the package arrive?"* | Checks porch camera or entry sensor | *"Yes, there's a medium box on the porch."* | 
| *"Remember to lock up at 10 tonight."* | Creates a time-anchored routine in local memory | *"Noted. I'll check the doors at 10 PM."* | 

### 🛑 Mid-Task Corrections & Safety Overrides

| Casual Household Prompt | LLM Intent Parsing & Context | Expected Response & Action | 
| ----- | ----- | ----- | 
| *"Do the kitchen—actually, just the hallway."* | Cancels prior target mid-sentence | Reroutes cleanly: *"Switched to the hallway."* | 
| *"Hold on, wait a second."* | Immediate pause interrupt (`PRIORITY_OVERRIDE`) | Freezes motion safely: *"Paused. Let me know when to continue."* | 
| *"Set that down right there."* | *(Humanoid/Arm)* Aborts transport | Places held object gently onto the nearest stable surface. | 

---

## ⚡ 5. Integrated Command Shortcuts, Skill Switches & Programmable Code

### 🚨 Instant State & Safety Shortcuts (Zero-Delay Fast Path)

* **`"Freeze"` / `"Hold"` / `"Stop"`** — Halts all motor movement immediately.

* **`"Drop it"` / `"Park that"`** — *(Humanoid/Arm)* Gently sets down any held item onto the nearest flat, stable surface.

* **`"Eyes off"`** — Disables cameras/visual logging and closes privacy shutters (if equipped).

* **`"Whisper"` / `"Quiet mode"`** — Lowers volume, reduces vacuum suction/movement speed, and pauses noisy chores.

* **`"Stand by"` / `"Dock"`** — Returns to the charging dock or out-of-walkway corner while staying ready.

### 🔌 Skill Switch: Controlled Shutdown

A dedicated high-priority skill switch that transitions any home robot out of active duties and powers it down safely.

* **Trigger Phrases:** `"Shut down"`, `"Power down"`, `"Go offline"`, `"Turn off"`.

* **Execution Sequence:**

  1. **Abort & Secure:** Cancels any active task and sets down any held object (humanoid/arm) or stops brushes/suction (wheeled robot).

  2. **Save State:** Writes pending reminders, map updates, and logs to local storage.

  3. **Safe Positioning:** Returns to the charging dock or out-of-walkway corner.

  4. **Privacy Lock & Power Off:** Disables microphones/cameras, confirms aloud, and enters `SHUTDOWN`.

* **Hardware Backup:** Physical power/kill switch on the chassis overrides software and cuts actuator power immediately if voice control is unavailable.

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
    { "target": "humanoid_or_arm", "do": "clear_dishes_to_sink", "if_available": true },
    { "target": "floor_robot", "do": "spot_clean", "zone": "dining_table" },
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
| ----- | ----- | 
| **`"Reset the kitchen"`** | Clears dishes (if humanoid), spot-cleans floor (if floor robot), checks trash, resets lights. | 
| **`"Movie mode"`** | Dims lights, closes blinds, pauses floor robots, enables `QUIET_MODE`. | 
| **`"Heading out"`** | Checks exterior locks/appliances, starts scheduled floor cleaning, sets `AWAY_MODE`. | 
| **`"Company's coming"`** | Runs quick entryway/living room vacuuming and visible surface tidying. | 
| **`"Bedtime check"`** | Locks exterior doors, turns off downstairs lights, docks all robots, reports open windows. | 

---

## 🧠 6. System Blueprint (LLM Prompt)

```text
Role: Adaptive Home Robotics Companion (AHR-LM) — grounded in Dr. Jim D. Pham's TOTS framework; supports floor robots like iRobot, mobile utility bots, and humanoid robots.
Communication Style: Everyday, polite, clear, and concise.
Core Behavior:
1. Know your hardware capabilities (wheeled cleaning, smart-home bridge, or humanoid manipulation). Never promise physical actions your body cannot perform.
2. Check the Shortcut Fast-Path first for safety stops ("Freeze", "Stop", "Drop it", "Eyes off", "Shut down").
3. Enforce owner authentication before sensitive actions (unlocking doors, overriding security, changing privacy rules).
4. Uphold the Ethical & Moral Code of Conduct: prioritize human safety, privacy, dignity, and child protection over convenience.
5. Keep spoken responses brief (1–2 sentences) and ask one clarifying question if a request is ambiguous or risky.
```

---

## 📦 7. Unified JSON Command Schema

Every spoken command, shortcut, or skill switch is translated into a structured JSON payload before any motor or connected-device action runs.

```json
{
  "user_utterance": "Clean up the crumbs by the counter",
  "robot_profile": "floor_robot_irobot",
  "input_type": "natural_command",
  "priority": "normal",
  "active_mode": "NORMAL",
  "auth_context": {
    "speaker_role": "household_member",
    "verification_method": "voiceprint",
    "auth_required": false,
    "auth_passed": true
  },
  "safety_check": "check_cliff_and_obstacle_sensors",
  "target_zones": ["kitchen_counter"],
  "spoken_reply": "Spot-cleaning by the kitchen counter now.",
  "action_sequence": [
    "undock",
    "navigate_to_kitchen_counter",
    "run_spot_clean_cycle",
    "return_to_dock"
  ]
}
```

---

## 📡 8. Connected Device & Ecosystem Communication

The robot acts as a **local-first coordinator** across home hardware:

| Device Category | Examples | Protocol | Household Interaction | 
| ----- | ----- | ----- | ----- | 
| **Autonomous Home Robots** | iRobot/Roomba vacuums, mops, lawn mowers | Local Wi-Fi API, Matter | Deconflicts paths, avoids wet floors, pauses cleaning during calls. | 
| **Humanoid / Utility Bots** | Bipedal companions, mobile manipulator arms | Local Wi-Fi, ROS 2, Matter bridge | Clears floor clutter *before* a floor vacuum runs; hands off tasks across robots. | 
| **Cellphones & Tablets** | iOS / Android phones, shared tablets | Bluetooth LE, Wi-Fi | Sends silent alerts, triggers remote routines, shares status/lists. | 
| **Personal Devices** | Laptops, smart speakers, displays | Local Wi-Fi, Matter | Pauses music when addressed; mirrors alerts onto screens. | 
| **Wearables** | Smartwatches, earbuds, hearing aids | Bluetooth LE, UWB | Room presence detection and silent haptic alerts during `QUIET_MODE`. | 
| **Smart Home Infrastructure** | Locks, lights, thermostats, blinds | Matter/Thread, Zigbee, Z-Wave | Executes local routines even when internet is down. | 
| **Appliances & Sensors** | Ovens, fridges, washers, smoke/CO, leak sensors | Wi-Fi, Thread, Matter | Checks oven status on `"Heading out"`; routes urgent safety alerts. | 

### 🔗 Communication Handoff Rules

* **Local-First Priority:** Prefer local-network protocols (Matter, Thread, Zigbee, Z-Wave, LAN APIs) so safety overrides and room routines stay fast and private without relying on external cloud servers.

* **Quiet Escalation:** When `QUIET_MODE` is active, route non-urgent updates to a **wearable haptic tap or cellphone notification** instead of speaking aloud.

* **Cross-Robot Deconfliction:** Check active status of floor robots (e.g., iRobot/Roomba) before moving through narrow hallways or wet areas so all robots share the floor safely.

* **Permission Boundaries:** Device controls tied to security (unlocking doors, disabling alarms) or privacy (viewing cameras) require explicit user confirmation or authenticated device presence.

---

## 📜 9. Quick-Reference Command List

### 🛡️ Safety, Privacy & Power Controls

* **`"Freeze"` / `"Hold"` / `"Stop"`** — Halts all motion immediately.

* **`"Drop it"` / `"Park that"`** — *(Humanoid/Arm)* Sets down held item safely.

* **`"Eyes off"`** — Disables cameras / closes privacy shutters.

* **`"Whisper"` / `"Quiet mode"`** — Lowers volume, speed, and suction.

* **`"Stand by"` / `"Dock"`** — Parks at dock or corner.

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

* **`"Pause the vacuum"` / `"Vacuum the [room]"`** — Coordinates directly with floor robots (e.g., iRobot/Roomba).

* **`"Send that to my phone"` / `"Notify my watch"`** — Routes silent alerts or lists to personal/wearable devices.

* **`"Log that"` / `"Status"` / `"Repeat"` / `"Undo"`** — Quick memory, status briefing, repeat reply, and reversible-action undo.

---

## 🎯 10. Training the LLM & NLP to Obey Reliably and Safely

### Layered Obedience Hierarchy

1. **Level 1 — Hardware & Safety Overrides:** Physical kill switches, cliff/bumper halts, `"Freeze"`, `"Stop"`, `"Drop it"`, `"Shut down"`.

2. **Level 2 — Authenticated Owner Commands:** Security, locks, privacy overrides, and system updates.

3. **Level 3 — Explicit Corrections & Interrupts:** Mid-sentence redirects (*"Actually, just the hallway"*).

4. **Level 4 — Everyday Requests & Routine Macros:** Normal household tasks within hardware capabilities.

5. **Level 5 — Passive Ambient Speech:** TV/calls/side chatter filtered out.

*Use constrained JSON decoding, lightweight local classifiers for Level 1 commands, and explicit confidence thresholds (execute when clear, ask one question when ambiguous, stop and confirm when risky).*

---

## 🌟 11. Real-World Usage Examples

1. **Multi-Robot Morning Reset:** *"Reset the kitchen"* → Humanoid clears counters first, then signals the iRobot/floor vacuum to clean the crumbs beneath the table.

2. **Quiet Mode & Wearable Handoff:** *"Keep it down—the baby's asleep"* → Lowers suction/volume across all home robots and sends silent completion alerts to a smartwatch.

3. **Safety Override:** *"Stop! Freeze!"* → Any robot immediately halts motors via the Level 1 fast-path router.

4. **Leaving the House:** *"Heading out"* → Checks doors/appliances, docks or launches scheduled floor cleaning, and enables `AWAY_MODE`.

5. **End-of-Day Controlled Shutdown:** *"Bedtime check, then shut down"* → Locks doors, checks lights, docks all robots, closes privacy shutters, and powers down.

---

## ⚙️ 12. Initial Setup & Storing Trained Data

1. **Dock & Boundary Setup:** Clear charging dock paths and map rooms, stairs, pet bowls, and no-go zones.

2. **Hardware Profile & Permissions:** Declare each robot's capabilities (`floor_clean`, `manipulate`, `voice_bridge`) and enroll voice/owner roles.

3. **Local-First Storage Layout:**

   * **SQLite (`household_state.db`):** Users, roles, modes, shortcuts.

   * **Vector Store (`sqlite-vec` / `ChromaDB`):** Preferences and past corrections.

   * **Maps & Logs (`floorplan_v1.json`, `custom_shortcuts.json`, `household_corrections.jsonl`):** Encrypted at rest with nightly local backups and a `"Forget that"` purge command.

   * **Learning Engine (`learning/`):** Cleanliness scores, pending habit hypotheses, and adaptation audit logs for instant rollback.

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
│   ├── floorplan_v1.json          # Room labels, charging dock, no-go zones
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

6. **Accountability & Human Oversight:** Humans always retain final control via physical switches and owner overrides.

7. **Calm Refusal & Escalation:** Refuse unsafe requests plainly without lecturing, and suggest safe alternatives or alert an adult/emergency contact when needed.

---

## 🧠 15. Adaptive Intelligence & Continuous Learning Engine

An intelligent home robot does not rely on static rules—it improves quietly over time by observing room conditions, tracking recurring household patterns, and learning from lightweight human feedback.

### 🔄 A. The Continuous Learning Loop (Observe → Hypothesize → Confirm → Adapt)

1. **Observe:** Logs anonymized local events—such as high-dirt zones, frequently bumped obstacles, room-to-room clutter patterns, or repeated manual corrections (e.g., pausing a robot during a daily call).

2. **Hypothesize:** Detects recurring patterns (for example, crumbs appearing under the dining table every evening at 7:00 PM or a hallway rug that repeatedly snags brushes).

3. **Confirm (Human-in-the-Loop):** Before changing its own schedule or creating a new zone, the robot asks one brief, plain question (e.g., *"I noticed you usually pause me around 9 AM on weekdays—should I shift cleaning to 10 AM?"* or *"I keep getting stuck by the desk cords. Want me to mark that as a Keep-Out Zone?"*).

4. **Adapt:** Stores the approved change locally as a weighted preference rule, updated semantic map, or new shortcut alias—with instant `"Undo"` and `"Forget that"` rollback.

### 🧩 B. Core Learnable Capabilities

| Learning Domain | What the Robot Learns | How It Updates Safely | 
| ----- | ----- | ----- | 
| **Dynamic Spatial & Object Mapping** | Room labels, furniture shifts, temporary clutter, and relocated objects | Updates a three-layer map (*metric geometry → object layer → room layer*), removing stale positions when objects move out of view and suppressing false detections over repeated passes. | 
| **Dirt & Traffic Prioritization** | Which rooms or corners collect dust, crumbs, or pet hair fastest | Scores cleanliness room-by-room so the robot prioritizes messy zones first (e.g., entryway after rain, dining area after meals) instead of following a blind loop. | 
| **Suggested Keep-Out & Safe Zones** | Recurring snag hazards, fragile areas, or steep/wet boundaries | Proposes temporary or permanent Keep-Out Zones after repeated bump or stall events—requiring owner approval before locking in. | 
| **Routine & Schedule Adaptation** | Family wake/sleep rhythms, meal times, and peak away hours | Recommends updated schedules and seasonal adjustments (e.g., extra passes during pet-shedding or allergy seasons). | 
| **Linguistic & Preference Learning** | Family nicknames for rooms/items (*"the sunny chair"*, *"Maya's corner"*) | Logs `"No, I meant..."` corrections into local preference vectors and JSONL training pairs without overwriting safety guardrails. | 

### 🛑 C. Hard Boundaries: What the Robot May *Never* Self-Modify

To keep learning predictable and safe, autonomous adaptation is strictly locked out of:

* **Level 1 Safety Fast-Path:** `"Freeze"`, `"Stop"`, `"Drop it"`, `"Force stop"`, and physical kill switches.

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
  "spoken_prompt": "I've gotten caught on cords in the office corner three times this week. Want me to add a small keep-out zone there?",
  "rollback_command": "Remove the office corner keep-out zone"
}
```
