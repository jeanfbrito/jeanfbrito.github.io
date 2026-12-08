---
title: "Forty Unreal Bots on a Frame Budget"
date: 2026-12-08 15:13:02 -0300
categories: [Game Development, Unreal Engine]
tags: [unreal-engine, game-development, debugging, benchmarking, pitfalls, tuning, claude-code]
description: "Forty bots in Unreal took 1.78 ms each frame and hitched up to 400 ms. A think tick, a job queue and one fixed preload list took the worst step under 10 ms."
pin: false
math: false
mermaid: false
---

My Tarkov-like Unreal project runs about 40 bots on a forest map. Each bot sees, hears, picks cover, walks paths and aims through the same body rules as the player. The bot brain took 1.78 ms of game-thread time in each frame. That is a lot, but it was not the real problem. The real problem was the long frames: one cover search took 102 ms, and one bot spawn took 409 ms. At 60 FPS a frame has 16.7 ms. A single 400 ms frame is a visible freeze.

This post is about how I split that work. The body runs each frame. The mind runs on a slower tick. The heavy queries go to a job queue. Then a last freeze turned out to be a preload list that had drifted from the code it was supposed to serve.

## The setup

The bot is a normal `ACharacter` with an AI controller. A small brain with priority layers runs on top of a StateTree. The model is the SAIN mod for SPT. Before this work, the controller ran all of it in its tick. That was the senses, the layer choice, cover search, path requests and the turn of the body.

The first step was not a fix. It was a way to see the cost. Each part of the tick got a named scope that counts calls, total time and the longest single call:

```cpp
{
    BOT_STEP(TEXT("Cover.Finder"), -1.0f);
    FindCover(...);
}
```

A console command writes the counters to JSON for a fixed time. A script starts a headless game on the forest map, waits for a warm-up, records 90 s and writes an HTML page:

```bash
Scripts/py Scripts/bot_report.py --run --seconds 90 --warmup 9
```

I also added a `--set` option that runs console commands before the capture, so an A/B test is two calls on one build:

```bash
Scripts/py Scripts/bot_report.py --run --set "ut.Bots.ThinkHz 0"
Scripts/py Scripts/bot_compare.py old=a.json new=b.json
```

The first capture (37 bots, 4867 frames) showed two kinds of cost. One kind was a lot of small work each frame: the turn of the body, the senses, the layer choice. The other was a few rare, very long calls. One was a synchronous path search with no cost limit. The other was the cover search, with its overlaps, line traces and path checks.

## What worked

### A think tick for the mind, every frame for the body

The body must move each frame, or the animation and physics look wrong. The mind does not. Senses, the track list of enemies and the choice of layer now run 10 times a second. Each bot has its own phase, so 40 bots spread over the frames, not all in one.

A calm bot that is farther than 150 m from each player thinks 4 times a second. A hit, a near miss, a perception event or a change of mind wakes the bot on the next frame. So a bot that is shot does not wait for its tick.

At 10 Hz the worst added delay is 100 ms. When I first asked myself whether 50 ms was too slow for a bot, the answer was no. A human visual reaction is usually slower than that, and these bots should miss and react like humans, not like an aimbot.

### A job queue for cover

The cover search was the largest source of long frames. It now runs as a job. An async overlap finds candidate points. Async line traces test each point against the enemy. `FindPathAsync` finds the path to each point. The queue starts at most 4 jobs in each frame. The bot keeps all of its other layers while the job runs. It shoots, it moves, it talks.

One rule needed care. A bot must not pick a cover point from an old search. A choice now uses only points that are less than 0.5 s old. At the start of a fight, there are no fresh points yet, so the bot waits for the first job to publish. During that wait, the other layers still run.

### A cost limit on each synchronous path

Some moves still use a synchronous path search, through `MoveTo`. With no limit, a search to a goal that the bot cannot reach explores the whole nav mesh. I overrode `FindPathForMoveRequest` to set a cost limit of 4 times the straight distance, with a minimum of 30 m. That alone removed the 102 ms calls.

### A slower turn for a sleeping body

Each turn of the pawn writes the kinematic bones to physics. That cost about 39 µs for each bot in each frame. A calm bot that no player can see now turns its body 20 times a second, not 60.

There is a second option, which is to defer the bone update. It is cheaper, but a bullet can then test bones that are one frame old. That changes what a hit means for every human, the player included, so it stays off until I decide. In this project, player and bots share all body rules, and a change to those rules is a design choice, not a performance switch.

### The result

| Measure | Before | After |
| --- | --- | --- |
| Bot brain, ms per frame | 1.78 | about 1.0 to 1.4 |
| Longest single step | 102 ms | under 1 ms |
| Worst bot spawn | 409 ms | 9.3 ms |

The brain number is a range because captures are noisy (see below).

