# Initiative: Caesar IV on Intel Macs

Written 21 December 2026 as the next initiative after release 1.0. **Not started.** Work begins when you say so, and each step waits for your go-ahead. Only reading and a trial compile in a scratch folder were done for this page.

Marks: **(C)** checked in the code or by a test here, **(P)** from the projects' or Apple's own pages, **(E)** an estimate.

## The goal

Someone with an Intel Mac downloads the same installer, picks their own copy of the game, and plays. Nothing changes for Apple silicon: same speed, same pictures, and still nothing of the game in the installer.

## In short

- **The graphics decide it.** mtld3d, which draws the game with Metal, refuses any graphics chip that isn't Apple's (C). It did support Intel Macs until 20 November 2026 and then removed that on purpose (C). The old code is in its history, so this is mostly bringing something back, not inventing it.
- **The translated game is the easy part.** It is plain C and compiles for Intel, apart from two small places of ours (C).
- **How old the Mac is matters as much as its processor.** The port asks for macOS 26, which runs on only four Intel models (P). An older iMac needs the port to run on an older macOS.
- **Speed is the open risk.** An older Intel core is perhaps a third to half as fast as this Mac's (E). Small and middling cities should be playable; the biggest will not be smooth.
- **It can't be finished without a real Intel Mac.** This Mac can test the processor side, but not Intel or AMD graphics.

So the order is: find out which Mac, prove the graphics, and only then do the rest.

## Which Macs

Apple's newest macOS for each Intel iMac (P), and what the port would need there:

| iMac | Newest macOS | What it takes, besides the graphics |
|---|---|---|
| 27-inch, 2020 | 26 | Nothing more |
| 2019, and iMac Pro 2017 | 15 | Build for macOS 15 |
| 2017 | 13 | Also a replacement for one Metal setting that came with macOS 15 |
| Late 2015 | 12 | Also do without MetalFX, which came with macOS 13 and which we don't use |
| Mid 2015 and older | 11 or less | Left out: mtld3d's shaders need macOS 12 |

The other Intel Macs with macOS 26 are the MacBook Pro 16-inch 2019, the MacBook Pro 13-inch 2020 with four ports, and the Mac Pro 2019. macOS 27 runs on no Intel Mac.

**Proposal:** aim at macOS 15 first, which covers 2019 and later and is what mtld3d supported on Intel. Go down to 13 only if the Mac we test on needs it.

## What ties the port to Apple silicon

### Graphics: mtld3d

Commit `d4181285` there, "Support only Apple Silicon with an arm64 Wine", took the Intel paths out. The project's native library, the one we use, is 12 days younger, so **it has never run on an Intel Mac** (C). With only the refusal lifted, these would go wrong (C, from reading):

- **Memory.** An Intel Mac's graphics chip usually has memory of its own. The old code copied each change over to it; today's assumes one shared memory. Buffers would probably work, slowly. A texture that must be shared would be refused.
- **16-bit textures.** They use formats only Apple's chips have. None of the game's 502 `.dds` files is 16-bit, but whether the game makes such textures while running wasn't checked.
- **Texture views** need a permission set that is no longer set.
- **Smooth sampling of 32-bit float textures** is always promised, and many Intel and AMD chips can't do it.
- **The crash reporter** has only the arm64 half.

The ways to get graphics:

| Way | For | Against |
|---|---|---|
| **A. Bring the removed paths back** onto the version we use, as patches of ours applied to a copy | One library for both kinds of Mac. The old code is known, and its authors' automatic tests ran on Intel with macOS 15 | 81 changes later, 22 of about 86 files don't take the old code as it is. Every update of mtld3d means doing it again |
| B. Use the last version with Intel support (v0.15.5) on Intel only | The Intel code is whole | The native library has to be brought to it, and two versions behave differently |
| C. Ask mtld3d to take Intel back | Least upkeep for us | They removed it deliberately, about 10,000 lines. Writing to them needs your yes |
| D. DXVK on MoltenVK instead | Still recommended for Intel by MoltenVK's authors | MoltenVK is no longer developed by Khronos, the Mac version of DXVK leaves out Direct3D 9, and all our drawing would be tested anew |

**Proposal: A,** with C asked once A works, because working patches are a better question than a wish. `installer/make.sh` already builds mtld3d in a copy of its own, so `third_party/` stays unmodified.

A useful find: the old version had settings (`intel.managedMemory`, `intel.expandPacked16`, `intel.linearAlign256`, `intel.denyFloat32Filtering`) that make an Apple chip take the Intel paths. Brought back too, they let most of this be tested here. Their own text warns that a forgotten copy to graphics memory only shows on a real Intel Mac.

### The processor: our code and the translated game

- **The trial compile** (C): 33 of our 34 files (those we change from pcrecomp included), the 11 runtime files we take from pcrecomp as they are, and a sample of 12 of the game's 281 translated files compile for Intel. Our own and the sampled ones also compile with macOS 11 as the oldest system. That is for the one-thread program; compiling is not running, and nothing was run.
- **Two places need an Intel half:** how a thread finds its registers (`MACHINE_OF_THREAD` in `port/patch_runtime.py`), which `caesar4-mt`, the program players get, depends on; and the list of registers printed after a crash (`port/main.m`).
- **Fixed to `arm64`:** `port/Makefile`, `port/lift_cc.sh`, `build.sh`, `installer/make.sh`, `installer/licences.py`, and `tools/host/build.sh`.
- **Rounding can differ in the last digit.** On Apple silicon the compiler may join a multiplication and an addition into one step; plain Intel code can't. The Intel result should be the closer one to the original game (E), but comparisons between the two Macs won't match bit for bit.
- **Order between threads** is stricter on Intel, so threads that work here should work there (E).

