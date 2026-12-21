# Initiative: Caesar IV on Intel Macs

Written 21 December 2026 and rewritten the same day, once the first test Mac was known: a 27-inch iMac from late 2013. **Not started.** Each step waits for your go-ahead. Only reading and trials in a scratch folder were done for this page.

Marks: **(C)** checked in the code or by a test here, **(P)** from the projects' or Apple's own pages, **(E)** an estimate.

## The goal

Someone with an Intel Mac, even an old one, downloads an installer made for it, picks their own copy of the game, and plays.

**It is a second edition, apart from the first.** It has its own graphics library, build script, installer and download. The Apple silicon edition stays as it is.

## In short

- **An iMac from 2013 looks possible.** The first version of this page said mtld3d's shaders need macOS 12. That is only the number mtld3d sets. They need Metal 2.1, which is what macOS 10.14 has (C).
- **The game was tried that way here.** With every shader held to Metal 2.1, Caralis loads and looks the same as today (C). That was on Apple's chip; an NVIDIA chip hasn't drawn anything yet.
- **The biggest unknown is the graphics chip's driver.** Apple and NVIDIA stopped working on it years ago, and only the iMac itself can show whether it draws correctly.
- **The second unknown is speed.** One core of that iMac is perhaps a third as fast as this Mac's (E).

So the first thing to make is a small check program for the iMac, before any larger work.

## The test Macs

| | iMac 27-inch, late 2013 | MacBook Pro with Touch Bar |
|---|---|---|
| Processor | Core i7, 3.5 GHz, 4 cores | Not known yet |
| Memory | 16 GB | Not known yet |
| Graphics | NVIDIA GeForce GTX 780M, 4 GB | Intel's own, some with AMD as well |
| macOS | 10.14.6, at most 10.15 (P) | At most 12 to 26, by year (P) |
| Screen | 2560 × 1440 | |
| Reached | From afar: programs are sent to it, results come back | |

**The iMac sets the floor: macOS 10.14.** A program made for 10.14 also runs on the newer Intel Macs, so one Intel edition should serve them all. It stays on 10.14: 10.15 would bring nothing we need.

If the MacBook is close by, it is the easier Mac to test on: the same edition, tried without sending anything.

## What is shared, and what is apart

| Part | |
|---|---|
| Translating the game (`tools/`) | Shared. It gives the same C code for both |
| The Mac side of the port (`port/`) | Shared, with a few checks for older systems. On Apple silicon the compiler leaves them out |
| The graphics library | Apart: our patches on a copy of mtld3d, in a new folder `intel/` |
| Build script, installer, download | Apart, in `intel/` |

**Why not split everything:** `port/` holds the game's window, sound, saving, keys and fixes. In two copies, every later fix would have to be made twice.

**What splitting the graphics library gains:** the Intel copy can stay on one version of mtld3d for good. The first plan's biggest risk, carrying the Intel patches through every update, goes away.

## What was tried (C)

