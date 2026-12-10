# yamaha-v9938

The Yamaha V9938 video display processor, the MSX2's video chip, with its
command engine, as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-yamaha-v9938`](https://github.com/emu198x/yamaha-v9938/tree/main/crates/emu198x-yamaha-v9938) | [crates.io](https://crates.io/crates/emu198x-yamaha-v9938) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The MSX2 uses it.

## What it models

The crate models the V9938 as the MSX2's CPU sees it:

- **Ports:** `#98` VRAM data, `#99` status and control, `#9A` palette and
  `#9B` indirect register writes, with 128 KB of VRAM behind them.
- **Screen modes:** the TMS9918's four modes, plus Text 2 and Graphic 3 to 7.
  Graphic 6 and 7 use the chip's planar VRAM layout.
- **Colour:** a 512-colour palette.
- **Sprites:** both sprite modes. Sprite mode 2 allows eight sprites a line
  and takes colour per line.
- **Display:** the line interrupt and vertical scroll.
- **Command engine:** the commands from STOP to HMMC, including POINT, PSET,
  SRCH and LINE.

The caller steps it one dot at a time. It owns no bus and makes no
callbacks: the machine drives its ports between ticks.

It models the V9938 only. The source does not distinguish silicon revisions,
and I have not checked whether any revision behaves differently.

## Using it

```rust
use emu198x_yamaha_v9938::{V9938, VdpRegion};

let mut vdp = V9938::new(VdpRegion::Ntsc);
vdp.write_register(1, 0x40); // R#1: display on
vdp.run_frame();
let pixels = vdp.framebuffer();
```

The [API documentation](https://docs.rs/emu198x-yamaha-v9938) is on docs.rs.

## How it is checked

The tests are unit tests in
[`src/tests.rs`](https://github.com/emu198x/yamaha-v9938/blob/main/crates/emu198x-yamaha-v9938/src/tests.rs).
They cover the ports, status registers, every screen mode, both sprite modes
and the command engine, driven through the ports as an MSX2 drives them.

| Area | Checked against |
|---|---|
| Ports, status, screen modes, sprites, command engine | No source is named in the test file |

The crate's own documentation says the register masks, planar mapping,
default palette and command delays are facts taken from openMSX, read for
facts and not copied as code. It says the behaviour follows the Yamaha V9938
Technical Data Book as openMSX documents it. openMSX is an implementation,
not a measurement of hardware.

No test here compares the crate with a recording from a real MSX2.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Ayamaha-v9938),
where this chip's issues carry the `chip:yamaha-v9938` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **The Technical Data Book is read through openMSX.** The crate follows the
  data book as openMSX documents it. I have not checked it against the data
  book directly.
- **Sprite colour combining.** The CC bit is modelled as hardware is usually
  described: a CC sprite's pixel is ORed into a pixel that an earlier non-CC
  sprite already drew, and is not shown where none did. I have no measurement
  from a real chip.
- **Command timing.** Each operation is charged openMSX's delay, but the
  engine does not wait for the access slots the display leaves. During active
  display the real chip is slower than this model. In blanking the two agree
  to within those deltas.

## Not modelled

- **CPU access slots.** CPU VRAM accesses happen at once, not in the slots the
  display leaves free. The TMS9918 crate models those slots; the V9938's are
  far more numerous and are not yet modelled here.
- **Interlace and page flipping.** `R#9` bits 2 and 3 are not rendered.
  `S#2`'s EO bit does toggle each frame.
- **Display adjust.** `R#18`'s display adjust is ignored.
- **Colour.** Colour is a linear map of each 3-bit level to 8 bits.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the MSX2 model, include the program or register
sequence, and say what real hardware does and how you know: a manual page, a
recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/yamaha-v9938/blob/main/crates/emu198x-yamaha-v9938/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
