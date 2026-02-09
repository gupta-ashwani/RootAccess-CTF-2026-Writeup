# Challenge Name  
**Echoes of the Future**

---

## Approach  

A multi-stage crypto challenge involving password-protected documents, binary prefix-free code reconstruction (Huffman-like tree), and monoalphabetic substitution cipher decryption to reveal a passage from George Orwell's 1984.

### Step 1: Initial Analysis  
- Provided files:
  - `vault.docx` – Password-protected Word document
  - `vaultkey.txt` – Text file with riddles for the password
  - `lmao` – Binary file (encoded data)
  - `Description.txt` – Challenge instructions
- The riddle in `vaultkey.txt` contained clues:
  ```
  One of them made D Albert's tree
  I want to know the name of the 3rd film of DOH, the Firefox
  For that is the key to the vault
  ```
- "D Albert's tree" → David Albert Huffman (Huffman coding)
- "3rd film of DOH" → Led to "The Onion Field"

### Step 2: Core Technique  
- **Binary Prefix-Free Code + Substitution Cipher**: Multi-layer cryptographic challenge
- The document described a complete binary tree with Kraft equality properties
- Character list provided: `h u b g s r e c k j q z x v y n I o l d m w p f a t [SPACE]`
- A binary string represented code assignments that needed reconstruction
- Decoded output was further encrypted with monoalphabetic substitution

### Step 3: Implementation  
1. Decrypted `vault.docx` using password: `The Onion Field`
   ```bash
   msoffcrypto-tool vault.docx decrypted.docx -p "The Onion Field"
   ```
2. Reconstructed prefix-free codes by parsing binary string with length constraints:
   - `h`: 0000, `u`: 00010, `b`: 000110, etc.
3. Decoded `lmao` binary file using reconstructed code table
4. Performed frequency analysis on decoded text using document hints:
   - Cipher `kya` → `the` (k→t, y→h, a→e)
   - Cipher `wul` → `and` (w→a, u→n, l→d)

### Step 4: Extraction  
- Decoded text revealed an excerpt from "The Theory and Practice of Oligarchical Collectivism" by **Emmanuel Goldstein** (fictional book from 1984)
- Flag format: Author's name with underscores

---

## Flag  

```
root{Emmanuel_Goldstein}
```

---

## Tools Used  

- msoffcrypto-tool – Decrypting password-protected Word document
- Python – Huffman code reconstruction and binary decoding
- Frequency Analysis – Solving monoalphabetic substitution cipher
- Pattern Matching – Identifying common English words
