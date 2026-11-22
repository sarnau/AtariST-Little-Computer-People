# Project history and research notes

This is the full working log of the port, kept verbatim from the old
CLAUDE.md (split out on 2026-10-05).  It records how byte identity was
reached, the source-shape rules recovered from the binary, and every
investigation with its evidence.  Names were updated by the 2026-10-05
rename pass; `source/tools/renames.tsv` maps any old name still found
in commit messages or Ghidra.  The short working guide is CLAUDE.md.

# Working notes for Claude / AI assistants on this repo

This is a **faithful C port** of the 1985 Atari ST game *Little Computer
People* (Activision).  **`DATA/LCP_STX.PRG` is the one and only
reference** -- the uncracked shipped build, extracted from the
protected Pasti image in the repo root.  It is the ground truth for
every function, initialization step, and control-flow decision.  The C
source in `source/` compiles under Alcyon C 4.14 (K&R) and runs on
Hatari.

**The WHOLE BINARY is byte-identical to it** -- 123 352 bytes, MD5
eae52d14023b51d7ac459a90d37eed10, text 104 156 / data 12 260 / bss
187 450.  (This paragraph said "the TEXT segment ... data and bss
layout are the remaining work" until 2026-09-06; that has been out of
date since the goal was reached on 2026-09-03, described under "GOAL
ACHIEVED" below.)

**One command runs everything:**

    source/tools/run_all.sh              # ~3.5 min, includes the emulator
    source/tools/run_all.sh --quick      # ~10 s, build + host only

It does the byte-identity checks on a clean SHIPPED build, then the
host build and unit tests, then the runtime tests on a GATED one, and
restores the shipped build afterwards even if something fails.  That
ordering is the whole point: the two configurations are not
interchangeable, and leaving the wrong one in `build/alcyon` makes the
next run lie in a way that looks like a real failure.

The individual pieces, if you want one of them:

    source/tools/alcyon_build.sh && source/tools/alcyon_link.sh
    bash source/tools/stx_check.sh
    LCP_REF=DATA/LCP_STX.PRG python3 source/tools/prg_diff.py
    python3 source/tools/reloc_audit.py

## Toolchain

LCP_STX was built with **Alcyon C as shipped in the 1985-05-30
distribution** at `~/Hatari_C/Compiler/Alcyon/alcyon2` -- its startup
is that distribution's `GEMSTART.O` verbatim (250 bytes, only the
relocation tails differ), and its runtime is that OSBIND/AESBIND/
VDIBIND/GEMLIB.  There is NO libf: `__pftoa`/`__petoa` call `_ftoa`
and `_etoa` at address ZERO, i.e. the 1985 link left the two
externals unresolved because the %f/%e conversions are unreachable.
`alcyon_link.sh` reproduces that with link68's `UNDEFINED`.

The host toolchain is REGENERABLE with `source/tools/build_toolchain.sh`,
which rebuilds cp68/c068/c168/as68/ar68/link68/relmod/optimize from
Thorsten Otto's cleaned-up Alcyon sources into
`~/Hatari_C/hatari-c/{bin,src,TOOLS/INCLUDE,GAME}`.  Host patches (all
scripted, see the script header): SSIZE 8->32 (identifier/macro
significance), parser/init.c unsigned-array initializer fast paths,
macOS shims.  Quirk: this cp68 crashes on ~120+ char input paths, so
keep build paths short.

**The rebuilt toolchain is codegen-equivalent to the one that built
LCP_STX** (tested 2026-09-01): running alcyon2's own C168.PRG under
Hatari on the same input emits, instruction for instruction, what our
rebuilt c168 emits.  So source-shape differences really are source
differences, and the campaign never needs the period compiler.

## The rule: Ghidra-faithful means literal-faithful

Before writing or modifying any code path, verify it against the
original in Ghidra.  Match structure, order of operations, identifier
shape — **and every numeric literal, comparison operator, and sentinel
value**.

A shape-match audit ("both check `if (key)`, both set `textTimer=160`")
is NOT sufficient.  A single-token divergence can produce a silent
runaway bug:

**The getKey sentinel incident (2026-07-19)** — tick.c compared
getKey()'s result against the wrong no-key sentinel, so the "key
received" branch fired every tick, resetting `textTimer = 160`
continuously and locking the split-copy compositor.  Visible screen
corruption at ~11 500 VBLs, TOS bus error shortly after.  A
shape-audit had passed; literal-audit had not.  Always verify the
sentinel against the binary, not against an anecdote -- getKey's
no-key sentinel is not the same in every revision.

**Every audit must diff:**
- Numeric literals (`0`, `-1`, `0xFF`, `160`, `27`, hex constants).
- Comparison operators (`==`, `!=`, `<`, `>`, `<=`, `>=`) — check
  operand values, not just the operator.
- Sentinel return values.  When Ghidra tests `foo() != foo_sentinel`,
  the port MUST test against the same sentinel, not a substitute like
  `0` or `NULL`.
- Bitmasks and shift counts.
- Loop bounds (`< N` vs `<= N` vs `< N+1`).

**Testing must be long enough to catch runaways.**  A corruption
caused by a per-tick reset takes ~3 min of gameplay to become
visible; it will not surface in a 25-second smoke test.  Regression
checks that exercise long-running gameplay (≥ 15 000 VBLs under
`--auto`) and diff a mid-run frame against an early-run frame catch
this class of bug in seconds — see
`source/tools/test_longrun_stable.sh`.

## Don't invent

- If a global reads NULL at runtime, find where the **original** sets
  it (init sequence, IRQ handler, asset loader) and port that.
  Don't invent a wrapper that sets it from `main()`.
- Don't invent glue functions like `init_compositing_screens()` or
  side pointers like `alt_screen_ptr` just because a global was
  uninitialized.  The 1985 code populated it somewhere; find that
  call site.
- Don't add error handling, fallbacks, or validation for scenarios
  that can't happen.  Trust internal code and framework guarantees.
- If a Ghidra decompile shows `if (x < 0)`, the port has `if (x < 0)`.
  Not `if (x <= 0)`, not `if (x == -1)`.

## Diagnostics are the exception

Sprinkling `gemdos(9, "…")` markers, dump-to-low-RAM writes, or
Hatari conditional breakpoints to localize a crash is fine.  Once
the diagnosis is done, **remove the test code**.  Ghidra-faithful
source ships; ad-hoc debug scaffolding does not.

## Launching / running the port

- **Always use the Hatari MCP server for interactive testing** (AI
  assistants: registered as `hatari` in local MCP config; source in
  `~/Downloads/Hatari/`).  It drives a patched Hatari over a socket:
  keyboard/mouse injection, inline screenshots, resolution & CPU
  clock control, floppy/GEMDOS-drive mounting, and debugger
  memory/register reads.  Batch regression scripts in `source/tools/`
  keep their own Hatari invocations.

- LCP.PRG must be launched **directly** — from Hatari's `--auto`
  option or double-clicked from the GEM desktop.  Launching via
  COMMAND.PRG (Atari's shell) leaves the workstation in a state
  where subsequent `Setscreen` calls invalidate VDI line-attribute
  state, and `vsl_color` silently falls back to pen 15 (dark brown).
  This causes the water tank to render brown instead of blue — see
  the comment above `beginDraw` in `source/parts/beginDraw.c`.
- There is ONE SHIPPED build configuration, and it must stay
  byte-identical.  Two defines exist for test builds only:
  `-DSKIP_MIDI=1` (skips the Timer-A install for frame-hash
  determinism), `-DSKIP_TITLE=1` (seeds the guestbook fields -- PLAYER,
  noon, 0-0-0 -- instead of waiting on getKey for a name, a date and a
  time, so an unattended run reaches gameplay) and `-DSKIP_COPYPROT=1`
  (see below).  Pass them through `ALCYON_CPPFLAGS`, and rebuild from
  clean afterwards -- a stale object from a gated build would silently
  break byte identity.  alcyon_build.sh now records the flags in
  `build/alcyon/CPPFLAGS` and alcyon_link.sh SKIPS the BSS remap when
  that file is non-empty: the layout spec describes the shipped build,
  and remapping a gated one fails on the first site the spec has never
  seen.

- **Do NOT combine `-DSKIP_MIDI=1` with a long gameplay run.**  Without
  the Timer-A ISR the mq_* engine never completes a record, the
  resident retries the activity, and each retry's `Fsfirst("*.sng")`
  leaks a TOS folder buffer until GEMDOS halts with "OUT OF INTERNAL
  MEMORY -- SYSTEM HALTED" -- measured at ~75 s of gameplay (~4000
  VBLs).  frame_hash.sh keeps SKIP_MIDI and stays under that ceiling
  (2000 VBLs); test_longrun_stable.sh drops it.

- **`-DSKIP_COPYPROT=1` is what makes the game playable under an
  emulator.**  It replaces main's `copyProtResult = checkCopyProt();` with a
  non-zero constant, so moveInScene and gameLoop take their normal paths
  instead of parking the resident in `while (1) dozeOff(-1);`.  It
  skips the CALL, not the check, which also avoids the FDC wait that
  never terminates when the program was launched from a drive that is
  not the floppy.  With it the move-in cutscene runs, the resident
  walks the house, uses the stairs, changes clothes and sits down to
  read -- none of which the shipped build will do on any emulator
  here.

## The host build (`cd source && make`)

Compiles every .c with the host cc as a syntax/semantic check; it does
not produce a runnable ST binary.  `make linktest` additionally links
all 32 objects.  Both work again as of 2026-09-05.

What it takes to keep clang and Alcyon reading the same source:

- **`include/hostgem.h`** stands in for the four DK headers the port
  includes but the host has no copy of -- `<vdibind.h>`, `<ostruct.h>`,
  `<gembind.h>`, `<obdefs.h>`.  Every one of those includes is wrapped
  `#ifdef HOST` / `#else`, so the Atari build is untouched.  MFDB and
  _DTA use `short` where the ST headers say `int`: Alcyon's int is 16
  bits, and with the host's 32-bit int these would be the wrong size
  and the host build would stop being a check on the real layout.
- **`hostasm.c` and `savehost.c`** supply the symbols the five .s files
  and the GEMDOS/BIOS traps provide on the ST.  alcyon_build.sh skips
  both BY NAME, so they cannot reach the shipped binary.
- **`SOURCES` is derived, not hand-written**: every .c except the
  unity-unit constituents named in columns 2+ of `tools/stx_units.txt`.
  The old hand list still had midi_seq.c in it after the globals.c
  fold, so it went into the link twice.  (Beware: a literal `#` inside
  `$(shell ...)` starts a make comment and swallows the closing paren
  -- the awk in that line uses `\043`.)
- **Four warnings are turned back into warnings**: implicit function
  declarations, implicit int, falling off the end of a non-void
  function, and pointer-to-long assignment are all legal Alcyon and
  hard errors in modern clang.  The port relies on the third
  deliberately (pkrOpenRank, pickIdleAction).
- **The lvalue cast has no clang spelling.**  `(char *) p += n;` is what
  emits `add.l d0,mem`, and clang cannot parse it at all, so its six
  sites (main.c, paperRow.c, sc_firsb.c) carry an `#ifdef HOST`
  alternative beside the shipped line.
- **main() is `lcp_main()` on the host** so the unit tests can supply
  their own; it now lives inside stx_u1.o and cannot be left out.

Declaration fixes that fell out of it, all verified byte-neutral:
`bjDealCard` was forward-declared `void` and defined `short`, `pkrShowdown`
had no declaration before its first call, `loadFrameFile` was declared
`void`, `readFile`'s definition had no return type at all, and
`eraseChar`/`enterField` were declared nowhere.  stx_u1 gained alerts.h,
assets.h and render.h; stx_u3 gained gfx_prim.h.

**`make test` runs all ten unit tests and they pass** (2026-09-05).
Two things to know before touching them:

- **The host is little-endian and the loaders are not.**  loadSounds and
  loadFrameFile read their length fields with raw two-byte fr_reads, so 34
  arrives as 8704 and the file walk is lost after the first block.
  That is faithful ST code.  t_sounds.c and t_assets.c therefore write
  a HOST-ENDIAN copy of the asset -- same payloads, same order, only
  the length fields swapped -- so the loader's LOGIC is what is under
  test.  Do the same for any new test that drives a real asset.
- **Not everything is checkable here.**  matchCommand walks phraseTable until
  `table[0] == 0xff`, and Alcyon narrows that constant to a signed
  char so the sentinel matches; clang does not, so on the host the
  walk runs off the end of the table.  t_parser.c reports that case
  instead of asserting it.

`tests/reference/sprite_golden.pgm` was re-blessed on 2026-09-05: the
old master came from the retired LCP_ORG revision, and the sprite path
is now the byte-identical LCP_STX code.  A sprite test must call
`initMirror()` -- mirrorTable is BSS here and built at boot, where it used to
be a shipped table, and without it every mirrored frame renders blank.

## Key project layout

- `source/*.c` — the port itself: the unity units (`stx_u1..4.c`,
  `games.c`, `vdistx.c`, `midi_seq.c`), the data files (`dat_*.c`,
  `globals.c`, `sprglobs.c`, ...) and the few modules that still hold
  code.  Function bodies live in `source/parts/`, one per file.  The
  eighteen `.c` files that had become comment-only redirects
  (`main.c`, `init.c`, `save.c`, `stubs.c`, ...) were deleted on
  2026-10-05; their explanations moved next to the code.
- **Names (2026-10-05):** every function and global was renamed to a
  readable lowerCamelCase name (`sc_ren8` -> `renderFrame`, `g_hatas` ->
  `headTarget`, `lcp` -> `resident`, ...).  `source/tools/renames.tsv`
  maps old to new -- older commits, the Ghidra project and parts of the
  history below were written with the old names.  The linker keeps only
  8 characters of a symbol (`_` + 7), so any new name MUST be unique in
  its first 7 characters; symbol files show the truncated form
  (`_headTar`).  Ghidra has not been re-synced to the new names.
- `source/include/*.h` — types, enums, struct layouts.  Every function
  declaration is in `protos.h` (the 43 per-module extern headers were
  merged on 2026-10-05) -- except `rnd()`, which lives in `rnd.h` and is
  included only by stx_u1.c, stx_u2.c and games.c: the original's
  stepHead calls rnd() undeclared (implicit int), and declaring it as
  long there changes that function's code.  The general lesson: a
  declaration of a long- or pointer-returning function is NOT neutral --
  making one visible to a unit that lacked it can change its bytes.
- `source/tools/` — build & test scripts (Alcyon build, Hatari-driven
  regression tests, symbol lookup helpers).
- `source/tests/` — host-side unit tests (compile under host cc, not
  Alcyon; not part of the shipped binary).

## Ghidra ↔ port cross-reference

`source/tools/ghidra_globals_map.md` documents every port global that
has a Ghidra counterpart with a different (usually longer) name.  To
push the map to the Ghidra project, run:

    source/tools/sync_ghidra_names.sh          # `verify` = read-only

**Ghidra must be CLOSED for it** -- it holds an exclusive lock, and
clearing a live one is how the database gets corrupted.  See "Syncing
names to Ghidra" further down for the address/truncation traps.

(`apply_ghidra_renames.sh` and `gen_ghidra_rename_tsv.py` were deleted
2026-09-06.  They POSTed to a Ghidra HTTP server on :8089 and needed
`RenameLcpGlobals.java`, `list_data_symbols.java` and a fresh
`/tmp/ghidra_syms.txt` -- none installed, and the endpoint does not
answer.  This paragraph used to present them as the way in.)

Struct name/field syncing uses the same HTTP mechanism via
`~/ghidra_scripts/RenameGhidraStructs.java` and a
`lcp_struct_rename_map.tsv`.

## Where the reference came from