- **Tools:** Xcode 27.3 here still makes Intel programs for macOS 10.14, although it only promises 12 and later. Rust's own floor is 10.12.
- **Our code:** 53 of 57 files compile for Intel and macOS 10.14, with any call to something newer counted as an error. The other four use nine newer calls between them (a window style, icons, the display's name and the like), plus the registers printed after a crash. The 57 include 11 of the game's 281 translated files. This is the one-thread program; the one players get needs one more Intel half, `MACHINE_OF_THREAD` in `port/patch_runtime.py`.
- **mtld3d's shaders:** 2.1 is the oldest language they compile in; 2.0 refuses them.
- **mtld3d's calls:** of about 310, some 20 are newer than macOS 10.14. Most only report or measure. Three matter:

| Newer call | Needed for | Instead |
|---|---|---|
| Texture views with swapped channels (10.15) | 24-bit and 8-bit textures: 162 of the game's 502 | Convert them when they are loaded |
| `setMathMode` (15) | Every shader | `fastMathEnabled` |
| MetalFX (13) | Nothing of ours | Leave it out |

- **mtld3d's removed Intel code** (commit `d4181285`): in 41 of 60 source files it goes back in cleanly; 19 need work by hand. It handles graphics chips with memory of their own, which this iMac has. It never ran on macOS older than 15, nor in the native library we use, which is younger.

Not tried: anything on an Intel Mac or under Rosetta.

## If the graphics don't work

The way out is a graphics layer of our own on OpenGL, which macOS 10.14 has, with [MojoShader](https://github.com/icculus/mojoshader) (zlib licence) to translate the game's shaders. That is far more work, weeks rather than days (E), so it gets its own decision and isn't part of this plan.

## Steps

**S** is about a day or less, **M** a few days, **?** can't be sized yet.

**Step 1. A check program for the iMac (S).** A small app without anything of the game. It reports what the graphics chip can do, compiles mtld3d's shaders, draws a few pictures with the texture kinds the game uses, times the processor and the graphics, and leaves one file to send back.
- *Go on if* the pictures are right. This is the cheapest way to find out whether the rest is worth it.

**Step 2. The Intel graphics library (?).** The removed code brought back in `intel/`, and the newer calls replaced.
- *Check here:* the main menu, Caralis and Roma et Nero, with mtld3d's old settings that force the Intel paths on Apple's chip.
- *Check there:* the check program again, now through the real library.

**Step 3. The Intel program (M).** The missing halves, the older window calls, built for 10.14.
- *Check here, under Rosetta:* `tools/difftest_fast.py`, `tools/ehdiff.sh`, the first mission, saving and loading. The Apple silicon program must come out the same as before.

**Step 4. The game on the iMac (M).** The whole game for the first time, from the iMac owner's own copy.
- *Measure:* frames a second in the first mission, Caralis and a big city, loading time, memory.
- *Decide with you:* is it pleasant to play?

**Step 5. The Intel installer (M).** It has to work with what macOS 10.14 offers. Two ways for the compiler, to be decided then:
- Apple's command line tools for that system, from 2019 (Xcode 11.3.1 is the last that runs there (P)).
- A compiler of our own inside the installer, with our side of the port already compiled. Only the game's code is then compiled on the iMac, and nothing of Apple's is needed. The download is larger, perhaps 100 MB (E).
- *Check:* a whole install on the iMac from a downloaded copy.

**Step 6. Release (S).** A download of its own, marked for Intel Macs, and a line in the README. Publishing needs your yes.

## What to expect (E)

- **Small and first cities:** 40 to 60 frames a second. A small city takes a third of one core here at 60.
- **A city like Caralis:** 15 to 25. It keeps one whole core busy here at 60.
- **The largest cities:** not playable. Roma et Nero is already slow here.
- **Making the app:** an hour or more, against 7 minutes here.

## Risks

1. **The NVIDIA driver** draws wrongly or stops. Step 1 looks for this first.
2. **Testing from afar is slow.** Every try is a program sent and a file sent back, so each must report as much as it can.
3. **Speed** in larger cities. The 60 fps plan is closed, and this doesn't reopen it.
4. **Rosetta's last macOS with full support is 27** (P), which this Mac runs. Step 3 should be done before it moves on.

## Decisions

Made on 21 December 2026: try it on the iMac too, as a separate edition with its own installer.

Open:

1. Start with step 1?
2. For step 2: may Rust's Intel files be downloaded here?
3. For step 3: may Rosetta be installed here?
4. How slow is too slow? A suggestion: 30 frames a second in the first missions, 20 in a city like Caralis.

## Sources

- Apple: [iMac models and their newest macOS](https://support.apple.com/en-us/108054), [MacBook Pro models](https://support.apple.com/en-us/108052), [Xcode 11.3.1](https://developer.apple.com/documentation/xcode-release-notes/xcode-11_3_1-release-notes), [the end of Rosetta](https://developer.apple.com/news/?id=w5ngl9k2)
- mtld3d: commit `d4181285` and the README before it, in `third_party/mtld3d`
