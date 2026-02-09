# Challenge Name  
**The McCallister Security Audit**

---

## Approach  

A multi-stage OSINT and steganography challenge inspired by Home Alone. Following metadata clues in images, extracting hidden data with steghide, and performing XOR decryption with ROT13 to reveal the final flag.

### Step 1: Initial Analysis  
- Challenge URL: `https://homealone.fwh.is/` – Returns 403 Forbidden
- HTML source revealed hint: "Kevin always leaves a trail in the metadata of his photos"
- Referenced image: `kevin_hallway.jpeg`
- Strings/metadata analysis revealed: `page_id=0h_n0_i_f0rg0t`
- Navigating to `?page_id=0h_n0_i_f0rg0t` granted access to "McCallister Family Vault"

### Step 2: Core Technique  
- **Steganography + XOR + ROT13**: Multi-layer extraction and decryption
- Vault page provided: `worried_siblings.jpeg` and `buzz_final.jpeg`
- Page source contained Base64 hint: `Um9hZCBSdW5uZXIg` → "Road Runner" (password for next layer)
- Used `steghide` on `worried_siblings.jpeg` with passphrase "Road Runner"
- Extracted `hidden_data.txt` with instructions:
  1. Extract Part 1 from `buzz_final.jpeg` (ZIP inside)
  2. Zip password: `KevinMcCallister`
  3. Part 2 of flag (Hex): `1606611d3e343e41000056000d5d51566708`
  4. XOR key: `RoadRunner`
  5. Apply ROT13 to decode prefix

### Step 3: Implementation  
1. **Extracted ZIP from `buzz_final.jpeg`** using binwalk/unzip
2. **Unlocked with password** `KevinMcCallister` → got `secret_part1.txt`
   - Part 1 (Hex): `370d0303293e5d18541c0d5e123b662a235a`
3. **Combined hex strings**:
   ```
   Part 1: 370d0303293e5d18541c0d5e123b662a235a
   Part 2: 1606611d3e343e41000056000d5d51566708
   ```
4. **XOR decryption** with key `RoadRunner`:
   - Result: `ebbg{K3v1n_1s_4_M4st3r_Pl4nn3r_2025}`
5. **ROT13 on prefix** "ebbg" → "root"

### Step 4: Extraction  
- Combined decrypted parts with ROT13-decoded prefix
- Final assembled flag obtained

---

## Flag  

```
root{K3v1n_1s_4_M4st3r_Pl4nn3r_2025}
```

---

## Tools Used  

- strings/exiftool – Image metadata extraction
- steghide – Extracting hidden data from JPEGs
- binwalk/unzip – Archive extraction from images
- Python – XOR decryption implementation
- ROT13 Decoder – Final prefix transformation
