# Challenge Name

**A game of circles and crosses** (Pwn/Logic)

---

## Approach

A logic exploitation challenge where a "super buggy" Tic-Tac-Toe game needs to be beaten by exploiting its flawed AI logic and bypassing network restrictions to retrieve the flag from a verification server.

### Step 1: Initial Analysis

- Provided file: `bugs.py` – A Tic-Tac-Toe game using `tkinter` for UI
- The game communicates with a verification server at `https://rootaccess.pythonanywhere.com/verify`
- Identified several logic bugs in the script:
  - **Transposed Indices**: Board accessed as `b[x][y]` where x=column, y=row (confusing)
  - **AI Cheat Logic**: AI programmed to win if it has 2 marks in a row
  - **Move Storage**: Human moves stored in `human_moves` list
  - **Verification**: Sends base64-encoded JSON payload to server on game end

### Step 2: Core Technique

- **Logic Exploitation + Network Bypass**: Exploited the deterministic AI behavior
- The AI's move selection follows a priority list: `[(1,1), (0,0), (1,0), (2,0), (1,2), (2,2), (0,1), (0,2), (2,1)]`
- By choosing specific moves, we can win before AI blocks or wins
- **Network Bypass**: Direct connection returned 403 Forbidden (IPS blocked)
  - Resolved hostname to IP: `35.173.69.207`
  - Used `Host: rootaccess.pythonanywhere.com` header with IP address

### Step 3: Implementation

Winning sequence discovered:

1. **Player Move**: `(1, 1)` (Center) → AI responds: `(0, 0)`
2. **Player Move**: `(0, 1)` → AI responds: `(1, 0)`
3. **Player Move**: `(2, 1)` (Wins the game!)

Created `solve_game.py` to:

- Send the specific move sequence to server
- Include Host header for virtual host routing
- Bypass SSL certificate verification (IP doesn't match cert)

### Step 4: Extraction

Server response:

```json
{
  "ok": true,
  "flag": "root{M@yb3_4he_r3@!_tr3@5ur3_w@$_th3_bug$_w3_m@d3_@l0ng_4h3_w@y}",
  "result": "player"
}
```

---

## Flag

```
root{M@yb3_4he_r3@!_tr3@5ur3_w@$_th3_bug$_w3_m@d3_@l0ng_4h3_w@y}
```

---

## Tools Used

- Python – Script analysis and exploit development
- Tkinter Knowledge – Understanding the game UI logic
- DNS Resolution – Bypassing network restrictions
- Requests Library – Crafting custom HTTP requests with Host header manipulation
