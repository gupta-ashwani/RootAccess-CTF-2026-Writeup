# Challenge Name  
**The Identity Crisis**

---

## Approach  

An OSINT + web client-side challenge involving identifying the real person behind the handle "daemonized.u", finding their portfolio website, and then reversing hidden JavaScript logic that reveals the flag only to the "true daemon".

### Step 1: Initial Analysis  
- Target: `daemonized.u`
- First I thought it was a website which i need to find out and then retrive the flag.
- But it was not so I started searching for the username on google, x, reddit and instagram.

### Step 2: Core Technique  
- **OSINT + JavaScript Reverse Engineering**
- Searched for username variations: `daemonized.u`, `daemonized_u`, `daemonizedu`
- Key hit: `daemonized_u`
  - Bio: "I am who I am." (matches the clue!)
  - Profile linked to portfolio site
- The "treats everyone as guest" hint suggested JavaScript role/identity logic
- Searched JS bundle for keywords: `daemon`, `guest`, `flag`, `atob`
- Found `atob()` with conditional branch on value `"daemon"` → base64-encoded flag

### Step 3: Implementation  
1. **Found the portfolio**:
   - Instagram profile `daemonized_u` contained:
     - Bio: "I am who I am."
     - External URL: `https://uttamm.web.app/`
   - Portfolio belonged to **Uttam Mahata**, B.Tech CST student at IIEST Shibpur

2. **Analyzed JavaScript bundle**:
   - Fetched main page HTML and extracted script tags
   - Downloaded: `/assets/index-CtPivjS7.js`
   - Found logic structure:
     ```javascript
     localStorage.getItem("identity_token") || localStorage.setItem("identity_token", "guest");
     // If m === "daemon", then: flag: atob(d)
     ```

3. **Extracted base64 value**:
   - Variable `d` was assigned: `"cm9vdHsxXzRtX1doMF8xXzRtXzIwMjV9"`

### Step 4: Extraction  
- Decoded the base64 string:
  - Input: `cm9vdHsxXzRtX1doMF8xXzRtXzIwMjV9`
  - Output: `root{1_4m_Wh0_1_4m_2025}`
- The segment `1_4m_Wh0_1_4m` is leetspeak for "I am who I am" – perfectly matching the challenge text and Instagram bio

---

## Flag  

```
root{1_4m_Wh0_1_4m_2025}
```

---

## Tools Used  

- Instagram – OSINT on username variants
- Instaloader – Querying Instagram profiles programmatically
- Browser DevTools – Extracting and analyzing JavaScript bundles
- CyberChef – Base64 decoding