The protected Pasti image `Little Computer People.stx` (repo root) was
extracted with `source/tools/stx_extract.py` -- an 80-track
single-sided FAT12 volume whose 32 DATA/ files are all byte-identical
to the repo's, plus the UNCRACKED `LCP.PRG` (123 352 bytes: text
104 156 / data 12 260 / bss 187 450), checked in as
`DATA/LCP_STX.PRG`.  It carries the playable minigames, an Xbtimer
(Timer-A) install, and a real copy-protection region.

**Ghidra correspondence:** `LCP.rep` contains two programs; the larger
one (`LCP.PRG.1.1`) IS LCP_STX loaded at BASE 0x10000.  Old port
comments citing addresses like `timerAIsr 0x1219a`, `gameTick 0x256a6`,
`main 0x15546` or `titleScreen 0x16de6` resolve as
`addr - 0x10000 = LCP_STX text offset`.

All comparison tools (verify_bytes.py, prg_diff.py, fn_diff.py,
stx_map.py) honour `LCP_REF=<path>`; the default is
`DATA/LCP_STX.PRG`.

## Recovering LCP_STX's C sources

**The library boundaries (maintainer, 2026-09-02).**  In LCP_STX
everything BEFORE skipTextField (0x12a) is runtime library -- alcyon2's
GEMSTART.O plus the trap bindings at 0x11a -- and everything from
vswr_mode (0x1733a) on is library too: the VDI bindings, AES, stdio,
string and math.  So the game's own code is 0x12a-0x1733a, 94 736 of
the 104 156 text bytes; the other 9 420 come from the link.  Both
library regions already match, with ONE exception, now resolved:

  **LCP_STX has no LIBF.**  Its __pftoa/__petoa call _ftoa and _etoa
  at address ZERO -- the 1985 link simply left the two externals
  unresolved (the %f/%e conversions are unreachable in this program).
  alcyon_link.sh reproduces that for the default build: gemlib without
  libf, linked with link68's `UNDEFINED` option so the danglers
  resolve to 0 instead of failing the link.  That removed 2 102 bytes
  of float formatter the original never had, and with it 17 divergent
  functions.

Locating a divergent function is its own problem: verify_bytes hunts
with the first 24 bytes and gives up when the prologue differs.  Four
tools solve it:
  * `archive/stx_addrs.py` reads callee addresses out of the relocated call
    sites inside functions that already match (and inside the matching
    PREFIX of divergent ones).  Authoritative.
  * `archive/stx_locate.py` slides a 40-byte window over the port's bytes and
    looks for a stretch that occurs exactly once in LCP_STX.  It
    located 36 further functions, but its start address assumes the
    code before the window is the same length in both revisions --
    treat it as a lead and expect to nudge the address.
  * `archive/stx_neighbor.py` infers a function's address from the matched
    function that precedes it: where a unity unit already reproduces
    LCP_STX's order, the next function starts where that match ends.
    It reports the matching prefix so a wrong guess is obvious.
  * `archive/stx_whatis.py` goes the other way -- given an STX address it
    ranks the divergent port functions by length and similarity.

  A `bsr`'s TARGET inside a matched function is the most reliable
  evidence of all: seqAdvance's call pinned parseEvents at 0x338, initSlots's
  pinned initMfdb at 0x6612, and foodDelivery's pinned openKitchenCab/openFrontDoor.
  Always prefer a harvested address over a window or neighbour guess.

Structural rules of this build:
- **loadSounds is a REAL SOUNDS.LCP block loader** (readFile sizes, Malloc
  per block, store into sfxData at 0x43f7a = Ghidra 0x53f7a - 0x10000,
  outOfMemory on failure).
- **GEMDOS binding lives at text 0x11a** (right after the alcyon2
  gemstart) and calls use MINIMAL argument shapes -- `Fclose(h)`
  pushes just the opcode+handle, no 3-arg padding.
