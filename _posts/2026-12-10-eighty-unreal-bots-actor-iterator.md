---
title: "Eighty Unreal Bots: 27 to 50 FPS From One Lookup"
date: 2026-12-10 23:28:05 -0300
categories: [Game Development, Unreal Engine]
tags: [unreal-engine, game-development, benchmarking, debugging, pitfalls, tuning, claude-code]
description: "80 bots on a big Unreal map ran at 27 FPS. Path limits, calm think times and a class lookup in place of TActorIterator gave 49.8 FPS."
pin: false
math: false
mermaid: false
---

My Tarkov-like Unreal project now has a big map with 36,113 actors. With 80 bots on it, the game ran at 27 FPS in my bot report run. The frame graph had spikes up to 144 ms. I expected the cost to be in the "smart" parts: path search, the environment queries, the line traces of sight. Most of it was not there. The largest single cost was a loop that asked "which humans are on this map?", and it took 432 µs each time it ran.

This post covers one evening of work on that problem. It shows what I measured and which fixes worked. It also shows three wrong turns on the way.

## The setup

The bots are normal `ACharacter`s with an AI controller. A small brain with priority layers runs on top of a StateTree. The model for the behavior is the SAIN mod for SPT. A bot knows only what it saw or heard. The player and the bots share the same body rules: recoil, sway and wounds apply the same way to both.

In an [earlier post]({% post_url 2026-12-08-forty-unreal-bots-frame-budget %}) I added named timing scopes to each step of the bot tick. A script starts a headless game, records the counters and writes an HTML report. That tool did all the measurement here:

```bash
Scripts/py Scripts/bot_report.py --run --map /Game/Maps/bigmap/bigmap \
  --full --scavs 80 --war 0 --warmup 60 --seconds 60
```

Each step in the report has calls per second, microseconds per call and the self time. I compare runs in "milliseconds of step time per second of play". That unit stays fair when two runs get different frame counts.

## Step 1: path tests with no cost limit

The first problem came from the roam query. Unreal's EQS pathfinding test (`UEnvQueryTest_Pathfinding`) searches a full path to each candidate point. That search has no cost limit. On a big map one query could compute for 113 ms, and the worst EQS frame took 32.4 ms with 26 bots.

The engine test ignores the query cost limit. So I wrote a subclass that runs one synchronous search per item, with a cost limit. It is the limit that my bot moves already use: 4 times the straight distance, at least 30 m. A custom `UEnvQueryManager` swaps the engine test for mine in each query instance.

Results with 26 bots on the big map:

| Measure | Before | After |
|---|---|---|
| Worst EQS frame | 32.4 ms | 2.4 ms |
| Worst query compute | 113 ms | 2.0 ms |
| Frame p95 | 26.6 ms | 21.7 ms |
| Worst frame | 74.7 ms | 57.8 ms |

In a forest fight with the limit on and off, the worst roam compute went from 149.6 ms to 1.4 ms.

There was a trap. The first version swapped the test only in new cache entries. The first query of each asset still ran the engine test, because the manager had already copied the asset into a running query. That showed as 19 to 23 ms spikes at exactly t = 12 s. The fix was to swap the test in the running queries too.

## Step 2: bots in a fight think first

The same manager now orders the queries. A query from a bot in a fight goes to the front. A query from a calm bot waits 1 to 3 s first. That is "think time", and it also matches how a person stands for a moment before they pick where to walk. In the fight test the fight queries got their result in 5 ms (p50). The calm queries got theirs in 1.8 s, as planned.

## The agent's first wrong turn

The queue was my idea: bots in a fight get their paths first, and calm bots wait. The agent (Claude Code) built it in front of an async path helper from an earlier session. It did not first check that any bot move used that helper. None did. Every move went through the synchronous `MoveTo` of the StateTree task. So the fight test showed no queue rows at all.

The idea was right. The mistake was in the check before the build, and then in the conclusion. The agent reverted the queue and wrote "not needed" in the notes. A queue on a code path that nothing calls does nothing. That does not make the queue useless. I asked what happens with 80 bots, and the trace answered: two synchronous path searches of 13 to 15 ms each. The true statement was "the queue is not connected", not "the queue is not needed".

The lesson for agent work: before you build on a helper, find its callers. Before you call a feature useless, check that the test reached it. The async path work then went to a separate branch, with one mechanism that makes the StateTree moves search in the background too.

## Step 3: measure 80 bots, step by step

At 80 bots the frame time was p50 60.5 ms and p95 87.5 ms in an Insights capture. Insights tracing adds cost. The bot report run without it gave 27.2 FPS. The bot AI took 29 ms of game thread time per frame. Path search was only 0.5 ms of it. The top steps were these:

| Step | ms per frame | Calls per s | µs per call |
|---|---|---|---|
| Sight look | 5.91 | 379 | 426 |
| Bot tick (self) | 3.60 | 2180 | 46 |
| Look at bodies | 1.94 | 127 | 416 |
| Loot scan | 1.31 | 25 | 1405 |
| Friend check (eat and drink) | 0.45 | 28 | 444 |
| Door check | 0.10 | n/a | 8 |

The door check that I suspected was cheap at 8 µs. Most of the cost was in checks that ran too often on bots with nothing to do.

## Step 4: calm bots check less often

A calm bot saw no enemy and heard no shot. It does not need to look for loot each second. I gave calm bots longer intervals, each one a console variable:

| Check | Calm interval |
|---|---|
| Loot scan | 6 s |
| Look at bodies | 1.5 s |
| Friend check | 3 s |
| Eyes (sight update) | 0.25 s |

When a calm bot sees or hears something, its mind state changes and it goes back to the full rate at once. The cost per second of play fell:

| Step | Before (ms/s) | Calm intervals (ms/s) |
|---|---|---|
| Sight | 162 | 108 |
| Look at bodies | 53 | 21 |
| Loot scan | 36 | 17 |
| Friend check | 12 | 6 |

The run with this change shared the machine with another build. That run got 1233 frames against 1635. So I compared time per second of play, not FPS.

## Where my guess went wrong

After the intervals, sight still cost 443 µs per look. The ray traces took 4 µs. The agent guessed that the cost was the bone positions of the target, which the code computed before it checked the view cone. So it added a whole-body gate: if the bounding sphere of the body is fully outside the view cone, skip all its points.

I wrote a unit test for the gate first: 4,000 random spheres, 64 sample points each. The test fails if the gate skips a sphere that has a point in view. To prove the test works, I removed the angle margin from the gate. The test failed on case 24, as it should.

Then I ran the 80 bot report again. Sight: 439 µs per look. The gate was right and saved almost nothing. The guess was wrong.

## Step 5: the real cost was a loop

Three checks had almost the same cost per call: sight 439 µs, look at bodies 435 µs, friend check 474 µs. Each one does different work. The only thing they share is the first line:

```cpp
for (TActorIterator<AShooterHuman> It(GetWorld()); It; ++It)
```

So I timed only that loop with a small console command on the 80 bot map. I compared it with `GetObjectsOfClass`, which reads the object system's index of objects by class:

```text
BOTPERF_ITER: 432.0 us per TActorIterator walk, 81 humans;
GetObjectsOfClass 1.3 us, 81 objects; 36113 actors in the world
```

The same 81 humans: 432 µs one way, 1.3 µs the other way.

The reason is in `EngineUtils.h`. In an editor build (`#if WITH_EDITOR`), the `FActorIteratorState` constructor gets the objects of the class. Then it copies every actor of every loaded level into an array and intersects the two. The comment says it does this because the editor can hold many worlds at once. On a map with 36,113 actors, that copy is the 432 µs.

The fix is a small helper that asks the class index and keeps only the actors of this world:

```cpp
template <typename T>
TArray<T*> Of(const UWorld* World)
{
    TArray<T*> Actors;
    if (!World) return Actors;
    TArray<UObject*> Objects;
    GetObjectsOfClass(T::StaticClass(), Objects, true,
        RF_ClassDefaultObject | RF_ArchetypeObject, EInternalObjectFlags::Garbage);
    for (UObject* Object : Objects)
    {
        T* Actor = static_cast<T*>(Object);
        if (IsValid(Actor) && Actor->GetWorld() == World && !Actor->IsActorBeingDestroyed())
            Actors.Add(Actor);
    }
    return Actors;
}
```

The world filter matters: in Play in Editor, the editor world and the play world both hold a copy of each actor.

There were 49 loops like this in game code, over humans, bots, doors, loot containers and spawners. A script changed the loops that had the plain form, and I changed the two loot loops and one spawner loop by hand. To stop new ones, a check script fails on any `TActorIterator<SomeClass>` outside the dev and test folders. On the old commit it reports 49. On the new one it reports 0.

## The result

Same map, same 80 bots, same 60 s capture:

| Step | Start | Calm intervals + body gate | Class lookup |
|---|---|---|---|
| FPS | 27.2 | 34.0 | 49.8 |
| All bot steps (ms per s of play) | 452 | 359 | 227 |
| Sight look (µs per call) | 426 | 445 | 14 |
| Look at bodies (µs per call) | 416 | 435 | 4 |
| Friend check (µs per call) | 444 | 474 | 37 |
| Loot scan (µs per call) | 1405 | 1297 | 215 |

The 132 tests that this change can reach passed, except one ammo data test that already failed before it.

## Where the explanation went wrong

The agent first explained it as "`TActorIterator` walks every actor of the world". I asked how the class lookup works. To answer, it read the engine source, and found the full copy only inside `#if WITH_EDITOR`. A packaged game asks the class index directly, which is the fast path.

So the 27 to 50 FPS gain is real in the editor, in Play in Editor, in my headless runs and in automation tests. I play and measure in those builds. In a packaged game, this part was probably fast already. I did not measure a packaged build, so that is a reading of the source, not a number. The fix is still correct in both builds, and the check script keeps the slow form out of the code.

## What is next

The largest step now is the bot tick's own code at 147 ms per second of play, 38 µs per bot per frame. Then come movement and animation, which only Insights shows. Most of that cost is on bots that are far away or calm.

The async path branch also had its first run. With 80 bots, the synchronous path search is gone from the game thread. Before, it ran 30 times per second, and the worst call took 7.2 ms. Now the worst path step on the game thread takes 76 µs, and a path comes back 2 frames after the request (on average). The FPS did not go up: 47.7 against 49.8, which is in the noise of two runs. This change removes rare long frames. It does not change the average frame. A movement probe counts bots that walk backward while they move to cover. With async paths on, it went over its 10% limit in the first three runs, so I suspected the 2 frames that a bot waits for its path. More runs showed that this was luck. Over alternating runs, 11.1% of samples were backward with async paths off (33 of 297) and 11.5% with them on (48 of 417). One run swings from 0% to 19% in both modes. The backward walk is an older problem in the cover moves, and async paths stay on. When a check sits near its limit, compare pooled counts from alternating runs, not one run.

## Takeaway

When several unrelated checks cost almost the same per call, look at what they share, not at what they do. Here, the shared first line cost more than all the work after it. Time that one line alone before you make the work after it faster.

---

_Written with [Claude Opus 5.5](https://www.anthropic.com/claude) (`claude-opus-5-5`) via Claude Code._
