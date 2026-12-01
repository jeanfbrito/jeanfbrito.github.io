---
title: "Every Shot Landed Left: A One-Frame Bug in Unreal"
date: 2026-12-01 03:00:37 -0300
categories: [Game Development, Unreal Engine]
tags: [unreal-engine, game-development, debugging, testing, pitfalls, aiming, reproducibility, claude-code]
description: "A lab check passed while every real shot hit 8 MIL left. A trigger call from a timer and a real click land at different points of an Unreal frame."
pin: false
math: false
mermaid: true
---

I aimed a 6x scope at a target about 100 m away, pressed the mouse button, and the round hit 80 cm to the left and 60 cm low. Then it did the same thing again, and again, for 131 shots. The automated check for exactly this case, "the round lands on the reticle when the rifle is in the hands", passed at 0.2 MIL. One of the two was wrong, and it was not my eyes.

## The setup

The project is a private learning project: a first-person shooter in Unreal Engine 5.8 that follows the gun handling of Escape from Tarkov, using the original game's data (through SPT, the single-player mod) as its reference. Nothing here is released. I build it with a coding agent (Claude Code), and I am the playtester.

Three parts of the project matter for this story:

- **One body for everyone.** The player and the bots share the same human code: same sway, same recoil, same gun. A fix in the gun code changes both.
- **Guns driven by animation data.** A gun action (fire, reload, chamber) is a small state machine. Each state plays a clip and has events at normalized times: eject the case, take a round from the magazine, release the round.
- **A playtest log.** Every shot writes a JSON line: where the gun's sight line pointed when the trigger went down, where it pointed when the round left, and where the round hit.

There is also a **Scope Lab**: a flat range with boards at fixed distances and a 1-MIL grid on each board. A MIL is 10 cm at 100 m, so 8 MIL at 100 m is 80 cm. The lab has a command that puts the rifle in the soldier's hands, aims at a board, pulls the trigger six times and compares each hit with the reticle. That check passed. My shots did not.

![Two target plots. Left: 131 of my shots in the Woods map, clustered 8 MIL left and 6 MIL below the center. Right: 4 shots of the lab check, on the center.](/assets/img/scope-shot-timing/01-woods-vs-lab-check.png)
_The center of each plot is where the gun pointed when the trigger went down. A green ring is where it pointed when the round left. A red dot is the hit. Left: my shots in a real session. Right: the lab check, same rifle, same scope._

## What worked

### Plot the player's own shots first

The playtest log already had everything. A 90-line Python script (Pillow, no plotting library) reads the `shot` and `impact` events, keeps the first round of each trigger pull, and draws one dot per hit against the aim point:

```python
for line in open(path, encoding="utf8"):
    e = json.loads(line)
    if e["event"] == "shot" and 0.0 <= e.get("trigger_s", -1) < 0.06:
        shots[e["id"]] = e          # the first round of a pull
    if e["event"] == "impact" and e.get("order") == 0:
        hits[e["id"]] = e["reticle_offset_mil"]
```

The picture above came from that script. When I saw it, I recognized it at once: that is exactly what the game felt like. The offset was not scatter. It was a tight group in the wrong place: 7.9 MIL left and 5.7 MIL down on average.

The log also said something more useful than "the hits are off". Two columns disagreed:

- The round left **along the barrel**, within about half a MIL. Ballistics were fine.
- The gun's sight line **moved** 4 to 8 MIL between the trigger press and the round.

So the rifle shot where it pointed. It just did not point where I had aimed, 30 ms earlier.

### Two lasers and a bench rest

Before trusting any of that, I wanted to see the geometry. I asked for two debug lasers in the lab: a red one from the center of the scope's lens to the reticle's aim point, and a green one along the barrel that the round leaves along. Each ends in a mark on the board, and a line of text gives the gap between the two marks.

![The view through the 6x scope in the lab, with the reticle on the 100 m board, bullet holes near the center, the debug laser line and a yellow text line with the gap between barrel and scope.](/assets/img/scope-shot-timing/05-lab-lasers.png)
_The lab with the lasers on. The yellow line at the top reads the gap between the barrel line and the scope line where they hit the board._

With the rifle held still and aimed, the barrel line was 0.04 MIL to the side of the scope line at 154 m (0.6 cm). It was 1.48 MIL above it, which is correct: the barrel points up a little so the round drops onto the zero.

Then I asked the question a shooter would ask: do we have the rifle fixed in a rest, with no hands, the way a scope is zeroed in real life? The lab had one, but only as commands for the agent. It became three buttons in the lab panel: put the gun on the rest, fire five rounds, put it back in the hands. From the rest, six rounds at 100 m grouped 0.02 MIL to the side of the reticle.

That closed two theories in a few minutes. The scope sat centered on the rifle, and the round followed the barrel. Whatever moved the gun happened only with a real trigger press in real hands.

### Same lab, same gun, my hand

I fired 26 shots in the lab with the mouse. The lab script had fired its shots in the same session, with the same rifle, at the same board.