- **bsr-vs-jsr call patterns differ throughout** because the STX
  build's SOURCE-FILE PARTITION is completely different from the
  port's.  `source/tools/archive/stx_objmap.py` recovers it wholesale: a
  bsr from A to B proves everything in [A,B] is one object (as68
  only shortens same-object calls, and the linker lays each object
  down contiguously), so merging all bsr intervals bounds the
  objects.  Result: **20 clusters, and ZERO of the 1426 jsr edges
  falls inside one** -- the model is airtight.  Independent proof
  it is real: the library clusters reproduce actual DRI libc source
  files (`_access,_chmod,_chown` / `_free,_realloc` / `_lseek,_tell`
  / `__creat,_opena,_openb`).

  The game code is only ~7 objects, all huge:

      0x0012a-0x01586   5.2 KB  mq_inti/unhookTimerA (MIDI init)
      0x0230e-0x04004   7.4 KB  (no matches yet)
      0x0400c-0x073ce  13.3 KB  dog, actions, movement, calendar,
                                renderx, alerts functions
      0x073e8-0x0d9ce  26.1 KB  the ENTIRE minigame suite (maps 1:1
                                onto the port's games.c -- already
                                a correct STX unit)
      0x0dece-0x1481c  27.0 KB  render, sprites, delivery, aidle,
                                asimple, ahouse, init, health,
                                gfx_prim functions
      0x14824-0x148e6   194 B   writeErrorAlert (alerts)
      0x148fe-0x172e8  10.7 KB  the sprite engine

  **Strategy consequence:** per-function regrouping between .c files
  is the wrong tool -- each such move was hand-replicating one edge
  of this partition.  The port instead builds ~7 "unity" translation
  units that #include the constituent .c files in STX order.  The
  moves already committed
  (setDogSprite/flipSprite -> alerts.c, panelBegin/panelEnd -> games.c,
  redrawHands/drawHands/drawLine -> init.c) are all consistent with the
  recovered partition -- e.g. writeErrorAlert ends at 0x148e6 and setDogSprite
  starts at 0x148fe, 24 bytes apart.

  **The unity-unit mechanism is VALIDATED** (probe, 2026-09-01): a
  TU that `#include`s movement.c + calendar.c compiles cleanly
  through cp68/c068/c168/as68 and turns the cross-file call into
  `bsrs` in the object bytes, where separate compilation emits
  `jsr abs.l` + relocation.  c168 always writes `jsr` in the .s;
  as68 alone decides the encoding, so ONLY the object bytes prove
  it (grepping the .s is misleading).

  **Membership must be per-FUNCTION, not per-file:** the port's
  alerts.c is split across two STX objects -- outOfMemory lands in the
  0x400c-0x73ce cluster while writeErrorAlert is in the 0x14824 one.  So
  the unity units cannot simply include whole port .c files
  wherever the port's own grouping disagrees; those files need
  splitting first (or per-function #ifdef gating as already done
  for setDogSprite/flipSprite).  Extending cluster membership beyond the 96
  byte-matched functions -- e.g. by collecting the `candidate
  orig=` addresses verify_bytes reports for divergent ones -- is
  the natural next evidence step before any restructuring.

  **Merging a straddler wholesale is a REGRESSION (measured
  2026-09-01).**  Adding sprites.c to unit 2 -- on the evidence that
  activateSprite and carryBehind are bsr targets from inside that object --
  dropped the count 130 -> 120, because most of sprites.c actually
  lives in the 0x148fe sprite object and the merge turned its
  cross-object jsr calls into bsr.  Reverted.  The right move is
  per-FUNCTION extraction through parts/: activateSprite, carryBehind, hideResident
  and showResident now have shared bodies in parts/, included by stx_u2.c
  at their STX addresses.  A
  unity unit also needs the constituent headers at its top (they
  emit no code, so the layout is unaffected) or the parts/ bodies
  compile with nothing in scope.

  **DONE: the LCP body/shape buffers are ARRAYS in STX, not
  pointers** (updateBody now matches).  The divergence was
      port:  muls.w #84,d0 ; ext.l d0 ; add.l bodyShapes,d0
      STX:   muls.w #84,d0 ;            add.l #184892,d0
  Probing settled it: `(char *)ptr + i * 84` and every cast variant
  emit the ext.l, while `a2[i]` on `char a2[][84]` (or `&sarr[i]` on
  an 84-byte struct array) emit exactly the STX shape -- an
  immediate base and no ext.l.  Checked against alcyon2's own
  C168.PRG under Hatari: it emits the ext.l too, so this is NOT a
  codegen difference; STX's source indexes real global arrays where
  the port carries `bodyFrames`/`bodyShapes` pointer variables assigned
  by al_locs from statics in assets.c.  Converted for the STX configuration: sprglobs.c defines
  bodyFrames[120][168] and bodyShapes[98][84] as globals, sprglobs.h
  declares them with LCP_BODY_FRAME_SIZE / LCP_BODY_SHAPE_SIZE (these
  used to be literal strides, because the two macros lived in sprites.h,
  which is included after sprglobs.h; since 2026-10-05 they are in
  enums.h),
  al_locs loads straight into bodyFrames, and updateBody indexes
  bodyFrames[frame] / bodyShapes[frame].  Same class as the
  g_obtmp->objMfdbs and
  od_* fixes -- expect more of these wherever the port carries a
  pointer variable that STX addresses as an array.

  **The VDI binding layer differs in three ways** (all six simple
  bindings recovered together): STX assigns intin[0] BEFORE filling
  contrl, RETURNS intout[0], and reaches the dispatcher with a jsr --
  i.e. it lives in another object.  vdistx_a.s supplies it as a
  separate object (see the byte-identity phase notes below).

  v_bar and v_pline go further: instead of copying points into ptsin
  they AIM the parameter block at the caller's array for the call and
  restore it afterwards (vdipb[2] = pxy; ... vdipb[2] = ptsin), the
  same trick vdilib.c's vro_cpyfm already used.  blitRect is likewise
  only a wrapper in STX -- it builds a pxy[8] on the stack and defers
  to the array-form vro_cpyfm rather than writing contrl itself.
  Also: stx_addrs resolves _vdi_go and _vdi_go2 to the SAME address
  (0x1772e), so STX has one trap dispatcher where the port carries
  two.

  **The port's file split does not match STX's.**  goToFridge (afood.c)
  sits at 0xebf8, BETWEEN two adoors.c functions -- closeBedCloset 0xeb54
  and putInFridge 0xec22 -- which is why its call to putInFridge is a short
  bsr.  So the STX sources grouped these differently again; per-
  function parts/ placement, not file ordering, is what reproduces
  it.  `archive/stx_addrs.py` plus a short-vs-word bsr is usually enough to
  pin where a function belongs.

  **Clusters are LOWER bounds -- objects start earlier.**  leaveGameTable
  (0xde80) and rejoinTable (0xdf66) sit in the gap BEFORE the 0xdece
  cluster, yet both reach walkToTarget (0x147a0) and carryBehind (0x1203a)
  with bsr, so they are part of that object: it begins before its
  cluster does.  Both moved from games.c into unit 2 via parts/ --
  games.c straddles the minigame object and this one.  Note that
  editing a parts/ file does NOT trigger a rebuild of the unit that
  includes it; rebuild the unit (or everything) explicitly.

  **Membership map (done -- `stx_objmap.py --members`).**  Folding
  in the candidate addresses, only FIVE port files straddle STX
  cluster boundaries and therefore need splitting; every other file
  already sits wholly inside one cluster:

      alerts.c    3 clusters  outOfMemory @0x400c | writeErrorAlert @0x14824
                              | setDogSprite,flipSprite @0x148fe
      games.c     2 clusters  minigame suite @0x73e8 | rejoinTable @0xdece
      gfx_prim.c  2 clusters  textBig @0x73e8 | drawPixel @0xdece
      init.c      2 clusters  mq_inti @0x12a | drawClock,redrawHands @0xdece
      sprites.c   2 clusters  hideResident,showResident @0xdece | updateBody @0x148fe

  Concrete restructuring plan, in order:
   1. Split those five files along the listed boundaries (or gate
      the minority functions per-configuration, as setDogSprite already
      is), so every port .c belongs to exactly one STX cluster.
   2. Add unity units (stx_u*.c) that #include their cluster's .c
      files; alcyon_build.sh compiles the units instead of the
      constituents.
   3. Recover intra-unit ORDER from the matched functions' STX
      addresses (e.g. cluster 0x400c runs dog < actions < movement
      < calendar < renderx < alerts) and order the #includes to
      match; ordering only affects addresses, not verify_bytes
      matching, so it can be tuned after the bsr/jsr shapes land.
   4. Re-sweep.

  **Step 1-2 DONE for the 0x400c object (stx_u1.c), and the measured
  result corrects the prediction above:** the unit compiles (17 bsr
  emitted where separate compilation had jsr), all seven of its
  byte-matched members still match and are now laid out contiguously
  in STX order -- but the match count did NOT move (112 before and
  after).  Unity units are necessary
  infrastructure, not a source of matches by themselves: a partition
  fix only flips a function to MATCH when the call shape was its
  LAST divergence.  The earlier gains that looked like partition
  wins (the ag_c* quartet, drawClock) were exactly those cases.  The
  remaining divergences inside stx_u1's files are ordinary logic and
  literal differences -- e.g. runEvent (0x5fae) is missing a call and
  has different branch structure -- so per-function recovery remains
  the way the count moves.  Build both configurations after any unit
  change: `tools/stx_units.txt` drives which files are skipped, and
  alcyon_build.sh deletes stale objects for skipped files.

  **Codegen is NOT the explanation for source-shape divergence
  (tested 2026-09-01).**  The obvious hypothesis -- that `i++` vs
  `i = i + 1` shapes come from LCP_STX's older compiler rather than
  from its source -- is FALSE.  Running alcyon2's own C168.PRG (the
  1985-05-30 binary that built LCP_STX) under Hatari on the same
  input emits, instruction for instruction, what our rebuilt c168
  emits: `i = i + 1` -> move/add/move through a register, `i++` ->
  `add #1,-2(R14)` straight to the frame slot.  So these really are
  source differences and must be recovered as such, and -- valuable
  side result -- the rebuilt
  toolchain is codegen-equivalent to the one that built LCP_STX, so
  the campaign never needs to run the period compiler under Hatari.

  **loadSounds is byte-recovered (2026-09-01).**  The SOUNDS.LCP block
  loader matches LCP_STX byte for byte at 0xdcc4.  The real
  1985 loader declares `fhandle, size, block, index` in that order,
  assigns the Malloc result straight into `sfxData[index]` and reads
  it back into `block`, widens with `(long) size + 4` (not
  `(long)(size + 4)`), and walks the buffer with `block++` before
  the payload read.  So the port's sound loading is not a
  reconstruction: it is the original's code.

  **Embedded-assignment rule (2026-09-01).**  Where the port writes
  two statements, LCP_STX often nests the assignment in the
  expression, which Alcyon compiles WITHOUT the reload:
      x = a / b;  y = x + '0';      ->  move.b d0,x / move.b x,d0 /
                                        ext.w / add / move.b d0,y
      y = (x = a / b) + '0';        ->  move.b d0,x / add / move.b d0,y
  The same holds for `s[6] = (rem = v % 100) / 10;`.  Confirmed by
  compiling both spellings (t1/t2/t4 probes) and comparing to the
  binary.  This recovered dispCompChips / dispPlyrChips / dispPot, whose STX
  versions also use `char str[10]` plus a `short rem` temp and carry
  no (char)/(int) casts at all.

  **Function ORDER inside an object matters** (and is measurable):
  a call is bsr.s only within +-128 bytes, so ordering shows up as
  bsr.s-vs-bsr.w.  panelErase's sole divergence was exactly that -- STX
  puts it at 0x86e0, past the anagram helpers, ~4 KB from panelBegin,
  where the port had it 40 bytes away.  Moving it fixed it.  Known games-object order from matched addresses:
  mgSetup 0x759c < textBig 0x75dc < panelBegin 0x764e < panelEnd 0x76d0
  < wpzMessage 0x7c78 < anaClrWord 0x7e9c < anaClrIntro < anaClrGuess < anaClrBottom
  0x7f4a < anaIntroText 0x7f84 < panelErase 0x86e0 < dispCompChips 0xad26 < dispPlyrChips
  < dispPot < cardMessage 0xb0aa < pushCard 0xb138.

  **verify_bytes extent fix (2026-09-01).**  A `static` function
  emits no symbol, so the old symbol-to-symbol extent swallowed it
  and reported the PRECEDING function divergent on bytes that were
  not its own.  Extents are now additionally bounded by the next
  `link a6` prologue that follows an rts/nop, which is the real
  function end.  That alone converted two standing false negatives
  (panelEnd, wpzMessage) into matches, so counts before and after this
  change are not directly comparable.

  **Recurring source-shape rules.**  Each row is `wrong shape  vs
  what LCP_STX actually has` -- the left column is the spelling the
  port had before the rule was found, kept because the contrast is
  what makes the rule usable.  Do NOT mass-apply them: gate per site,
  when a fn_diff shows it.

      i = i + 1            (no)   vs  i++            (STX)
      x = x - 5            (no)   vs  x -= 5         (STX)
      *idx = *idx + 1      (no)   vs  (*idx)++       (STX)
      do{d--;if(!d)break;  (no)   vs  while(--d){body;
        body}while(cond)              if(!cond)break;}
      r = f(); if (r)      (no)   vs  if (f())       (STX)
      while (A && B){}     (no)   vs  while(A){if(!B)break;}
      unsigned short i     (no)   vs  short i        (STX)
      BOOL16 flag          (no)   vs  char flag      (STX)
                                      (tst.b at the use sites --
                                       songPlaying, defVelocity, defPsgVol)
                                      (no clr.w zero-extension
                                       around index arithmetic)
      mask in the loop     (no)   vs  folded into the assignment,
        condition                     computed once
      gameTick(3)          (no)   vs  t = 3; ... gameTick(t)
      if (x == 3) A else B (no)   vs  if (x != 3) B else A
      resFacing = c ? L : R (no)   vs  the assignment duplicated
                                      inside both branches
      unsigned bound       (no)   vs  signed (bcs vs blt on the
                                      loop comparison)
      p = f(); q = p & 3   (no)   vs  p = f() & 3
      if/else-if ladder    (no)   vs  switch (Alcyon puts the
                                      compare chain at the bottom)
      w = f(); g(w)        (no)   vs  g(w = f())
      while (n != 0){...   (no)   vs  while (n--) { ... }
        n = n - 1;}                   (load into d0, subq to memory,
                                       test the OLD value in d0)
      if (c) f(); break;   (no)   vs  if (!c) break; f(); break;
                                      (the beq displacement gives it
                                       away: over the call vs to the
                                       switch end)
      case ORDER in the source is recoverable from the jump table's
        targets (STX's runEvent writes BOOK, RECORD, FOOD, PHONE,
        GET_DRESSED (now ACTION_NOD_OK), DOG_FOOD)
      statement ORDER of two initialisations is evidence too
        (sayHello clears pick before prev_pick in STX)
      (Random() & 7) + 293 (no)   vs  (int)(Random() & 7) + 293
                                      (the cast makes the ADD word-
                                       sized: and.l then add.w, where
                                       the uncast form adds long)
      f((x & 15) | 1)      (no)   vs  f((int)((x & 15) | 1))
                                      (uncast, Alcyon computes in the
                                       argument slot: move.l d0,(sp) /
                                       andi.l #15,(sp))
      RECT16/short[4]      (no)   vs  short pts[10] -- the STX TV
                                      routines all carry a 10-short
                                      point buffer and write all four
                                      coordinates
      x = x + 1; if (x > N) (no)   vs  if (++x > N)  (the pre-increment
                                      form loads the value back for
                                      the compare: add.q then move to
                                      a register, where the compare on
                                      the plain variable is cmpi #N,mem)
      a = 0; b = 0; c = 0; (no)   vs  a = b = c = 0 (one value computed
                                      into d0 and stored right to
                                      left -- the FIRST store is the
                                      RIGHTMOST variable, so the store
                                      widths give the declaration
                                      types away)
      helper C function    (no)   vs  hand-assembly (psgWrite, psgMixer
                                      and aciaWrite are frameless
                                      absolute-long pokes in LCP_STX;
                                      source/psg_asm.s carries them)
      f(&d, &c, &b, &a)    (no)   vs  f(&a, &b, &c, &d)
      short table          (no)   vs  char table (sfxPriority, sentProgram),
                                      and nextEvTick/lastExpTick are LONG
                                      tick counters
      int field             (no)   vs  unsigned field (clr.w before
                                      every load -- copyScreen's MFDB
                                      extents; `(unsigned short) f`
                                      at the use site reproduces it)
      p->fd_addr = addr;   (no)   vs  the address latched, masked to
                                      its high half and stored as two
                                      words through a (short *) cast
                                      (initMfdb)
      } else {             (no)   vs  } else if (arg != 0) {
                                      (a redundant re-test of the
                                       argument already implied by the
                                       else -- openFrontDoor/openKitchenCab/openDresser,
                                       and foodDelivery re-tests isDogDelivery)
      one assignment       (no)   vs  an if/else whose two arms assign
                                      the SAME value (initHouseBuf's size)
      p = (T *)((char *)p    (no)   vs  (char *) p += n;
        + n)                          (Alcyon C 4.14 accepts a CAST
                                       AS AN LVALUE; the compound form
                                       emits add.l d0,mem where the
                                       assignment form emits
                                       add.l mem,d0 / move.l d0,mem --
                                       paperRow/stripeRow/blackRow)
      (long) row * 160     (no)   vs  row * 160  (muls.w + ext.l
                                      instead of a call to lmul)
      for (i=0; s[i]; i++) (no)   vs  while (dst[i++] = *src++ & 0xff)
        dst[i] = s[i];                (v_gtext, and contrl[3] = --i)
      case X: return V;    (no)   vs  case X: return V; break;
                                      (the dead break emits a second
                                       branch; the LAST arm has none
                                       -- getKey)
      if (c) return v;     (no)   vs  if (c) return v; else <stmt>
                                      (the else-skip branch shows up
                                       even though the then-arm
                                       returns)
      for(;;){...if/else}  (no)   vs  a label + two explicit `goto`s
                                      (a loop whose arms each branch
                                       straight back, with no shared
                                       loop-back branch: openFile,
                                       readFile)
      void f()             (no)   vs  short f() returning the value
                                      the ORG version discards
      for (;;)             (no)   vs  while (1)  (the while form
                                      emits an entry bra to the
                                      bottom jump; for(;;) does not)
      x <<= 9              (no)   vs  x = x << 9  (<<= loads the
                                      shift count first)
      short table          (no)   vs  char table (moveb + extw at
                                      the use sites -- sfxPriority)
      a static helper      (no)   vs  the body written out at each
                                      call site (dv_pick)
      if (a <= b)          (no)   vs  if (b >= a)  (which operand
                                      lands in d0 gives it away)
      Setscreen(l,p,-1L)   (no)   vs  Setscreen(l,p,-1)
      Giaccess(0L, 0x88L)  (no)   vs  Giaccess(0, 0x88) with the
                                      alcyon2 header's (char)/(short)
                                      argument casts
      resY = resY + 9    (no)   vs  resY += 3; ... resY += 6;
                                      (STX splits the step around the
                                       state assignment -- two subq/
                                       addq to memory, not one addi)
      p[i - 1]             (no)   vs  *(p + i - 1)  (writing the
                                      offset arithmetic inside the
                                      dereference makes the POINTER
                                      the index register and the
                                      counter the base -- unpackChanMap)
      short locals for     (no)   vs  globals (aes_ini's graf_handle
        out-parameters                metrics; vdiInit's work_in /
                                      wk_out -- the frame collapses
                                      from -150 to -6)
      short *tab[3] = {r0, (no)   vs  short tab[3][8] and `tab[i][j]`
        r1, r2}                       (two ext.l and a trailing
                                      `add.l #base` -- pickIdleAction)
      x = x - 1;           (no)   vs  x--; if (x <= 0)   (subq to
        if (x < 1)                    memory then an explicit tst)
      x = x - 1;           (no)   vs  if (--x == 0)      (the subq's
        if (x == 0)                   own flags, no tst at all)
      t = f(); if (t == v) (no)   vs  if (f() == ++v)    (the call
                                      result stays in d0 across the
                                      addq to memory -- simStep)
      C helper             (no)   vs  hand-assembly: copyBlocks32 is an
                                      unrolled `dbf` loop of eight
                                      post-increment long moves
                                      (source/blkcp_a.s)
      two early returns    (no)   vs  one compound `if (a && b) {...}`
                                      followed by `break` (handleKey's
                                      default arm -- the guards branch
                                      to the break, not the epilogue)
      arr[i] = v           (no)   vs  *(i + arr) = v  (naming the
                                      index first folds the base into
                                      `add.l #base,An` instead of a
                                      second address register)
      `return v;` in every (no)   vs  NO return at all in the arms:
        arm of a ladder               the ladder's jump to the
                                      function end leaves the last
                                      compared value in d0 (pickIdleAction)
      x = 4;               (no)   vs  x == 4;  -- a real 1985 typo in
                                      simStep's sickness clamp; the
                                      compiler emits the comparison
                                      and discards it, so the clamp
                                      never happens.  Preserved.
      Random()             (no)   vs  rnd(), a global wrapper around
                                      the bare XBIOS call that STX
                                      routes seven call sites through
                                      (rndRng still inlines the trap)
      hideMouse only            (no)   vs  hideMouse AND showMouse -- STX has the
                                      mouse-show counterpart right
                                      after it
      mirrorTable as DATA      (no)   vs  built at run time by a 94-byte
                                      routine behind a 10-byte wrapper
                                      (STX 0x6804/0x680e -- not yet
                                      ported)
      no resolution check  (no)   vs  vdiInit splits in two: the
                                      opener checks wk_out[0] and hangs
                                      on a "[1][Must be in|low
                                      resolution.][REBOOT]" alert loop
                                      before bsr.s-ing into the
                                      attribute/clear half
      arr[i] != '\0'       (no)   vs  arr[i]  -- a BARE truthiness
                                      test is what makes Alcyon reach
                                      the array with an indexed EA
                                      (movea.w idx,a0 / movea.l
                                      #base,a1 / tst.b (0,a0,a1.l));
                                      the explicit `!= '\0'` emits the
                                      base+add form (playAnagrams)
      c = *p; if (c==' ')  (no)   vs  while ((c = *p++) == ' ')
                                      (Alcyon saves the flags across
                                       the pointer increment:
                                       cmp / move sr,d0 / addq to
                                       memory / move d0,ccr / branch)
      x = x + 1; if (x<N)  (no)   vs  if (x++ < N)  -- the same
                                      flag-save trick around a global
                                      (playAnagrams's guess counter), so
                                      BOTH arms see the increment
      dispPlyrChips();           (no)   vs  dispPlyrChips;  -- a real 1985 typo in
                                      playWar: the parentheses were
                                      left off, so Alcyon just emits
                                      move.l #_pk_dppm,d0 and drops
                                      it.  Preserved.
      switch with default: (no)   vs  no default arm -- the
                                      out-of-range branch goes to the
                                      switch END, not to a body
      a = f(); b = g();    (no)   vs  if ((a = f()) > (b = g()))
        if (a > b)                    (both values stay in d0/d1, so
                                      the compare is register-to-
                                      register with no reload)
      for(;;){...continue} (no)   vs  a label + `goto` -- `continue`
                                      branches to the loop's BOTTOM
                                      edge, a goto branches straight
                                      to the label, and the two are
                                      distinguishable whenever the
                                      loop is longer than a short
                                      branch (playWar)
      (long) x             (no)   vs  (long) x & 0xffffL  (the cast
                                      forces ext.l into d0 followed by
                                      and.l; without it Alcyon just
                                      sign-extends through an address
                                      register -- startSfx)
      short table row      (no)   vs  12-byte WORD_TO_ACTION: ten
                                      signed mask bytes, the action id
                                      at +10 and the priority at +11,
                                      with wordByte/wordBit/bitMask8/phraseBits
                                      all char (matchCommand)
      concat22/rd_hz       (no)   vs  written out inline: startSfx
        helpers                       builds the 32-bit duration from
                                      its two halves and keeps its own
                                      Super block, with an UNUSED
                                      short in the frame between the
                                      counter pointer and the value
      Giaccess(d, r)       (no)   vs  xbios(28, d, r) written out --
                                      sendMidiEvent's PSG writes skip the
                                      macro's (char) cast on the data
                                      argument (stopSfx still uses the
                                      macro, so do NOT change it)
      x &= 0xf             both       -- but `x = x & 0xff` is a
                                      DIFFERENT shape (load/and/store
                                      vs andi to memory); sendMidiEvent uses
                                      each in the same function
      a = 1; b = 1;        (no)   vs  b = a = 1  (moveq into d0, then
                                      both stores from the register)
      char msg[] = "..."   (no)   vs  char *msg = "..."  (pkrMsgBet and
                                      pkrMsgRaise are POINTERS, so every
                                      patch is movea.l var,a1 first)
      x-- < 1              (no)   vs  x-- <= 0  -- `< 1` lets Alcyon
                                      compare in memory and save the
                                      flags across the decrement,
                                      `<= 0` loads the old value into
                                      d0 and tst's it (stepEnvelopes)
      (char)((int) x / 10) (no)   vs  x / 10 + '0'  -- the (int) cast
        + '0'                         adds an ext.w the original has
                                      nowhere
      short ikey (a local) (no)   vs  a GLOBAL (playBlackjack's key variable
                                      is addressed absolutely)
      CARD_NONE == -1      (no)   vs  255 -- but popCard's empty-pile
                                      return is a plain -1
      if (A || B || C) {}  (no)   vs  if (!A && !B && !C) goto <next>;
                                      followed by the body unnested --
                                      the minigame mains invert every
                                      guard into a goto
      for (i = 0;          (no)   vs  for (i = 0; i < 5; i++) {
        i < 5 && a[i] != N;             if (a[i] == N) break; body; }
        i++) body;
      dealer stands > 16   (no)   vs  >= 17 (the literal in the cmpi
                                      is 17, not 16)
      sfxGreeting then sfxSpeech (no)  vs  sfxSpeech then sfxGreeting (sayHello's
                                      random arm -- the wrapper ids
                                      settle which is which)
      } else if (k == 1) { (no)   vs  goto next_round; } if (k == 1) {
                                      (the minigame mains close each
                                      arm with an explicit goto and
                                      start a fresh if; sizes are the
                                      same, only the branch TARGET
                                      differs -- the chain end vs the
                                      loop label)
      ...} goto next_round; (no)  vs  ...goto next_round; } (the
                                      trailing goto INSIDE the deepest
                                      block, which makes every
                                      end-of-if jump target the
                                      epilogue instead of the goto)
      x < 12 && x > 7      (no)   vs  x <= 11 && x >= 8  (the literal
                                      in the cmpi and the branch
                                      condition both change)
      while ((*p)-- != 0)  (no)   vs  while ((*p)--)
      short off = g*6      (no)   vs  arr[i + g * 4] written inline --
                                      `arr[idx + g * 4]` is exactly
                                      what emits moveaw g,a0 / addaw
                                      a0,a0 / addaw a0,a0 / addaw idx
                                      (probe-confirmed); a temp with
                                      the same arithmetic does not

  **Compare the `link #-N` frame size FIRST.**  It says exactly how
  many locals the function really has, before touching anything:
  idleShrug needed an UNUSED local the port lacked, a_getd (now nodOk) reuses one
  variable as its loop counter, and tidyHouse/stopRecord/morningRoutine have
  NONE because every call result is consumed in place.  Removing a
  declaration without checking every use breaks the build (tidyHouse
  used `result` twice).

  **An unbalanced conditional does not fail the build.**  cp68 does
  NOT error on an unclosed `#ifdef` -- it silently drops everything
  from there to EOF, so the build reports OK while whole functions
  disappear (hit in aleisure.c, 2026-09-02).  `stx_check.sh` runs
  `tools/ppbalance.py` first; run it after any batch edit.

  **Local offsets are assigned in DECLARATION order**, so the frame
  offsets in a fn_diff pin the declaration list exactly.  Declaration
  ORDER is evidence too: the frame offsets pin it (washAtSink
  is rnd, counter, last_pick, pick in STX; the port had rnd, pick,
  last_pick, counter).  And STX's washAtSink never initialises last_pick
  -- the first comparison reads whatever the slot held.  Preserved as
  written; do not "fix" such things.
  exercise alone needed six of these; expect several per function.
  **A parts/ file may hold several functions only if they are
  adjacent in LCP_STX.**  The four p_sf* wrappers are one file each,
  because their order (tvc, spe, hnd, grt) had to be discovered from
  the sound ids in their bodies.

  **STX inlines what the port factored into static helpers.**
  parseSongHeader's switch case bodies ARE the mh_chac/mh_temp/mh_volu/
  mh_scat/mh_proc code (the jump-table targets 0x1246/0x1264/0x129c/
  0x12a4/0x132c all lie inside parseSongHeader) -- the port's own comments
  even carry those addresses, because its author read them there and
  factored them out.  Since the helpers are `static`, they emit no
  symbols and verify_bytes never reported them; the divergence only
  showed up as parseSongHeader's shape.  Expect more of this: a port helper
  whose comment cites an address INSIDE another function's range is
  inlined in STX.

  Two more type findings from the same function: STX's switch selector
  is masked (`switch (*p & 0xff)`), and defVelocity/defPsgVol are `char`,
  not short -- byte compares and stores, word-aligned by Alcyon so
  they still sit 2 bytes apart.  Its scale-table ladder also emits the
  final `defVelocity < 0x80` arm that looks dead (Alcyon
  narrows 0x80 to a signed byte, making the compare trivially true).

  A narrowing cast changes the operand width: `(Random() & 0x7f) | 8`
  gives or.l, `(unsigned short)(Random() & 0x7f) | 8` gives or.w
  (Alcyon's int is 16-bit).  Verify each guess by compiling both
  spellings before editing -- it is faster than re-running a sweep.
  **Do NOT mass-apply these rules (tested and reverted
  2026-09-01).**  Converting all 147 `x = x + 1` for-loop
  increments to a gated STEP() macro across 31 files moved the
  count 120 -> 122; gating the ONE loop there was actual evidence
  for (rummageCabinet) reached the same 122 by itself.  The macro would
  have committed ~145 loops to a shape confirmed in only about five
  functions -- precisely the speculative single-token editing that
  produced the 2026-07-19 incident.  Gate per site, when a fn_diff
  shows it.

**Status (2026-09-03): the TEXT segment is BYTE-IDENTICAL to
DATA/LCP_STX.PRG -- 104 156 bytes on both sides, zero differing bytes
modulo relocations.  All that remains is the data (+3008) and bss
(+53884) layout; see "Byte-identity phase" below.**

**checkCopyProt is Activision's, not LCP's: 97.2% of it is byte-identical to
THE MUSIC STUDIO** (found 2026-09-06).  Extract the Music Studio ST
disk with the project's own `stx_extract.py` --
`Retro/Atari ST/music_studio_activision_(usa)/*.stx` -- and hash 32-byte
windows of its `AUDIO.PRG` text against LCP_STX's.  10 063 bytes are
shared, and the largest single run is **6 904 bytes, LCP_STX
0x02514-0x0400C**, which ends exactly at 0x400c where cp_asm stops and
stx_u1 begins.  Of cp_asm's 7 499 bytes, **7 289 are shared**; the 210
that are not sit in five islands (64 at the entry, then 41, 89, 13, 3),
and the 89-byte one is about the size of the self-decrypting block
described below.  So the protection is a shared Activision routine
with per-title constants, which independently corroborates that this
region is hand assembly rather than compiled C.

Two related results from the same comparison, and the sharing is
per-FUNCTION rather than a vague total:

      _cp_main    7290 / 7500   97.2%
      _mq_bust     344 /  466   73.8%
      _mq_dise     556 / 1258   44.2%
      _mq_pars      45 /  662    6.8%
      _psg_wr       78 bytes
      _sf_irqp       0 /  456    NOTHING

So LCP's **MIDI sequencer really does descend from Music Studio's
player** -- buildNoteMap, the scale-table builder, is three-quarters
identical and sendMidiEvent, the MIDI-out dispatcher, nearly half -- which
is the lineage the shared .SNG format only implied.  But the
**sound-EFFECT engine does not**: startSfx shares ZERO of its 456
bytes, and the whole game-code span 0x400c-0x1733a shares nothing at
all.  That is why Music Studio cannot settle the sfxBuffer size question
-- the function that copies into that buffer is LCP's own code.
Everything else shared is DRI library, expected of two Alcyon builds.

**The comparison is a tool: `source/tools/xbin_diff.py`.**  Give it a
PRG or a whole .stx (it runs stx_extract.py itself) and it reports
shared bytes, coverage PER REFERENCE FUNCTION from lcp_sym.68k, and
the longest runs.  Judge by the coverage column, never by run length:
relocated longwords hold absolute addresses that two binaries never
agree on, so a shared function is chopped into a run per relocation
site.  Matches at or above 0x1733a are DRI library and expected;
matches BELOW it are the finding.

**The baseline, so the numbers mean something** (2026-09-06).  Run
against the period Alcyon toolchain's own binaries -- DRI-built ST
programs with no relationship to LCP whatsoever:

      C168.PRG      4347 shared, but only  68 below 0x1733a
      CP68.PRG      4177 shared, but only  68 below
      DOODLE.PRG     219 shared,            0 below
      COMMAND.PRG      0 shared,            0 below
      AUDIO.PRG    10055 shared,         8614 below   <-- Music Studio

So an unrelated Alcyon program shares 0-68 bytes of non-library code
with LCP_STX, and every one of C168's matches is libc (__doprt,
_malloc, __flsbuf, _free).  Music Studio's 8614 is ~125x that.  The
relationship is real and not an artifact of shared tooling -- which is
the question a reader should ask first, and now does not have to.

**Other Activision ST titles are NOT reachable here** (checked
2026-09-06).  Music Studio is the only one on this machine as a usable
image.  PaintWorks, Ghostbusters II, Fighting Soccer and Hacker II
exist only as GreaseWeazle FLUX dumps (`.scp` inside `.7z`, under
`Retro/Floppies and HDs/.../Atari ST Stream Images`), and neither
converter installed here will do it headlessly: `gw convert` dies with
`'bitarray.bitarray' object has no attribute 'itersearch'` (bitarray
3.x dropped it), and HxCFloppyEmulator / UnifiedFloppyTool are GUI
only.  Pinning an older bitarray would fix `gw`, but that is the
maintainer's environment to change.

checkCopyProt (0x22c0-0x400b) is recovered as **hand-written assembly**
(`source/cp_asm.s`), not C -- the maintainer confirmed the whole
region is assembly, and it proves out: the object is entirely
self-contained, all 21 of its relocations pointing back inside
itself.  It saves d1-d7/a0-a5 into its own static block rather than
the stack, goes supervisor, sets TOS's flock byte at $43e, decrypts
96 bytes of itself in place (keyed by the current drive number) under
a raised interrupt mask, drives the 1772 FDC directly through
$ff8604/$ff8606 and the DMA address registers $ff8609/$ff860b/
$ff860d to restore-seek-read the protected track into a 6560-byte
buffer that lives INSIDE the text segment, then re-encrypts itself,
clears flock and restores the registers.  Its long return value is
assembled by six mutually recursive stubs that each add a constant --
obfuscation, not arithmetic.  main stores it in copyProtResult and moveInScene
parks the resident in `while (1) dozeOff(-1);` if it is zero.

**Assemble cp_asm.s with `as68 -n`.**  as68 shortens branches on its
own and ignores an explicit `.w`; the original picks bsr.w in places
where bsr.s would fit (cpnxt's first call, +0x7e), so branch
optimization must be OFF and every branch in the file carries its own
size suffix.  Note also that `stx_check.sh`'s object list must mirror
`alcyon_link.sh`'s exactly -- if the symbol side-link disagrees with
LCP.PRG about object order, every symbol extent comes out wrong and
the sweep reports mass divergence that is not real.

titleScreen (0x6d7e) and moveInScene (0xe500) were written from scratch and
both match.  titleScreen brought three helpers the port never had:
eraseRectColor (0x871a -- panelErase with an explicit fill colour, the four VDI
attribute calls written out instead of panelBegin/panelEnd), eraseChar
(0x72e6 -- blank one 8x8 character cell) and enterField (0x718e -- the
fixed-width numeric field reader, which skips every third column so
the separators in MM/DD/YY and HH:MM cannot be typed over).

**The minigame mains share one skeleton** (playPoker and playBlackjack both
match it): a `goto round; next_round: gameTick(0x18); round:` label
loop rather than a loop statement, the Mfree/hideMouse cleanup written
INSIDE the first exit test with every other exit `goto`-ing into it,
each key read as its loop's condition, and cardKeyInput's idle sentinel
passed as 255 rather than 0.

walkStep's three static helpers (wkCyc, setHTgt, stairCyc) do NOT
exist in LCP_STX -- their bodies are written out at all sixteen call
sites -- and every stair state machine WRAPS to its F0 frame instead
of clamping at F3S.  Expect more of both.

Functions DELETED because LCP_STX has no counterpart: al_loan and
fLoad (rollResident inlines the NAMES read, main inlines the .SCN path),
mq_spgm (a duplicate of sendProgChange), concat22 and rd_hz (inlined into
startSfx).

A fifth unity unit exists now: **stx_u4.c** for the sound object that
sits just ahead of the big 0xdece one -- playSongFile 0xd9ea < startSfx
0xdafc < loadSounds 0xdcc4 < sfxSelect 0xdd88 < stopSfx 0xddd8.  The evidence
is that startSfx reaches stopSfx with a bsr while typeKeySound (inside the
0xdece object) reaches sfxSelect with a jsr.  aletter.c joined stx_u2
between drawTvPicture and typeKeySound; nextWaypoint and floorOfY joined stx_u1 as
adjacent parts.

  Object membership is as much of the work as source shape.  A call
  that is `jsr` in the port but `bsr` in STX means the callee is in
  the STX object; a `bsrw` where STX has `bsrs` means the callee must
  be placed immediately after the caller.  Both are fixed by moving
  the function into `parts/` and including it at the right point in
  the unity file (see the `parts/` list in stx_u1.c / stx_u2.c /
  stx_u3.c).  Several port files straddle two STX objects and had to be split
  through parts/: render.c (fillPanel -> 0x400c, the rest 0xdece),
  gfx_prim.c (copyScreen/initHouseBuf -> 0x400c, beginDraw/endDraw/drawPixel ->
  0xdece), walk.c (walkStep/playFootstep -> 0x400c with floorOfY, walkToTarget
  -> 0xdece), init.c (drawClock/redrawHands/drawHands/drawLine -> 0xdece),
  sprites.c (updateBody/deadHook/updateHead after gameTick), sprender.c
  (initMfdb -> 0x400c), renderx.c (printString/printChar -> 0x148fe), save.c
  (saveFile closes the 0xdece object), sound.c (sfxClick), tvanim.c
  (tvClearAnim), and agames.c joins the 0xdece object entirely.

  **Extraction hazard:** a regex that stops at the first column-0 `}`
  can still sweep the NEXT function (or a following
  `#include "parts/..."` line, whose relative path then no longer
  resolves).  After every extraction, check that the new parts/ file
  defines exactly one function and contains no `#include "parts/...`.

  **Finding a divergent function's STX address: use the CALL GRAPH.**
  The most reliable pairing signal is the set of already-matched
  callees.  For each divergent port function collect its call targets
  that are matched, translate them to STX addresses, and intersect
  with the call targets of each unclaimed STX slot; a 1.00 score with
  a plausible length is almost always right.  This pinned main 0x5546,
  loadSavedGame 0x5ac8, vdiInit 0x66fe, pickIdleAction 0x6210, simStep 0x133da,
  animRecPlayer 0x13aec, scrollStrip 0x16d5a and a dozen more in one pass.
  (stx_locate/stx_neighbor are much weaker -- stx_neighbor in
  particular reports the function AFTER a match, which is only right
  when the port and STX agree on what comes next, and it produced
  several confident-looking false pairings.)

  **Unclaimed-slot inventory.**  Marking every matched function's STX
  bytes as claimed and splitting the remaining runs at `link a6`
  prologues gives the list of STX functions still unaccounted for,
  with exact addresses and lengths.  Disassembling a small slot is
  often enough to name it outright (a 20-byte slot that clears two
  globals, a 36-byte slot that calls graf_mouse(257) = `showMouse`, a
  10-byte slot that just calls the next function).

## GOAL ACHIEVED (2026-09-03): BYTE-IDENTICAL to LCP_STX.PRG

**The build reproduces `DATA/LCP_STX.PRG` exactly -- MD5
eae52d14023b51d7ac459a90d37eed10, 123 352 bytes: text 104 156, data
12 260, bss 187 450, relocations 6 908.**  Reproduce from a clean tree:

    rm -rf source/build/alcyon
    source/tools/alcyon_build.sh
    source/tools/alcyon_link.sh
    LCP_REF=DATA/LCP_STX.PRG python3 source/tools/prg_diff.py

The final step is `tools/bss_remap.py`.  lo68 and the 1985 linker pack
the same `.comm` blocks at different offsets (altScreen appears to land
on an odd address -- but that is an ARTEFACT of the port's `+0x1FF`
reading, not a measurement; see the category-E note below), so TEXT,
DATA and the relocation stream come out identical while every relocated
BSS longword points somewhere else.  The original allocation is carried as
a checked-in spec, `tools/stx_bss_layout.tsv` (417 rows, port
symbol+offset -> address, bss size in the header).  alcyon_link.sh
takes a second SYMBOLS link as `lcp_sym.68k`, resolves the spec against
it, and rewrites the 3 842 affected sites; **the reference binary is
not read at link time.**  `bss_remap.py --gen` regenerates the spec
after a layout-affecting change, and its site-by-site pairing is the
proof that the port's reference structure matches the original's.

Keep the invariant: run prg_diff.py after any change.  Regenerate the
spec only when the layout really moved, and read the diff.

**prg_diff.py is not enough on its own.**  It compares the binary AFTER
bss_remap has rewritten every relocated BSS longword, so a wrong
variable reference is invisible to it -- as it is to verify_bytes and
stx_txtdiff, which wildcard relocated longwords outright.
`source/tools/reloc_audit.py` closes that hole: it pairs the two
relocation streams site by site (they are identical, because text and
data are) and reports six ways the port's variable structure can
disagree with the original's -- merges, aliases, split symbols,
symbols nothing relocates against, symbols whose base is only
INFERRED, and arrays declared larger than the original's storage.  Run
it after any change that touches a global.  What it should report:

    A merges          0
    B aliases         0
    C split symbols   0
    D unverifiable    0
    E inferred bases  1   altScreen
    F over-declared   0

**scn_cmn was not real** (closed 2026-09-05).  Ghidra's own main
settles it: the 30-byte dictionary read is
`move.l #0x2c6ce,(SP) / move.l #0x1e,-(SP) / bsr readFile`, and 0x2c6ce
is link-time 0x1c6ce -- scnDict.  The `@ 0x4cf7c` in the port's old
comment was simply a wrong address: 0x3cf7c is two bytes INSIDE
scnBuffer and would run over houseMfdb, typingOff and letterWord, every one of
them a symbol real relocations point at.  One object, two names, and
the unreferenced one is gone.

**Stale LABELS in Ghidra are not a different program.**  The open
project decompiles main with calls to `unScn`, `fLoad` and `lcp_load`,
which LCP_STX does not have as functions -- and that looks exactly
like the retired image until you check the bytes.  It is not: the
disassembly at 0x15546 matches our byte-identical build at text 0x5546
instruction for instruction.  Those were LCP_ORG-era NAMES still
attached to LCP_STX functions.  When a Ghidra name contradicts the
port, disassemble and compare bytes before concluding anything about
which revision you are looking at.  (Renamed 2026-09-05: unScn ->
decodeScn, fLoad -> loadFrameFile, lcp_load -> loadSavedGame, al_lost -> loadSprites,
sp_reglp -> defineSprite.)

**Syncing names to Ghidra: use `source/tools/sync_ghidra_names.sh`.**
The old `apply_ghidra_renames.sh` needed `RenameLcpGlobals.java`,
`list_data_symbols.java` and a fresh `/tmp/ghidra_syms.txt` -- none of
which are installed -- and it POSTed to `/run_script`, which this
plugin does not serve.  The replacement drives `analyzeHeadless` with
`tools/ghidra/LcpSyncNames.java`: no server, no GUI, works on a closed
project.  `sync_ghidra_names.sh verify` re-runs it read-only.

**But for ONE symbol, do not close Ghidra -- talk to the plugin over
HTTP** (established 2026-09-06).  The GhidraMCP plugin answers on
:8089 while Ghidra is OPEN, which the headless script cannot be.  It
takes `POST /<tool_name>` with a JSON body, and an earlier note here
that there is "no data-symbol rename endpoint" is WRONG -- the MCP
*tool* surface has none, but the plugin does:

    # what is actually at that cell, before touching it
    curl -s -X POST -H 'Content-Type: application/json' \
         -d '{"address":"0x2b6d6","length":2}' \
         http://127.0.0.1:8089/analyze_data_region
    # -> current_name, current_type, xref_count, xref_map

    curl -s -X POST -H 'Content-Type: application/json' \
         -d '{"address":"0x2b6d6","newName":"patAllowed"}' \
         http://127.0.0.1:8089/rename_data

Note `newName`, camelCase, where the address parameter is `address`;
`new_name` is silently null and the call fails with a Java NPE.  Other
live endpoints: `rename_or_label`, `create_label`,
`batch_create_labels`, `list_data_items`, `get_version`.  Endpoint
names match the bridge's tool names (`~/GhidraMCP/bridge_mcp_ghidra.py`
is the list); GET returns 404 on almost all of them, so probe with
POST.

`analyze_data_region`'s **xref_count is a free sanity check** and it
earned its keep: after correcting the action-table rows it showed
eventQueue with 18 xrefs (everything tests `eventQueue[0]`) against 1 each for
activeActions/moderateActions/relaxedActions (indexed once apiece in airandom.c) and 1 each
for alarmFrames/clockFrames/phoneFrames (one drawObject call apiece) -- Ghidra's own
analysis agreeing with the corrected pairing.  The plugin also warns
that a global "must start with g_"; that is ITS convention, not this
project's, and does not apply.

**The verify's expectations are GENERATED now** (fixed 2026-09-07).
They used to be a hand-written `~/ghidra_scripts/lcp_verify.tsv`,
outside version control and edited by hand during a sync session, so
renaming a port symbol made `verify` report a FALSE mismatch until
someone remembered that file too -- dg_petok -> patAllowed produced exactly
that (`want=dg_petok got=patAllowed`), with Ghidra being the CORRECT side.
`tools/gen_ghidra_verify.py` builds the list instead, from
`lcp_sym.68k` plus `tools/stx_bss_layout.tsv`, and
`sync_ghidra_names.sh verify` regenerates it every run.  Nothing to
hand-patch, so nothing to forget.

Two design decisions in that generator are worth knowing, because both
are about keeping the report free of noise a real drift could hide in:

  * **It expands the truncated linkage names**, against the identifiers
    the port declares at FILE SCOPE, and only where the expansion is
    unique.  Comments, string literals and K&R parameter lists are
    excluded from that name pool: prose supplies "controlled" and
    "controller" for `_control`, and `short index;` sitting at column 0
    between loadSounds's header and its brace is a LOCAL -- harvesting it
    made the libc symbol `_index` resolve to it and assert a name the
    repo never owned.
  * **It omits the ~98 library symbols.**  `___pname`, `__afreeb` and
    `_malloc_` have no declaration in this tree, so the repo cannot say
    what they should be called, and Ghidra's names for them follow no
    reproducible rule (`___pname` but `_afreebase`, `_iob`, `_ctype`).
    The hand-written file guessed, and those guesses were 14 of its 15
    standing mismatches.

The first run of the generated list immediately found four names the
hand file had been hiding -- `body_sh`, `body_pt`, `evnt_ti` and
`form_al`, all pushed by an earlier sync straight from lcp_sym.68k,
the same class of error as `lcp_pat` for `walkStep`.  It also found
five addresses where Ghidra had NO label at all.  Both are fixed and
**verify is now ok=693 mismatched=0 no_symbol=1**.

The one remaining is **altScreen, and it stays that way on purpose**.
The other four -- envPtrs, spareWord, posYOffset, psgVolRegs -- are DATA cells
nothing in the image references, and DATA is byte-identical to the
reference, so lcp_sym.68k's addresses ARE the reference's and labelling
them involves no inference.  altScreen is category E: its base is only
known from a +511 reference, so a label there would be a guess, and
guessing is what this whole apparatus exists to avoid.

**A contradictory sync list used to apply silently.**  The list
inherited from $HOME named 0x3d23c both `body_sh` and `bodyShapes`, so a
run renamed the cell twice and whichever row came last won -- which is
how the truncated names survived a sync in the first place.
LcpSyncNames now reports `SYNC NOTE DUPLICATE` when two non-D rows name
one address differently.

**The sync list is in the repo too** (`tools/ghidra/lcp_sync.tsv`, moved
from $HOME the same day).  It stays CURATED rather than generated on
purpose: the generated verify list names all 694 port symbols, and
pushing every one would overwrite the descriptive names Ghidra's own
analysis carries for the globals the map has never covered (defProgMap is
`midi_channel_volume` there).  Confirming one of those is research, not
a mechanical push.

Ghidra MUST be closed -- it holds an exclusive lock, and clearing a
LIVE lock is how the database gets corrupted.  The script refuses
rather than fight over it.  If a SIGTERM ever leaves `LCP.lock` and
`LCP.lock~` behind with no process running, those are stale and safe
to delete; verify afterwards by reopening headless before committing
the database.

Three things to get right when building the rename list:
  * **Ghidra address = link address + 0x10000.**
  * **For BSS, lcp_sym.68k's address is lo68's, not the reference's.**
    Take it from `tools/stx_bss_layout.tsv`, which is where the remap
    actually puts the symbol.  DATA and TEXT are byte-identical, so
    their link addresses are the reference's already.
  * **lcp_sym.68k carries 8-char TRUNCATED linkage names.**  Pushing
    those gives Ghidra `lcp_pat` for `walkStep` and `aes_ini` for
    `initAes` -- an earlier sync did exactly that, and four survivors
    of it (`body_sh`, `body_pt`, `evnt_ti`, `form_al`) were still in
    the database until 2026-09-07.  Expand them against the
    declarations in `include/*.h` first, or let
    `tools/gen_ghidra_verify.py` do it and read what verify reports.

Rename data symbols BY ADDRESS, not by name, wherever the port's own
name has changed -- and always where two names were SWAPPED.  Going by
name there chases a symbol that has moved or collides with the name
still held by the other cell.  That is how the noteHigh/noteLow pair had
to be done, and doing it by address is what revealed that GHIDRA had
them right all along and the port had them backwards.

State after the 2026-09-05 sync: 676 of 784 port symbols verified in
place by address, 0 failures.  Of the 97 that differ, 14 are DRI libc
internals (`___pname`), 4 are Ghidra placeholders with no name at all,
and 79 are globals the map has never covered -- the "~93 remaining"
its own coverage note describes.  Extending it is research, not a
mechanical push: each needs confirming that Ghidra's descriptive name
really is that symbol.  One to look at first is `defProgMap`, where
Ghidra says `midi_channel_volume`.

E is the one category that cannot be closed from the binary at all:
altScreen is referenced only at +511 through the align-up constant, and
that constant lives inside a relocated longword, so `+0x1FF` with base
0x1a7 and `+0x200` with base 0x1a6 are indistinguishable.

**But the layout leans hard on `+0x200`, i.e. base 0x1c866, one byte
BELOW what the port declares** (noticed 2026-09-07 while labelling the
symbol in Ghidra; not acted on, because it is a claim about the 1985
source and the maintainer's call).  Three independent indications:

  * **Every other symbol in the reference layout sits at an EVEN
    address** -- all 282 of them.  Under the port's `+0x1FF` reading
    altScreen is the only odd one in the whole BSS.
  * **The cell below it ends exactly at 0x1c866.**  `inEvent` is a
    `BOOL16` at 0x1c864, so it occupies 0x1c864-0x1c865 and 0x1c866 is
    the next free byte -- dense packing, which is what these `.comm`
    blocks do everywhere else.
  * **The two sibling align-up sites use +512, not +511.**  initHouseBuf
    0x65ae and fillPanel 0x6880 both `addl #512` then `andl #-512`, so
    `+0x200` is this program's idiom; only the altScreen site bakes the
    constant in, which is why it is the one that cannot be read
    directly.

Note the circularity to avoid: "the original does not even align them
-- altScreen lands on an odd address", written elsewhere in this file, is
NOT independent evidence.  It is a restatement of the `+0x1FF`
assumption.  Nothing else in the layout is odd.

Flipping it would keep the binary byte-identical (the stored longword
is the same either way) but moves the spec row, so it needs the
regenerate-and-review cycle plus a prg_diff.

**Decided (maintainer, 2026-10-04): do NOT flip it.**  The port keeps
`+0x1FF` and base 0x1c867.  The evidence above is suggestive, not
decisive, and the binary cannot settle it either way, so altScreen stays
the one category-E symbol as declared.  Do not re-propose the flip
without new external evidence.

**`sizeof` on an `extern T a[]` declaration is silently wrong in
Alcyon** (found 2026-10-05).  Where a unit sees the array only through
the header's size-less declaration, `sizeof(a)/sizeof(a[0])` compiles
to 1 -- Alcyon takes the element size for the whole array and raises no
error.  Name the count instead (PAT_FRAMES sizes patSprites and bounds
its loop).

**A constant subscript is not evidence of an array.**  Alcyon folds it
into the absolute address, so `arr[7]` and a plain short emit the same
instruction.  aes_intO[16] was a single short (now beatTicks); the cell
sits 14 bytes past AESBIND's int_out, which made "the sequencer borrows
int_out[7]" tempting and wrong -- int_out is only 14 bytes, so writing
it that way lands on the next global.  This is what category E guards:
a symbol referenced only at a non-zero offset has an inferred base, and
the inference is only as good as the assumed shape.

**A char array's declared size never reaches the codegen**, so only the
gap to the next cell the reference uses can settle it: anaScrambled is 10,
letterWord 40, sfxBuffer 56.  The last one means the original really does
overrun its Dosound buffer -- startSfx copies `size` bytes there
straight from SOUNDS.LCP, which holds longer effects.  Reproduced as
written; do not widen the buffer.  (But see "Is the 56 real?" under the
Hatari chapter: that reading is an inference, not a measurement.)

**The BSS accounting CLOSES, and it localises every open size question
to three symbols** (2026-09-06).  lo68 gives the port 185 892 bytes of
BSS where the reference has 187 450 -- bss_remap only patches the
header number -- so the reference holds **1558 bytes that no port
symbol claims**.  Summing the gaps between each remapped symbol and
its declared size accounts for **1556** of them (the missing 2 are the
last symbol's tail).  That is a useful invariant: every other byte of
the reference's BSS is claimed, so the port's sizes are right
everywhere except where a gap shows.  27 gaps exist and 24 are <= 20
bytes of alignment slop.  The three that matter:

      533   altScreen    category E -- its base is inferred from a +511
                       reference, so its size is undecidable (see
                       reloc_audit)
      488   loopStack    see below
      340   sfxBuffer    the Dosound-buffer question above

Re-run this sum after any change that touches a global: if the total
stops matching 1558, a declared size has drifted.

**loopStack's 488-byte hole: open, but harmless** (2026-09-06).  The
port declares `long loopStack[50]` (200 bytes) and the reference's next
used cell, noteToQueue, is 688 bytes away.  Every other mi_* symbol in the
region is dense, so this is a genuine standout.

Two things make it a WEAKER puzzle than sfxBuffer, and the difference is
worth internalising:

  * **Nothing sits inside the gap.**  sfxBuffer's case is forced because
    sfxDosStat/sfxDosCtl are referenced at +56/+58, INSIDE the disputed
    extent, which is what rules out a plain array and demands a
    struct.  Here the 488 bytes are untouched by any relocation, so
    "loopStack is simply bigger" and "loopStack is 200 and a dead ~488-byte
    global follows it" are both unforced.  Dead declarations are known
    in this source -- studioSig is declared and referenced by nothing,
    parseNumber is an uncalled static.
  * **The size has NO behavioural consequence.**  pushLoop guards
    `loopTop < 49` and writes [loopTop] and [loopTop+1]; popLoop reads
    [loopTop-2] and [loopTop-1].  loopTop starts at 9 and moves in
    steps of 2, so it is always odd: the last push is at 47 and writes
    [47] and [48].  Max index 48, so the highest byte touched is
    48*4+3 = **195 of 200** (an earlier version of this note said 49
    and 199; the conclusion is the same).  No overrun is possible at any
    declared size >= 200.  Whichever reading is right, nothing
    observable changes -- unlike sfxBuffer, where the answer decides
    whether a shipped overrun exists at all.

Curiosity worth recording: the loop stack's empty sentinel is
`loopTop == 9`, and initSongState initialises loopTop to 9 -- so indices
0..8 (36 bytes) are dead at the FRONT too.  Only [9..48] is ever
touched, a 160-byte window inside a 688-byte allocation.  (This said
`mq_zero`, which does not exist; the reset is in initSongState.)

An avenue that is CLOSED: declaration order cannot place a
hypothetical dead global here.  The 1985 linker's `.comm` order is not
source order -- the run around loopStack comes out in globals.c line
order 438, 247, 233, 273, 161, 30, 577, 97, 643, 537, 299, 199, 238 --
so there is no way to argue from where a declaration would have sat.

**Regenerating the spec needs the PRE-REMAP binary.**  alcyon_link.sh
leaves it as `build/alcyon/LCP_nobss.PRG`, and both `bss_remap.py
--gen` and reloc_audit.py default to it.  Running --gen against an
already-remapped LCP.PRG would pair the reference against itself and
freeze the drift into the spec.

**verify_bytes is not sufficient for this phase.**  It wildcards
relocations AND PC-relative displacements, so a function can report
MATCH while its internal branch targets differ (stepEnvelopes and playAnagrams
both did), and it walks the port's SYMBOL table, so `static` helpers
-- which Alcyon emits without a symbol -- were never compared at all
(`source/tools/archive/stx_unverified.py` prints those runs).  Two tools
carried this phase instead:
  * `source/tools/stx_txtdiff.py` -- whole-text compare, relocations
    only wildcarded.  `[START] [COUNT]` to focus.
  * a prologue-span pairing pass: split both images at `link a6`
    prologues that follow an rts, then match each LCP_STX span to the
    port span of the same length with zero differing bytes.  That is
    what produced stx_u2's function order and what proves the
    inventory complete -- **265 LCP_STX spans against 265 port spans,
    one to one.**

Three layout levers, all now applied:

 1. **Object order** -- alcyon_link.sh names LCP_STX's explicitly for
    the default build: midi_seq 0x12a, timerAIsr 0x219a, psg_asm 0x2272,
    cp_asm 0x22c0, stx_u1 0x400c, games 0x73e8, stx_u4 0xd9ea,
    stx_u2 0xde36, stx_u3 0x148fe, blkcp_a 0x17310, vdistx 0x1733a,
    then the library, with osbind.o right behind gemstart (the trap
    bindings sit at 0xfa).  stx_check.sh reuses that list verbatim --
    if the symbol side-link disagrees with LCP.PRG about object order,
    every symbol extent comes out wrong and the sweep reports mass
    divergence that is not real.
 2. **Function order inside each object.**  For a unity unit this is
    just reordering the #include lines -- but the unit then needs
    every header at the top (they emit no code, so layout is
    unaffected), and obdefs.h has no include guard of its own, so port
    sources include `obdefs1.h` instead.
    **LCP_STX did NOT group stx_u2 by source file**: aleisure's nine
    functions alone run from 0xe338 to 0x12ca0.  So the port has no
    action .c files left at all (aleisure, asimple, adoors, delivery,
    afood, abathrm, aidle, ahouse, aletter are deleted); every body
    lives in parts/, and **stx_u2.c's include list IS the object's
    function order**.
 3. **The VDI binding module.**  LCP_STX has ONE trap dispatcher and
    ONE parameter block where the port carried three copies of the
    same 22-byte routine (vdiown_a.s's vdi_go on vdipb, vdilib_a.s's
    vdi_go2 on vdipb2, VDIBIND's gsx1 on its private pblock) -- the
    port's entire +44-byte text surplus.  Its module is one object:

        vswr_mode 0x1733a < v_bar < v_gtext < v_opnvwk 0x17426
        < v_pline < vqt_attributes 0x174e4 < vro_cpyfm 0x1753a
        < vsf_color < vsf_interior < vsf_style < vsl_color
        < vst_color < vst_height 0x176b8 < wr_src < wr_dst
        < gsx1 0x1772e

    vqt_attributes and vst_height sitting BETWEEN Activision's own
    bindings proves they are not linked from VDIBIND there: the 1985
    source copied the DRI bodies in, as it did with the rest of the
    layer.  The default build therefore compiles `source/vdistx.c`
    (module in STX order; the nine shared bindings come from parts/,
    the four library-shaped bodies are written out) plus
    `source/vdistx_a.s` (wr_src, wr_dst and the single `_gsx1` on
    `_vdipb` -- defining `_gsx1` keeps VDIBIND's gsx1 member and its
    private pblock out of the link).  vdiown.h maps vdi_go/vdi_go2
    onto gsx1 for this configuration, tools/stx_units.txt skips
    vdiown.c and vdilib.c, and alcyon_link.sh drops
    vdilib.o/vdilib_a.o from the default LIST.

**Statics recovered in this phase** (all byte-exact, all found with
stx_txtdiff.py): pkrCallOrRaise 0x87a0, pkrEvalHand 0x8804, pkrShowdown 0x9a3a,
pkrOpenRank 0xa1bc, pkrDecideBluff 0xa24a, pkrCompDraw 0xa27a, pkrAnte 0xaf66,
bjScore 0xd1b4, bjPlayHand 0xd294, bjIsNatural 0xd608, bjDealCard 0xd67c,
bjShowBet 0xd78e, bjSettle 0xd864, warRound 0xb784, parseNumber 0x17278.
Recurring findings in this class: the counter is declared FIRST and
the inner loops reuse it; one local often doubles as two things
(pkrEvalHand's j is the bubble-sort flag, its tmp is both the swap
temporary and the wheel flag); comparisons put the computer's side on
the left; scan loops are written body-first with a break, not with a
compound for condition; flag arrays are tested bare; and a helper
often has NO explicit return on its success path, leaving the last
compared value in d0 (pkrOpenRank, the pickIdleAction pattern).  pkrMsgTake joins
pkrMsgBet and pkrMsgRaise as a char POINTER.

A static defined AFTER its caller needs a file-scope forward
declaration or Alcyon treats the call as an external and the linker
resolves it to 0 -- and playPoker reaches pkrShowdown with a bsr.s, so
pkrShowdown must sit immediately behind it.

Things that cost bytes the original does not have: a `static` Alcyon
emits even when nothing calls it (midi_seq.c's five mh_* header
handlers, games.c's gamePlWQ), and helpers whose LCP_STX version is
smaller (gameCleanup takes no argument there and does not free).  Both
classes are now gated.  The converse also happens: **LCP_STX emits
statics nothing calls** -- parseNumber (0x17278) has no jsr or bsr
anywhere in the image -- so an unreferenced helper in the 1985 source
still costs its bytes.

Two more findings from this phase: LCP_STX keeps seqBusy, envBusy,
seqCountdown, songActive and psgActive in the TEXT segment immediately behind
timerAIsr (0x226a-0x2271), and the last two are real BYTES, not BOOL16
words -- mq_tick.s defines all five itself now.

**Duplicated bodies are real.**  LCP_STX carries the "stand and look"
gesture twice -- 0x12c08 with `link #-10` (three locals it never
references) and 0x12c54 with `link #-4` -- and the callers name them:
playRecord/stopRecord reach the first (recordStoop), tvOn/tvOff the second
(tvStoop).  Beware the mirror-image trap: two functions with identical
bodies make length+content pairing report a duplicate that is not one.
0xe310 is endDraw, NOT a second panelEnd, even though their bodies are
the same `Setscreen(drawLogbase, -1L, -1)`; verify_bytes had simply never
compared it, because it skips functions under 48 bytes.

Source shapes recovered late in this phase:
  - The four SFX wrappers are ordered tvc, spe, hnd, grt (ids in the
    0xf91e SPEECH/3 and 0xf952 GREETING/2 bodies), and sayHello's
    random arm plays SPEECH on the non-zero roll, GREETING on zero.
  - gameTick's `if (pendX[carriedSprite] < 0) pendX[carriedSprite] = 0;` clamp
    is INSIDE the non-carrying arm -- the 0x1570e end-of-then jump
    (to 0x157bc, the epilogue, not to 0x1579a) is what says so.
  - playPoker's round loop: three `else if` chains are separate `if`s
    whose preceding arm closes with `goto next_round;`, and the
    trailing `goto next_round;` lives INSIDE the deepest block, which
    is why every end-of-if jump in the function targets the epilogue.
  - `x <= 11 && x >= 8` (not `< 12 && > 7`) for the face-card range.

Roadmap:
 1. ~~Function-level recovery~~ DONE -- 265/265 spans, zero code
    differences.
 2. ~~Object and function order~~ DONE -- text is byte-identical.
 3. **DATA and BSS layout.**  Analysed and largely fixed 2026-09-03
    by RELOCATION PAIRING: the text is byte-identical, so its 6429
    relocation SITES are identical in both binaries, and each site's
    stored longword gives a port-address -> LCP_STX-address pair.
    That pairs ~1070 distinct addresses and yields LCP_STX's whole
    data/bss layout without guessing.  **This is the tool for the
    layout phase** -- rebuild the pairing after any change and ask it
    which symbols are in the wrong segment, the wrong size, or the
    wrong order.

    Deltas went from data +3008 / bss +53884 to **-44 / -580**.  What
    the pairing showed and what was done:

    * 155 port DATA symbols were BSS in LCP_STX -- every
      `short x = 0;`.  Alcyon puts an explicitly zeroed global in
      .data; LCP_STX writes `short x;` and gets a `.comm`.  Twenty of
      them were NOT zero (compChips/plyrChips 400, ticksToNext/nextEvTick/
      lastExpTick/envDivider 100, noteVolume 15, loopTop 9, waterLevel 7,
      walkSpeed/cmdPriority 5, foodSupply 4, bowlLevel/anaGuessNum/screenScale 1,
      lastAction/g_msmap/carriedSprite -1, vdipb's five pointers) -- LCP_STX
      initialises none of them and each has a run-time writer.  vdipb
      is safe because v_opnvwk assigns all five entries before its
      first trap.
    * 8 port BSS symbols were DATA in LCP_STX and got their real
      contents, read straight out of its data segment: bitSet32 and
      bitClear32 (LCP_STX ships the 32 shift/mask longs rather than
      building them at run time -- so initBM is not "dead code", it is
      redundant), noteMap, sentProgram, chanMap, pendReady, mouseHidden, phraseTable.
    * **phraseTable can be a real table after all.**  Alcyon rejects the
      NESTED form `{ {..}, a, p }` with "mismatched curly braces", but
      takes the FLATTENED list -- which is how LCP_STX ships it.  And
      the port's host-side rows had action and priority the wrong way
      round in 33 of 34 rows: matchCommand returns the byte at +10 and
      adds the byte at +11 to cmdPriority, and LCP_STX's row 0 is (24,15).
    * **noteMap's static content is 0..99 then 110..127 then zeros** --
      the row 100..109 is missing from the 1985 table.  Preserved;
      buildNoteMap rewrites all 132 entries before anything reads them.
    * BSS was two over-allocated arrays.  altScreen and houseBuf are ONE
      aligned screen each (32512), not two -- the "alt screen at
      +0x8000" reading came from the `&altScreen[0x8000]` bug.  stripStore
      is 12832 bytes: fillPanel's largest caller is mgSetup's
      fillPanel(0x4d) = 77 rows of 160, plus the 512 the align-up can
      shift (LCP_STX's gap there is 12836).
    * SPRITE_HW_SLOTS_ALLOC is 8 again.  The port had widened those
      arrays to 10 so a stray slot-9 write stayed in bounds regardless
      of link order; LCP_STX tolerates it because the write lands in
      the ADJACENT array (pendY[9] == drawnWidth[1]).  That safety now
      rests on reproducing the original's adjacency.
    * Deleted workin/work_out and g_setmt/g_setaw/g_setah -- duplicates
      of work_in/wk_out and the g_obt* trio, referenced by nothing.

    **A 2-D array's ROW STRIDE is written down in the text.**  Alcyon
    indexes `T a[N][M]` as `base + i * sizeof(T[M])` and emits that
    scale as a literal `muls.w #K,Dn` (or a shift for a power of two),
    so `source/tools/archive/stx_strides.py` reads every array's stride back
    out of the disassembly.  Combined with the relocation gap it gives
    the OTHER dimension for free: N = gap / K.  It independently
    confirmed objMfdbs[56] (stride 20, gap 1120), wpzAnswers[5][12] (stride
    12, gap 60) and SPRITE_HW_SLOTS = 8 (slotImgMfdb/slotMaskMfdb, stride 20,
    gap 160), each of which had been derived a different way -- and it
    checks a declaration outright: if the port says `a[N][M]` and the
    text multiplies by anything but M, one of them is wrong.  Watch for
    false positives: a `muls.w #10` next to a reference to a char
    buffer is decimal arithmetic (`d[1]*10 + d[2]`), not indexing.

    **The code's own loop bound is the authority on an array size.**
    main's OBJECTS walk is a literal `for (i = 0; i < 56; i++)`, so
    objMfdbs/objWidths/objHeights are [56] -- and LCP_STX's gaps for all
    three agree (1120/112/112).  Conversely a loop bound can be a
    generous limit rather than the size: loadSounds walks `index < 500` but
    LCP_STX's sfxData measures ~100 bytes, because the SOUNDS.LCP
    size-0 sentinel ends it after ~25 blocks.  And LCP_BODY_DEST_WORDS
    is 256 even though expandFrame only ever writes 168 of them -- four
    independent gaps (bodyImage/bodyMask/headImage/headMask, 512 bytes each)
    say the original declared a round 256.

    **Screen buffers are 32512, not a round 32768.**  32000 plus the
    512 the align-up can shift.  All three align-up sites mask to 512,
    which is visible in the binary -- sprites.c 0x15110 pushes
    altScreen+0x1ff then `andi.l #-512,(sp)`; initHouseBuf 0x65ae and
    fillPanel 0x6880 both `addl #512` then `andl #-512`.  The ST
    hardware only needs 256-byte alignment (which would make 32255
    enough), but this code does not use it.

    **DATA IS DONE (2026-09-03).**  12 260 == 12 260, the relocation
    site lists are IDENTICAL, and only NINE bytes differ: the low three
    bytes of each of envPtrs's three pointers into BSS, whose 14-byte
    stride already matches and whose base moves once BSS is laid out.

    Getting there needed one more idea beyond relocation pairing:
    **a compilation unit's .data comes out in source order, and its
    string bodies come out in the order c168 met them.**  Both streams
    therefore record where each declaration sits relative to the
    functions around it, and the two constraints together pin a global
    exactly:
      * A global's own bytes land among the globals of the file that
        declares it, in declaration order.
      * A string literal it names lands in the unit's literal pool,
        after the literals of every function compiled before that
        point.
    So a pointer whose string is late in the pool was declared late in
    the source -- e.g. pexName ("pex.lcp", not "PE0.LCP") sits between
    loadSprites and main, and letterSignoffs's four sign-offs between playRecord and
    writeLetter.  Moving such a declaration moves BOTH its bytes and its
    string, so a neighbour sometimes has to move with it (typingSprites
    followed letterSignoffs).  The port carries this as per-object data files
    included at the right points: dat_world.c/dat_aitables.c/dat_colors.c/
    dat_pexname.c, dat_house.c/dat_letter.c, dat_anim.c/dat_parser.c and dat_sound.c,
    all listed in tools/stx_units.txt.  (games.c declares its globals
    inline at the same four points since 2026-10-05; the dat_games*.c
    files were folded in.)

    **A switch jump table splits a data file.**  Alcyon emits the table
    into the .data of the object holding the function, so anything
    declared after that function lands after the table: runEvent's and
    runAction's occupy 0xa20..0xaf3 and getKey's 0xba4..0xbe7, which is
    why stx_u1's globals come in three pieces.  A table's targets all
    point inside one function, which is how to tell it from a string
    pointer array.

    Content recoveries that fell out of the same comparison, each
    settled by the reference's own bytes:
      * sfxPriority is 26 entries, not 32.  The port's dump had swallowed
        six bytes of studioSig, the ten-byte Music Studio file signature
        (0xCD "Mstudio" 0xCD 0x02) that every SOUNDS.LCP and .SNG
        starts with -- a declared global nothing references.
      * defProgMap: sixteen bytes of initialized program map that the
        port had swallowed as keyScaleMask's second half while pointing
        progMap at a same-named EMPTY BSS array.  _mi_pgmapb and
        _mi_pgmap both truncate to _mi_pgma, so the pointer had been
        initialized to its own address.
      * wordByte is 161 bytes: it ends in -1 and Alcyon pads the odd
        length to 162.  That 0xff had been mistaken for a {255, 0}
        sentinel at the head of wordBit.
      * dogRoamSpots and dogYNudge are nine entries (the picker's index is
        rndRng(base, 8)), dogXNudge eleven.
      * monthNames holds three-letter abbreviations, so the calendar
        reads "Sep 4, 1985"; letterSignoffs's sign-offs are real strings, not
        the four NULLs an LCP_ORG-era comment claimed; the anagram
        prompts are padded to 19 characters so each overwrites the
        last; anaPrompts[10] and anaWrongMsgs[5] are declared past their
        initializer lists and Alcyon zero-fills the tails.
      * env_val, g_mccha, g_dsb and g_obtmp do not exist.  They were
        referenced by no code -- only by prose in comments -- and with
        them parked at the end the port carried 404 data relocations
        against 402.
      * parseSongHeader has no default arm.  Its default slot pointed at a
        `bra` that the text (already byte-identical) still contains;
        writing `break;` after the MIDI_HDR_END arm's `return;` keeps
        that unreachable branch and sends the default straight to the
        switch end.

    **BSS: DONE.**  Its layout is the LINKER's `.comm` allocation and
    matches no surviving tool, so it is not reproduced -- it is
    REMAPPED after the link from a checked-in spec (see the top of
    this section).  What the port had to fix first was not sizes but
    REFERENCES: pairing every relocation target and demanding the same
    SEGMENT, and the same address for text and data targets, turned up
    nine bugs no byte comparison can see.

      * dogNextWaypt and nextWaypoint had their first comparison's operands
        the wrong way round.  Alcyon evaluates the RIGHT operand
        first, so `floorOfY(dogY) != floorOfY(dogYTarget)` reaches dogY in
        the second relocation -- the port compared the same two values
        but loaded them in the other order.
      * gameTick's four sound guards test sfxPlaying, the "an effect is
        playing" flag sfx_irq sets, not sfxPending.
      * mgWaitKey reads the global waterLevel, not resident.water_level.
      * screenMfdb is a `short[10]`, not an MFDB, and initHouseBuf clears its
        first two words -- the halves of fd_addr -- where the port set
        fd_w/fd_h and passed the base four bytes below what copyScreen
        used.  (Alcyon rejects `((short *) &screenMfdb)[0] = 0` outright,
        "no code table for =", which is its own argument that the
        original declared an array.)
      * g_msmap and songEndPtr are one variable: the end-of-sequence
        pointer, with -1 for "no limit".
      * noteDur is a SECOND duration cell -- parseEvents writes it and
        only queueNote reads it, while peekNoteDur's identical expression
        goes to ticksToNext, which drives the tick counters.
      * noteHigh / noteLow were named backwards (0x60 is the TOP of the
        playable note range), and sendMidiEvent's guard tests the low limit
        first.
      * leaveGameTable and rejoinTable write typingOff, not keysBlocked.
      * redrawHands's second drawHands call reads the cached clockMinute and
        clockHour back rather than t_min/t_hour.

    The last of these was last_hz / mi_lasT: ONE cell in the original,
    word accesses from the compositor and byte accesses from the
    sequencer, a byte write landing on the word's high half.  A cast
    macro does NOT express it -- `#define mi_lasT (*(char *) &last_hz)`
    makes Alcyon take the width from `&last_hz` and emit move.w where
    the original has move.b.  A UNION does: `union LASTHZ { unsigned
    short w; char b; }` with `#define last_hz lasthz.w` and
    `#define mi_lasT lasthz.b` keeps every use site unchanged and emits
    the original's widths exactly.  One symbol, one address, and the
    spec dropped from 417 rows to 416.  bss_remap.py still allows
    many-to-one and prints any alias, but there is none left.

    **Relocation pairing catches what byte comparison cannot.**  Both
    verify_bytes and stx_txtdiff wildcard relocated longwords, so a
    function can match byte for byte while the ADDRESS it loads is
    wrong.  Two such bugs fell out of this pass:
      - renderFrame's alternate compositing buffer.  `&altScreen[0x8000]`
        does not mean what it looks like: Alcyon's int is 16-bit, so
        0x8000 is -32768 and c168 emitted `move.l #-32768+_scrbufA` --
        the alt screen base was a pointer into the TEXT segment.
        LCP_STX stores `altScreen + 0x1FF`, the same aligned buffer
        initMfdb uses.
      - mq_tick.s had songActive and psgActive swapped (LCP_STX: psgActive
        0x2270, songActive 0x2271), so seven relocations pointed one byte
        off.
    With both fixed, every text relocation resolves to the same
    segment as LCP_STX's and every text->text one to the identical
    address.

## Running it under Hatari (2026-09-04)

Setup: TOS104US.ROM (never EmuTOS) copied somewhere with NO SPACES in
the path -- Hatari's option parser rejects a quoted path -- plus
`--machine st --cpulevel 0 --cpuclock 8 --memsize 1`.  Without those
the saved config's MMU/68030 settings double bus error during boot,
which looks like a game crash and is not.

**Every scripted launch also needs `--confirm-quit off`** (added
2026-09-07).  The default is ON, so a quit request -- `hatari-shortcut
quit` down the command FIFO, a SIGTERM from the scripts' own `pkill`,
or closing the window -- pops a modal "All unsaved data will be lost.
Do you really want to quit?" alert and WAITS.  The process survives its
own shutdown, a stale emulator is left on screen, and the next run's
`pkill` finds a window already sitting on a dialog.  All four launch
sites pass it now (hatari_probe.sh, run_hatari.sh x2,
test_longrun_stable.sh), and every `pkill -x hatari` escalates to
`pkill -9` after a second, which covers an instance someone started by
hand.  The Hatari MCP server does not have the problem at all.

What works: the build boots, draws the title screen, takes the
guestbook name/date/time through enterField, loads HOUSE.SCN and draws the
house, and runs for ten emulated minutes with the dog wandering all
three floors and the clock advancing, with no frame corruption.

**What does NOT work: the copy protection.**  Under Hatari `checkCopyProt`
always takes its failure path -- `copyProtResult` reads 0, so `moveInScene` enters
`while (1) dozeOff(-1);`, which re-runs `waitHeadTurn()` every iteration:
**the resident stands and waves for ever and the game never starts.**
`cpretv` (text 0x2604) is also 0, so it bails inside `cpseek`/`cprd`
-- the restore-to-track-0 and seek-to-track-79 step -- before it ever
issues the Read Track (0xE4) that reads the protected track.  Tried
without effect: --fastfdc off, --compatible on, --cpu-exact on,
--protect-floppy on, --drive-a-heads 1 and 2.

This is NOT a port defect, and the control is decisive: the run that
fails is `A:\LCP.PRG` off the Pasti image itself -- the original 1985
binary, which cmp shows is byte-identical to what we build.  Do not
chase it in the C source.  When a session shows the resident waving on
the spot, read copyProtResult before assuming a regression.

**Build with `-DSKIP_COPYPROT=1` to actually play it** (see "Launching
/ running the port").  Verified 2026-09-04 from a GEMDOS drive: the
move-in cutscene plays, the dog arrives, the resident walks down from
the attic, sits in the armchair to read, and later changes clothes --
about ten emulated minutes with no corruption.  That configuration is
NOT byte-identical, by construction; rebuild from clean before
checking prg_diff again.

Launching from a GEMDOS drive fails earlier and differently: checkCopyProt
calls Dgetdrv() and derives the PSG drive-select from it, so on C: it
selects no drive at all and spins in the FDC wait.  The game has to run
from the drive holding the disk.

**A gated build's BSS layout is not the original's, and that is not
cosmetic** (diagnosed 2026-09-06).  A `-DSKIP_COPYPROT` run used to die
at **VBL 16983**, reproducible to the frame: a bus error reading
`$ffffffa8` inside TOS's VDI at `$fd23da`, after which TOS loops on
`Pterm(-1)` and the program exits -- about 4.7 emulated minutes, which
is the "game exits after four minutes" report.

It is the `sfxBuffer` overrun, and it is worth knowing how it was found
because the same route works for any wild-pointer crash here:

  * `--trace vdi` names the failing call outright (`VDI 0x6D`,
    vro_cpyfm).  `--trace gemdos,cpu_exception` is 300 MB of normal
    trap dispatch -- exception 33 is TRAP #1, 34 is TRAP #2, 28/30 are
    autovector interrupts.  None of those is a fault; only exception 2
    is.
  * Hatari drops into its debugger on a bus error, so piping commands
    to its **stdin** dumps memory at the fault.  The first debugger
    entry is the harmless boot-time `$ffff8a00` blitter probe, so the
    script is `c` and then the real dump.
  * The load base is in the log: `Mshrink(0x12496, ...)` gives the
    basepage, text is basepage + 0x100 = **0x12596**, and
    `runtime - 0x12596` indexes `lcp_sym.68k` directly.

That gave `contrl[0]=109`, a source MFDB of `objMfdbs + 0x118` (stride
20, so object 14 -- perfectly valid) and a `pxy` of
`0,0,15,0x8003 / 271,92,286,0x805F`.  Working back through drawObject,
`sy2 = objHeights[14] - 1`, so `objHeights[14]` was `0x8004`.  `objWidths` was
intact; `objHeights` held **SOUNDS.LCP block 17's payload[56:], byte for
byte** -- `startSfx`'s copy running off the end of `sfxBuffer[56]`.

SOUNDS.LCP has 23 effects; three exceed 56 bytes -- block 8
(SFX_HEAD_NOD) and block 17 (SFX_TOILET_REFILL) at 148, block 19 at
60.  So the worst overrun is **92 bytes**.

**Is the 56 real?  UNDECIDED, and the binary cannot decide it**
(raised by the maintainer, 2026-09-06).  A declared array size never
reaches the codegen, so `sfxBuffer[56]` was only ever inferred from the
distance to the next referenced cell.  `0x3fe48 -> 0x3ffd8` is exactly
**400**, which invites the reading that the original declared one
400-byte object and that `sfxDosStat`/`sfxDosCtl` are FIELDS INSIDE it at
+56/+58 -- in which case there is no overrun at all and the port has
simply mis-split one object into three.

What is settled: a plain `char sfxBuffer[400]` plus two separate
`short`s is IMPOSSIBLE.  `.comm` blocks pack densely here (see
0x3fe2a/0x3fe2e/0x3fe46), so a 400-byte buffer would put `sfxDosStat` at
+400, not +56.  If the buffer is 400 those cells must be struct
fields.

What is not settled, and cannot be from the image:

  * 56+2+2 needs an unreferenced ~340-byte global at 0x3fe84.  That is
    NOT exotic in this source -- `studioSig` (the ten-byte Music Studio
    signature) is declared and referenced by nothing, and `parseNumber`
    (0x17278) is a static with no caller in the whole image.  There is
    a second unexplained hole of the same kind at `loopStack` (+488).
  * A 400-byte struct needs a 56-byte buffer, two write-only status
    words, and a 340-byte unused tail.
  * 400 is round; so is the 340 the other model leaves.
  * Both models are BEHAVIOURALLY IDENTICAL -- under either, any
    effect over 56 bytes writes those two cells, and under either they
    are write-only.  No run can tell them apart, and the shipped
    binary is byte-identical either way.
  * A tempting false lead: `0xff` then `0` is the Dosound terminator,
    which would make the cells sound DATA.  It does not hold -- the
    reference emits `move.w`/`clr.w`, so the bytes are `00 FF 00 00`,
    not `FF 00`.

**THE MUSIC STUDIO CANNOT SETTLE IT EITHER** (checked 2026-09-06).
The obvious external source is the Activision Music Studio ST disk,
whose player LCP's sequencer descends from, and it IS on this machine
under `Retro/Atari ST/music_studio_activision_(usa)`.  Extracting it
and diffing its `AUDIO.PRG` against LCP_STX finds 10 063 shared bytes
-- but they are the copy protection (97.2% of cp_asm), the MIDI
sequencer's descent from the Music Studio player (buildNoteMap 73.8%,
sendMidiEvent 44.2%), and DRI library.  **startSfx shares ZERO of its 456
bytes**, and the whole 0x400c-0x1733a game span shares nothing.  The
function that copies into sfxBuffer is LCP's own code, so Music Studio's
layout says nothing about that buffer.  Its `STANDARD.SND` is an
instrument-NAME table (signature version 0x01), not Dosound data, and
is no help either.  That avenue is closed; anything further has to
come from actual 1985 source or an analysis note predating the Ghidra
sync.

Ghidra's independent analysis calls them `soundeffect_dosound_status`
and `soundeffect_dosound_control`, separate from
`soundeffect_DoSound_Buffer[]` -- the same model the port uses, but an
analyst reading absolute addresses cannot distinguish a struct field
from a global either, so that is not evidence.

Treat the paragraph below as describing the port's CURRENT model, not
a proven fact about the 1985 source.  Settling it needs external
evidence, not another sweep.

Why the shipped build does not care: bss_remap puts `sfxBuffer` at
0x3fe48 followed by `sfxDosStat` (+56) and `sfxDosCtl` (+58) -- both
**write-only**, set by `stopSfx()` and read nowhere in C or asm -- and
then 342 bytes no symbol claims (next is `drawLogbase` at +400).  The
overrun dies in that hole.  That is why 1985 shipped it.  A gated
build skips bss_remap, and lo68 puts `objHeights` -- the 56-entry object
HEIGHT table -- at exactly +56.

`globals.c` therefore pads `sfxBuffer` to 400 **in test builds only**
(`SKIP_COPYPROT` / `SKIP_TITLE` / `SKIP_MIDI`), reproducing the
original's gap.  The shipped build keeps 56: widening it there would
change the BSS size in the header and break byte identity.  Verified
both ways -- shipped still MD5 eae52d14..., gated now runs 40 000 VBLs
with no bus error and no exit.

Two harness lessons from the same session.  `test_longrun_stable.sh`
ran to 15 000 VBLs, i.e. it stopped **1983 VBLs short** of the bug and
scored STABLE; the default is now 30 000.  And this Hatari wants
`--avirecord on` -- the bare flag now eats the next argument, which is
why the script reported "didn't produce an AVI" while swallowing
`--auto`.

**Song actions hang when run from a GEMDOS (host-folder) drive**
(observed 2026-10-05 through the Hatari MCP's run_program).  After
PLAY PIANO the game froze: frameCount stopped, and the user stack showed
openFile -> form_alert -- the "cannot open" retry loop, invisible because
the alert draws to a screen the game is not showing.  Likely cause, NOT
verified: playOrgan and playRecord pass playSongFile a pointer into the DTA's own
d_fname, and playSongFile's Fsfirst(filename) overwrites that DTA before the
name is read; real TOS on a floppy copes, Hatari's GEMDOS emulation
apparently does not.  Test song playback from a floppy image, not a
mounted folder, before suspecting the port.

*Correction (2026-11-22):* from a floppy image the organ and in-range
records play under both TOS 1.0 and TOS 1.04, so the floppy advice holds.
But a floppy is not enough on TOS 1.04: a record pick past the last .SNG
file hangs in the same "Bad file open" alert there -- an original bug,
see "Four bugs confirmed in Hatari" below.

**cp68 has no `defined()`.**  `#if defined(A) || defined(B)` does not
fail the build loudly, it just makes the file MISS; collect the gates
with separate `#ifdef`s instead.

## Every typed command tested (2026-09-06)

The parser's whole reachable surface, driven through the Hatari MCP and
checked against `queueActions`/`queueCount`, which is where submitCommand appends the
action matchCommand returned.

**How the parser works, and how to enumerate it.**  Each recognised
word ORs `bitMask8[wordBit[w]]` into `phraseBits[wordByte[w]]`; each of phraseTable's
rows is a 10-byte mask plus an action at +10 and a priority at +11, and
a row fires when its mask is a SUBSET of the accumulated bits.  First
match wins.  So the command set is fully derivable from the tables --
pick, for each bit a row needs, a word that supplies it, then check no
earlier row is also satisfied.  `PLAY GAME` -> row 22 -> action 16
validates the model against observed behaviour.

**33 rows, 31 reachable, all 31 verified.**  One command per row:

    1 MAKE LOG 20        2 YOU SEEM COLD 20    3 USE LOG 20
    4 PUT MUSIC 5        5 TIDY UP OUGHT 36    7 USE PIANO 26
    8 USE SONG 26        9 TICKLE IVORIES 26  10 TYPE NOTE 7
   11 IS NOTE 7         12 BRUSH TEETH 17     13 MESSY TEETH 17
   14 DRINK WATER 13    15 SEEM GLASS 13      16 FEED DOG 31
   17 FILL CAN 31       18 OPEN CAN 31        19 MOON 8
   20 TIRED MUSIC 6     21 HATE MUSIC 6       22 USE WAR 16
   23 DUST ADDITION 14  24 ATARI 2            25 WHAT IN UPSTAIRS
   CLOSET 27            26 WHAT IN BEDROOM CLOSET 34
   27 WHAT IN KITCHEN CABINET 18              28 WHAT IN FILING
   CABINET 16           29 WHAT IN FREEZER 18 30 WHAT IN FRIDGE 18
   31 WHAT IN DRESSER 34                      32 WHAT IN NIGHTSTAND 34

**TWO rows can never fire, and it is the 1985 data that says so** --
the tables are byte-identical, so these are the original's quirks, not
port bugs.  Both predictions were confirmed by typing them: neither
produced a queue entry.

  * **Row 0, ACTION_HELLO.**  Its mask needs byte 9 bits 0x01|0x02.
    Only five words reach byte 9 -- EXCUSE, PARDON, HELLO, ATTENTION,
    HEY -- and ALL FIVE carry bit 0x02.  Nothing supplies 0x01, so the
    greeting action is unreachable from the keyboard.
  * **Row 6, the `MESSY IS HOME` phrasing of ACTION_CLEAN_UP.**  It
    needs byte 4 bit 0x08, which only `IS` at vocabulary index 84
    supplies -- and index 84 is a DUPLICATE.  lookupWord returns the
    first spelling match, index 26, whose bit is byte 1 0x02.  (The
    action itself is still reachable through row 5, `TIDY UP OUGHT`.)

**vocabulary has four dead entries.**  lookupWord scans linearly and returns
the first match, so a repeated spelling makes every later copy
unreachable: **START** (idx 35, shadowed by 20), **LIKE** (71, by 3)
and **IS** (84, by 26).  And index 0, **PLEASE**, is dead for a
different reason -- matchCommand tests `lookupWord(...) == 0` as
"unrecognised", so the word at index 0 can never contribute its bit
and instead takes the +4 priority PENALTY that unknown words get.
Saying please makes the request less likely to be obeyed.

**Correction (2026-10-05):** the opposite.  A request's priority must reach
8 to be obeyed and is dropped below 4, so PLEASE's +4 makes it MORE likely
to be obeyed; and words the vocabulary does not know add nothing at all --
`lookupWord` returns -1 for them, and only 0 triggers the +4.  See
docs/PEOPLE.md, "Typed requests".

Method notes: a newline inside `type_text` acts as Return, so several
commands go in one call; the queue holds 10 and submitCommand drops anything
further, so drain it under turbo (watch queueCount) between batches.  A
long batch can silently lose a keystroke -- two commands that failed
in a batch of five both worked when retyped alone, so re-test a
failure individually before believing it.

## All ten handleKey key commands work (2026-09-06)

Driven through the Hatari MCP and verified by STATE, not by animation
-- each one has a global that must move:

      Ctrl-A  0x01  alarm     alarmRinging set, then cleared when consumed
      Ctrl-B  0x02  book      queueEvent() entered
      Ctrl-C  0x03  phone     queueEvent() entered
      Ctrl-D  0x04  dog food  queueEvent() entered
      Ctrl-F  0x06  food      queueEvent() entered
      Ctrl-M  0x0D  Return    submitCommand -- proven all session (PLAY GAME,
                              CALL DOG, every minigame answer)
      Ctrl-P  0x10  pat LCP   patActive set then cleared (the RESIDENT,
                              not the dog -- see below)
      Ctrl-R  0x12  record    queueEvent() entered
      Ctrl-W  0x17  water     waterLevel 4 -> 7 for three presses
      (8)           erase     typedCursor 5 -> 4, typedLine[4] nulled --
                              works from the cursor-LEFT arrow and
                              from Backspace, which are the same code

**`KEY_CURSOR_LEFT` is named correctly** -- an earlier note in this
file called it a misnomer and that was WRONG, retracted 2026-09-06.
getKey has `case 0x4b: return 8;`, and 0x4b IS the cursor-left
scancode, reached because the arrow's ASCII byte is 0.  Backspace
independently IS ASCII 8.  So the two keys are aliases and both erase
a character; measured, the arrow takes typedCursor 5 -> 4 and nulls
typedLine[4].  (titleScreen and enterField spell the same code as a bare `8`.)

The retracted claim came from a test run with turbo ON, where the
arrow appeared to do nothing.  It was the textTimer confound below:
key code 8 is NOT in tick.c's exempt list, so a key arriving after
textTimer has expired hits `typedCursor = 0` FIRST and the erase then finds
an empty buffer.  With turbo off the same keypress works every time.
A key that looks dead under turbo is the emulator's pacing, not the
port's.

**Ctrl-P pats the RESIDENT, not the dog** (corrected by the
maintainer, 2026-09-06 -- an earlier note here called it "pat dog",
which is wrong).  The code says so three ways:

  * the handler sets `resident.happiness = MOOD_HAPPY` -- the RESIDENT's
    mood, with `happiness_duration_active` reloaded;
  * the animation cycles `SPRITE_PET_HAND_1..6` -- a HAND, drawn
    `SPRITE_BEHIND_LCP` and ping-ponged 1->6->2 by tick.c -- at a
    FIXED (192,165), i.e. the player's hand reaching in, not the
    resident reaching for anything;
  * (192,165) is the phone: tick.c draws OBJ_PHONE_2 at (190,168),
    and answerPhone draws od_med1 at the same spot.

**Two renames followed, and only two** (2026-09-06):

    POS_BTM_DOG_FOOD (43)  ->  POS_BTM_COUCH
    dg_petok               ->  patAllowed

`POS_BTM_COUCH` is `posXHalf[43] = 110`, i.e. **x = 220** on the BOTTOM
floor.  That is the couch beside the phone, and three things say so:
sitWithDog sits there with `STATE_SIT_COUCH_UPRIGHT` and parks
SPRITE_READING_1 at (221,172); answerPhone answers the phone there; and
the real dog bowl is `POS_BTM_DOG_BOWL` (33) at x = 16, over in the
kitchen, used by feedDog.  The old name had ONE user -- callDog --
and was almost certainly guessed from callDog's own name, which makes
it circular evidence.

**The rest of the "dog" cluster was left alone, because it is not
wrong.**  sitWithDog genuinely drives `STATE_SIT_COUCH_PETTING_DOG`: the
resident really does pet the dog on that couch.  So `callDog`
(crouches -- plausibly calling the dog over), `petDog`,
`ACTION_CALL_DOG` and `ACTION_PET_DOG` all have real dog evidence and
keep their names.  `POS_BTM_DOG_FOOD_STORE` (44) is referenced by
NOTHING, so renaming it would swap one guess for another; left as is.

**Correction (2026-10-05):** it does not.  Run under Hatari, action 19 shows
him in the red armchair by the phone holding up an open book --
`SPRITE_READING_1`, drawn at (221, 172) over his face -- with the dog
elsewhere in the house; nothing in sitWithDog, callDog or petDog reads or
sets any dog variable, and the dog's target is only ever set by its own
wander picker.  The "dog" names describe what the first analysis guessed.
See docs/PEOPLE.md, "Misleading names".

Renaming cost nothing here and that was checked, not assumed:
POS_BTM_* are `#define`s, and neither patAllowed nor patActive has a row in
`tools/stx_bss_layout.tsv` (only patFrame does, and "petting anim
frame" is already accurate).  `bss_remap.py --gen` reproduced the
spec UNCHANGED at 416 rows, prg_diff stayed BYTE-IDENTICAL, and
reloc_audit stayed clean.  Anything that DOES have a spec row needs
the regenerate-and-review cycle before it can be renamed.

For testing: patAllowed is set ONLY by callDog, which no typed command
reaches -- neither ACTION_CALL_DOG (40) nor ACTION_PET_DOG (42)
appears in phraseTable, so both are autonomous-only.  The reachable route
is a phone call (answerPhone calls callDog), but the YES window is narrow
and easy to sample past.  Force the guard instead:
`w $<patAllowed> 0 1` (that write syntax is byte-at-a-time), then press
the key and watch patActive.

Three traps, all of which cost time here:

  * **The load base is NOT the same under the MCP.**  `--auto` puts
    text at 0x12596; the MCP's run_program puts it at **0x12492**.
    Every symbol address shifts by 0x104, and a wrong base reads
    plausible-looking garbage rather than failing.  Derive it at run
    time instead of assuming: dump a known table and subtract.  The
    power-of-two longs 1,2,4,8,16 are bitSet32, which pins the base in
    one read.  (An earlier session's movingIn/dogHidden readings used
    the wrong base; re-verified at the right one, both are 0 and the
    conclusion was unaffected -- but only the screenshots had ever
    really supported it.)
  * **Read memory while the machine is RUNNING.**  `debug('m ...')`
    works without pausing, and pause/resume round trips cost enough
    emulated time that short-lived state is gone before you look.
  * **Turbo makes transient state unobservable.**  textTimer is 160
    ticks, and with turbo on hundreds of frames pass between two MCP
    calls, so typedCursor resets to 0 and a typed buffer looks like it
    never accumulated.  For anything transient use a VALUE-CHANGE
    breakpoint -- `($addr).w ! ($addr).w` -- which catches both the
    set and the clear and cannot be sampled past.  That is how
    alarmRinging and patActive were confirmed after direct reads showed 0.

## All five minigames play (2026-09-06)

Driven end to end through the Hatari MCP on the gated build.  **All
five work**, and between them they exercise most of the statics the
byte-identity phase recovered:

  1. **Anagrams** (`playAnagrams`) -- puzzle rendered, a guess accepted and
     rejected (-> "Guess #2"), F1 clue re-jumbled the letters and
     consumed itself (the header drops "F1 Clue").
  2. **War** (`playWar`) -- 25/25 deal, round resolved to 24/26, next
     card dealt.
  3. **Poker** (`playPoker`) -- ante, five-card deal, bet, draw, second
     betting round, the RESIDENT bet 14 of its own accord, call,
     raise, showdown, pot of 32 transferred (384 -> 416).  Covers
     pkrCallOrRaise/bjSettle, pkrEvalHand, pkrCompDraw/cardLoad.
  4. **Blackjack** (`playBlackjack`) -- bet, deal, SPLIT offered on 6h/6d
     (bjScore), double-down offered (bjShowBet), hit to 19, stand,
     settled 401/399.
  5. **Word Puzzles** (`playWordPuzzle`) -- puzzle rendered, F1/F2 navigation
     between puzzles, solve mode, two-word answer taken a word at a
     time (wpzSolve), return to selection.

Stability alongside it: **VBL 579 524, about 2.7 emulated hours**, 34x
past the 16 983 crash point, no bus error and no corruption, with the
house still compositing cleanly at the end.

**How to reach the menu.**  Type `PLAY GAME` and press Return --
ordinary characters accumulate in `typedLine` through `handleKey`'s
default arm and `KEY_CTRL_M` (Return) submits via `submitCommand()`.  The
resident then fetches the game box from the filing cabinet, carries it
down to the kitchen table and sits; the menu is `playGame`'s, keys
'1'..'5'.  It is a long walk -- budget a few thousand frames -- and a
need (thirst, bathroom, a delivery) can interrupt it through
`leaveGameTable`, in which case the resident abandons the table and the
attempt has to be repeated.

Two harness traps, both of which cost real time:

  * **Keystrokes buffer and replay.**  `playGame` polls `getKey()` in a
    loop, so digits pressed early sit in the IKBD buffer and relaunch
    the game again and again -- measured at 7 entries to `playAnagrams` and
    26 to `playWar` from a handful of presses.  Those counts look
    exactly like a re-entrancy bug and are not one.  Screenshot to
    confirm the menu is actually up, then press the digit ONCE.
  * **`breakpoint_hits` under-reports.**  Breakpoints on `playPoker`,
    `playBlackjack` and `playWordPuzzle` stayed armed (`list_breakpoints` confirms)
    yet reported no hits while all three demonstrably ran.  Do not
    read a silent `breakpoint_hits` as "the code never executed" --
    corroborate with a screenshot, which is the stronger evidence
    anyway: the game's UI cannot render without its main having run.

## Four bugs confirmed in Hatari (2026-11-22)

Four original bugs found by reading the code (docs/BUGS.md) were checked
at run time.  Setup: a gated build (SKIP_TITLE, SKIP_COPYPROT) on a FAT12
720 KB floppy image with the DATA files, including the original disk's
HYBER (a resident with recordCount 28), launched from A:.  Load base
0x12596 under TOS 1.04 (autostart) and 0x1126e under TOS 1.0, which has no
autostart and was started from the desktop.  Random picks were forced with
a breakpoint whose `:file` script sets d0 right after the rndRng call
(`r d0=...`).

- **Second phone call.**  Ctrl-C twice during one ring: eventQueue held
  two ACTION_EVENT_PHONE_CALL entries (0x1E) with phoneRinging = 1, and a
  breakpoint on answerPhone counted two runs.
- **Records that never stop.**  After a record ended, songPlaying = 0 and
  recordPlaying = 1, and PUT ON A RECORD was refused.
- **The anthem's volume.**  Organ forced to STARSPAN.ORG: defVelocity
  0x5B, defPsgVol 13.  He then played TANGO.SNG: defVelocity 0x7F,
  defPsgVol still 13 (it was 15 after TANGO before the anthem).
- **More records than songs.**  Record pick forced to 28: 27 Fsnext
  calls on both ROMs (11 .SNG files).  TOS 1.0 leaves the DTA name as
  TANGO.SNG and the record plays.  TOS 1.04 zeroes its first byte;
  playSongFile's Fopen gets "\0ANGO.SNG", the "Bad file open. Try
  re-booting." alert retries for ever, and frameCount stops.  Pick 11
  (TANGO.SNG, inside the list) plays on TOS 1.04.  The first, unforced
  TOS 1.04 run hit this naturally: 17 of HYBER's 28 picks are past the
  end.

Harness notes: Hatari MCP breakpoints set after restore_state never
fired; boot fresh instead.  A GEMDOS trace is useless during play (the
sound code calls Super twice per tick); breakpoints on GemdosOpcode
count calls well.

## Issue log -- ALL CLOSED

Kept as historical findings; none is an open port bug.

- **"The dog is missing", movingIn/dogHidden never clear (CLOSED
  2026-09-06).**  Not a separate bug and nothing to do with
  SKIP_TITLE, which is where it was wrongly pinned twice.  It was the
  `sfxBuffer` overrun crash: `moveInScene` is a LONG cutscene -- doorbell,
  kitchen cabinet, sink, dresser, bathroom, suitcase -- and only its
  last few statements release the dog (`dogHidden = 0`) and clear
  `movingIn`.  The program died at VBL 16983, i.e. INSIDE the
  cutscene, so neither ever ran.  With the overrun contained the
  cutscene completes: measured at VBL 25560, `movingIn` 0, `dogHidden`
  0, dog visible in the kitchen and walking the ground floor two
  thousand frames later.

  The general lesson is worth keeping: a symptom that looks like
  missing game logic can just be a crash upstream of the code that
  would have produced it.  Check that the program is still alive
  before hunting for the flag that never got set.

- **test_longrun_stable.sh env-side failures (CLOSED 2026-07-21).**
  Root cause was tvBounce / tvPattern calling v_pline with count=2 but
  only initialising 1 point; fixed in 12e572f.  The 36000-VBL
  long-run has passed repeatedly since, with and without SKIP_MIDI.

- **Stairs (CLOSED 2026-07-21).**  The TEST_STAIRS harness was a
  false negative -- it warped the LCP past the AI walk that
  establishes valid stair state.  Real play walks stairs correctly;
  walkStep/nextWaypoint byte-faithful.  Harness deleted.

- **Real-time crash inside TOS VDI (CLOSED).**  The July report --
  wild PC in low RAM, TOS cleanup cascading into $fc9304 -- predates
  the tv polyline fix (12e572f), the freeze fix, and the whole
  byte-fidelity campaign, and its "memwatch $25722" diagnostic
  address is stale after the layout reshuffle.  Caveat for future
  repro attempts: the saved Hatari config has bFastForward = TRUE, so
  scripted runs MUST pass an explicit --fast-forward on/off -- past
  "real-time" attempts that omitted the flag were silently
  fast-forwarded.

- **.SNG playback (CLOSED).**  The Timer-A ISR installs and ticks
  idle through a 36000-VBL --auto long-run (0 bus errors); a
  GEMDOS-traced run showed the resident simply never chose the record
  player autonomously in 10 minutes.  Nothing to fix -- hearing a song
  is a play-session activity (ask the resident to play a record).
