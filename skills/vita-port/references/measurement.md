# Measuring a Vita port without fooling yourself

Every expensive mistake in this file was made by a confident engineer holding a real number that
answered the wrong question. The numbers below are from a real GameCube-on-Vita port, but the traps are
not engine-specific.

Read this before you optimise, and before you write down any performance or correctness claim.

## Ground rules

1. **Name the units and the conditions next to every number.** "200 ms/frame" means nothing without
   the emulator, the scene, the frame range and the draw count.
2. **An aggregate is not evidence.** A count of groups, runs, buckets or "mergeable" items only means
   something once you have written down the *complete* condition for the thing you want to do. If you
   instrument a partial condition, you will believe the partial answer.
3. **A screenshot filename is an expectation, not evidence.** `o_gameplay_3.png` is a name someone
   chose. Decode the pixels.
4. **An instrument that can silently not run is worse than none.** It produces an empty log that reads
   exactly like "nothing to report".
5. **Correct yourself in the document.** When a written claim turns out to be wrong, replace it and say
   it was wrong. A stale claim is worse than a gap, because the next person trusts it.
6. **An instrument inside the span it measures biases the number, and on a Cortex-A9 the bias is not
   small.** Compile the instruments out for any build whose frame times you intend to quote (see 2.11).
7. **A markdown trap number is a permanent citation.** When two traps turn out to be one lesson, merge the
   text and leave the number, rather than deleting it and renumbering everything that cites it.
8. **A lever is not a number.** The same change measured on two ports is two measurements. Quote whose
   port, whose scene, and whose hardware before you compare them (see 2.12).

## 1. What Vita3K can and cannot tell you

| Question | Vita3K | Notes |
|---|---|---|
| Does it install, link and start? | yes | but hides memory-budget and permission problems |
| Is a specific draw, texture or viewport correct? | yes, well | a deterministic GL replay with pixel assertions is excellent here |
| Did the draw count change? | **yes** | this is the reliable performance signal |
| Did GPU work change? | partially | as draw count and resolve/copy counts, not as time |
| Did it get faster by 1–2 ms? | **no** | its own noise swamps it |
| Does it fit in the console's RAM? | **no** | the host has different limits |
| Will it behave the same on a Cortex-A9? | **no** | guest ARM runs roughly an order of magnitude faster on the host |

**Do not quote a Vita3K timing win.** A measured example: the same configuration produced **171–504 ms
per frame across runs**. Two "before/after" means of anything smaller than that range are noise, and a
single A/B pair cannot separate a real 20 ms gain from the emulator's variance. Emulator runs are for
*shape* — which stage dominates, how many draws, how many programs — not for elapsed time.

**What to do instead:** assert on things the emulator reproduces exactly (pixel values, draw counts,
state transitions, log order), and take anything time-based to hardware with
`references/agent-loop.md` section 2.

## 2. Instrument design: thirteen failures worth not repeating

Numbered traps are permanent citations: `2.7b` and `2.12` exist because merging or appending text must
not renumber the ones already referenced elsewhere. Read the heading numbers, not the count.

### 2.1 Gated on a frame number the run never reaches
A one-shot survey gated on `frame == 2760` produced **nothing**, because the input script ended at
frame ~2,400. Worse, a careless edit had nested the whole 120-frame timing window inside that gate, so
every `window @frame` line vanished too — the empty log was the only clue.

**Fix:** gate on a property of the data (`draws >= 350`), not on elapsed time or a frame index, and
latch on a counter so it fires exactly once. A frame number is a hidden dependency on how far the
driving script happens to get.

### 2.2 A threshold low enough to always fire fires on the wrong data
With the gate changed to `draws >= 100`, the survey fired at frame 240 — a **loading** frame with 163
draws — while the scene that mattered had 422–442. The measurement was internally consistent and
completely unrepresentative.

**Fix:** before trusting a sample, print what it sampled and compare it against the steady state. Take
several samples and report them all; six identical lines is evidence, one line is an anecdote.

### 2.3 Measuring an incomplete merge criterion (twice, in the same direction)
The question was "how much can draw calls be reduced". Three answers, each believed for a while:

| Criterion measured | Result | Why it was wrong |
|---|---|---|
| same pipeline only | 320 → 57 groups ("5.6×") | ignored texture bindings, which vary per draw |
| + same texture bind group | → 123 adjacent runs ("2.6×") | ignored that one draw carries **one uniform set** |
| + same uniform **content** | → **377 calls, 1.17×** | this one is the merge criterion |

The real answer was a sixth of the first claim. **Fix:** write the full legality condition down
*before* instrumenting it — here: same program, same samplers, same uniform content, contiguous
vertices — then measure exactly that. Any aggregate of a condition you have not fully stated is
fiction.

