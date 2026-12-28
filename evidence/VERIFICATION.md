# Verification record

Build timestamp: 28 December 2026. Compiler source revision `323d1e393a99421fd5fed8becc812c810e821077` (unmodified upstream dev). Official seed v0.0.25, Clang/LLD 19.1.7, Linux x86-64, glibc 2.41. One compiler job, source std, object cache disabled. Wall time 650.341 s; peak RSS 8038.5 MiB. The original profile is in [BUILD-PROFILE.txt](BUILD-PROFILE.txt).

| Gate | Result |
| :--- | :--- |
| Development compiler build | PASS: actual ELF executable; `blood 0.0.26 (store vintage #33f2e756)` |
| Source/byte provenance | PASS: archive SHA-256 verified, 757 unique safe regular file/directory members, executable SHA-256 verified |
| Original migration probe | PASS: check/lint, five targeted native/VM tests and native output `shorthand=3 explicit=0` |
| Small original laboratory examples | PASS: seed and dev native and WASI output matched (`BLOOD laboratory: 3 pages`); 22 targeted passes, two expected VM refusals for host-effect MemFs |
| Local dependency migration | PASS: 20 targeted native/VM passes (6 seed, 14 dev), clean check/lint and two successful native executables; canonical manifest matched |
| Sealed standard-library store | NOT INCLUDED: first attempt timed out after 240 seconds |
| Windows, other Linux platforms, full official release suite | NOT VERIFIED |

These counts are scoped to named fixtures, not full language or release coverage. The build uses a pinned upstream snapshot. Later upstream changes are not represented by this executable.

Dependency migration evidence: seed `pkg add ../dial-scale --offline` infers `dial-scale`; the pinned dev build infers `scale` from target `Package.name`. Removing the legacy alias before adding the canonical dependency and explicitly naming it in the seed both produced the same final manifest.

This independent research build is not an official upstream release and is not evidence of being the first person to compile BLOOD 0.0.26.
