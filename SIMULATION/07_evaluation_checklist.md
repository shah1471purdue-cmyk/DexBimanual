# 07 — Evaluation Worksheet and Checklists

Use this to compare **every** candidate camera position the same way.
Copy the sheets into `evidence/comparison/` and fill them in from real
tests only.

---

## 1. Give each candidate an ID

`C01`, `C02`, `C03` … in the order you try them. The ID never changes, even
if the candidate is rejected. A changed pose is a new ID.

Candidate record (one per candidate, in `evidence/candidates/C0X/notes.md`):

```markdown
# Candidate C0X
Short description (where / looking where):
Offset (forward, normal, lateral) [m]:
Tilt / pan [deg] (or basis matrix):
Lens: resolution      focal_length      clipping
Mount revision (if any):
Git commit / diff file:
Tested in: env_1 [ ]  env_shape_insert [ ]  bimanual [ ]
Methods: stationary A [ ]  B [ ]  C [ ]   Vision Pro [ ]   replay [ ]
Evidence files:
Notes:
```

---

## 2. Rejection conditions (check these first)

A candidate is **rejected** if any answer is "yes", no matter its score.

| # | Rejection condition | C01 | C02 | C03 |
|---|---|---|---|---|
| R1 | The camera or mount would hit the table, the object or the robot in a normal task motion | | | |
| R2 | The mount blocks finger motion or restricts the wrist | | | |
| R3 | The camera is in an exposed, fragile place (first contact point, under the palm, beyond the fingertips) | | | |
| R4 | Critical task visibility is lost: the object or the contact area disappears during grasp or release | | | |
| R5 | The cable cannot be routed without pinching or sharp bending | | | |
| R6 | The pose cannot be built or measured on the real robot | | | |

---

## 3. Scores (1–5)

| Score | Meaning |
|---|---|
| 1 | Unacceptable |
| 2 | Poor — large problems |
| 3 | Acceptable — some problems |
| 4 | Good — small problems |
| 5 | Excellent — no problems seen |

Every score needs a reason and an evidence file. "4 — thumb hidden only
while fully closed, see `C02_vp_grasp_f0150.png`".

| Criterion | What to check | C01 | C02 | C03 |
|---|---|---|---|---|
| Hand visibility | Is the hand visible throughout movement? | | | |
| Finger visibility | Can we see important fingers and grasping motion? | | | |
| Object visibility | Can we see the manipulated object? | | | |
| Workspace visibility | Can we see enough of the table and task environment? | | | |
| Occlusion | Do fingers, palm, wrist or mount block the view? (5 = no blocking) | | | |
| Mechanical safety | Is the camera protected from impacts? | | | |
| Robot clearance | Does the mount avoid collisions and motion restrictions? | | | |
| Cable routing | Can cables be routed safely? | | | |
| Physical feasibility | Can we build and install this mount? | | | |
| Sim-to-real consistency | Can we reproduce the same camera pose on the real robot? | | | |
| **Total** (only for candidates with no rejection) | | | | |

**Do not choose by the total alone.** Two candidates with the same total
can be very different: one may lose the contact area at the critical
moment. The final choice is a written argument that uses the scores, the
rejection list and the evidence ([06 §6](06_mount_design_and_finalization.md#6-final-camera-specification-template)).

---

## 4. Visibility during the motion test

One table per candidate, filled from [05 §4](05_vision_pro_testing.md#4-the-motion-test-do-every-step-for-every-candidate).
V = visible, P = partly, L = lost. Write what blocked it.

| Motion | Hand | Fingertips | Object | Contact area | Table/workspace | Blocked by | Evidence |
|---|---|---|---|---|---|---|---|
| 1 Open | | | | — | | | |
| 2 Closed | | | | — | | | |
| 3 Single fingers | | | | — | | | |
| 4 Wrist rotate / translate | | | | | | | |
| 5 Approach | | | | | | | |
| 6 Grasp | | | | | | | |
| 7 Lift / transport | | | | | | | |
| 8 Release | | | | | | | |

---

## 5. Mechanical design and safety checklist

For the selected candidate (and its mount revision):

- [ ] Camera model and every value in [06 §1](06_mount_design_and_finalization.md#1-the-physical-camera-measure-do-not-assume) obtained or measured
- [ ] Housing modeled at real size, lens center at the measured place
- [ ] Mount attaches to a stated reference (flange `ur5_tool0` or hand base) with locating features
- [ ] No interference with fingers open, closed, at joint limits (CAD)
- [ ] No interference with wrist links at the angles used in the tasks
- [ ] Lowest camera height in recorded attempts checked ([05 §5.3](05_vision_pro_testing.md#53-lowest-camera-height-in-an-attempt))
- [ ] Bimanual: the two mounts cannot touch at the start pose
- [ ] Lens recessed / protected; housing not the first contact point
- [ ] Two or more fasteners, vibration-safe
- [ ] Cable: exit, strain relief, service loop, bend radius, no pinch points
- [ ] Mass noted; size as small as practical
- [ ] Buildable in the lab; removable and replaceable
- [ ] CAD source and exported meshes saved with a revision label
- [ ] Final view re-tested in simulation with the matched lens

---

## 6. Simulation/test hygiene checklist

- [ ] Every screenshot has a record (candidate ID, values, commit, method)
- [ ] Same environment and same arm pose when comparing stationary images
- [ ] Same recorded attempt when comparing motion (state replay)
- [ ] The 240 px operator view checked for the final candidate
- [ ] No change to controller, retargeting, recording or launcher files
      (`git diff --stat` shows only `robotspec/hand_profiles.py` and docs/evidence)
- [ ] No leftover simulator process in your container after each run