### 2.4 Comparing addresses instead of content
The frame's uniform arena reuses storage, so two draws with **different offsets** can hold **identical
bytes**. A survey comparing offsets found **0 of 441** adjacent pairs shared one; comparing content
found **69**. The first number would have closed the investigation for the wrong reason.

**Fix:** when the question is "are these two things the same", compare values, not identifiers,
pointers or offsets. And check what is baked per-item upstream before assuming a per-item field blocks
a merge — a per-vertex baked matrix does not.

### 2.5 Reading a `tail` as if it were the end of the story
A log printed a heartbeat at frames 0–9 and then every 300. A `tail` showed `frame=1800`, which looked
like the last one; counting found 39 occurrences running to frame 8,700. The false conclusion was "the
loop stopped".

**Fix:** count occurrences before concluding anything stopped. Print the maximum, not the last.

### 2.6 Concluding from "the screenshot did not change"
Two screenshots showing identical pixels is evidence about **when they were taken**, not about what the
game can do. A real example: three screenshots taken at 6–9 minutes showed a "frozen" menu, and the
state machine had in fact been advancing all along; it simply had no reason to change the pixels until
minute ~10.

**Fix:** add a state probe that logs transitions, and read it. A menu is a state machine; print
`(state, submenu)` on every change, once per distinct tuple, and the last line tells you where it
stopped. This settled in one run what several rounds of staring at images got wrong.

### 2.7 A timing A/B where only one arm contains the instrumentation
This is the most expensive one, because the result looks like a clean signal. A verification mode
(re-decode every result and `memcmp` it) ran automatically for the first 60 frames. It costs a second
decode, and it only exists in the build where the feature under test is present -- so the "feature on"
arm paid for every draw twice and the "feature off" arm did not. Three A/B rounds reported a
**20 % regression** that was mostly the verifier. The feature was in fact 19 % slower, so the
conclusion was right and the number was wrong, which is the worst combination: the mistake would never
have been caught by disagreeing with the expected answer.

**Fix, two rules:**
- Correctness instrumentation must be **OFF by default and enabled deliberately** (`TPV_VERIFY_DECODE=1`),
  never auto-running for the first N frames. Prove correctness first, with it on; then measure, with it off.
- After any timing result, ask *what else differs between the two arms besides the feature*. If the
  answer is not "nothing", the number is not the feature's.

Corollary that makes this cheap to detect: an implausible mechanism. A 20 % loss from a phase that was
0.2 % of the frame cannot be explained by that phase, so it was not the phase. When a result resists the
mechanism you believe in, re-derive the mechanism before trusting the number.

### 2.8 A benchmark whose workload merged into a single item
A synthetic scene issued 400 draw calls per frame and the recorder merged them into ONE, because
adjacent draws merge only when their uniform BYTES are identical and nothing varied between them. The
pipelining benchmark then had exactly one item to pipeline, the consumer blocked on 100 % of its waits,
and the run "proved" that overlapping does not work -- correctly, for a reason unrelated to the
question. One per-draw `GXSetTevColor` fixed it and the same code showed a 0.18 % stall rate.

**Fix:** count the items the feature operates on and print the count next to the result. For a
producer/consumer pipeline, `waits: N calls, M blocked` with `M == N` means there was nothing to overlap.
A benchmark of a mechanism that silently degenerated to one iteration is not a benchmark of that
mechanism.

### 2.7b An enclosing-span timer books other people's costs to the phase you named
A phase measured as `whole - inner` is an enclosing span, not an attribution: anything the thread blocks
on inside it lands there. Measured: `pass` (defined as `draw_pass()` minus the submit timer) read 24-29 %
of the frame after a decode worker's hand-off was added inside that span, and the release alone accounted
for all of it. The same phase read **2.1 %** with the worker disabled. Nothing about the GL-state work had
changed; a cost introduced elsewhere was being reported as this phase growing.

**Fix:** split the phase into its individual calls before drawing any conclusion about it, and time each
call you are about to add *inside* an existing phase. `pass` split into five parts (program lookup/bind,
state application, uniform upload, texture binds, fog LUT) showed 53 % / 37 % / 5 % / 2 % / 2 % of `pass`,
and `pass` is 2 % of the frame -- which moved the lever to `submit` at 85 %, the opposite of the ranking
the enclosing-span number had produced.

### 2.9 Two runs of the same script that did not stay in the same scene
Comparing two emulator runs by FRAME NUMBER produced a "70 % improvement" that was pure scene content:
game time was wall-clock while the script advanced with rendered frames, so one run ended at frame 3480
and the other at 9480, with draw counts differing by 2.6x. Pairing by draw count is better but still not
sufficient; a frame-time-vs-draw-count fit gave **R² = 0.014**, i.e. the model described nothing.

