# Challenge Name  
**RootAccess CLI**

---

## Approach  

A reverse engineering challenge involving an obfuscated NPM CLI tool. Analyzing the package source code, bypassing "Shadow Mode" protection, and forging a master key to unlock an encrypted vault containing the flag.

### Step 1: Initial Analysis  
- Challenge involved a mysterious CLI tool distributed as NPM package (`root-access`)
- Extracted source code using: `npm pack root-access` → `root-access-1.3.41.tgz`
- Key files discovered:
  - `dist/bin/cli.js` – Main entry point with "Shadow Window" check
  - `dist/lib/` – Libraries: `crypto.js`, `keyforge.js`, `vault.js`, `network.js`
- Source code was obfuscated JavaScript

### Step 2: Core Technique  
- **Shadow Mode Bypass + Master Key Forging**
- The CLI checked for a file at `/tmp/.rootaccess_shadow` to activate "Shadow Mode"
- Created the trigger file:
  ```bash
  mkdir -p c:/tmp && touch c:/tmp/.rootaccess_shadow
  ```
- Verified with `rootaccess status` → "Shadow Window: ACTIVE"
- The `rootaccess forge` command required assembling a 5-component Master Key

### Step 3: Implementation  
Used `rootaccess forge --hint=<n>` to get instructions for each component:

| Component   | Calculation                            | Result       |
|-------------|----------------------------------------|--------------|
| VERSION     | `1.3.37` → Remove dots                 | `1337`       |
| CODENAME    | MD5("SHADOWGATE") first 4 chars        | `3987`       |
| XOR_PAIR    | XOR "ROOT" with "FLAG" (hex)           | `14030e13`   |
| TIMESTAMP   | Sum digits of epoch 1704067200         | `1B` (27)    |
| PRIMES      | Sum first 6 primes (2+3+5+7+11+13=41)  | `29` (41)    |

**Pattern**: `SHADOW_{v}_{codename}{xor}_{time}{primes}_GATE`
**Constructed Master Key**: `SHADOW_1337_398714030e13_1B29_GATE`

### Step 4: Extraction  
- Created `exploit.js` to directly call library functions
- Instantiated `DataVault` class and called `getSecretEntry` with the forged key
- Successfully decrypted vault contents revealing flag fragments

---

## Flag  

```
root{N0d3_Cl1_R3v3rs3_3ng1n33r1ng_M4st3r_0f_Sh4d0ws}
```

---

## Tools Used  

- npm – Package extraction and analysis
- Node.js – Running exploit scripts and library inspection
- JavaScript Deobfuscation – Understanding CLI logic
- Cryptographic Calculations – MD5, XOR, hex conversions
