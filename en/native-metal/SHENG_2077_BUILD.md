# sheng NativeMetal/2077 local integration

> **Language**: English | [简体中文](../../native-metal/SHENG_2077_BUILD.md)

This run merges upstream, builds the native GPU and deploys boot_b. It is not a performance benchmark. No code or documentation was pushed and no PR was created. Current status: official image build and boot_b deployment passed; desktop session reached; rendering errors observed.

| Input | Selection |
| --- | --- |
| Board / OS | sheng, SM8550, Adreno 740; macOS 27.3 26C5035r |
| Core | main 1377404, preserved local changes and explicit native source integration |
| Device / UEFI / SoC | 9a69dc2 / workflow-pinned 4e782bdc / 2dc650c |
| NativeMetal | Official 2077 at d3395957b11dab8548d8068484736cc2d59748e2, unmodified source |
| Mesa | 85fda3b36405bcaea8bffc64aa4f2651dc90770d and the Core-recorded patch sequence |
| Tools | Xcode 27.2 SDK, Rust 1.98.0, arm64e macOS 27 target |

The local native_metal_source input selects the native producer while retaining official release, addon and owner trust collection. Three local modules, DDR12, stock audio, pen, native fingerprint policy migration, original Data identity and Android A remain selected.

The native component compiled and linked. PAC rewriting covered 584 blr and 93 br sites in 74 objects; 4 KiB signing passed. The output is an arm64e MH_BUNDLE without Vulkan, m2v or libLLVM runtime linkage. Neither host-mock nor no-AIR compiler mode is enabled.

Five unused locals and one unused helper remain visible warnings in the 2077 frontend. Other errors, ABI, PAC and signature checks remain fatal. PM4 aggregate initialization flags match upstream macOS checks. The initial wrapper omitted the existing Mesa venv from Ninja's PATH; the installed mako dependency now resolves. The old Mesa cache was validated against its old official patch sequence and preserved; official prepare created the new locked source. No resolved source was patched manually.

Performance, 120 Hz delivery, application coverage and long-term stability are unverified. Earlier nm01–nm04a results are not attributed to this run. Final image and device results will be updated here.

## Final image and device result

The final official release completed with all four stages returning zero. The
73,355,264-byte boot image has SHA256
`0b3bcd34031fdabe90e0cdcf20f5bbb184378d8eee0a8900ab6ba4bb8f2148bd`.
SSH requested the native desktop restart; Fastboot identity and B-slot capacity
were checked, and only boot_b was flashed. Original Data and Android A were
preserved. The installed native binary SHA256 is
`4b7c690c3bdf2af50b0e354d31f6864c897e8f808f1e46983cb1a4bb103cc00c`,
matching the packaged binary and its owner-trusted CDHash.

Boot `4975E03E-821E-46C6-82DE-23ED97246749` reports build-tag=nm2077 and
console UID501. WindowServer executes the native driver. Its unified log shows
`prepare_inprocess failed: Emit(BoundsOverflow)` on compute submissions;
iconservicesagent also reports `tag=cmd no_rp` and failed command buffers.
These are observed runtime errors, not a diagnosed root cause. The 2077 source
remains unmodified. Rendering correctness, performance and stability are not
qualified. No extra GPU development or benchmark loop was performed.