**Fix:** make the comparison fixed by construction -- replay ONE recorded frame N times in-process and
time that (`--bench <scene> <frames>` in the host harness). If the only available data are two live
runs, use RATIOS WITHIN a run (phase shares, per-draw costs), which cancel scene composition, and report
the frame-time delta with its spread and a warning when the spread exceeds the median. Never quote a
cross-run frame-time delta matched on a frame index.

### 2.10 Two ways an A/B silently stops being an A/B
Both were found on the same port, after the timing had already looked good.

**A flag whose PRESENCE enables a feature cannot be turned off by setting it to 0.**

```c
if (std::getenv("TPV_ENABLE_DECODE_WORKER") == nullptr) return false;  /* =0 still ENABLES */
```

The "control" arm ran the feature under test and reported `2 threads`, so the comparison was feature vs
feature. Parse the value and treat `0`, `off`, `no`, `false` and the empty string as disabled. Applies to
env vars, ini keys, and `stat()`-style marker files alike: a marker's presence is a boolean, so never
build a boolean out of something that carries a value, and never let the absence of a value mean "on".

**`condition_variable::wait_for` returns on TIMEOUT with the predicate still false.**

```c
cv.wait_for(lock, 200us, pred);   /* WRONG: after 200 us this proceeds even if pred is false */
while (!pred()) cv.wait_for(lock, 1ms, pred);   /* RIGHT: a timeout means "check again" */
```

Used as a bare statement it silently means "wait a little, then do it anyway". Measured consequence: a
producer overwrote a buffer the consumer was still reading. **The frame got about 3 % faster and 29 of
23,600 decoded results differed (0.12 %)** -- the rate you expect from occasional timeouts, invisible in any
screenshot, and invisible to a frame-time measurement because it *improves* the number. Only the byte-exact
verifier caught it.

Order of operations that follows: prove correctness FIRST with the optimisation on, then measure. If a
change makes the frame faster and a verifier is not part of the build, the faster number is not evidence.

### 2.11 The instrument is not free, and on a Cortex-A9 it is not cheap either

A per-phase timer is usually treated as free because on x86 `steady_clock::now()` is a vDSO read that
costs nothing measurable. On a Vita it is a **counter read on a 444 MHz Cortex-A9**, and if it sits inside
the span it measures the reading is part of the result.

Measured on a real port: a per-draw timer made **two clock reads per `glDraw`**, and the phase it was
measuring was reported as **99.7 % of the pass** — a figure the whole optimisation work order was then
built on. No emulator run can predict that bias, because the emulator's clock read is the x86 one.

Two consequences, and both are release decisions, not code style:

- **Gate the instruments behind a build flag** (`TPV_NO_PHASE_TIMERS` → `TPV_PHASE_TIMERS 0`), with a
  `PhaseStamp` struct whose constructor compiles to nothing when the flag is off. Prefer that to
  `#if` around every span: one flag, one struct, no scattered conditionals.
- **Ship two builds with distinct title ids** so both install on one console and a log is attributable to
  the build that produced it (instrumented `TPLG00001` vs timing-clean `TPLG30001`). Read **ms/frame from
  the timing-clean build** for any decision, and the phase split from the instrumented build for
  attribution only. A number from one must never be compared against a number from the other.

Verify the gate by counting call sites in the **disassembly**, not in the source, and check a
known-positive token first — an attempted count that returns `0` in *both* configurations is usually a
probe that failed to compile, not a gate that worked. On the measured port: 32 call sites → 9, and **zero
on any per-draw path**, for 4.6 KiB of object size.

Also give the report an exit path. A report gated on `frame_index % 120 == 0` prints nothing when a run
ends at frame 95; call it from `shutdown_gl()` and state explicitly that the final window is **partial**,
or the short window silently under-weights itself in any average. Hand the same summary to the crash
recorder, because a logger that cannot flush from a fatal path will lose it.

### 2.12 A lever borrowed from another port is not a prediction for yours

The most expensive number in a porting project is often someone else's. Two ports built on the same
upstream renderer implemented the same lever -- a GX worker thread with frame overlap, the single
biggest item on both work orders -- and measured:

| Port | Scene / condition | Without | With | Change |
|---|---|---|---|---|
| DuskOnVita, console, 444 MHz, 75 % render | Ordon village | 20.5 FPS | 25.9 FPS | **+26 %** |
| tp-vita, Vita3K, phase split | steady gameplay windows | -- | -- | **+3 %**, after a first attempt at **−19 %** |

