# Challenge Name  
**Internal Anomaly**

---

## Approach  

A network forensics challenge where TLS session keys were exfiltrated on a separate port. Using these keys to decrypt the encrypted traffic reveals an HTTP response containing the flag in a system health report.

### Step 1: Initial Analysis  
- Provided file: `challenge.pcapng` – Network traffic capture
- Initial review showed standard UDP/SSDP traffic and TCP connections
- Protocol Hierarchy analysis revealed traffic on unusual ports
- Key observation: Significant data transfer on port 8000

### Step 2: Core Technique  
- **TLS Decryption via Exfiltrated Keys**: The attacker exfiltrated TLS session keys in cleartext
- Applied filter: `tcp.port == 8000`
- Following TCP Stream (Stream 3030) revealed NSS Key Log format data:
  ```
  CLIENT_HANDSHAKE_TRAFFIC_SECRET ...
  SERVER_HANDSHAKE_TRAFFIC_SECRET ...
  ```
- Saved stream content as `ssl_keys.log`

### Step 3: Implementation  
1. Extracted TLS keys from port 8000 stream (saved as `ssl_keys.log`)
2. Configured Wireshark for TLS decryption:
   - `Edit → Preferences → Protocols → TLS`
   - Set `(Pre)-Master-Secret log filename` to `ssl_keys.log`
3. Applied HTTP filter to view decrypted traffic:
   ```
   http
   ```
4. Found `GET /sys_health_report.log` request (Stream 3025) to `10.31.42.158:8443`

### Step 4: Extraction  
- Examined HTTP 200 OK response (packet 22535)
- System Health Report contained:
  ```
  ===== System Health Summary =====
  Node: srv-prod-02
  Timestamp: 2026-02-06 02:11:43
  ...
  audit_maker= ROOT{P4cK3T_4n4L7515_55ucC355F0L}
  ```
- Converted to lowercase per challenge requirements

---

## Flag  

```
root{p4ck3t_4n4l7515_55ucc355f0l}
```

---

## Tools Used  

- Wireshark – Traffic analysis, TCP stream following, TLS decryption
- Protocol Hierarchy Analysis – Identifying unusual port activity
- NSS Key Log Format – Understanding TLS session key structure
