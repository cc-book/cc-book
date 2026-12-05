---
description: "Hands-on confidential computing labs: attest an Azure SEV-SNP CVM, run CoCo without TEE hardware, use cococtl, deploy peer pods, and simulate a Root of Trust."
---

# Confidential Computing Hands-On Labs

These hands-on confidential computing labs show how to deploy and attest
confidential virtual machines and CNCF Confidential Containers. You will use
Azure, Kubernetes, Trustee, cococtl, and peer pods in practical exercises that
can be completed in order or independently. Lab 5 goes one level down, to the
hardware Root of Trust that every TEE depends on, and needs nothing but a
Linux machine with podman. It is a good place to start if you want to see the
primitives before the platforms.

| Lab | What you'll do | Hardware needed |
|-----|---------------|-----------------|
| [Lab 1: CVM Attestation on Azure](12_lab1_cvm_attestation.md) | Provision two Azure VMs (Trustee + SEV-SNP CVM), run hardware attestation end-to-end, retrieve a secret | Azure account |
| [Lab 2: CoCo Without Confidential Hardware](12_lab2_coco_without_hw.md) | Deploy CoCo on a standard Kubernetes cluster using the sample verifier | Any Linux VM |
| [Lab 3: CoCo-fy a Workload with cococtl](12_lab3_cococtl.md) | Transform an existing Kubernetes app into a confidential workload with one command | Any Linux VM |
| [Lab 4: CoCo on a Real CVM via Peer-Pods (BYOM)](12_lab4_byom.md) | Run a CoCo pod on a real Azure SEV-SNP CVM using cloud-api-adaptor's BYOM provider | Azure account |
| [Lab 5: Root of Trust, Secure Boot, and Measured Boot on a Simulated SoC](12_lab5_soc_root_of_trust.md) | Boot a simulated RISC-V SoC, tamper with its firmware, and watch secure boot halt it and measured boot record it | Any Linux machine with podman |

## Component Versions

All labs in this chapter use the following pinned versions:

| Component | Version |
|-----------|---------|
| Ubuntu (VMs and CVMs) | 26.04 LTS |
| Kubernetes | 1.36.1 |
| CoCo helm chart (Labs 2 & 3) | 0.21.0 |
| Peerpods helm chart (Lab 4) | 0.3.0 (CAA v0.21.0) |
| Kata Containers | 3.31.0 |
| Trustee | v0.20.0 |
| guest-components | v0.20.0 |
| LiteX (Lab 5) | 2026.08 |
| Lab 5 sources | [bpradipt/soc](https://github.com/bpradipt/soc/tree/v1.0) v1.0 |
