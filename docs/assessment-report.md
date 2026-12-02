# NETWORK SECURITY ANALYSIS — PROJECT REPORT

**Project owner:** Joshua Nweke  
**Project type:** Personal cybersecurity project  
**Primary focus:** Network defence and packet analysis

## 1. Purpose
I undertook this project to build practical familiarity with basic network security controls and packet-level traffic inspection. I wanted to move beyond definitions and understand how common defensive settings and network protocols appear in a real capture.

## 2. Work completed
### 2.1 Security awareness
I reviewed common threats including viruses, worms, trojans and phishing to establish the threat context for the defensive activities.

### 2.2 Windows Defender Firewall
I enabled Windows Defender Firewall for the Domain, Private and Public profiles. This exercise reinforced the role of host-based firewall controls and the need to apply network rules deliberately.

### 2.3 Wireless security
I changed the router's default administrator password and reviewed WPA2 (AES)-PSK wireless security. This provided practical exposure to basic router hardening and the importance of avoiding default administrative credentials.

### 2.4 Wireshark traffic inspection
I captured network traffic and applied the following display filters:

| Filter | Analysis focus |
|---|---|
| `tcp` | TCP packets and communication details |
| `dns` | DNS queries and responses |
| `http` | HTTP traffic visible in the capture |
| `tls` | TLS protocol traffic |

I inspected packet details and practised narrowing a capture to relevant protocol traffic. Interpreting packets and distinguishing useful observations from routine background communication required the most attention.

## 3. Evidence
The `evidence/` directory contains screenshots associated with the firewall configuration and Wireshark exercises. Each image should be interpreted in the context of the activity described above.

## 4. Outcomes
Through this work, I developed stronger familiarity with:
- Windows firewall profiles and basic endpoint defence.
- Router credential hygiene and wireless security configuration.
- Capturing traffic and applying protocol-specific display filters.
- Reading packet details for TCP, DNS, HTTP and TLS.
- The importance of context when interpreting network activity.

## 5. Scope and limitations
This project documents personal hands-on learning. It is not a comprehensive network audit or penetration test. The available evidence does not establish that an intrusion occurred or that a malicious actor was identified. No detection-rate, performance or enterprise-wide security claims are made.

## 6. Conclusion
This project gave me a practical foundation in network hardening and packet analysis. My next step is to build on these skills with controlled PCAP investigations, traffic baselining and structured network-security triage.
