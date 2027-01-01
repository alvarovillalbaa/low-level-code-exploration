# weird-binaries

<!-- project-family:start -->
> **Project family:** [Engineering Research](https://github.com/alvarovillalbaa#engineering-research) · **Area:** Systems
<!-- project-family:end -->

**Featured experiment · How many skills does the tiny C parser see in `C,,SQL,`?**

[![Profile parser trace showing the editable three-line input, recognized fields and predicted output](docs/launch/preview.png)](docs/launch/index.html)

[Interactive demo](docs/launch/index.html) · [Watch the 30-second walkthrough](docs/launch/demo.mp4) · [Five walkthroughs](docs/launch/use-cases.md) · [Contribute to the parser](parser-1kb/CONTRIBUTING.md) · [Parser license](parser-1kb/LICENSE)

**Try it offline.** Download the demo with GitHub’s **Download raw file** button and open the HTML file in a browser. No sign-in, API key or network connection is needed. Edit the sample, then try **Adjacent commas**. The browser models the short ASCII inputs used in the [parser exercise](parser-1kb/README.md). It never executes a native binary. The linked license and guide apply only to this experiment and its accompanying example.

**Build and run the sample** from a fresh checkout with GNU Make and a C compiler. `-B` forces a source rebuild instead of relying on the bundled artifact. The 1 KiB size is a goal. Measure the executable produced by your toolchain.

```sh
make -B -C parser-1kb build && parser-1kb/build/parser < parser-1kb/samples/sample1.txt
```

---

A playground of finished, demonstrable low-level experiments: polyglot binaries, loader oddities, verified packers, tiny parsers, and MOV-only boot toys. Each subproject ships with a README, build/test/demo targets, and validation scripts.

## Layout

- `docs/init.md` — original sequencing/requirements document.
- `tools/` — shared helpers for format validation, disassembly, and timing harness; [project scaffolding](tools/project-scaffold/README.md) is copied beside the experiment it serves.
- `trimodal-ape/` — APE/Bios/UEFI tri-boot artifact.
- `cross-isa-same-bytes/` — x86-64 ↔ RISC-V same-bytes demo.
- `identity-polyglot/` — PNG/EXE and WAV/ELF identity files.
- `mov-os/` — MOV-only bootable service.
- `parser-1kb/` — ≤1 KiB parser demo.
- `verified-packer/` — formally-inclined packer scaffold.
- `pce/` — proof-carrying executables prototype.
- `meta-assembler/` — peephole/e-graph rewrites with proof logs.
- `.github/workflows/ci.yml` — CI smoke.

## Quickstart

```bash
make help        # show targets
make tools-check # optional sanity of local deps
make smoke       # light, dependency-checked demos
```

Heavy runs (QEMU, pngcheck, movfuscator) are guarded; scripts skip gracefully when missing.
