# Challenge Name  
**Flashes**

---

## Approach  

A video forensics challenge where characters flash quickly in a video. Slowing down the playback speed reveals the hidden flag character by character.

### Step 1: Initial Analysis  
- Provided: An MP4 video file
- The video contained rapidly flashing content
- Characters appeared too quickly to read at normal playback speed
- Required slowing down the video to extract the hidden message

### Step 2: Core Technique  
- **Video Speed Manipulation**
- The flag was encoded as individual characters flashing in sequence
- Each character appeared for a very brief moment
- By reducing playback speed significantly, each character became readable

### Step 3: Implementation  
1. Opened the Video in VLC Media Player.
2. Played through the video frame by frame by using key E.
3. Noted down each character as it appeared on screen
4. Combined all characters to form the complete flag

### Step 4: Extraction  
- Recorded each flashing character in sequence
- Assembled the characters to reveal the flag

---

## Flag  

```
root{D!ff2c}
```

---

## Tools Used  

- VLC Media Player – Video playback speed manipulation
- Frame-by-frame analysis – Extracting individual flashing characters