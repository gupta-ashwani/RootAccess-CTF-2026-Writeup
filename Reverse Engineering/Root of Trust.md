# Challenge Name  
**Root of Trust - Boot Integrity**

---

## Approach  

A reverse engineering challenge involving a custom bootable ISO. The flag is verified by an `init` binary that uses XOR obfuscation with alternating keys and ROT13 transformation. Reverse engineering the verification logic reveals the encoded flag.

### Step 1: Initial Analysis  
- Provided file: `custom_root_access.iso` – A "secure boot appliance" that verifies credentials
- Extracted ISO contents:
  - `boot/kernel` – Linux kernel
  - `boot/initramf.gz` – Initramfs archive containing the verification logic
- Decompressed and extracted initramfs:
  ```bash
  gunzip initramf.gz
  # Extract CPIO archive to extracted_fs/
  ```
- Found statically linked ELF 64-bit binary: `init`
- Strings revealed: "SECURE BOOT VALIDATOR", "Enter Authentication Credentials (Flag):", "root{"

### Step 2: Core Technique  
- **XOR + ROT13 Obfuscation Reversal**: Binary uses dual encoding scheme
- Disassembly analysis revealed verification logic at `0x401cfd`:
  1. **Hardcoded encrypted bytes** loaded via `movabs`:
     - `0x269a0acb649e20fa`
     - `0x1af5329f3dcf12f5`
     - `0xcb66d265cf1af532`
  2. **Alternating XOR keys**:
     - Even index: `0xAA`
     - Odd index: `0x55`
  3. **ROT13 transformation** on alphabetic characters (detected at `0x401739`)

### Step 3: Implementation  
1. **Extracted bytes** from `movabs` values in little-endian order:
   ```
   [0xfa, 0x20, 0x9e, 0x64, 0xcb, 0x0a, 0x9a, 0x26, 0xf5, 0x12, 0xcf, ...]
   ```
2. **Reversed XOR** with alternating keys:
   ```python
   # Index 0: 0xFA ^ 0xAA = 0x50 ('P')
   # Index 1: 0x20 ^ 0x55 = 0x75 ('u')
   # ... and so on
   ```
   XOR Result: `Pu41a_0s_Eeh5g_Oe0x3a`
3. **Applied ROT13** (self-inverse):
   ```python
   import codecs
   result = codecs.decode('Pu41a_0s_Eeh5g_Oe0x3a', 'rot_13')
   ```

### Step 4: Extraction  
- XOR Decoded: `Pu41a_0s_Eeh5g_Oe0x3a`
- ROT13 Decoded: `Ch41n_0f_Tru5t_Br0k3n`
- Added flag wrapper: `root{...}`

---

## Flag  

```
root{Ch41n_0f_Tru5t_Br0k3n}
```

---

## Tools Used  

- 7-Zip/gunzip – ISO and archive extraction
- objdump (WSL) – Binary disassembly and analysis
- strings – Quick string extraction from binary
- Python – XOR reversal and ROT13 decoding
- Hex analysis – Byte ordering and value extraction