Same lever, same class of hardware, two different results an order of magnitude apart. The mechanism
difference is the whole finding: DuskOnVita's overlap is coarse-grained, while the first tp-vita build
handed each draw off individually and paid a synchronisation cost per draw; a coarse release turned
the same worker from a 19 % loss into a 3 % win. **Neither number transfers.** What transfers is the
question "how coarse is the hand-off, and what does each hand-off wait on?".

Practical rules that follow:

- Cite a borrowed number with its port, scene, hardware and render scale attached, every time. "The
  sibling port sees +26 %" is usable; "+26 %" is not.
- Before adopting a lever, find out what made it work *there*. Their win may depend on a prerequisite
  you do not have (here: a worker thread that did not exist yet, and a renderer path with different
  per-draw cost).
- When your result disagrees with a better-instrumented port by more than 2x, suspect the
  implementation, not their measurement. Measure the hand-off count and the wait time before you
  conclude the lever is worthless.
- An emulator cannot settle this question at all. Vita3K is fine for the phase *shares* that justify a
  work order; the +26 % vs +3 % gap needs a console, which is why a phase split is the most an
  emulator run can honestly contribute.

Two related results from the same investigation, both worth internalising:

- **A defect class found twice is a class, not a coincidence.** Both ports independently found that
  Dusklight multiplies Link's two heaps by 20 under `#if TARGET_PC`, and both reduced it (to x3) after
  measuring actual use. The second port found it because the first published the fix as a patch. Read
  the sibling port's patch series before writing a work order; a fix that already exists costs a
  cherry-pick, not a session.
- **A platform guard is only real if the macro is not also defined for your platform.** That ×20
  block was `#if TARGET_PC`, and the Vita build defined `TARGET_PC=1`. Check the compile definitions,
  not the `#if`.

## 3. Reading a screenshot numerically

Do not ask a human "does this look right?" for a question a diff can answer, and do not read images into
a prompt when you need a number. This is cheap and answers most questions:

```python
from PIL import Image
import numpy as np

def compare(paths):
    prev = None
    for p in paths:
        a = np.asarray(Image.open(p).convert('RGB')).astype(np.int16)
        uniq = len(np.unique(a.reshape(-1, 3), axis=0))
        line = f'{p}: {uniq} distinct colours'
        if prev is not None and prev.shape == a.shape:
            changed = 100.0 * (np.abs(a - prev).max(axis=2) > 8).mean()
            line += f', {changed:.2f}% pixels changed vs previous'
        print(line)
        prev = a
```

What the numbers mean in practice:

| Observation | Interpretation |
|---|---|
| a few hundred bytes, one distinct colour | the capture is **blank** — not a dark game frame |
| thousands of distinct colours | untextured / flat-shaded output |
| tens of thousands of distinct colours | textured output |
| consecutive frames differ by **< 1 %** | a **frozen** screen: same screen, later in time |
| consecutive frames differ by **30–40 %** | a live scene with motion |

The blank-file signature is worth memorising: a 263-byte PNG is a failure, and an image that "looks
black" in a report that only lists file sizes is indistinguishable from a real dark scene.

**Caveat:** none of this tells you the picture is *correct*, only that it changed, is textured, or is
blank. Correctness needs an eye, a reference image, or a pixel assertion against a known-good render.

## 4. Turning a symptom into a named state

The general recipe that worked repeatedly:

1. **Find the state variable** the engine uses for the thing that is wrong (a phase index, a process
   id, a menu cursor) — not the thing you *think* is wrong.
2. **Log transitions, not levels.** One line per *distinct* `(a, b, c)` tuple. A 9,000-frame run then
   costs a handful of lines, and the last line is the state it ended in.
3. **Gate the probe on a change**, and keep it in the tree if it earns its place: ~15 lines that answer
   "which phase is it in" without a debugger are worth more than a paragraph of theory.
4. **Read the state before the handler runs**, not after, so "never entered" cannot be mistaken for
   "succeeded".
5. **Remove probes from a hot path** once the question is answered. Instrumentation in a per-draw or
   per-frame path is not free, and a survey left enabled for months becomes folklore.

## 5. Reporting what you measured

State, for every number: **what** was measured, **where** (emulator, hardware, host test), **under what
conditions** (scene, frame range, draw count), and **whether it reproduced**. Mark unproven gains as
unproven:

- "Removed ~440 heap allocations per frame. Correctness verified by the host suite (87 scenes, 14,242
  checks, 0 failed). **The timing gain is unproven**: the emulator's own noise is larger than the
  effect, and it has not been run on hardware."
- "Draw batching is **not** worth doing: 442 draws reach 377 calls, 1.17×, measured six times on real
  play-scene frames. The earlier 2.6× figure in this document was wrong; it ignored per-draw uniforms."

That last sentence is the kind of correction a reader needs more than a success story.
