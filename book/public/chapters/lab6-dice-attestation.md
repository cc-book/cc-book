---
description: "Lab: give a simulated SoC a DICE identity, attest its firmware to a verifier, and release a secret only to the official firmware, even through a hostile host."
---

# Lab 6: DICE Attestation and Key Release on a Simulated SoC

[Lab 5](12_lab5_soc_root_of_trust.md) ended with a gap: the firmware reports
its measurement, but nothing stops malicious firmware from sending a verifier
any number it likes. This lab closes the gap the way real hardware does. A
DICE boot ROM derives a signing key from a fused device secret *and* the
firmware's measurement, so different firmware gets a different key. The
firmware signs fresh evidence with that key, a verifier checks the chain of
signatures, and a secret is released only to the official firmware, encrypted
so that the untrusted host relaying the messages cannot read it. This is the
[remote attestation](05_remote_attestation.md) flow that
[Trustee](11_trustee.md) runs for confidential VMs and containers, reduced to a
chip you can read end to end.

The lab comes from the *SoC and Confidential Computing* blog series. The blog
post [Proving What
Runs](https://bpradipt.github.io/blogs/2026-11-19/cc-attestation) covers the
design in more depth. The source is in the
[`cc-attest-lab`](https://github.com/bpradipt/confidential-computing-soc-labs/tree/v1.0/cc-attest-lab)
directory of the lab repository.

## Prerequisites

- A Linux machine with [podman](https://podman.io/) (Docker also works, but
  files it writes into the lab directory will be owned by root)
- About 2 GB of disk for the container image
- [Lab 5](12_lab5_soc_root_of_trust.md) recommended: this lab assumes you know
  what the boot ROM, the OTP fuses, and the RoT lock do

## Estimated Cost

None. Everything runs locally.

## Step 1: Build the Toolchain Image

If you cloned the lab repository for Lab 5, reuse that clone and skip the
`git clone` line.

```bash
git clone --depth 1 --branch v1.0 https://github.com/bpradipt/confidential-computing-soc-labs.git
cd confidential-computing-soc-labs/cc-attest-lab
podman build -t cc-attest-lab .
alias lab='podman run --rm -it -v "$PWD":/lab:Z -w /lab cc-attest-lab'
```

The image is the Lab 5 toolchain plus Python's `cryptography` package, which
the verifier uses. Drop `:Z` if your host does not use SELinux.

## Step 2: Know the Keys and the Players

### DICE: a key that depends on the firmware

Attestation needs a signing key with two properties: it belongs to *this chip*,
and it *changes when the firmware changes*, so malicious firmware cannot sign
"I am the official firmware" with the official firmware's key. The Trusted
Computing Group's DICE (Device Identifier Composition Engine) design gets both
from a few derivations in the boot ROM (`sw/bootrom.c`):

| Value | Derived from | Lifetime |
|-------|--------------|----------|
| **UDS** (Unique Device Secret) | Random, burned into the OTP fuses at the fab | Forever. The ROM reads it once, then locks the RoT so the fuses read as zero |
| **DeviceID key** | HKDF of the UDS | Same on every boot: the chip's long-term identity. The fab publishes the public key |
| **Measurement** | SHA-256 of the 32 KiB firmware partition | Changes with every firmware byte |
| **CDI** (Compound Device Identifier) | `HMAC(UDS, measurement)` | Same chip and same firmware give the same CDI |
| **Alias key** | HKDF of the CDI | Handed to the firmware. Different firmware gets a different Alias key |
| **Alias certificate** | The Alias public key and the measurement, signed with the DeviceID key | Handed to the firmware |

Before jumping to the firmware, the ROM wipes the UDS, the CDI, and the
DeviceID private key. The firmware receives only its own Alias key pair and
the certificate that ties that key to its measurement.

Unlike Lab 5, this ROM does not enforce secure boot. It boots any firmware,
because attestation decides what the firmware gets, not whether it runs.

### The players

`cc_soc.py` plays every role except the chip itself:

| Role | In the lab | RATS role |
|------|------------|-----------|
| **Fab** | Generates the chip's UDS (`build/fab/uds.bin`) and publishes its DeviceID public key | Endorser |
| **Vendor** | Publishes the SHA-256 of the official firmware partition | Reference Value Provider |
| **Chip** | The simulated SoC: DICE boot ROM plus firmware | Attester |
| **Host** | Runs the simulator and relays every message. May be hostile | Untrusted |
| **Verifier** | `verifier.py`: checks the evidence and decides whether to release a secret | Verifier and Relying Party |

### The protocol

```{mermaid}
sequenceDiagram
    participant F as Firmware (chip)
    participant H as Host (untrusted)
    participant V as Verifier
    F->>H: HELLO
    H->>V: HELLO
    V->>H: NONCE n
    H->>F: NONCE n
    F->>H: EVIDENCE DeviceID, Alias cert, report(n, key-release pub), signature
    H->>V: EVIDENCE ...
    V->>H: SECRET encrypted to key-release pub, or DENIED
    H->>F: SECRET or DENIED
```

1. The firmware says `HELLO`, and the verifier answers with a fresh random
   **nonce**.
2. The firmware creates a **key-release key pair** (X25519) for this
   attestation. It builds a **report** containing the nonce and the
   key-release public key, and signs the report with its Alias key.
3. It sends the **evidence**: its DeviceID public key, its Alias certificate,
   the report, and the report signature.
4. The verifier runs four checks, in order:
   1. The DeviceID key is on the fab's list of genuine chips.
   2. The Alias certificate is signed by that DeviceID key.
   3. The measurement in the certificate is the vendor's reference value.
   4. The report carries this attestation's nonce and is signed by the Alias
      key in the certificate.
5. If all four pass, the verifier encrypts the secret to the key-release
   public key. Otherwise it answers `DENIED`.

Every message passes through the host. It cannot forge a certificate (no
DeviceID private key), sign a fresh report (no Alias private key), or read the
secret (no key-release private key). It can only drop messages.

## Step 3: Run 1 — Official Firmware

```bash
lab ./cc_soc.py
```

As in Lab 5, the first run compiles the simulator. The lines that matter:

```text
[fab] chip provisioned, DeviceID public key 6df07d0d3c163e9f47902daeffd5bd86f12e612fdbac62a8f177f3b984cf5007
[vendor] reference measurement f31e21ed845a7cf24cf213aeaa61c50a3cb2faa5b2b2f314a581fa71e9203a67
[rom] reset vector reached, DICE boot ROM running
[rom] firmware measurement : f31e21ed845a7cf24cf213aeaa61c50a3cb2faa5b2b2f314a581fa71e9203a67
[rom] UDS copied, RoT locked
[rom] DeviceID public key  : 6df07d0d3c163e9f47902daeffd5bd86f12e612fdbac62a8f177f3b984cf5007
[rom] Alias public key     : 992d28c5f3ccd0ad18d91cd4e0e1a2215ce3c8721dc87aed43e00c188c920702
[rom] Alias certificate signed with the DeviceID key
[rom] UDS, CDI and DeviceID private key wiped, jumping to firmware @ 0x40000000
[fw] hello from the official firmware
[fw] the ROM left me an Alias key and its certificate
[verifier] chip said HELLO, sent nonce 58531a4f5888fa05...
[verifier] got evidence, appraising:
[verifier]   ok   the DeviceID key belongs to a genuine chip (manufacturer's list)
[verifier]   ok   that chip's ROM signed the Alias certificate
[verifier]   ok   the certified measurement f31e21ed845a7cf2... is the vendor's firmware
[verifier]   ok   the report carries our nonce and is signed by the certified Alias key
[verifier] secret released, encrypted to the key in the report
[fw] unwrapped the secret: "tenant-42 disk key: open sesame!"
```

Your DeviceID and Alias keys and your nonce will differ: the fab step gives
your checkout its own random UDS (kept in `build/fab/uds.bin`, so your chip
keeps its identity across runs), and the verifier picks a new nonce every
time. The measurements match if you use the container.

What to observe:

- **The `[fab]` and `[rom]` DeviceID keys match.** The fab computed the public
  key from the UDS it burned; the ROM derived the same key on the chip. That
  shared value is what lets a verifier recognize genuine chips.
- **All four checks pass, and only the firmware can read the secret.** The host
  relayed the encrypted secret without being able to decrypt it.

## Step 4: Run 2 — Modified Firmware

```bash
lab ./cc_soc.py --tamper
```

`--tamper` patches the firmware in RAM before boot, the same 17-byte change as
in Lab 5.

```text
[attacker] patched firmware, it now measures f9958c81a0959a87a0eaa02c525d4cc60b08c0ef016f82055503547685ecdc8c
[rom] firmware measurement : f9958c81a0959a87a0eaa02c525d4cc60b08c0ef016f82055503547685ecdc8c
[rom] DeviceID public key  : 6df07d0d3c163e9f47902daeffd5bd86f12e612fdbac62a8f177f3b984cf5007
[rom] Alias public key     : f05c4e4f742e8a76a96b5765a2cb75eb3020368fe7f8d14bed2643ea0983e799
[fw] hello from the EVIL  firmware!!!
[verifier]   ok   the DeviceID key belongs to a genuine chip (manufacturer's list)
[verifier]   ok   that chip's ROM signed the Alias certificate
[verifier]   FAIL the certified measurement f9958c81a0959a87... is the vendor's firmware
[verifier] secret NOT released
[fw] verifier said: DENIED evidence failed appraisal
```

The chip is genuine, so the DeviceID key and the first two checks are
unchanged. But the ROM measured different firmware, so the CDI and the Alias
key changed too (`f05c4e…` instead of `992d28…`), and the ROM honestly
certified the new measurement. Check 3 fails, and the malicious firmware
never sees the secret, even though it is running and controls the CPU.

## Step 5: Run 3 — A Hostile Host Replays a Certificate

```bash
lab ./cc_soc.py --tamper --replay
```

The malicious firmware cannot get a certificate for the official measurement.
So the host tries to help it: it recorded the Alias certificate from Run 1,
and swaps it into the evidence on the way to the verifier.

```text
[host] swapped in the Alias certificate recorded from an official boot
[verifier] got evidence, appraising:
[verifier]   ok   the DeviceID key belongs to a genuine chip (manufacturer's list)
[verifier]   ok   that chip's ROM signed the Alias certificate
[verifier]   ok   the certified measurement f31e21ed845a7cf2... is the vendor's firmware
[verifier]   FAIL the report carries our nonce and is signed by the certified Alias key
[verifier] secret NOT released
```

The replayed certificate is genuine, so checks 1 to 3 pass. But it certifies
the *official* firmware's Alias public key, and the malicious firmware holds
only its own Alias private key. It cannot produce a report signature that
verifies under the certified key, so check 4 fails. Signing the report is
what binds the evidence to the code that is running now. The nonce in the
same report stops the other replay, in which the host records an entire
evidence message from an official boot and plays it back later.

## What Just Happened

The lab's pieces map directly onto the TEEs in
[TEE Technologies](04_2_tee_technologies.md) and onto
[Trustee](11_trustee.md):

| In the lab | In production |
|------------|---------------|
| UDS and DeviceID key | A chip-unique secret in fuses. AMD derives the SEV-SNP VCEK from it, mixing in the TCB version (firmware and microcode versions), the same idea as DICE |
| The fab's list of DeviceID keys | Certificate chains from the manufacturer: AMD's ARK, ASK, and VCEK certificates from the Key Distribution Service, Intel's PCK certificates for TDX |
| Measurement in the Alias certificate | The launch `MEASUREMENT` in an SEV-SNP report, `MRTD` (and the `RTMR`s) in a TDX quote |
| Nonce and key-release key in the signed report | The 64-byte `REPORT_DATA` field. CoCo's Attestation Agent binds the KBS nonce and an ephemeral public key there as runtime data |
| `verifier.py` | Trustee: the Attestation Service verifies evidence, RVPS supplies reference values, and the KBS releases secrets encrypted to the ephemeral key |

## What the Lab Leaves Out

- **Isolation and memory encryption.** The firmware keeps its Alias private key
  in ordinary RAM, where a real host could read it and sign anything. Real TEEs
  stop that with hardware access control and memory encryption. That is the
  half of confidential computing this lab does not model.
- **Real certificate and token formats:** X.509 chains to a manufacturer CA,
  and evidence formats such as EAT, instead of a 128-byte custom certificate.
- **Firmware versions and rollback:** the verifier compares one exact hash,
  while real verifiers also refuse old, vulnerable versions.
- **More DICE layers:** real chips derive a new CDI at every boot stage.
- **A hardware RNG and authenticated encryption:** the firmware derives its
  key-release key from the Alias key and the nonce, and the secret is XORed
  with a hash of the X25519 shared secret. Production systems use a hardware
  RNG and a scheme such as HPKE.
- **Revocation** of leaked chip keys.

The next post in the series, [Teaching Trustee a New
TEE](https://bpradipt.github.io/blogs/2026-11-19/trustee-attestation),
replaces `verifier.py` with Trustee by adding this chip as a new TEE type.

## Exercises

1. **Same firmware, same key.** Run `lab ./cc_soc.py` twice and compare the
   Alias public keys and the nonces. The Alias key is identical, because it
   depends only on the chip and the firmware. The nonce is new each time. Which
   of the two makes the report fresh, and which identifies the firmware?
2. **Forget to wipe the DeviceID key.** Suppose `bootrom.c` left `device_priv`
   in the handoff area. Malicious firmware could then sign its own Alias
   certificate that claims the official measurement. Which of the verifier's
   four checks would still catch it? What does that tell you about the ROM's
   wipe step?
3. **Make a new chip.** Change `cc_soc.py` so the verifier reads a fixed
   manufacturer list from a file, then delete `build/fab/uds.bin`. Which check
   fails, and why?
4. **Add a version number.** Put a firmware version in the image, mix it into
   the CDI, and make the verifier refuse versions below a minimum. Compare
   your design with AMD's VCEK.

## Cleanup

```bash
rm -rf build sw/*.o sw/*.d sw/*.elf sw/*.bin
podman rmi cc-attest-lab
```
