# Benchmarks

The median of 7 rounds, and in brackets the lowest and the highest round. One round is the median of
the samples of `blood bench`. Both versions ran in turns, in reversed order every other round, on
2026-12-26. No other measurement ran meanwhile, but it is a desktop PC in normal use, hence the high
outliers.

Intel Core i7-14700KF, pinned to one thread of a fast core, Windows 11, Blood 0.0.23, `-O3`.
The code is in [ecs_bench.blood](ecs_bench.blood). Run it with `blood bench`.

## Version 0.1.2 and 0.2.0

| | 0.1.2 | 0.2.0 |
|---|---|---|
| position += velocity, 10,000 entities | 10.8 us (10.6 us to 14.4 us) | 9.7 us (9.4 us to 14.2 us) |
| the same, 1,000,000 | 1.38 ms (1.04 ms to 1.86 ms) | 1.09 ms (1.03 ms to 2.46 ms) |
| 1,000,000, columns in different orders | 11.53 ms (5.96 ms to 20.32 ms) | 8.96 ms (7.29 ms to 12.87 ms) |
| the same after `align` | 1.20 ms (1.05 ms to 2.08 ms) | 1.14 ms (1.05 ms to 1.96 ms) |
| position += velocity for 100 of 10,000 | 183 ns (174 ns to 325 ns) | 181 ns (177 ns to 195 ns) |
| read one column of 10,000 | 4.6 us (4.4 us to 5.1 us) | 4.5 us (4.4 us to 4.7 us) |
| visit 100 tagged of 10,000 | 372 ns (359 ns to 387 ns) | 372 ns (362 ns to 738 ns) |
| look up 10,000 in scattered order | 22.4 us (22.2 us to 28.7 us) | 22.4 us (21.8 us to 39.1 us) |
| add and remove a component, 10,000 | 51.2 us (47.8 us to 56.3 us) | 50.9 us (48.7 us to 57.7 us) |
| spawn with two components and despawn, 10,000 | 129.6 us (123.4 us to 155.0 us) | 123.6 us (121.3 us to 139.2 us) |
| walk a tree of 10,000 | 91.5 us (89.7 us to 93.6 us) | 93.0 us (89.0 us to 105.7 us) |
| 1,000 events in, read once | 235 ns (230 ns to 298 ns) | 238 ns (231 ns to 315 ns) |
| position += velocity, position tracked, 10,000 | 11.6 us (11.0 us to 31.7 us) | 11.7 us (11.2 us to 11.8 us) |

0.2.0 has observers, and its `Events` come from `eventemitter`. In a world that nobody watches,
neither costs time that can be told from noise. None of these allocates once warm, and the memory of
the process at its peak is the same. `Entities` and each `Column` are 48 bytes larger, once for each
world; `Events` are not.

## Watched

| | 0.2.0 |
|---|---|
| position += velocity with a watched position, and take the 10,000 changes | 27.1 us (26.1 us to 43.8 us) |
| add and remove a watched component on 10,000 entities, and take the 20,000 changes | 80.7 us (80.1 us to 86.8 us) |

So a change costs about 1.5 ns to note and to take.

These two were left out of the comparison above. In one program with them, `1,000 events` takes
about 360 ns instead of 235, probably because the loop ends up in another place. It does so with the `Events` of
0.1.2, too. Differences of that size say nothing about the code in question.

## Tried and dropped

The first version with observers was 8% slower at spawning and despawning. What only watched and
tracked stores need is now in functions of its own, which are not inlined.
