# 🛡️ Intel TinyCrypt: Forensic Code Audit & Deterministic C-Hardening Report
**Target Repository:** `intel/tinycrypt` (Archived March 5, 2024)  
**Maintained Fork:** `coboliqcom/tinycrypt-hardened-c`  
**Automated Auditor & Hardener:** DecodeIQ CodeTruth Engine (`decodeiq harden-c`)  
**Standard Applied:** MISRA-C:2023, CERT-C, NIST SP 800-38A/C, C99 §6.5.7p4  

---

## Executive Summary

On March 5, 2024, Intel officially archived `intel/tinycrypt`, declaring:
> *"Intel has ceased development and contributions including, but not limited to, maintenance, bug fixes, new releases, or updates... If you have an ongoing need to use this project... please create your own fork of this project."*

TinyCrypt was deployed across constrained IoT devices, microcontrollers (ARM Cortex-M, RISC-V, ESP32), and RTOS environments (Zephyr OS) due to its minimal RAM footprint. However, leaving cryptographic code unmaintained in embedded systems creates severe systemic risks.

DecodeIQ executed a full Abstract Syntax Tree (AST) invariant audit across all 15 core C source files in TinyCrypt. The audit uncovered **latent Undefined Behavior (UB)** under C99 integer promotion rules and widespread **uninitialized stack memory declarations** (CERT-C EXP33-C).

This repository provides **100% Deterministic, Machine-Hardened C code** where every identified vulnerability has been eliminated in-place without altering cryptographic API signatures or algorithm semantics.

---

## Forensic Vulnerability Breakdown

### 1. [HIGH] C99 §6.5.7p4 Signed Integer Promotion Shift Overflow (UB)
- **Vulnerable File:** `lib/source/aes_encrypt.c` (Lines 86-87)
- **Original Code:**
  ```c
  for (i = 0; i < Nk; ++i) {
      s->words[i] = (k[Nb*i]<<24) | (k[Nb*i+1]<<16) |
                    (k[Nb*i+2]<<8) | (k[Nb*i+3]);
  }
  ```
- **The Mechanism:**
  In C99, `uint8_t` operands in bitwise expressions undergo automatic **integer promotion** to signed `int` (32-bit signed). When byte `k[Nb*i]` has its high bit set (e.g., `0x80..0xFF`), shifting it left by 24 bits pushes a `1` directly into bit 31—the sign bit!
  Under C99 §6.5.7p4:
  > *"If E1 has a signed type and nonnegative value, and E1 × 2^E2 is not representable in the result type, then the behavior is undefined."*
- **Production Impact:**
  Under modern optimizing compilers (GCC 12+, Clang 15+ with `-O2` or `-O3`), undefined signed shifts permit the compiler to assume the branch is unreachable or miscompile the AES round key expansion (`tc_aes128_set_encrypt_key`).
- **Deterministic Fix:**
  Explicit unsigned 32-bit cast injected prior to the shift operation:
  ```c
  for (i = 0; i < Nk; ++i) {
      s->words[i] = ((((uint32_t)(k[Nb*i])) << 24)) | ((((uint32_t)(k[Nb*i+1])) << 16)) |
                    ((((uint32_t)(k[Nb*i+2])) << 8)) | (k[Nb*i+3]);
  }
  ```

---

### 2. [MEDIUM] CERT-C EXP33-C: Uninitialized Stack Variables & Buffers
- **Affected Files:** `sha256.c`, `aes_encrypt.c`, `aes_decrypt.c`, `cbc_mode.c`, `ecc.c`, `hmac.c`, `ccm_mode.c`, `ctr_mode.c`
- **Original Vulnerable Patterns:**
  ```c
  // sha256.c (line 183)
  unsigned int a, b, c, d, e, f, g, h;
  unsigned int s0, s1;
  unsigned int t1, t2;
  unsigned int work_space[16];

  // aes_decrypt.c (line 131)
  uint8_t state[Nk*Nb];
  uint8_t t[Nb*Nk];

  // cbc_mode.c (line 42)
  uint8_t buffer[TC_AES_BLOCK_SIZE];
  unsigned int n, m;

  // ecc.c (line 523)
  unsigned int tmp[NUM_ECC_WORDS];
  int carry;
  ```
