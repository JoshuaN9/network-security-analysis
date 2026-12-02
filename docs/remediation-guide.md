# NETWORK DEFENCE — HARDENING NOTES
This guide records defensive practices relevant to the controls explored in my project.

## Windows Defender Firewall
- Keep the firewall enabled for the network profiles in use.
- Review inbound and outbound rules periodically.
- Remove rules that are no longer needed.
- Allow only trusted applications and required services.
- Avoid opening ports broadly when a narrower rule is sufficient.

## Router and wireless security
- Replace default router administrator credentials.
- Use a unique, strong administrative password.
- Use WPA2-AES or a stronger supported wireless security mode.
- Set a strong Wi-Fi passphrase.
- Keep router firmware updated using the vendor's official process.
- Disable remote administration if it is not required.
- Review connected devices and remove unknown devices after verification.

## Packet capture and analysis
- Capture traffic only on networks and devices you own or are authorised to monitor.
- Use focused filters such as `tcp`, `dns`, `http` and `tls`.
- Correlate packet observations with timestamps, endpoints and expected activity.
- Do not label traffic malicious based on a protocol name or isolated packet alone.
- Treat PCAP files as sensitive because they may contain identifiers or unencrypted content.
- Redact sensitive details before publishing screenshots or captures.

## Further practice
For continued learning, use controlled lab traffic and trusted sample PCAPs. Record the question being investigated, the filter applied, the observation and the reasoning behind any conclusion.