### The installer

- **Its parts are arm64 only and ask for macOS 26** (C): its window, the graphics library and innoextract. The Python package with the disassembler is arm64 only too.
- **`build.sh` stops** on a Mac without Apple silicon, and downloads the arm64 Rust.
- **Apple's command line tools** for older macOS bring an older compiler. The port has only been built with those of macOS 26 and 27.
- **Building takes longer.** It took 7 minutes 23 seconds here, on 16 cores. An iMac with four older cores may need an hour or more (E), so the installer must say so. It already keeps the Mac awake.

**Proposal: one installer for both kinds of Mac,** with both halves inside, so nobody has to know which Mac they have. It makes a `Caesar IV.app` for that Mac only. The download grows from 6 MB to about 12 MB (E).

## Testing

| Where | What it can show | What it can't |
|---|---|---|
| This Mac, Apple silicon build | That nothing got worse | Anything about Intel |
| This Mac, Intel build under Rosetta | The translated game, threads, sound, saving, and mtld3d's Intel paths on Apple's chip | Intel or AMD graphics, and real speed |
| A real Intel Mac | Everything | |

- **Rosetta isn't installed here** (C). It comes from Apple with one command, and needs your yes.
- **There is a deadline of sorts.** macOS 27, which this Mac runs, is the last one with full Rosetta (P). So do the Rosetta tests before this Mac moves to macOS 28.
- **GitHub's Intel machines** could compile our own code after each change. They must never get the game or code translated from it.
- **The real Mac doesn't have to be here.** A small test program without anything of the game can be sent to it: it reports the model, macOS and graphics chip, draws a few test pictures, and saves them with a log to send back.

## Steps

Sizes, not dates. **S** is like a step of the hotkey plan, each of which was done within a day; **M** is like the installer, which took about a day; **?** can't be sized before the trial.

**Step 0. Which Mac (you).** Model, year, macOS version, graphics and memory, all in Apple menu > About This Mac. Also whether it can be borrowed or only reached from afar.

**Step 1. The graphics trial (?).** The step that decides.
- Bring the removed paths back in a copy of mtld3d, with the four settings, and build it for both processors.
- Check here, with the Intel paths on: main menu, Caralis and Roma et Nero look the same as today.
- Send the small test program to the real Intel Mac.
- *Go on if* its pictures are right. *Stop, or turn to way D, if* the paths can't be brought back or the chip draws wrongly for reasons we can't find.

**Step 2. The Intel program (S to M).** The two missing halves, and the processor as a setting of the build.
- *Check:* `tools/difftest_fast.py` and `tools/ehdiff.sh` built for Intel, then under Rosetta the main menu, the first mission, Caralis, saving and loading. The Apple silicon program must come out the same as before.

**Step 3. On the real Intel Mac (M).** `build.sh` by hand, before any installer work.
- *Check:* the first mission, a middling city, sound, full screen, saving and loading, and playing with a mouse, since an iMac may have no trackpad.
- *Measure:* frames a second in the first mission, Caralis and Roma et Nero at the graphics levels, loading time, build time, memory.
- *Decide with you:* is it pleasant to play? If only small cities are, the README says so.

**Step 4. Older macOS (S for 15, S more for 13).** Lower the version every part asks for, replace the newer Metal setting, and build with that macOS's own command line tools.

**Step 5. The installer (M).** Both halves in one app, the right message on a Mac that is too old, an honest word about the build time, signed and checked by Apple.
- *Check:* a whole install on the Intel Mac from a downloaded copy, and one on Apple silicon.

**Step 6. Release (S).** README ("What you need"), the results page, and the release itself. Publishing needs your yes.

## Risks

1. **Upkeep.** With way A, Intel support is ours alone to carry through every later version of mtld3d. If that gets too heavy, Intel can stay on an older version of the library.
2. **Speed.** The work in big cities is mostly on one core, and that is where older Intel Macs are weakest. The 60 fps plan is closed; this initiative doesn't reopen it.
3. **Few players.** Intel Macs get no new macOS after 26. The original game also runs on them in Windows, through Boot Camp. The initiative is worth it for people who don't want Windows, not for the numbers.
4. **Different graphics chips.** Intel's own and AMD's differ, and we will have tested one Mac.

## Decisions

Open, for when we start:

1. Which Intel Mac to test on (step 0). It sets the oldest macOS and the graphics chip.
2. Way A for the graphics, as proposed?
3. One installer for both kinds of Mac, as proposed?
4. May Rosetta be installed on this Mac?
5. How slow is too slow? A suggestion: 30 frames a second in the first missions, and 20 in a city like Caralis.

## Sources

- Apple: [Macs that run macOS 26](https://support.apple.com/en-us/122867), [iMac models and their newest macOS](https://support.apple.com/en-us/108054), [the end of Rosetta](https://developer.apple.com/news/?id=w5ngl9k2)
- [MoltenVK](https://github.com/KhronosGroup/MoltenVK), [DXVK for Mac](https://github.com/Gcenx/DXVK-macOS)
- mtld3d: commit `d4181285` and the README before it, in `third_party/mtld3d`
