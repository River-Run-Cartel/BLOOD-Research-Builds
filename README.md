<p align="center"><img src="assets/blood-research.svg" alt="BLOOD 0.0.26 DEV research build" width="100%"></p>

<p align="center"><b>Independent research build · Linux x86-64 · 28 December 2026</b></p>
<p align="center"><a href="https://github.com/River-Run-Cartel/BLOOD-Research-Builds/releases/tag/v0.0.26-dev-323d1e3">Download the compiler</a> &nbsp; | &nbsp; <a href="evidence/VERIFICATION.md">Verification</a> &nbsp; | &nbsp; <a href="https://github.com/anomalyco/blood">Upstream BLOOD</a></p>

> [!IMPORTANT]
> This is an unofficial, AI-assisted independent build of **unmodified** upstream compiler source. It is not an official Anomaly release, a new compiler implementation, or a claim of first-ever compilation. The official published release was v0.0.25 when this snapshot was built and when this repository was prepared.

<p align="center"><img src="assets/evidence.svg" alt="Build time, scoped migration test count and SHA-256 integrity" width="100%"></p>

## Download

| Artifact | Platform | Status |
| :--- | :--- | :--- |
| `BLOOD-0.0.26-dev-323d1e3-linux-x64.tar.gz` | Linux x86-64, glibc 2.41 build environment | Development compiler, matching source std, original migration probe |

The archive contains the actual executable and its matching upstream standard library source. It does not contain a sealed standard-library store or a Windows executable. The 240-second store sealing attempt timed out. Official full-distribution release gates have not been run.

```text
blood 0.0.26 (store vintage #33f2e756)
source: 323d1e393a99421fd5fed8becc812c810e821077
seed:   v0.0.25
clang:  19.1.7
```

## Integrity

Archive SHA-256:

```text
1c0730ebc69641c08553c0e39709feb6cc4a45a6a6a88e3720120ace3f7dae9b
```

Executable SHA-256:

```text
f70f712def1f0453d8f2f3ce555b63145c9ce21dff629d250de4b94d047a7734
```

## Run the research probe

On a compatible Linux x86-64 machine with the required Clang/LLD toolchain:

```sh
sha256sum -c SHA256SUMS.txt
mkdir blood-research
tar -xzf BLOOD-0.0.26-dev-323d1e3-linux-x64.tar.gz -C blood-research
cd blood-research
export BLOOD_STD_STORE=0 BLOOD_TOOLCHAIN=local BLOOD_JOBS=1 BLOOD_OBJ_CACHE=0
./blood --version
./blood --db "$PWD/store" load --stage-only .
./blood --db "$PWD/store" check probe
./blood --db "$PWD/store" lint probe
```

Do not apply this pre-alpha compiler or unaudited standard-library cryptography to production security workloads. Consult upstream for authoritative language documentation and releases.

## Credits and provenance

Research packaging, build execution and independent test evidence: **PlsDntChase / River Run Cartel**, with AI-assisted development and testing.

BLOOD is created by Anomaly and its contributors. The compiler and matching source standard library are redistributed under the upstream MIT license; see [upstream source at the exact pinned commit](https://github.com/anomalyco/blood/tree/323d1e393a99421fd5fed8becc812c810e821077). The [original license and third-party notices](licenses/) are preserved. No endorsement or affiliation with Anomaly is claimed. The original research presentation and probe remain separately credited to PlsDntChase.
