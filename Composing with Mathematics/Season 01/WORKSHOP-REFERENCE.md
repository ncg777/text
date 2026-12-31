# Workshop reference — expanded season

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

For the introductory orbit rhythm experiment use separate one-voice drum tracks (one bit per lane) to avoid relying on default kit order. Fixed kick hits at indices 0,3,6,9; orbit R selects shaker/rim attacks. In a two-lane 1-bit kit, 1 and 2 activate lane 0 and 1; 3 both. With 2 bits, full hits are 3 and 12 respectively. Check lane order and bit width before pasting.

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

## Cross-tool workflow and representation contract

| Object | Representation | Where it belongs |
| --- | --- | --- |
| Pitch-class set | actual distinct pitch classes modulo 12; concrete Forte suffix | KComplexExplorer |
| Relative pitch selection | integer mask over chosen ordered global collection | GateRunner melodic track |
| Ordinal pitch index | 0-based index into explicit pitch/palette list | Sequence Operator Apply / bounded walks |
| Packed rhythm digit | MSB-first digits per beat, binary/octal/hex | Rhythm Navigator |
| Rhythm onset vector | 0/1 per pulse in time order | Rhythm Navigator analysis / Sequence Operator |
| Packed drum step | LSB first for lane 0; 1-bit or multi-bit velocity fields | GateRunner rhythmic track |
| Arrangement mask | nonnegative integer, LSB first for ordered track 0 | GateRunner B |
| Ternary contour | −1/0/+1 or packed balanced ternary | Sequence Operator; remap to pitch or motion before rendering |
| Permutation map | zero-based bijection; read source at output position's listed index | Sequence Operator |
| Harmonic matrix | rows = voices/strands, columns = time cells | KComplexExplorer |
| Rhythm matrix | rows = rhythm strings, columns = equal-length segments | Rhythm Navigator |

Rhythm Navigator effective steps per quarter = digits-per-beat × bits-per-digit, before time scaling in Combined sequence. GateRunner denominator already counts steps per quarter. Combined sequence displays effective denominator and ordered lane labels. The GateRunner supported denominator is 1–16; if the combined grid exceeds it, use separate tracks, MIDI, or redesign the clocks rather than forcing an invalid denominator. Check pulse order explicitly: decimal masks and grouped rhythm digits have different semantics.

KComplexExplorer Polychord bitmask uses k positions per octave (k = global PCS cardinality); column tokens are stacked in order with shifts by i*k bits. It silently skips pitches outside the selected upper bound. Ensure every cell is contained, use same ordered concrete set in GateRunner, and ensure representable integer and audible register ranges. MIDI export does not embed GateRunner internal reference tuning, generators or effects.

## Sequence Operator additional worked examples

Run from a built checkout. The Combiner is the pairing/enumeration rule; the Operation is a function on each selected pair and may emit more than one value.

| Combiner, operation, x, y | Expected result |
| --- | --- |
| Recycle / Or / 1 2 4 / 8 16 | 9 18 12 17 10 20 |
| Divisive / Or / 1 2 4 / 8 16 | 9 9 10 18 20 20 |
| Product / Or / 1 2 4 / 8 16 | 9 17 10 18 12 20 |
| SwappedProduct / Or / 1 2 4 / 8 16 | 9 10 12 17 18 20 |
| Triangular / Or / 1 2 4 / 8 16 32 | 9 10 18 12 20 36 |
| SwappedTriangular / Or / same | 9 17 18 33 34 36 |
| Mixed Radix / Multiply / 2 3 / 1 4 | 0 1 4 5 8 9 |
| Apply / X / 1 2 4 8 / 0 2 2 3 1 | 1 4 4 8 2 |
| Recycle / ProjectBits / 0 1 2 3 4 5 6 7 / 21 | 0 1 4 5 16 17 20 21 |
| Recycle / Bits / 13 / 4 | 1 1 0 1 |
| Recycle / Bits / 13 / -4 | 1 0 1 1 |
| Recycle / Trits / 5 / 3 | 1 -1 -1 |
| Recycle / ExpandBits / 5 / 1 | 34 |
| Recycle / ExpandBitsFill / 5 / 1 | 51 |
| Recycle / DeBruijn / 2 / 3 | 0 0 0 1 0 1 1 1 |
| Convolution / Add / 1 2 3 / 4 5 | 13 12 14 |

