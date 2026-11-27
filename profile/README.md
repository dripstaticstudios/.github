# Dripstatic Studios

**Independent research lab and software studio.** Founded and run by Kyle Lloyd in New Hampshire. We build software for Windows and the web, and we publish the research behind it — with the receipts attached.

This organization is a **curated portfolio of reproducible research**, not an archive of everything the lab has ever produced. A repository appears here when it meets the publication standard below, and every repository here is meant to strengthen the credibility of the others.

## Flagship

### [carbon-wasm-repro](https://github.com/dripstaticstudios/carbon-wasm-repro)

Carbon — Google's experimental successor to C++, which ships **no web target** — compiled to WebAssembly through its own LLVM IR, with output **byte-identical to the native binary** (SHA-256 `cbe5cfbd…cadeb`, 720 frames / 15,840 values). The browser pages hash the program's output in the tab and check it against the native hash while you watch. The full repro pack is in the repository: run it, and if any step doesn't reproduce, the claim is broken — that's the point of shipping it.

- **Live proof:** [dripstaticstudios.github.io/carbon-wasm-repro](https://dripstaticstudios.github.io/carbon-wasm-repro/) · [the live demo page](https://dripstaticstudios.github.io/carbon-wasm-repro/browser/carbon-live.html)
- **Discussion:** [carbon-lang Discussion #8196](https://github.com/carbon-language/carbon-lang/discussions/8196)
- **Hardware receipt:** the browser gate was re-run on a real NVIDIA GeForce RTX 5080 with identical verdicts — see `HARDWARE-PLAYTHROUGH-2026-11-27.md` in the repo.

## The DSS publication standard

Every research repository published here follows the same structure:

- **Claims** — stated plainly, up front, in the README
- **Code** — the actual source the claim rests on
- **Receipts** — evidence and hashes, not screenshots of vibes
- **Reproduction** — instructions a stranger can follow to check the claim
- **Limitations** — what the work does *not* prove, stated by us before anyone else has to

## Scope, honestly

This organization currently publishes **exactly one repository**. Further curated entries are in preparation inside the lab and will appear here only when they meet the standard above. We would rather publish slowly than publish everything.

## Elsewhere

- **Website:** [dripstaticstudios.com](https://dripstaticstudios.com)
- **X:** [@dripstatichq](https://x.com/dripstatichq)

## Rights

Unless a repository states otherwise, work published here is © Dripstatic Studios LLC, all rights reserved: published so anyone can **read and reproduce** the verification — that use is welcome — with no license granted to reuse, redistribute, or incorporate the work into other works without prior written permission. Third-party components keep their own licenses.
