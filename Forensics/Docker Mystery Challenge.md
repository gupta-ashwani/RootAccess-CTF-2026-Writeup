# Challenge Name  
**Docker Mystery Challenge**

---

## Approach  

A Docker forensics challenge requiring layer-by-layer analysis of a suspicious Docker image to find flag parts hidden using various Docker techniques including deleted files, environment variables, labels, and dotfiles.

### Step 1: Initial Analysis  
- Target image: `ghcr.io/uttam-mahata/rootaccess:latest`
- Direct `docker pull` might fail in restricted environments
- Used Docker Registry API (GHCR) to:
  1. Authenticate with `ghcr.io`
  2. Retrieve the image **manifest**
  3. Download the **image configuration** (`config.json`)
  4. Download and extract individual **layers** (tarballs)

### Step 2: Core Technique  
- **Docker Layer Forensics**: Exploiting how Docker builds images in layers
- Key insight: Files "deleted" in later layers still exist in earlier layer archives
- Flag was split into 4 parts using different Docker hiding techniques:
  - Deleted files (still in earlier layers)
  - Environment variables
  - Image labels (metadata)
  - Hidden dotfiles

### Step 3: Implementation  

**Part 1 – The "Deleted" File:**
- Location: `layers/extracted_2/tmp/.secret_layer.txt`
- Content: `FLAG_PART_1: root{L4y3r3d_`

**Part 2 – Environment Variables:**
- Location: `config.json` → `config` → `Env`
- Content: `FLAG_PART_2=D0ck3r_`

**Part 3 – Image Labels (Metadata):**
- Location: `config.json` → `config` → `Labels`
- Content: `flag_part_3=1m4g3s_`

**Part 4 – Hidden Dotfile:**
- Location: `layers/extracted_8/app/.hidden_flag_part4.txt`
- Content: `N3v3r_F0rg3t}`

### Step 4: Extraction  
Assembled all four parts in order:
1. `root{L4y3r3d_`
2. `D0ck3r_`
3. `1m4g3s_`
4. `N3v3r_F0rg3t}`

---

## Flag  

```
root{L4y3r3d_D0ck3r_1m4g3s_N3v3r_F0rg3t}
```

---

## Tools Used  

- Python – Custom script for GHCR API interaction and layer extraction
- Docker Registry API – Retrieving manifest, config, and layers
- Tar – Extracting layer archives
- JSON Parser – Analyzing image configuration
- File Search (grep/find) – Locating hidden files across layers
