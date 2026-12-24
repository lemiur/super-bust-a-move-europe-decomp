# Notes

What is said here is about this release. NOTES.md of the [American release](https://github.com/lemiur/super-bust-a-move-usa-decomp) has what the two western releases have in common, and what the Korean one does otherwise. NOTES.md of the Korean one, [Super Puzzle Bobble](https://github.com/lemiur/super-puzzle-bobble-korea-decomp), has the rest:
the compiler's tests, the forms that only the bytes explain, the mistakes of the original.

## How it was done, 2026-12-24

| Step | Functions that match, of 945 | Bytes, of 831,736 |
|---|---|---|
| The finished American source, untouched | 830 | 481,572, 57.9% |
| The numbers for 50 pictures a second and 256 lines, the tables, autoLoadTask and ttReadPad | **945** | 831,736, 100% |

- 24 of the 209 files differ from the American source. Apart from autoLoadTask and ttReadPad, only numbers, tables and texts do.
- Most of the numbers were found by a script: where one instruction had another number, it tried the numbers of that line until fewer instructions differed. Every change was read afterwards, and they fit: see below.

## What differs from the American release

- **50 pictures a second in place of 60.** Times are 5/6 as long: 300 is 250, 60 is 50, 8 is 7. Speeds are 6/5 as high: 384 is 460, 8192 is 9830. The two demo games have 1500 steps in place of 1800. The clock of the clear screen divides by 3000 and 50. Five
  pieces of music have a higher tempo (sound.c): 118 is 141, 213 is 255, 70 is 98. The other ten keep
  theirs.
- **256 lines in place of 224,** and 512 in place of 448: the drawing area, the scissors, the position of the text (LOCATE in `include/library.h`), the buttons at the foot of the options, pauseBuffer's strips. ttInitDispMode sets videoMode to 3.
- **autoLoadTask,** step 8: message 29 stays until a button is pressed. One starts again from step 1, the other ends. In the American release message 5 stands there for 480 pictures, 8 seconds. Behind this step is a jump that nothing
  reaches, so our source has `break;` twice.
- **The memory card** has the four messages of the Korean release that the American one lacks (33 in place of 29, and 35 pictures in place of 31). saveload.c shows 29, 30, 31 and 32 where the American one shows 5, 7, 24 and 6. The name is
  "BESLES-50076SBAM".
- **ttReadPad** doesn't clear phase and rterm_id: like the Korean release, unlike the American.
- **The staff roll** has "discover of the legend" (pZoneZ4) like the Korean one; the American has "discover of legend". **BECtbl** (bubble.c) has the Korean order.
- So in these places this release is like the Korean one, and in everything else like the American: it seems to stand between them.

## The borrowed debug info

- 1,545 functions have the same instructions in the American release, addresses aside, and 96 changed ones lie between two of these in the same order. All have a partner, the ones in Sony's libraries, too.
- Variables: 704 are placed by an instruction that uses them, 1,397 by a pointer in a table, 187 between two neighbours that moved by the same distance, 2 by their contents, 1 by a pointer in a table that changed. None rests on one use alone.
- One address had two candidates: PADcancel, 100 uses against 1. The one is autoLoadTask, where another button is asked first.
- **Sizes:** the American ones were too small in four tables and too large in two (`config/borrow.csv`). `python tools/gaps.py` looks for such rests: 16 places are left, all short texts (321), and each of them is in the compiled files, too.
  The counts in all 154 `RF_` tables agree with their lists.
- What the comparison can't prove: that a name still has the meaning it has in the Korean release, where the code around it differs.

## Checks, 2026-12-24

In a clean copy, set up from nothing: the same headers, lists and borrowed file; 945 of 945 functions, no table and no constant differs; no rule violation; 2,839 of 2,839 layout checks; the tools' self-tests pass. 661 planted mistakes that
compile, 3 unnoticed, all harmless: `while (2)` for `while (1)` twice, and a local array that is one longer, inside the same stack frame.

## Carried over

- getAlighmentMalc's two instructions of assembly, as in the American source, and the exceptions of the Korean one: SAVE_RA in six functions, `do { } while (0)` in two, the assembly of ttWaitDMA and ttWaitVU1, our
  macros, the forms that only the bytes explain. They are used here for the same functions, whose instructions are the same.

## Not checked

- Nothing was run. A description that says what is on the screen comes from reading the code.
- A number that is right in the bytes can be written in another form than the original had: `45` may have been `50 - 5`. Whether one source gave both releases, with a switch for the 50 pictures, can't be seen.
- The `structure:` notes of `match` compare with Korean lines. They weren't looked at.
