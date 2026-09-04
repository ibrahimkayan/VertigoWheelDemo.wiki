# Project Notes

## Overview

This project was developed as a Unity 2021 LTS wheel-of-fortune demo.

The goal was to recreate the core risk/reward loop of the referenced card game mechanic with a wheel-based interaction: the player spins the wheel, collects rewards, decides whether to continue, and risks losing collected rewards by landing on a bomb.

The project focuses on a clean and editable gameplay/UI structure rather than a production-level economy or backend system.

---

## Wheel Spin Timing

The wheel spin duration and speed are currently tuned to make testing faster.

During development, repeatedly waiting for long spin animations slows down iteration, so this first version uses relatively short timing values. These values are not intended as final production balancing.

They can be adjusted easily from the Unity Inspector through the `WheelSpin` component:

- Spin Duration
- Minimum Full Turns
- Maximum Full Turns
- Result Pause Duration

This makes it possible to quickly tune the feel of the wheel without changing the gameplay flow.

---

## Reward Selection, Tier Logic And Amount Scaling

Rewards are defined through ScriptableObjects using `RewardDefinition`.

Each reward definition includes editable data such as:

- Reward id
- Display name
- Icon
- Reward type
- Minimum tier
- Base amount
- Whether the reward amount scales with tier

A tier value was added to reward definitions because the assignment expects rewards to get better as the player progresses through zones. Instead of hard-coding every zone's reward list manually, rewards are grouped by tier and selected according to the current zone progress.

This gives the project an editable reward progression structure:

- Tier values can be changed manually from the Unity Editor.
- New rewards can be added without changing the wheel generation code.
- Reward quality can increase as the player reaches later zones.
- Different reward pools can be used for normal, safe, and super zones.
- The number of tiers and the reward distribution can be tuned later if needed.

The current demo uses a simple tier-based selection approach. Early zones mostly use lower-tier rewards, while later zones can introduce stronger rewards. Super Zones prefer higher quality rewards and do not include bombs.

Reward amounts are calculated with a scalable logic based on the reward's base amount and the current zone. The scaling is intentionally more aggressive in the later version of the demo so that progression feels more rewarding. Safe Zones apply an additional reward amount bonus, while Super Zones apply a much stronger bonus to make Golden Spins feel more valuable.

The exact reward table and economy values of the original game were not provided, so this system was designed to be configurable rather than fixed. A production version could later replace this with a detailed reward table, weighted probabilities, or backend-driven economy configuration.

---

## Exit Flow Decision

There is a small ambiguity in the assignment description about when the player can exit.

One line states that the player can choose to leave when the wheel is not spinning and when the zone is Safe or Super. However, another part describes the core loop more generally: before spinning the wheel, the player has a chance to walk away and collect all rewards received until that point.

The referenced Critical Strike card game also allows the player to exit before taking the next risk, not only on safe-style steps.

Because of this, this project allows Exit whenever the wheel is not spinning. This was chosen because it better supports the main risk/reward loop: after each result, the player can either stop and keep the collected rewards or continue and risk losing them.

To avoid accidental interaction, the Exit button is disabled while the wheel is spinning and re-enabled after the spin result flow is completed.

---

## Bomb And Revive Flow

When the player lands on a bomb, the bomb panel is shown and the collected rewards are at risk.

The player can either:

- Give Up and restart the run
- Revive and continue from the next zone

The revive button displays a gold cost, and this cost increases as the run progresses and with repeated revive usage. However, the demo does not include a real player account, wallet, inventory, backend, or persistent save system.

Because of that, the revive cost is shown as a demo mechanic but is not deducted from a real balance.

This was implemented as a bonus flow to demonstrate how a continue/revive system could be integrated later.

---

## Reward Reveal Animation

After the wheel stops, the selected reward is not added instantly to the rewards panel.

Instead, a short reward reveal flow is used:

1. The selected reward is shown in the center.
2. The reward amount is displayed.
3. A short highlight animation is played.
4. A copy of the reward icon flies toward the rewards panel.
5. The rewards panel is updated.

DOTween is used for this animation sequence.

The reveal panel itself is built in the Unity UI hierarchy, so the visual design remains editable from the scene. The script only controls the timing, icon assignment, amount text, and movement animation.

---

## Run Summary Panel

When a run ends, the game shows a summary panel before resetting.

This panel is shown in three cases:

- The player exits and collects rewards.
- The player hits a bomb and chooses Give Up.
- The player completes the final zone.

The summary panel displays the rewards collected during that run using a separate reward card prefab. After the player presses Continue, the existing reset flow starts a new run.

This avoids an abrupt reset and gives the player clearer feedback about what was earned before the run ends.

---

## UI And Aspect Ratio Notes

The UI was designed as a landscape mobile layout.

The main layout is divided into clear areas:

- Zone progress at the top
- Rewards panel on the left
- Wheel in the center
- Safe/Super zone indicators on the right
- Modal panels for bomb, exit confirmation, reward reveal, and run summary

A layered background was added using the provided UI/VFX assets. The center glow helps separate the wheel from the background, and a lightweight shine effect is shown during wheel rotation to improve spin feedback without adding external assets.

The layout was tested in:

- 20:9
- 16:9
- 4:3

Screenshots are included in the repository under:

`Docs/Screenshots/20x9`, `Docs/Screenshots/16x9`, and `Docs/Screenshots/4x3`

The final Android build is locked to landscape orientation to keep the intended composition consistent on real devices.

---

## Current Scope And Limitations

Some parts are intentionally simplified for the demo:

- No real player inventory exists.
- No real currency balance exists.
- Revive cost is displayed but not deducted.
- Reward balancing is approximate and editor-configurable.
- Reward probabilities are not backend-driven.
- The APK is intended as a demo build, not a production release.

These choices were made to keep the project focused on the requested wheel gameplay, editor-configurable content, UI flow, and mobile presentation.
