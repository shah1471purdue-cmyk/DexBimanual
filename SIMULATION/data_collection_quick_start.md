# Robot Data Collection — Quick Start Guide

**Prepare → Start → Check → Collect → Save → Finish**

> **For now: practice** how the robot follows your hands. Real tasks come later (group meeting).

## 1. Prepare

- [ ] The computer is prepared for you.
- [ ] Vision Pro on, on lab Wi-Fi, tracking app open.
- [ ] The foot pedal is plugged in.

## 2. Start

1. Open a terminal and go to the project folder:

   ```bash
   cd ~/dex_hand_manipulation/tactile_isaac_lab_main
   ```

2. Type **one** command exactly as shown.

   **One hand:**

   ```bash
   ENVIRONMENT=env_shape_insert \
   TELEOP_OUTPUT_ROOT=outputs/practice \
   bash scripts/teleop_single_hand_collection.sh
   ```

   **Two hands:**

   ```bash
   ENVIRONMENT=env_bimanual_packaging \
   TELEOP_OUTPUT_ROOT=outputs/practice \
   bash scripts/teleop_bimanual_collection.sh
   ```

- `ENVIRONMENT` = the task. `TELEOP_OUTPUT_ROOT` = where attempts are saved. For practice, do not change them.

## 3. Check

- The line starting with `=== test` names your task.
- Wait for **`Control panel ready.`**
- In the headset: the robot view, plus **one** wrist view (one hand) or **two** (two hands).
- There is no `Traceback`, `Error` or `[FATAL]` line.

## 4. Collect

| LEFT pedal | MIDDLE pedal | RIGHT pedal |
|:---:|:---:|:---:|
| **DISCARD** + reset | **START** | **SAVE** + reset |

1. Press **MIDDLE**. Hold the start pose and keep your head still.
   - **One hand:** right hand in view, still.
   - **Two hands:** hands open, palms facing, fingers level, close but not touching. Look between them.
2. **Wait for the start.** Do not move yet.
   - One hand: the terminal shows `[Recorder] Episode started.`
   - Two hands: the robot hands follow yours. A `[StartGate]` line tells you what to fix.
3. Do the task.
4. Good → **RIGHT**. Bad → **LEFT**.
5. Scene resets. **MIDDLE** = next attempt.

- “Good” depends on the task; you will be told.
- `saved` = stored, not “done well”.
- **Red banner** = arm stopped. Move your hand slowly back to the robot hand. Still red → **LEFT**.

## 5. Save and Finish

1. Save your last good attempt with **RIGHT** first. Stopping throws away an unsaved attempt.
2. Press **`Ctrl+C` once**. Do not press it again. Do not close the terminal.
3. Wait until you can type again. The last lines show:
   - `=== output ...` = your session folder.
   - `=== dataset ...` = the saved attempts.
4. No line may say `WRONG`.

**Tip:** make a mark on paper for each RIGHT press (the numbers in the `saved` lines change).

---

### Need help?

| Problem | What to do |
|---|---|
| **No headset view** or `headset not reachable` | Program stopped (you can type again): check headset, Wi-Fi and tracking app; run the same command again. Still running: `Ctrl+C` once and wait first. **Never start a second copy.** |
| **Robot does not move** or stays red | Did you press MIDDLE and wait for the start? Keep your hand(s) in view and still. Still stuck: LEFT, then MIDDLE. |
| **Nothing saved**, `WRONG`, or an error | Also `SETTINGS CHECK FAILED`: do not use this session. **Stop and contact me.** |
