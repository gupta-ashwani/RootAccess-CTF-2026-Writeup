# Challenge Name  
**Rootium Browser** (Secret Vault)

---

## Approach  

A reverse engineering challenge involving a custom Electron-based browser with a "Secret Vault" feature. Extracting and disassembling the native vault binary reveals a custom encryption scheme using XOR and bit rotation that can be reversed to obtain the master password and flag.

### Step 1: Initial Analysis  
- Downloaded Linux `.deb` installer for Rootium Browser
- Extracted the package:
  ```bash
  ar x rootium-browser_1.0.0_amd64-1.deb
  tar -xvf data.tar.xz
  ```
- Found Electron app at `/opt/Rootium/resources/app.asar`
- Extracted asar contents:
  ```
  \app\index.html
  \bin\rootium_vault (native binary)
  \bin\rootium_vault.exe
  \main.js
  \package.json
  ```
- `main.js` spawns native binary for AUTH and GET_FLAG commands

### Step 2: Core Technique  
- **Custom Encryption Reversal**: Binary uses XOR + bit rotation scheme
- Disassembly analysis with `objdump` revealed:
  1. **Anti-debug**: Uses `ptrace(PTRACE_TRACEME)`
  2. **Password Decryption** (at 0x125c):
     - XOR with `0x42`
     - Rotate Right by 3 bits
     - XOR with `(key_byte XOR 0xaa)`
  3. **Flag Decryption** (at 0x130a):
     - XOR with `0x7e`
     - Rotate Right by `(index % 8)` bits
     - XOR with `password[index % password_length]`
  4. **Key bytes**: `d8 c5 c5 de c3 df c7` (7 bytes from overlapping movl)

### Step 3: Implementation  
```python
def rotate_right(byte, shift):
    shift = shift % 8
    return ((byte >> shift) | (byte << (8 - shift))) & 0xff

key_bytes = bytes([0xd8, 0xc5, 0xc5, 0xde, 0xc3, 0xdf, 0xc7])

def decrypt_password(encrypted):
    result = []
    for i in range(len(encrypted)):
        byte = encrypted[i]
        byte ^= 0x42
        byte = rotate_right(byte, 3)
        byte ^= (key_bytes[i % 7] ^ 0xaa)
        result.append(byte)
    return bytes(result)

def decrypt_flag(encrypted, password):
    result = []
    for i in range(len(encrypted)):
        byte = encrypted[i]
        byte ^= 0x7e
        byte = rotate_right(byte, i % 8)
        byte ^= password[i % len(password)]
        result.append(byte)
    return bytes(result)

enc_password = bytes.fromhex('62989282aa134270a29a789a13aa70a2a21b9868b860')
enc_flag = bytes.fromhex('7ac816be8e5829cb60f67b747e167e7e747e6f5e0a35fecb38567e17eb94bfdc7d467e34aebf')

password = decrypt_password(enc_password)
flag = decrypt_flag(enc_flag, password)
```

### Step 4: Extraction  
- **Master Password**: `v4ult_m4st3r_p4ss_2026`
- **Flag** decrypted using password as final XOR key

---

## Flag  

```
root{n0_m0r3_34sy_v4ult_3xtr4ct10n_99}
```

---

## Tools Used  

- ar/tar – Extracting .deb package
- npx asar – Extracting Electron app.asar
- objdump – Binary disassembly and reverse engineering
- Python – Implementing decryption algorithm
- Hex analysis – Memory layout and byte extraction