CantorIntervalBinaryNumber constructs packed patterns via a Cantor-decoded interval and step count: x=8,y=42 decodes to interval +1 and six placements, output 63; x=8,y=19 decodes to interval −1 and four placements, output 240. Decode time order with Bits width −8. Negative x complements the finite window. For basic arithmetic control, also experiment with Min, Max, Distance, GCD, LCM and comparisons (Equal, NotEqual, LessThan, GreaterThan etc. yield 0/1). Avoid RandInt if exact reproducibility is required; record actual output when using it. Most multi-output operations are flattened into one sequence. Mixed Radix should use small, strictly positive nonzero radices in workshops; size is the product.

Binary sign/width: signed-magnitude digits, positive width MSB-first, negative width reversed, truncation to explicit width, not native JS two's complement. Bitwise logical functions infer width independently per pair. Use explicit universe masks for complements. ProjectBits deposits low compact-selector bits at set positions of reference mask in increasing bit order; distinct from And.

Ternary single-digit table, row and column order −1,0,+1:
```
TritCons       TritAny        TritSum
-1  0  0      -1 -1  0       1 -1  0
 0  0  0      -1  0  1      -1  0  1
 0  0  1       0  1  1       0  1 -1
```
TritAnd=min, TritOr=max, TritMul=product; corresponding N forms negate these tables, including TritNcons and TritNany. TritSum wraps per digit, no carries. Multi-trit operations use balanced ternary then repack. Unary Tritwise operators include Buf, Not, Abs and positive/negative/zero selectors; inspect current CLI --help names. PermuteBits/PermuteTrits use encoded permutation numbers of the lower digits; negative code reverses permutation list, not automatically the inverse.

## Rhythm Navigator predicate catalogue

The nested GUI predicate tree supports AND/OR; CLI comma-separated filters are AND only. Empty groups act as no filter. Shadow-contour isomorphic depends on contour options, but metrical predicates have their own explicit definitions.

| Exact predicate ID | Structural test |
| --- | --- |
| isomorphic | canonical and shadow canonical contour compare under selected invariances |
| maximallyEven | all cyclic spans of consecutive IOIs have floor/ceil proportional lengths |
| rop23 | even cycle, all IOIs 2 or 3, no half-arc, at least two onsets |
| odd-intervals | even cycle, odd IOIs, no half-arc, at least two onsets |
| no-antipodes | no pair separated by half a cycle; odd lengths pass |
| lowEntropy | Shannon natural-log entropy of circular IOIs below length-dependent bound |
| noGaps | contiguous nonzero bins in interval vector, not contiguous onsets |
| relativelyFlat | no gaps, positive bins within half of implementation's mean |
| duplePartitioned | forward/reverse IOI increases allowed only after power-of-two cumulative sum |
| erdosDeep | nonzero interval count multiplicities are exactly 1..k−1 |
| winogradDeep | all interval vector counts distinct, including zeros |
| reflectionSymmetric | some cyclic reflection preserves onset set |
| primitive | no proper nonzero rotational symmetry |
| metricalConflict | h1*h2*h3<0 in natural Walsh order, length 2^m≥4; invariant to rotation |
| sharedOmission | b divisible by 4, no attack at b, attacks at b−1 and b−2; fixed origin, length 2^m≥4 |

Examples: [2,2,3,3] span condition fails vs [2,3,2,3] passes. Onsets 0,3,6 over 8: tresillo passes maximallyEven, rop23, no-antipodes and metricalConflict. Shared omission 11110000 passes, 11100100 fails. Treat predicates as structural, not a perceptual ranking. Source: https://github.com/ncg777/rhythm-navigator/blob/main/src/utils/predicates.ts and https://github.com/ncg777/rhythm-navigator/blob/main/src/types/predicateExpression.ts.

