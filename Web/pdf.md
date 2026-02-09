# Challenge Name  
**.pdf** (RootAccess Web CTF)

---

## Approach  

A multi-stage web challenge requiring reconnaissance, OSINT, encoding/ciphers, and binary analysis to follow a trail of hidden clues leading to a font file containing the flag.

### Step 1: Initial Analysis  
- Visited the challenge URL: `https://rootaccess-web-chal-pdf.vercel.app/`
- Found a simple webpage with an image (`ep.png`) and hidden white-on-white CSS text
- Discovered hidden hint text: "scroll for cookies"
- Examined HTML source code and found a hidden comment containing a GitHub repository link:
  `https://github.com/Asif-Tanvir-2006/rootaccess_web_chal_pdf`

### Step 2: Core Technique  
- **OSINT + Encoding Analysis**: The challenge required following breadcrumbs across multiple platforms
- The CSS contained a suspicious font reference: `font-family: "hidden_font"` with `src: url("./ep.png/Ubuntu-MonoNerd.ttf")`
- This hinted at a polyglot file (font hidden inside PNG)
- Git commit history contained a Base64-encoded message that needed further decoding

### Step 3: Implementation  
1. Found encoded string in commit history:
   ```
   dWdnY2Y6Ly9lbmoudHZndWhvaGZyZXBiYWdyYWcucGJ6L05mdnMtR25haXZlLTIwMDYvc2JhZ2Yvem52YS9zYmFnLmdncw==
   ```
2. Base64 decoded → `uggcf://enj.tvguhohfrepbagrag.pbz/Nfvs-Gnaive-2006/sbagf/znva/sbag.ggs`
3. ROT13 decoded → `https://raw.githubusercontent.com/Asif-Tanvir-2006/fonts/main/font.ttf`

### Step 4: Extraction  
- Downloaded `font.ttf` from the decoded URL
- Searched the binary file for the flag pattern using PowerShell:
  ```powershell
  $bytes = [System.IO.File]::ReadAllBytes('font.ttf')
  $text = [System.Text.Encoding]::UTF8.GetString($bytes)
  [regex]::Matches($text, 'root\{[^}]+\}')
  ```
- Flag was embedded directly in the font file's binary data

---

## Flag  

```
root{easy_if_u_follow}
```

---

## Tools Used  

- Web Browser – Initial reconnaissance and source code analysis
- Base64 Decoder – Decoding commit history message
- ROT13 Cipher Decoder – Secondary decoding layer
- PowerShell – Binary file analysis and regex pattern matching
- Git – Commit history analysis
