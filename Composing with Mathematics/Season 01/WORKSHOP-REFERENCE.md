# Workshop reference

All examples are reproducible starting material, not recordings or claims of musical quality. Listen and choose during the sessions.

## Setup

- [Sequence Operator](https://ncg777.github.io/sequence-operator/) version 2026.12.31; [source](https://github.com/ncg777/sequence-operator). Cycle Generator was introduced in 2026.12.24. OrbitApply and SwappedOrbitApply come from ultra-mega-enumerator 2026.12.31.
- [GateRunner](https://ncg777.github.io/gaterunner/) and [manual](https://github.com/ncg777/gaterunner/blob/main/HELP.md). The documented features here are present in 2026.12.25; layout may evolve.
- CLI from a built Sequence Operator checkout. Run yarn build-tools if needed. Check node dist-tools/cli.js combine --help lists both OrbitApply combiners before filming. Use decimal integers; if a deployed browser build is cached, check versions before recording.
- Fountain: https://fountain.io/syntax/. NARRATOR dialogue is a suggested spoken track; action paragraphs are screen directions. Notes delimit what to verify rather than pre-scripted reactions.

## Shared material

```text
M (motif) = 1 0 4 2 0 8 16 0 32 4 0 2
R (onset mask) = 1 0 0 1 0 0 1 0 0 0 1 0
Bass = 1 0 0 0 4 0 0 0 16 0 0 0
H (chord palette) = 5 9 17 21 3 10 18 33 34 42 36 12
S (selector) = 0 4 8
sigma = 4 7 8 6 9 1 11 10 5 2 3 0
tau = 8 6 7 4 9 2 11 10 5 0 1 3
sigma^3 = tau^3 = 2 3 1 0 8 10 4 6 7 5 11 9
```

GateRunner melodic values are bitmasks, not MIDI notes or ordinal pitches. Start with 7-35.11 (C D E F G A B), where 1=C, 2=D, 4=E, 8=F, 16=G, 32=A, 64=B, 5=C+E, 0=no new attack; tails can continue. Register, note length and velocity are independent. A4=420 Hz is an optional consistent choice in internal audio; ordinary MIDI does not preserve this tuning or synth effects.

## CLI recipes

```sh
node dist-tools/cli.js cycle --size 12 --digits "42 7 3"
node dist-tools/cli.js cycle --size 12 --digits "42 7 4"
node dist-tools/cli.js cycle --size 12 --describe --json
node dist-tools/cli.js permutation-power --permutation "4 7 8 6 9 1 11 10 5 2 3 0" --exponent 3
node dist-tools/cli.js permutation-power --permutation "8 6 7 4 9 2 11 10 5 0 1 3" --exponent 3
node dist-tools/cli.js permute-blocks -s "1 0 4 2 0 8 16 0 32 4 0 2" -p "4 7 8 6 9 1 11 10 5 2 3 0"
node dist-tools/cli.js permute-blocks -s "1 0 4 2 0 8 16 0 32 4 0 2" -p "8 6 7 4 9 2 11 10 5 0 1 3"
node dist-tools/cli.js combine -x "1 0 4 2 0 8 16 0 32 4 0 2" -y "4 7 8 6 9 1 11 10 5 2 3 0" -c SwappedOrbitApply -o X
node dist-tools/cli.js combine -x "4 7 8 6 9 1 11 10 5 2 3 0" -y "0 4 8" -c OrbitApply -o X
node dist-tools/cli.js combine -x "5 9 17 21 3 10 18 33 34 42 36 12" -y "4 9 5 9 2 1 2 8 7 8 5 10 5 1 3 1 7 6 7 10 11 10 3 0 3 6 4 6 11 9 11 0 2 0 4 8" -c Apply -o X
node dist-tools/cli.js combine -x "1 0 0 1 0 0 1 0 0 0 1 0" -y "4 7 8 6 9 1 11 10 5 2 3 0" -c SwappedOrbitApply -o X
```

Permute Blocks uses out[i] = in[p[i]] for equal lengths. It reads from indices, rather than moving source i to destination p[i]. Use the inverse when you intend the latter. Longer inputs are split into blocks; unequal lengths and repeated values complicate musical period. 12-position full cycles number 11! = 39,916,800. Hierarchy radices 10,395 * 120 * 32; locks on first two coordinates leave 32 alternatives sharing the cube (and hence its powers). The shared cube has order 4, the sixth power order 2; sigma and tau order 12.

SwappedOrbitApply with operation X: fixed X values, valid permutation Y; each successive power of Y indexes into X. Starts at power 1 and includes the identity once as the last row. With 12 values and 12-cycle, 144 outputs. All twelve M rows are distinct here, but repeated values could shorten a musical period.
```text
0 0 32 16 4 0 2 0 8 4 2 1
4 0 8 2 4 0 1 2 0 32 16 0
4 2 0 1 32 0 0 16 0 8 2 4
32 16 0 0 8 2 4 2 0 0 1 4
8 2 0 4 0 16 4 1 2 0 0 32
0 1 2 4 0 2 32 0 16 0 4 8
0 0 16 32 0 1 8 4 2 2 4 0
0 4 2 8 2 0 0 4 1 16 32 0
2 4 1 0 16 4 0 32 0 2 8 0
16 32 0 0 2 4 0 8 4 1 0 2
2 8 4 0 1 32 2 0 4 0 0 16
1 0 4 2 0 8 16 0 32 4 0 2
```
Tau alternative:
```text
32 16 0 0 4 4 2 0 8 1 0 2
8 2 0 4 1 0 2 0 4 32 16 0
4 2 0 1 32 0 0 16 0 8 2 4
0 0 16 32 8 0 4 2 0 4 2 1
0 4 2 8 4 16 1 2 0 0 0 32
0 1 2 4 0 2 32 0 16 0 4 8
16 32 0 0 0 2 8 4 2 0 1 4
2 8 4 0 0 0 4 1 2 16 32 0
2 4 1 0 16 4 0 32 0 2 8 0
0 0 32 16 2 1 0 8 4 2 4 0
4 0 8 2 2 32 0 4 1 0 0 16
1 0 4 2 0 8 16 0 32 4 0 2
```

OrbitApply with operation X: X is a valid permutation, Y is fixed selector (may repeat indices). The operation receives selected value and original index; lookup wraps modulo length. Operation X returns the selected value, Y returns original index. Apply is one non-orbit indexed lookup. Do not confuse permutation orbit numbers (ranks) with the orbit's actual maps. Expected triples from OrbitApply:
```text
4 9 5
9 2 1
2 8 7
8 5 10
5 1 3
1 7 6
7 10 11
10 3 0
3 6 4
6 11 9
11 0 2
0 4 8
```
Apply H to flattened indices:
```text
3 42 10
42 17 9
17 34 33
34 10 36
10 9 21
9 33 18
33 36 12
36 21 5
21 18 3
18 12 42
12 5 17
5 3 34
```
To align three chord attacks/12-step bar with the melody use explicit four-slot expansion (one attack and three zeros; set note gate separately):
```text
3 0 0 0 42 0 0 0 10 0 0 0
42 0 0 0 17 0 0 0 9 0 0 0
17 0 0 0 34 0 0 0 33 0 0 0
34 0 0 0 10 0 0 0 36 0 0 0
10 0 0 0 9 0 0 0 21 0 0 0
9 0 0 0 33 0 0 0 18 0 0 0
33 0 0 0 36 0 0 0 12 0 0 0
36 0 0 0 21 0 0 0 5 0 0 0
21 0 0 0 18 0 0 0 3 0 0 0
18 0 0 0 12 0 0 0 42 0 0 0
12 0 0 0 5 0 0 0 17 0 0 0
5 0 0 0 3 0 0 0 34 0 0 0
```

Rhythm R orbit (four onsets per row):
```text
0 0 0 1 0 0 0 1 0 0 1 1
0 1 0 0 0 0 1 1 0 0 1 0
0 1 0 1 0 1 0 1 0 0 0 0
0 1 0 0 0 1 0 0 1 0 1 0
0 0 1 0 0 1 0 1 1 0 0 0
0 1 1 0 0 0 0 0 1 1 0 0
0 0 1 0 1 1 0 0 0 1 0 0
1 0 0 0 1 0 0 0 1 1 0 0
1 0 1 0 1 0 0 0 0 0 0 1
1 0 0 0 0 0 1 0 0 1 0 1
0 0 0 1 1 0 1 0 0 0 0 1
1 0 0 1 0 0 1 0 0 0 1 0
```

For the rhythm experiment use separate one-voice drum tracks (one bit per lane) to avoid relying on default kit order. Fixed kick hits at indices 0,3,6,9; orbit R selects shaker/rim attacks. In a two-lane 1-bit kit, 1 and 2 activate lane 0 and 1; 3 both. With 2 bits, full hits are 3 and 12 respectively. Check lane order and bit width before pasting.

## Timing and final arrangement

GateRunner's Playback numerator = quarter-note beats per bar; denominator = subdivisions per beat, not conventional time-signature denominator. Set numerator 4, denominator 3, 96 BPM throughout the controlled demo. 12 steps = 4 beats = 2.5 sec; 144 = 12 bars = 30 sec. Comparing denominator 4 at the same BPM is a different timing experiment (12 steps = 3 beats).

Make a 48-bar, two-minute piece: all tracks the same duration, no extra delays/padding or section overrides (12-step loops repeat 48 times; 144-step loops repeat 4 times). Track order bass, pad, arp, orbit rhythm, accent. Track Activation (B) 3 11 31 3 splits the full loop into four equal 12-bar sections: bass+pad; add rhythm; all; return to bass+pad. Recalculate masks if order changes. For chord track use expanded H orbit; test audible duration and set gate. Stop/restart after editing prepared playback. Add movement gradually and leave headroom. Export preset and WAV; MIDI optional. Listen to exports before calling a section finished.

## Source and verification

- https://github.com/ncg777/sequence-operator/blob/main/README.md
- https://github.com/ncg777/sequence-operator/blob/main/src/cycleEnumeration.ts
- https://github.com/ncg777/sequence-operator/blob/main/src/cli.ts
- https://github.com/ncg777/sequence-operator/blob/main/src/patch/nodes.ts
- https://github.com/ncg777/ultra-mega-enumerator/blob/main/src/Numbers.ts
- https://github.com/ncg777/ultra-mega-enumerator/blob/main/src/objects/Sequence.ts
- https://github.com/ncg777/ultra-mega-enumerator/blob/main/spec/objects/Sequence.spec.ts

The checked-in cycle module was executed on Node 24 to verify the two full cycles, hierarchy, and shared cube. Orbit rows and lookups were independently calculated following source and tests. Full CLI and browser playback are recording preflight, not verified auditions.

## Session log template

Episode / date:
Software version and patch/preset name:
Question and invariant:
Input values, coordinates and exact outputs:
Pitch set, tuning, timing, register, sound:
A, B, and rejected alternatives:
What I heard, and why I chose:
Exports (preset/patch, original WAV, optional MIDI):
Chapter times measured after recording:
Accurate creative/tool/AI credits and any relevant distribution or platform disclosure:
