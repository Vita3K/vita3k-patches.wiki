# Writing Cheats

Cheats are the FinalCheat / VitaCheat `*.psv` databases the PS Vita plugins use, and Vita3K reads
them as they are. This page is about making a new one. If you only want to use existing cheats,
see [Using Cheats](#using-cheats) below and stop there.

> **Warning**
> Cheat codes are tied to one build of one game. A code made for the US release will not work on
> the JP release, and a code made for 1.00 will not work on 1.03. Always record the version you
> tested against.

## Using cheats

Drop the database in the `cheats` folder next to `config.yml` (`portable/cheats` on a portable
install), then open **Manage ▸ Cheats**, or right click the game in the app list and pick
**Manage Cheats**.

Two layouts are read:

    cheats/PCSA00147.psv        one game per file, named after its title id (.txt also works)
    cheats/cheat.db             many games in one file, each opened by a `_S <title id>` line

A file named after the title id wins over a combined database. Ticking a cheat takes effect
immediately while the game runs, **Save** writes the ticked ones back as `_V1` so they come back
on the next boot, and **Reload** re-reads the file so you can edit it without restarting.

## Writing cheats

#### Format

    # PCSA00147 Freedom Wars 1.02

    _V0 Max Gold
    $0200 81000000 3B9AC9FF

    _V1 Infinite HP
    $3201 81000000 000008D8
    $3300 00000000 3B9AC9FF

`_V0` declares a cheat that is off until the user ticks it, `_V1` one that is on as soon as the
game boots. Every `$` line below it belongs to that cheat until the next declaration. Lines
starting with `#`, `;` or `//` are comments, and anything after the three tokens of a code line is
ignored, so you can annotate a code in place:

    $3300 00000000 00000000    # <-- put the level here

A code line is `$XXXX AAAAAAAA BBBBBBBB`, where the four digits of the control word are
`<type><width><related codes or pointer level>`. The width digit is `0` for 8-bit, `1` for 16-bit
and `2` for 32-bit.

Codes that span several lines put **one word per line, in the second field**. The control word of
those continuation lines is written `$0000` by some databases and as the block marker (`$33`,
`$77`, `$88`, `$89`) by others; it is not read, only the line count matters.

#### Code types

| Type | Layout | What it does |
| --- | --- | --- |
| `$0X00` | `<address> <value>` | Write `value` at `address`. |
| `$3X<level>` | `<address> <offset>`, then one line per further offset, then the line carrying the value | Follow `level` pointers, adding one offset at each step, then write. Up to 5 levels. |
| `$4X01` | `<address> <value>` + `$<count> <address gap> <value gap>` | Repeat the write `count` times, stepping address and value by their gap. |
| `$5X00` | `<destination> <source>` | Copy the value at `source` to `destination`. |
| `$7X<level>` | a `$3` block, then `$<count> <address gap> <value gap>` | Follow the pointers, then repeat the write like `$4`. |
| `$8X<level>` + `$8<4\|5\|6><level>` | two `$3`-style blocks, closed by `$88` and `$89` | Like `$5`, with a pointer chain on both sides. The first block is the destination. |
| `$AX00` | `<address> <instruction>` | Patch guest code, `X` is `1` for a 16-bit and `2` for a 32-bit instruction. |
| `$B2<module>` | `0000000<segment> 00000000` | Make the following addresses relative to a module segment. |
| `$C2<codes>` | `<pad type> <button mask>` | Run the next `codes` codes only while those buttons are held. |
| `$DX<codes>` | `<address> <value>` | Run the next `codes` codes only when the comparison holds. `X` picks comparison and width: `0`-`2` `==`, `3`-`5` `!=`, `6`-`8` `>`, `9`-`B` `<`. |

The count on `$C2` and `$D` is a number of **codes**, not of lines, so a multi-line pointer write
below a condition is skipped as a whole. A count of `00` guards the single code right below.

Button masks are the `SCE_CTRL_*` values: `0001` Select, `0008` Start, `0010` Up, `0020` Right,
`0040` Down, `0080` Left, `0100` L, `0200` R, `1000` Triangle, `2000` Circle, `4000` Cross,
`8000` Square. `$C201 00000001 00000300` runs the next code while L **and** R are held.

### Finding an address

#### 1. Scan for it

Vita3K keeps the whole 4 GiB Vita address space inside one reservation in its own process, so any
memory scanner that attaches to `Vita3K.exe` works. On Windows the reservation normally sits at
host address `0x4_0000_0000`, which makes the arithmetic trivial:

    vita address 0x81234567  ->  host address 0x4_8123_4567

In other words the **low 32 bits of the host address are the Vita address**. Restrict the scan
range to `0x400000000` - `0x500000000` so you do not waste time on the emulator's own memory, then
search the usual way: unknown initial value, then changed / unchanged as the value moves in game.

If Vita3K could not get its preferred address the reservation lands elsewhere. You can tell from
the log, which prints where the executable was loaded:

    Loaded module segment 0 @ [0x81000000 - 0x81DD2F6C / 0x81000000] (size: 0x00DD2F6C) of module app0:eboot.bin
    Loaded module segment 1 @ [0x81DD3000 - 0x822964E8 / 0x81DD3000] (size: 0x004C34E8) of module app0:eboot.bin

Anything in that range is the executable's own memory; the base is whatever you have to subtract
from a host address there to land back on those numbers.

#### 2. Decide whether it is stable

An address you found by scanning is only good for that session if the value lives in a structure
the game allocates at runtime. Restart the game and check: if the address moved, you need a
pointer chain, not a plain `$0` write. Run a pointer scan to get a static base plus offsets, then
encode it as `$3`.

Vita3K resolves a pointer write like this:

    address = base
    for each offset:
        address = read32(address) + offset
    write(address, value)

So a two level chain with base `0x81D762B8` and offsets `0x5C`, `0x10C4` is:

    _V0 Player Size
    $3202 81D762B8 0000005C
    $0000 00000000 000010C4
    $0000 00000000 40100000

Head line, then one line per further offset, then the line carrying the value. The value always
sits in the second field of the last line of the block.

#### 3. Make it survive a game update

An absolute address like `0x81D762B8` breaks the moment the game is patched. `$B2` fixes that by
making the addresses that follow relative to a module segment, so the same code works on every
build where the offset inside the segment did not move.

Find which segment your address falls in, then subtract that segment's start. With the log above,
`0x8110A79C` sits inside segment 0, which starts at `0x81000000`:

    0x8110A79C - 0x81000000 = 0x0010A79C

Then write:

    _V0 Max Money
    $B200 00000000 00000000
    $0200 0010A79C 3B9AC9FF

`$B2<module>` takes the module index in the last two digits and the segment in the last digit of
the middle field. **Vita3K only registers the main executable, so the module index must be `00`**,
and the segment must be `0` or `1`. Segment 0 holds code and read-only data, segment 1 holds
writable statics, so most value cheats use segment 1 and instruction patches use segment 0.

#### 4. Patching an instruction

`$A` replaces an instruction instead of a value, which is how "the game stops subtracting HP"
cheats are made. `0000BF00` is a Thumb `nop`, so this deletes a 16-bit instruction:

    _V0 No Ammo Decrease
    $B200 00000000 00000000
    $A100 00095992 0000BF00

Vita3K remembers the bytes it replaced and puts them back when the cheat is unticked, and it
invalidates the recompiler cache so the change takes effect immediately.

Finding the instruction is the hard part; **Debug ▸ Disassembly** shows guest code at an address,
and disassembling `eboot.bin` in a static analyser is usually faster than working from the running
game.

#### 5. Test it

Open **Manage ▸ Cheats** and select the cheat. The pane below the list shows the codes exactly as
Vita3K parsed them, which is the quickest way to spot a typo in a control word. Edit the file,
press **Reload**, and the running game picks up the change without a restart.

If a cheat is silently doing nothing, check the log. Vita3K names the cheat and the reason when it
cannot interpret a code, for example a pointer block that ends before it gave all the offsets its
level announced.

### Contributing

- Name the file after the title id, `PCSA00147.psv`, one game per file.
- Put the game version in a comment at the top. Codes are version and region specific, and a
  database entry that does not say which build it was made on is close to useless.
- Leave cheats as `_V0`. `_V1` turns a cheat on for everyone the first time they boot the game.
- Prefer `$B2` plus a segment offset over an absolute address, and a `$3` chain over an address
  that only holds for one session.
- One effect per `_V` block, with a name that says what it does.

### Known differences from the Vita plugins

- The pad type field of `$C2` is ignored. Vita3K exposes a single virtual pad whatever controller
  is plugged in, so a code written for the DualShock 4 behaves like the Vita one.
- Codes run once per vblank, the same as the plugins do on hardware.