## Where it almost went sideways

### The captures disagreed with each other by up to 50 %

Two captures of the same build differed by up to 50 % in their totals. The fights are different each run: a bot that sees an enemy runs more code than a bot that walks. The fix was to stop reading totals. I compared microseconds per call and the longest call of each step. Those numbers were stable across runs. A total can tell you that something changed, but it cannot show which step changed.

### Async queries come back one frame late, and some cannot be stopped

Two engine facts set the shape of the job queue (UE 5.8):

- `QueryTraceData` and `QueryOverlapData` return only the results of the previous frame. A job that does an overlap, then traces, then a path, takes at least three frames. That is fine at 10 Hz, but the design must count frames, not assume a same-frame answer.
- `AbortAsyncFindPathRequest` cannot stop a path search that has already started. When a newer job replaces an old one, the old result still arrives. The job must check that the result still belongs to the current job and drop it if not.

### The last freeze was not where I looked

After all of that, the worst frame was a bot spawn: 409 ms. The spawn queue already created one bot every 0.25 s, and only after a background list of assets was in memory. So I asked the obvious question: should the spawn not already run off the main thread?

It cannot. `SpawnActor` must run on the game thread in Unreal. Only the asset loads can run in the background, and they already did. So something in the spawn was still loading from the disk.

My first guess was wrong. A scav bot builds its kit two times, first as a generic human, then again when it gets its side. That looked wasteful. I added steps around both builds, and they cost 0.2 to 0.5 ms. The second guess was the spawn of the gun actors. That cost 0.4 ms. I split the step again and again, one level for each capture:

| Step | Average | Longest |
| --- | --- | --- |
| Spawn of the bot actor | 13.5 ms | 409 ms |
| Spawn of the gun actors | 0.4 ms | 0.7 ms |
| Activation of a gun | 5.7 ms | 398 ms |
| Hit effect preload, inside the activation | 5.6 ms | 398 ms |

The average of 5.6 ms was misleading. It was one call of 398 ms, and about zero for every other call. When a gun goes to a hand for the first time, it preloads the hit effects of its caliber. Then the first shot does not wait for the disk. That preload had a guard: once for each caliber size. So it ran once, early, and slowly.

Next I added a log line with the load time of each asset over 20 ms. It showed 24 Niagara systems at 30 to 130 ms each, all in one frame. They were the hit effects of 8 surfaces: asphalt, gravel, tiles, mud, rock, water, plastic and planks.

Those 8 surfaces were added to the surface enum later, for footstep sounds. The code that preloads the effects at gun activation walks the whole enum. The background list that the spawn queue waits for walked the enum only up to `Flesh`:

```cpp
// before: stopped at Flesh
for (uint8 Surface = 0; Surface <= uint8(EBallisticSurface::Flesh); ++Surface)

// after: the whole enum, as the gun activation does
const UEnum* Surfaces = StaticEnum<EBallisticSurface>();
for (int32 Index = 0; Index < Surfaces->NumEnums() - 1; ++Index)
```

The list grew from 76 to 118 assets. The worst spawn went from 409 ms to 9.3 ms, and no effect loaded from the disk after the map load.

The bug was not in either loop alone. Each loop did its job when someone wrote it. The list was a copy of the range of another loop, in another file, and the copy did not follow when the enum grew. So the fix also has a test that compares the two. For each surface and size, the background list must hold the path that the gun activation loads. When the next surface goes into the enum, the test fails before a player sees a freeze.

### A small one: I lost track of a background run

During the spawn work I started one capture with a plain `&` at the end of a shell chain, so no tool tracked it. When I killed part of the chain, the next command in it started a headless game. That game held the log file, and the next real capture refused to start. Then `tasklist` showed the process as alive after it had already exited. PowerShell `HasExited` said `True`. Long jobs now go only through the tracked background option of the agent harness, never through `&`.

## What is still open

- The bones-one-frame-old option stays off until I decide on the hit rule.
- The report should show the think rate of each bot by its state of mind.
- Each rate needs its own tuning. The first example is the door check. It runs 5 times a second for each bot, but it costs only 0.01 ms per frame today, so it is low on the list.
- A spawn still costs about 5 ms. Almost all of it is the engine `SpawnActor` for the body and 1 or 2 guns. A pool of spawned bots could remove it, but at one spawn every 0.25 s it is not worth the work yet.

## Takeaway

Read the longest call of each step, not the average or the total. A freeze is one call, and an average hides it. When one step is slow, split it until one call is left, then log what that call loads. And when a list copies the range of a loop in another file, give it a test that compares the two. The next person to add a value will not know that the list exists.

---

_Written with [Claude Opus 5.5](https://www.anthropic.com/claude) (`claude-opus-5-5`) via Claude Code._