Rhythm matrix generator source applies predicate to each cell, horizontally adjacent pair unions INCLUDING cyclic last-to-first and full vertical column union. The wording “row-pair union” means neighboring cells in a row here. Sequence columns accepts comma-separated zero-based indices, duplicates allowed. Reordering can create new horizontal adjacent pairs; recheck. The sequence operation also contributes extracted rhythms to the library. A separate Combined sequence display provides decimal 1-bit drum masks and effective denominator, with first ordered track as bit 0. Source: https://github.com/ncg777/rhythm-navigator/blob/main/src/utils/matrixSampler.ts and https://github.com/ncg777/rhythm-navigator/blob/main/src/utils/combinedDrumSequence.ts.

XOR Circular Convolution uses parity of products (mod 2), not Sequence Operator Convolution's additive accumulation. Toy carrier 1100, impulse 1100 -> 1010. Scaling inserts vacant pulses, wrapper pads shorter result to equal length. Rhythm-Driven Sequence Generator returns bounded differences/positions and powered rhythm; actual stochastic output varies, so preserve results. Use nonnegative small pitch-index bounds before generating powered rhythm for GateRunner. Source: https://github.com/ncg777/rhythm-navigator/blob/main/src/utils/convolution.ts and https://github.com/ncg777/rhythm-navigator/blob/main/src/utils/rhythmSequence.ts.

## Harmony matrix versus rhythm matrix

KComplexExplorer's constrained matrix is an independent search: each cell, every forward pair of cells in each row (not merely adjacent), and full column unions must have attractive predicted sentiment. Raw positive candidates are weighted; stiffness penalizes nonzero Hamming movement exponentially and stasis weight handles exact repeat. Predictions are not universal harmonic quality. Model score threshold is >1/3 attractive and <-1/3 repulsive. Whole common column permutations preserve pair and column union identities under the symmetric union rule, but change adjacent transitions. Source: https://github.com/ncg777/KComplexExplorer/blob/main/src/randomPitchClassMatrix.ts and https://github.com/ncg777/KComplexExplorer/blob/main/src/KComplexExplorer.tsx.

Rhythm matrix uses selected rhythm predicates (not sentiments), adjacent pair unions, and full vertical unions. In both tools, a union is across aligned cell positions, not chronological concatenation. The integrated episode treats each row/cell as source material, selects a common route, then separately decides temporal length and register.

## GateRunner notes

- Track clocks: numerator quarter-note beats/bar; denominator steps/quarter; longest track defines loop. Track Activation B divides longest loop equally; checks final timed onset, clips active gates when inactive boundary follows, tails may remain.
- Warp mapping: normalized T per chunk, amount blends with identity, optional grid snapping, then fractional track phase, then articulation offsets; activation limits final events. T*T maps early times closer together and later times farther apart, without changing section length. Compare straight, warp-only and combined phase separately.
- Developed tracks: phrase sections supersede Track Repeats, seeded choices repeat with same stable identities, last matching conditional alternative wins, step locks reset each attack. Separate timeline automation, per-note and per-voice modulation, return-bus motion. Some parameters require prepared playback. Actual current editor names verified in manual, no assumption about an unmerged UI change.
- Internal audio A4 is adjustable; MIDI does not encode that or effects. Use WAV, preset and portable samples/metadata together.

Source: https://github.com/ncg777/gaterunner/blob/main/HELP.md and https://github.com/ncg777/gaterunner/blob/main/README.md.

## Verification and recording preflight

Implementation and test fixtures for the named operators, predicates, matrix conversion and GateRunner controls were reviewed. The original exact full-cycle maps/common cube were previously executed against the checked-in cycle module; examples here were derived from implementation, tests and arithmetic. The full applications, current UI builds, generated projects, CLI wrappers and audio were not run for this expanded draft. Run a short preflight for each recording; choose the actual generated result and record it instead of replacing it with an invented output.
