# Packet Capture Analysis: Hidden Data in DNS

**Challenge Type:** Forensics  
**Difficulty:** Easy  
**Tools:** tshark, Python, Wireshark

## Description

A PCAP file containing network traffic is provided. There are unusual DNS queries that appear to encode hidden data in subdomains.

## Solution

### Step 1: Examine the PCAP

```bash
tshark -r capture.pcap -Y "dns" -T fields -e dns.qry.name
```

Output shows repeated DNS queries to hex-encoded subdomains like:
```
68656c6c6f.example.com
776f726c64.example.com
```

### Step 2: Extract and Decode

```python
import pyshark

cap = pyshark.FileCapture("capture.pcap", display_filter="dns")
flag_parts = []
for pkt in cap:
    qname = pkt.dns.qry_name
    subdomain = qname.split(".")[0]
    try:
        decoded = bytes.fromhex(subdomain).decode("utf-8")
        flag_parts.append(decoded)
    except (ValueError, UnicodeDecodeError):
        pass

print("".join(flag_parts))
```

### Step 3: Reconstruct the Flag

The extracted hex strings decode to the flag.

## Key Takeaways

- Always inspect DNS traffic for data exfiltration attempts
- Use `tshark` for command-line packet analysis
- Hex-encoded data in subdomains is a common covert channel
