# Challenge Name  
**mid_aah_finguh** ("Nasty aah finger :0")

---

## Approach  

A multi-layer steganography challenge with data hidden after PNG IEND marker, including a decoy ELF binary, a password-protected PDF, and XOR-encrypted flag requiring multiple extraction and decryption steps.

### Step 1: Initial Analysis  
- Provided file: `middle_fingu.png` (63,833 bytes for a 100x159 pixel image – suspicious)
- PNG IEND marker (end of image) at offset `0x6CC7`
- File continues with 35,986 additional bytes after IEND
- Hidden data discovered:
  - Base64 encoded string
  - ELF Binary (decoy)
  - Password-protected PDF

### Step 2: Core Technique  
- **Multi-layer Steganography + XOR Decryption**
- Base64 string found after IEND:
  ```
  WU9VX0NBTl9PTkxZX1VOTE9DS19NRV9XSEVOX0lfQU1fQVRfTVlfRlVMTF9QT1dFUg==
  ```
  Decoded to: `YOU_CAN_ONLY_UNLOCK_ME_WHEN_I_AM_AT_MY_FULL_POWER` (PDF password hint)
- ELF binary at offset `0x6D0C` was a red herring (outputs decoy message)
- PDF file at offset `0xCA90` was the real target

### Step 3: Implementation  
1. **Extracted PDF** from PNG:
   ```python
   with open('middle_fingu.png', 'rb') as f:
       data = f.read()
   with open('extracted.pdf', 'wb') as f:
       f.write(data[0xca90:])
   ```
2. **PDF Password**: `20` (derived from "FULL_POWER" hint)
   ```python
   import pikepdf
   pdf = pikepdf.open('extracted.pdf', password='20')
   ```
3. **PDF contained encrypted text**: `7**1>//.7v#v7v+&vpq7v#0+8`
4. **XOR decryption** with key 69 (ASCII 'E' - from "how many eyes?" hint):
   ```python
   enc = '7**1>//.7v#v7v+&vpq7v#0+8'
   key = 69
   flag = ''.join(chr(ord(c) ^ key) for c in enc)
   ```

### Step 4: Extraction  
- XOR decryption revealed the final flag
- Layers solved: PNG steganography → Base64 hint → PDF password → XOR decryption

---

## Flag  

```
root{jjkr3f3r3nc354r3fun}
```

---

## Tools Used  

- Hex Editor – File structure analysis and offset identification
- Python (pikepdf) – PDF decryption with password
- Python (pdfplumber) – Text extraction from PDF
- Base64 Decoder – Decoding hidden hints
- XOR Decryption – Final flag extraction
