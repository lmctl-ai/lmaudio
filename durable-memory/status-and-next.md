# Status and next steps

At baseline `0feb29b`, the public checkout contained 22 lmscript examples. The host-flag gate passed, and the workflow's README check reported 60 Markdown links and image sources and 23 matching raw autorun URLs. The link count includes external entries, which the local target check skips.

- A local typecheck of `examples/fm_bell_spectrum.lms` stopped because the compiler had no cached `lmaudio` schema. Full-suite typecheck and rendering results are unknown. For example changes, set up the hosts before checking affected examples. CI pins `@lmctl-ai/lmctl@0.2.420`, which has no `run_lmcode`, so its typecheck step is expected to fail on the current examples. Check with a newer compiler and the lmaudio and lmplot hosts.
- [The gallery renderer](../examples/render-all.sh) calls `scripts/select-compiler.sh`, which is absent from the public checkout. For gallery regeneration, resolve that dependency before using the bulk renderer or render individual examples from an empty directory.
- For new examples, add a gallery image and caption and keep WAV output 16-bit mono at 22.05 kHz and under 200 KB, per [AGENTS.md](../AGENTS.md).
