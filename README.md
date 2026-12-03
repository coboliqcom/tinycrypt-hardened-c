# TinyCrypt Hardened C (`coboliqcom/tinycrypt-hardened-c`)

<!-- AWS_TOP_BADGE_START -->
> **LIVE on AWS Marketplace (`$1,000/mo` flat per container, 100% Air-Gapped, Zero Sales Calls):** [Decode.IQ (C/C++ -> Safe Rust/Go, IBM i RPG -> Linux, Parity)](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) | [Cobol.IQ (52 Mainframe MCP Tools)](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) | [All Listings](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok)
> **100% Commercial Output Ownership (`$0` runtime tax):** Ship, modify, or sell generated/hardened code to clients with zero royalties or vendor lock-in.
<!-- AWS_TOP_BADGE_END -->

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

<!-- DECODEIQ_MCP_CTA_START -->
---

## Deploy Decode.IQ & Cobol.IQ on AWS Marketplace (100% Air-Gapped Containers)

Eliminate C/C++ memory undefined behavior, lift legacy C99/C++ to `#![forbid(unsafe_code)]` Safe Rust or Pure Safe Go, migrate IBM i (AS/400) RPG/DDS directories to Linux (`decodeiq move`), and verify COBOL migration parity with zero LLM hallucinations:

- **AWS Marketplace — Decode.IQ (LIVE):** [Decode.IQ - C/C++ to Safe Rust & IBM i RPG to Linux MCP Engine](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) — **`$1,000/month` flat per container** (SCMP Standard Contract, 17 MCP tools, real-time C/C++ LSP, `decodeiq`, `rpg2rust`, `rapidcobol`, 39.0 MB non-root Linux container).
- **AWS Marketplace — Cobol.IQ (LIVE):** [Cobol.IQ - COBOL & Mainframe MCP Engine for AI Agents and Humans](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) — **`$1,000/month` flat per container** (52 deterministic mainframe COBOL/JCL/CICS/DB2/VSAM MCP tools, 42.2 MB non-root Linux container).
- **100% Commercial Output Ownership (`$0` Runtime Tax, Zero Lock-In):** Every line of code generated, lifted, or hardened by our engines (Safe Rust, Safe C, Safe Go, Java Spring Boot, Python FastAPI/Django, OpenAPI) belongs **100% to you**. Use it internally, ship it in commercial products, or sell it to your clients with **$0 runtime royalties, zero per-vCPU fees, and zero vendor lock-in**.
- **Compatible AI Agents & IDEs:** Streamable HTTP MCP (`0.0.0.0:8000/mcp`), stdio MCP, and real-time C/C++ LSP for Amazon Bedrock, Amazon Q Developer, Claude Code, Cursor, and VS Code.
- **Storefront, Live Demos & Enterprise Inquiries:** [AWS Seller Profile](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok) | [coboliq.com/decodeiq](https://coboliq.com/decodeiq/) | `sales@coboliq.com` (async written inquiries, zero sales calls)
<!-- DECODEIQ_MCP_CTA_END -->
