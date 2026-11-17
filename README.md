# TinyCrypt Hardened C (`coboliqcom/tinycrypt-hardened-c`)
[![License: BSD 3-Clause](https://img.shields.io/badge/License-BSD_3--Clause-blue.svg)](LICENSE)
[![C99 Safe](https://img.shields.io/badge/C99-MISRA--C%20%7C%20CERT--C-success.svg)](TINYCRYPT_HARDENING_FORENSIC_REPORT.md)
[![Automated Invariant Audit](https://img.shields.io/badge/DecodeIQ-CodeTruth%20Verified-brightgreen.svg)](https://coboliq.com)

> **Maintained, hardened, and verified fork of Intel's archived `intel/tinycrypt` library.**  
> Automatically audited and remediated by the **DecodeIQ CodeTruth Engine**.

---

## Why This Fork Exists

On March 5, 2024, Intel archived the official [intel/tinycrypt](https://github.com/intel/tinycrypt) repository, leaving constrained IoT devices, Zephyr OS deployments, and embedded microcontrollers without upstream security maintenance.

Intel's archival statement:
> *"Intel has ceased development and contributions including, but not limited to, maintenance, bug fixes, new releases, or updates, to this project. Intel no longer accepts patches to this project. If you have an ongoing need to use this project... please create your own fork of this project."*

We took up Intel's invitation.

Using **DecodeIQ CodeTruth Engine**, we ran a comprehensive AST-level invariant and forensic audit across all 15 cryptographic C source files. We resolved **48 latent compiler and memory hazards**, including:
1. **C99 §6.5.7p4 Signed Integer Promotion Shift Overflow (UB):** Left-shifts on promoted `uint8_t` bytes into the sign bit in AES key expansion were causing Undefined Behavior under modern GCC/Clang `-O2`/`-O3` optimization levels.
2. **CERT-C EXP33-C Uninitialized Stack Storage:** Standalone stack buffers and comma-separated variable declarations (`unsigned int a, b, c;`) were left uninitialized, risking non-deterministic behavior and residual stack memory leakage.

For full technical and forensic details, see the **[Forensic Hardening Report](TINYCRYPT_HARDENING_FORENSIC_REPORT.md)**.

---

## Supported Cryptographic Primitives

- **SHA-256** (FIPS 180-4)
- **HMAC-SHA256** (RFC 2104 / FIPS 198-1)
- **HMAC-PRNG** (SP 800-90A)
- **AES-128** (FIPS 197)
- **AES-CBC** (NIST SP 800-38A)
- **AES-CTR** (NIST SP 800-38A)
- **AES-CMAC** (NIST SP 800-38B)
- **AES-CCM** (NIST SP 800-38C)
- **ECC-DH / ECDSA** (NIST P-256 / secp256r1)

All primitives maintain their original lightweight, zero-allocation C API footprint.

---

## Building and Verification

### Standard Makefile Build
```bash
make
make test
```

### Integration in Embedded Projects / Zephyr
Simply replace the C source files in `lib/source/` and include directories in `lib/include/tinycrypt/` with this repository. The C ABI and header definitions are 100% backward compatible with original Intel TinyCrypt v0.2.8.

---

## Safe Rust Alternative

Prefer memory safety without the C undefined behavior hazard?
Check out our sister repository: **[`coboliqcom/tinycrypt-safe-rust`](https://github.com/coboliqcom/tinycrypt-safe-rust)**.
- `#![no_std]` (zero dynamic allocation)
- `#![forbid(unsafe_code)]` (100% memory safe Rust)
- NIST KAT verified

---

## License

This project retains Intel's original BSD 3-Clause License. See [`LICENSE`](LICENSE) for details.  
Hardening analysis and synthesis by [DecodeIQ / CobolIQ](https://coboliq.com).