| Who pressed the trigger | Shots | Hits against the aim |
| --- | --- | --- |
| Lab script | 4 | 0.2 MIL left, 0.1 MIL up |
| Me, with the mouse | 26 | 4.3 MIL left, 2.9 MIL down |

Both paths end in the same function, `DoStartFiring()`. The obvious suspect was my hand: a click can jerk a mouse. The project has a debug command that sends a key through the player's real input path with no physical device:

```cpp
Controller->InputKey(FInputKeyEventArgs::CreateSimulated(Key, IE_Pressed, 1.0f));
```

Five simulated presses of the fire key, with nobody touching the mouse, landed 3.1 MIL left and 1.6 MIL down. The gun moved 2.6 MIL left and 2.3 MIL down before each round. So it was not my hand. It was the path.

![Two target plots. Left: 26 mouse clicks in the lab, clustered 4 MIL left and 3 MIL down. Right: 5 simulated key presses, clustered 3 MIL left and 2 MIL down.](/assets/img/scope-shot-timing/02-my-clicks-vs-simulated-key.png)
_Left: my mouse clicks in the lab. Right: the fire key pressed by code through the input system, with no mouse involved. Both miss the same way._

### Log every frame around the press

The last instrument was a per-frame log in the gun's tick: the frame number, the sight line as drawn, and a line for each trigger press and each round. Here are two presses from that log. The numbers are the sight line against where it was at the press, in MIL (right, up).

| Frame | Press from the lab's timer | Press through the input |
| --- | --- | --- |
| 0 | press: 0.00, 0.00 | press: +0.05, +0.40. The fire action starts |
| +1 | **round leaves**: -0.03, -0.20 | **round leaves**: -2.89, -1.87 |
| +2 | -2.80, -1.08 | +3.02, +2.35 |
| +3 | +1.05, +0.32 | +3.69, +4.75 |
| +4 | +1.57, +11.24 | +3.66, +15.21 |

Both columns show the same motion: the gun dips left and down for one frame, then the recoil takes it up. That dip is the first pose of the fire animation. In the left column the round is already gone when the dip shows. In the right column the round leaves **during** the dip.

The fire clip's own event list says which one is right. This is the fire state of the rifle (`ak74m_fire`, 0.967 s long, played at 10.83x):

| Normalized time | Event |
| --- | --- |
| 0.0000 | `FiringBullet` |
| 0.0020 | `Disarm` |
| 0.1623 | `Arm` |
| 0.2735 | `ShellEject` |
| 0.6652 | `DelAmmoChamber` |
| 0.7758 | `AddAmmoInChamber` |
| 0.8726 | `FireEnd` |

The round is released at time zero, before the clip moves anything. The left column is the intended behavior. The right column, the one a real player gets, was one frame late.

### Why a timer and a click are different

One world tick in Unreal 5.8 (`UWorld::Tick` in `LevelTick.cpp`) runs in this order:

```mermaid
flowchart TD
    A[World time advances by the frame delta] --> B[OnWorldPreActorTick delegate]
    B --> C[Actor tick groups: the controller reads input, the gun ticks, the body animates]
    C --> D[Timer manager runs its timers]
    D --> E[Late tick groups, then the frame is drawn]
```

The world time changes once, at the top, and stays the same for the rest of the frame. That detail is the whole bug.

The gun's tick decides when a shot starts by comparing the time of the press with the time now:

```cpp
const float After = static_cast<float>(FMath::Clamp(Now - NativeNextShotTime, 0.0, static_cast<double>(DeltaSeconds)));
const float Before = DeltaSeconds - After;
if (!UpdateNativeAction(Before)) return;
if (IsRoundChambered() && StartNativeAction(ENativeWeaponControl::Fire))
{
    UpdateNativeAction(After);
}
```

- **Press from a timer.** The timer runs after the actors of frame N-1. In frame N the clock has moved one frame, so `After` is a whole frame. The fire action starts and advances by that frame. Its time-0 event fires, and the round leaves along the barrel that was drawn in frame N-1.
- **Press from the input.** The controller reads the click early in frame N, and the gun ticks later in the same frame. The clock has not moved, so `After` is `0`. The fire action starts and advances by nothing.

And the action player does this with a zero advance:

```cpp
if (DeltaSeconds == 0.0) { GetSamples(OutStep.Samples); return true; }
// ...
// Events at this exact boundary become eligible only when time advances past it.
```

That rule is reasonable by itself: event times are half-open, and no time passed. But together with `After == 0` it means the `FiringBullet` event at time 0 waits for the next tick. By then the body has drawn the fire clip's first pose, the dip, and the round goes along that barrel.

### The fix

A fire action now advances at least a tenth of a millisecond in the tick that starts it:

```cpp
// the least time a new fire action advances in the tick that starts it:
// enough to pass its start events, too short to see
static constexpr float FireStartAdvance = 1.0e-4f;

UpdateNativeAction(CVarFireStartsRound.GetValueOnGameThread() ? FMath::Max(After, FireStartAdvance) : After);
```

The console variable keeps the old path available, which made the before and after measurable on demand. The change is in the shared gun code, so bots get it too. A bot whose controller pressed the trigger before the gun's tick had the same late round.