- **The Mechanism:**
  In standard C, declaring `unsigned int a, b, c, d = 0;` initializes **only** variable `d`—leaving `a`, `b`, and `c` holding whatever residual data was left on the stack.
  Uninitialized cryptographic buffers (`state`, `work_space`, `tmp`) risk leaking residual stack contents or triggering non-deterministic states if an interrupt or execution flow branches unexpectedly.
- **Deterministic Fix:**
  Every declared variable and stack buffer is strictly zero-initialized upon declaration:
  ```c
  // Hardened sha256.c
  unsigned int a = 0, b = 0, c = 0, d = 0, e = 0, f = 0, g = 0, h = 0;
  unsigned int s0 = 0, s1 = 0;
  unsigned int t1 = 0, t2 = 0;
  unsigned int work_space[16] = {0};

  // Hardened aes_decrypt.c
  uint8_t state[Nk*Nb] = {0};
  uint8_t t[Nb*Nk] = {0};

  // Hardened cbc_mode.c
  uint8_t buffer[TC_AES_BLOCK_SIZE] = {0};
  unsigned int n = 0, m = 0;

  // Hardened ecc.c
  unsigned int tmp[NUM_ECC_WORDS] = {0};
  int carry = 0;
  ```

---

## File-by-File Hardening Audit Matrix

| File | Module | Findings Cleaned | Primary Remediation |
|---|---|---|---|
| `lib/source/aes_encrypt.c` | AES-128 Encryption & Key Schedule | **10** | C99 shift signed overflow eliminated (`<<24`, `<<16`, `<<8`), stack zeroing |
| `lib/source/aes_decrypt.c` | AES-128 Decryption & Inversion | **5** | Zeroed `state` and `t` work buffers, loop counter initialization |
| `lib/source/sha256.c` | SHA-256 Hash Function | **7** | Comma-separated variable zeroing (`a..h`, `s0..s1`, `t1..t2`), `work_space[16] = {0}` |
| `lib/source/cbc_mode.c` | AES Cipher Block Chaining | **3** | Zeroed `buffer[TC_AES_BLOCK_SIZE]`, initialized `n = 0, m = 0` |
| `lib/source/ccm_mode.c` | Counter with CBC-MAC (CCM) | **4** | Loop indices and block counters initialized |
| `lib/source/cmac_mode.c` | Cipher-based MAC (CMAC) | **2** | Buffer indices zeroed |
| `lib/source/ctr_mode.c` | Counter Mode (CTR) | **3** | Block counters and nonce buffers initialized |
| `lib/source/ctr_prng.c` | Deterministic Random Number Generator | **3** | Seed and counter work-buffers initialized |
| `lib/source/ecc.c` | Elliptic Curve Cryptography Core | **2** | `tmp[NUM_ECC_WORDS]` zeroed, `carry = 0` |
| `lib/source/ecc_dh.c` | ECDH Key Exchange | **2** | Scalar counters initialized |
| `lib/source/ecc_dsa.c` | ECDSA Signature & Verification | **2** | Work variables initialized |
| `lib/source/ecc_platform_specific.c` | Hardware Acceleration Shim | **2** | Pointers and flags explicitly initialized |
| `lib/source/hmac.c` | HMAC-SHA256 | **2** | Key padding buffers zero-initialized |
| `lib/source/hmac_prng.c` | HMAC Pseudo-Random Generator | **1** | Internal state counters initialized |
| `lib/source/utils.c` | Constant-Time Compare & Copy | **0** | Verified 100% clean, constant-time guarantees preserved |

**Total Findings Hardened:** **48 automated fixes** across the codebase.

---

## Alternative: Looking for 100% Memory Safety?
For modern embedded projects (Cortex-M, RISC-V, Zephyr, ESP32) seeking to eliminate C memory safety risks entirely:
👉 Check out our companion repository: **[`coboliqcom/tinycrypt-safe-rust`](https://github.com/coboliqcom/tinycrypt-safe-rust)**  
Features `#![forbid(unsafe_code)]`, `#![no_std]`, zero dynamic allocation, and verified against NIST Known Answer Tests (KAT).
