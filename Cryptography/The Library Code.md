# Challenge Name  
**The Library Code**

---

## Approach  

A classic cryptography challenge using Caesar Cipher. The clue provides an IP address whose digit sum reveals the rotation key needed to decrypt the ciphertext and obtain the flag.

### Step 1: Initial Analysis  
- Clue provided: "The IIEST Library Question Bank holds the answer—its digital address (10.11.1.6) reveals the key. Sum all the essence within."
- Ciphertext: `Dro pvkq sc ss3cd5_vslbkbi`
- Analyzing the structure of first three words (`Dro pvkq sc`):
  - Strongly resembles the standard flag prefix phrase "The flag is"
  - `D → T`, `r → h`, `o → e`
- This shift pattern indicates a **Caesar Cipher** (Simple Substitution)

### Step 2: Core Technique  
- **Caesar Cipher Decryption** with key derived from IP address
- The clue instructs us to "Sum all the essence within" the IP address `10.11.1.6`
- Calculating the sum of digits:
  ```
  1 + 0 + 1 + 1 + 1 + 6 = 10
  ```
- **Key = 10** (Left shift / ROT-10 backwards)
- Verification: Letter `T` (position 20) shifted forward by 10 → `D` (position 4)

### Step 3: Implementation  
Applied a -10 shift to the encrypted flag portion `ss3cd5_vslbkbi`:

| Cipher | Calculation         | Plaintext |
|--------|---------------------|-----------|
| s      | 19 - 10 = 9         | i         |
| s      | 19 - 10 = 9         | i         |
| 3      | (keep digit)        | 3         |
| c      | 3 - 10 = -7 → 19    | s         |
| d      | 4 - 10 = -6 → 20    | t         |
| 5      | (keep digit)        | 5         |
| _      | (keep symbol)       | _         |
| v      | 22 - 10 = 12        | l         |
| s      | 19 - 10 = 9         | i         |
| l      | 12 - 10 = 2         | b         |
| b      | 2 - 10 = -8 → 18    | r         |
| k      | 11 - 10 = 1         | a         |
| b      | 2 - 10 = -8 → 18    | r         |
| i      | 9 - 10 = -1 → 25    | y         |

### Step 4: Extraction  
- Decrypted text: `ii3st5_library`
- Numbers `3` and `5` kept as literals, creating leetspeak "ii3st" (matching "IIEST" from the clue)
- Full decrypted message: "The flag is ii3st5_library"

---

## Flag  

```
root{ii3st5_library}
```

---

## Tools Used  

- Caesar Cipher Decoder – Applying character rotation
- Manual Calculation – Deriving key from IP address digit sum
- Pattern Recognition – Identifying "The flag is" structure in ciphertext