### Fix the probe too

The lab check passed because it pressed the trigger like this:

```cpp
// old: a world timer, which runs after the gun's tick
After(World, 3.0f + 2.0f * I, [Weak]() { if (AShooterCharacter* P = Weak.Get()) P->DoStartFiring(); });
```

Now it presses where a key does, before the actors tick:

```cpp
static FDelegateHandle Press;
Press = FWorldDelegates::OnWorldPreActorTick.AddLambda([Weak](UWorld* Ticking, ELevelTick, float)
{
    AShooterCharacter* Human = Weak.Get();
    if (Human && Human->GetWorld() != Ticking) return;   // another world's tick (the editor's)
    FWorldDelegates::OnWorldPreActorTick.Remove(Press);
    if (Human) Human->DoStartFiring();
});
```

With that probe, the old timing fails the check and the new timing passes it.

![Two target plots. Left: 6 shots with the old timing, clustered 8.5 MIL left and 2 MIL down. Right: 6 shots with the new timing, on the center.](/assets/img/scope-shot-timing/03-old-vs-new-timing.png)
_The same six presses before the actors tick. Left: the old timing. Right: with the fix._

### The numbers

| Case | Shots | Hits against the aim (MIL: right, up) |
| --- | --- | --- |
| My session before the fix | 131 | -7.9, -5.7 |
| Lab check, press from a timer (old probe) | 4 | -0.2, +0.1 |
| Lab, my mouse clicks, before the fix | 26 | -4.3, -2.9 |
| Lab, simulated key press, before the fix | 5 | -3.1, -1.6 |
| Lab, press before the actors tick, old timing | 6 | -8.5, -2.2 |
| Lab, press before the actors tick, new timing | 6 | -0.2, +0.3 |
| Lab, real fire-key presses, new timing | 5 | +0.1, +0.6 |
| My session after the fix (median range 76 m) | 22 | median +0.06, +0.31 |

With the old timing the round left 0.030 s after the press. With the new timing it leaves in the frame of the press.

![Two target plots. Left: 131 shots before the fix, 8 MIL left and 6 MIL down. Right: 22 shots after the fix, on the center.](/assets/img/scope-shot-timing/04-woods-before-after.png)
_The same rifle and scope in real play, before and after._

## Where it almost went sideways

### A passing check delayed the fix

The check for "in the hands, the round lands on the reticle" had been written one day earlier, for an earlier form of this same complaint. It found a real 0.7 MIL error, the fix brought it to 0.19 MIL, and the check went green. I kept playing and kept missing by 8 MIL. For a while the passing check counted as evidence that the rifle was fine and that the rest was drop past the zero distance, or my aim. I even asked whether wind moved the bullets. There is no wind in the game.

The check was not wrong about what it measured. It measured a press that no player can make.

### The agent misread its own log field

The first read of my session log was also wrong. The log has a field called `reticle_to_sight_mil`. The agent read it as "the reticle is drawn 8 MIL away from the true sight line" and told me the scope picture was misplaced. A fix cycle started on where the scope picture and its mount sit.

Two things stopped that. I pointed out that the rifle it used as the "good" comparison had iron sights and no scope, so it proved nothing about scopes. Then the agent opened the code that writes the field. The "reticle" in that name is the gun's own sight line at the moment of the trigger press. The field measures how far the gun moved between the press and the round. The scope picture was never in it.

A field name is a claim. Read the three lines that compute it before building a theory on it.

### Live patching crashed the editor

To add the lasers fast, the agent used Unreal's Live Coding to patch the running editor. The next Play session crashed with an access violation in an unrelated HUD function that already had a null check. A full rebuild with the editor closed fixed it, and every later change in this session used the full rebuild. It costs about a minute. A crash costs more, and it puts a false lead in the log.

### What I still do not know

- **Why the jump varied.** The same bug gave 2.6 MIL in one lab run, 4 MIL in another and 8 MIL in my long session. The dip is the fire clip's first pose against the pose the body held, and I did not find what changes its size. The fix removes the round from that frame, so the size no longer reaches the shot.
- **A small offset up.** After the fix, groups sit 0.3 to 0.6 MIL above the aim. My guess is one frame of sway between the two logged sight lines. It is a guess.
- **Other guns up close.** In the same session, another rifle landed a median of 1.5 MIL left and down at about 9 m. That is 1.3 cm, in fast shots with a lot of sway. I have not looked at it.

## Takeaway

Calling the same function is not the same as taking the same path. In a frame-based engine, where in the frame a call happens is part of its input: a timer, a console command and a key press run at three different moments, and state that depends on "what already ticked" will differ between them. A probe of a player action should enter where the player enters, through the input system or before the actors tick.

And when a person says the game is wrong and the check says it is right, plot the person's own data before anything else. Mine was a tight group of 131 shots in the wrong place. No amount of green could argue with that picture.

---

_Written with [Claude Fable 5.2](https://www.anthropic.com/claude) (`claude-fable-5-2`) via Claude Code._
