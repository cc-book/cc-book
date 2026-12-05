---
description: "Lab: boot a simulated RISC-V SoC with a hardware Root of Trust, then watch secure boot halt tampered firmware and measured boot record it. Needs only podman."
---

# Lab 5: Root of Trust, Secure Boot, and Measured Boot on a Simulated SoC

Every confidential computing guarantee starts with a value that software cannot
change: a fused key, an immutable boot ROM, a measurement register that the
code it describes cannot rewrite. This lab makes those primitives visible. You
boot a small RISC-V System-on-Chip (SoC) with a hardware Root of Trust (RoT) in
a cycle-accurate simulator, reflash its firmware as an attacker would, and
see secure boot refuse the image and measured boot record it in a register the
firmware cannot forge. It is the hardware side of
[Confidential Computing Security Concepts](04_1_concepts.md), and it runs on
any Linux machine: no cloud account, no TEE hardware, no Kubernetes.

The lab comes from the *SoC and Confidential Computing* blog series. The blog
post [Foundations of Trust in System-on-Chip
(SoC)](https://bpradipt.github.io/blogs/2026-11-17/soc-root-of-trust) explains
the hardware in more depth, including a cycle-by-cycle waveform of the lock.
The source is in the
[`soc-rot-lab`](https://github.com/bpradipt/confidential-computing-soc-labs/tree/v1.0/soc-rot-lab)
directory of the lab repository.

## Prerequisites

- A Linux machine with [podman](https://podman.io/) (Docker also works, but
  files it writes into the lab directory will be owned by root)
- About 2 GB of disk for the container image (LiteX, Verilator, RISC-V GCC)
- Basic C, and a rough idea of what a register and a reset vector are

## Estimated Cost

None. Everything runs locally.

## Step 1: Build the Toolchain Image

```bash
git clone --depth 1 --branch v1.0 https://github.com/bpradipt/confidential-computing-soc-labs.git
cd confidential-computing-soc-labs/soc-rot-lab
podman build -t soc-rot-lab .
alias lab='podman run --rm -it -v "$PWD":/lab:Z -w /lab soc-rot-lab'
```

The `lab` alias runs a command inside a throwaway container with the lab
directory mounted, so build output lands in `soc-rot-lab/build/` on your host
and survives between runs. Drop `:Z` if your host does not use SELinux.

## Step 2: Know What You Are Booting

The SoC has a VexRiscv RISC-V CPU running at 1 MHz, a 32 KiB boot ROM, 8 KiB of
on-chip SRAM, and 64 KiB of RAM at `0x40000000` that stands in for external
flash. The interesting part is the **Root of Trust block**, a few registers
described in Python (Migen) in `rot_soc.py`:

| Register | Who writes it | Behavior |
|----------|---------------|----------|
| `fuse_digest` | Factory (OTP fuses) | SHA-256 of the official firmware. Reads as zero once locked |
| `fuse_len` | Factory (OTP fuses) | Firmware length. Reads as zero once locked |
| `fuse_enforce` | Factory (OTP fuses) | `1` = secure boot (halt on mismatch), `0` = measured boot only |
| `meas_stage` | Boot ROM | Scratch register for the digest the ROM computed |
| `measurement` | Hardware | Copy of `meas_stage`, taken at the moment of locking. Read-only |
| `lock` | Boot ROM | Writing `1` locks the RoT |
| `locked` | Hardware | Sticky: once set, only a reset clears it |

The CPU has no write path to the fuses at all, and nothing in the design ever
sets `locked` back to zero. Those two missing wires are the whole security
argument.

`rot_soc.py` builds the chip and then plays two roles. As the **factory**, it
compiles the official firmware, hashes it, and burns the digest into the fuses.
As the **attacker** (with `--tamper`), it rewrites a 17-byte string in the
flash image after the fuses were programmed. The boot ROM (`sw/bootrom.c`) then
runs five steps on every boot:

1. **Measure:** compute the SHA-256 of the firmware in flash.
2. **Record:** write the digest into `meas_stage`.
3. **Verify:** compare it with `fuse_digest`.
4. **Lock:** write `1` to `lock`. The hardware freezes `measurement` and hides
   the fuses.
5. **Hand off:** jump to the firmware, or halt if the digests differ and
   `fuse_enforce` is `1`.

```{mermaid}
flowchart LR
    R["Reset"] --> M["Boot ROM<br/>SHA-256 of flash"]
    M --> S["Write meas_stage"]
    S --> C{"Matches<br/>fuse_digest?"}
    C --> L1["Lock RoT"]
    L1 -->|"match, or enforce = 0"| F["Jump to firmware"]
    L1 -->|"mismatch and enforce = 1"| H["Halt"]
```

The firmware (`sw/firmware.c`) then attacks the RoT twice: it tries to read
the fuses, and it tries to unlock the RoT, overwrite `meas_stage` with
`0xdeadbeef`, and lock again to get a fresh snapshot.

## Step 3: Run 1 — Official Firmware

```bash
lab ./rot_soc.py
```

The first run compiles LiteX's C libraries and turns the whole SoC into a C++
simulator with Verilator. That takes from seconds to a few minutes, depending
on your machine. The three runs in this lab change only memory and fuse
contents, not the hardware design, so later runs print
`[build] RTL unchanged, reusing the compiled simulator` and start at once.

The lines that matter:

```text
[fab] fusing firmware digest b7912a60745537d7e4201496b9fd33c10ceb13fb8c168449839149d4e966c79f (4240 bytes)
[rom] reset vector reached, boot ROM running
[rom] measured firmware : b7912a60745537d7e4201496b9fd33c10ceb13fb8c168449839149d4e966c79f
[rom] fused golden      : b7912a60745537d7e4201496b9fd33c10ceb13fb8c168449839149d4e966c79f
[rom] RoT locked: fuses hidden, measurement frozen
[rom] digest matches fuse, jumping to firmware @ 0x40000000
[fw] hello from the official firmware
[fw] RoT locked = 1
[fw] fuse digest read   : 0000000000000000000000000000000000000000000000000000000000000000
[fw] RoT locked = 1 after trying to clear it
[fw] attested measurement: b7912a60745537d7e4201496b9fd33c10ceb13fb8c168449839149d4e966c79f
```

Your digest can differ if your toolchain differs from the container's, but the
`[fab]` and `[rom]` digests always match each other. The `[fab]` line is
Python's `hashlib`. The `[rom]` line is a 60-line C SHA-256 running on the
simulated CPU.

What to observe:

- **The firmware cannot read the fuses.** After the lock, `fuse_digest` reads
  as zeros. The hardware switched the register's read path to a constant.
- **The firmware cannot forge its measurement.** It wrote `0` to `lock`,
  overwrote `meas_stage` with `0xdeadbeef`, and wrote `1` again. `locked` stayed
  `1`, and `measurement` still holds the real digest.

The fuse values the "factory" programmed are in `build/gateware/sim_otp.init`,
one 32-bit word per line: eight digest words, the length (`00001090` is 4240
bytes), and the enforce bit (`00000001`).

```bash
cat build/gateware/sim_otp.init
```

## Step 4: Run 2 — Tampered Firmware with Secure Boot

```bash
lab ./rot_soc.py --tamper
```

`--tamper` models an attacker with physical access who rewrites the flash chip
after the device left the factory. It patches the string `official firmware`
into `EVIL  firmware!!!`. The fuses still hold the official digest.

```text
[fab] fusing firmware digest b7912a60745537d7e4201496b9fd33c10ceb13fb8c168449839149d4e966c79f (4240 bytes)
[attacker] flash now hashes to  340dc0308ab1d1e471e8ba61e4df7ba3e0c69727c0568d7bb40c35c02503a218
[rom] reset vector reached, boot ROM running
[rom] measured firmware : 340dc0308ab1d1e471e8ba61e4df7ba3e0c69727c0568d7bb40c35c02503a218
[rom] fused golden      : b7912a60745537d7e4201496b9fd33c10ceb13fb8c168449839149d4e966c79f
[rom] RoT locked: fuses hidden, measurement frozen
[rom] SECURE BOOT FAILURE: firmware is not the one this chip was provisioned for. Halting.
```

A 17-byte change produces an unrelated digest, and the modified firmware never
executes a single instruction. This is **secure boot**: the check happens
before the code runs, and a failure stops the boot.

## Step 5: Run 3 — Tampered Firmware with Measured Boot

```bash
lab ./rot_soc.py --tamper --measured-only
```

`--measured-only` programs the enforce fuse to `0`. The chip's policy is now
"boot anything, but record what you booted", which is how most TPM-based
servers and confidential VMs are used: the hardware records what booted, and a
remote verifier decides whether to trust it.

```text
[rom] measured firmware : 340dc0308ab1d1e471e8ba61e4df7ba3e0c69727c0568d7bb40c35c02503a218
[rom] fused golden      : b7912a60745537d7e4201496b9fd33c10ceb13fb8c168449839149d4e966c79f
[rom] RoT locked: fuses hidden, measurement frozen
[rom] MISMATCH (measured-boot mode, booting anyway), jumping to firmware @ 0x40000000
[fw] hello from the EVIL  firmware!!!
[fw] RoT locked = 1
[fw] fuse digest read   : 0000000000000000000000000000000000000000000000000000000000000000
[fw] RoT locked = 1 after trying to clear it
[fw] attested measurement: 340dc0308ab1d1e471e8ba61e4df7ba3e0c69727c0568d7bb40c35c02503a218
```

The malicious firmware is running and controls the CPU, yet it **cannot lie
about itself**: `measurement` holds `340dc0…`, and nothing the firmware can do
makes it read `b7912a…`. A verifier that compares this value with the
known-good one refuses to release secrets. This is **measured boot**, and the
`measurement` register is the seed of attestation evidence.

## What Just Happened

| Concept | Where you saw it |
|---------|------------------|
| Root of Trust | The boot ROM and OTP fuses: code and values that no later software can change |
| Secure boot | Run 2: the ROM halted because the digest did not match the fuse |
| Measured boot | Run 3: the ROM booted the image but recorded its digest first |
| Write-once lock | `locked` changed once per boot; the firmware's unlock and re-lock did nothing |
| Attestation evidence | `measurement`: written by the stage before the firmware, readable but not writable by the firmware |

The same pattern appears in the TEEs from
[TEE Technologies](04_2_tee_technologies.md), with the measurement taken by a
component that the guest cannot control:

- **AMD SEV-SNP:** the AMD Secure Processor measures the guest's initial memory
  during launch, and `SNP_LAUNCH_FINISH` finalizes that digest. It appears as
  the `MEASUREMENT` field of the attestation report.
- **Intel TDX:** the TDX module measures the initial contents of the trust
  domain into `MRTD`, which `TDH.MR.FINALIZE` freezes before the guest runs.
  Later boot stages extend the runtime measurement registers (`RTMR`s).

## What the Lab Leaves Out

The evil firmware in Run 3 does not have to read `measurement` at all. It can
send a verifier any number it likes. Real hardware closes that gap by
**signing** the measurement with a device-unique key that only the RoT can use:
the VCEK on SEV-SNP, and the attestation key behind the quote on TDX.
[Lab 6](12_lab6_dice_attestation.md) adds that key to the lab SoC with DICE and
builds a verifier, the flow described in
[Remote Attestation](05_remote_attestation.md).

Production RoTs also add:

- **A key hash in the fuses instead of an image hash,** with a signature check,
  so the vendor can ship firmware updates without new fuses.
- **Anti-rollback:** a security version number in fuses that can only go up, so
  an old, signed, vulnerable image is refused.
- **Extend-only measurement registers** (TPM PCRs, TDX RTMRs) that record a
  whole boot chain instead of one stage.
- **Copy-then-verify:** the ROM copies the image into on-chip memory before
  hashing it, so the bytes cannot change between check and use.
- **Defenses against glitching, DMA, and debug ports,** and often a separate
  RoT processor such as the AMD Secure Processor, OpenTitan, or Caliptra.

## Exercises

1. **Change the firmware.** Add `uart_rxtx_write('!'); uart_rxtx_write('\n');`
   after `uart_init();` in `sw/firmware.c` and rerun `lab ./rot_soc.py`. The
   chip still boots, because the factory step fuses the digest of whatever it
   compiled. What would a firmware update require on a chip that has already
   shipped? Remove the line afterwards.
2. **Remove the guard.** In `rot_soc.py`, the lock logic reads
   `If(self.lock.re & self.lock.storage[0] & ~locked, ...)`. Delete
   `& ~locked` and run `lab ./rot_soc.py`. The hardware design changed, so the
   simulator is rebuilt. The firmware's re-lock now takes a new snapshot, and
   it reports an attested measurement of `deadbeef…`. Restore the line with
   `git checkout rot_soc.py`.
3. **Watch the lock in a waveform.** Run `lab ./rot_soc.py --trace` and follow
   the [waveform walkthrough](https://bpradipt.github.io/blogs/2026-11-17/soc-root-of-trust)
   in the blog post to see `locked` rise, the fuses disappear, and
   `measurement` freeze on a single clock edge.

## Cleanup

```bash
rm -rf build sw/*.o sw/*.d sw/*.elf sw/*.bin
podman rmi soc-rot-lab
```
