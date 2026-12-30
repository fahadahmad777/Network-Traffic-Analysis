# Network Traffic Analysis Using Wireshark and Zeek

## 1. Project Overview

This project focuses on practical network traffic analysis using Wireshark and Zeek in a controlled lab environment.

The objective is to understand normal network behaviour, investigate network protocols, analyse structured Zeek logs, and identify patterns associated with suspicious network activity through a simulated TCP SYN port scan.

## 2. Objectives

- Capture and analyse network traffic.
- Investigate DNS queries and responses.
- Analyse TCP and UDP connections.
- Examine TLS communication metadata.
- Investigate unusual network events using Zeek.
- Simulate and analyse a TCP SYN port scan.
- Document findings from a SOC analyst perspective.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Wireshark | Packet capture and protocol analysis |
| Zeek | Network monitoring and structured log analysis |
| Nmap | TCP SYN scan simulation |
| tcpdump | Packet capture |
| Docker | Running Zeek |
| Kali Linux | Analysis environment |

## 4. Project Structure

```text
Network-Traffic-Analysis/
├── captures/
│   └── port_scan.pcap
├── reports/
│   ├── dns-analysis.txt
│   ├── connection-analysis.txt
│   ├── tls-analysis.txt
│   ├── weird-log-analysis.txt
│   └── port-scan-analysis.txt
├── wireshark/
│   └── screenshots/
│       ├── port-22-open-wireshark.png
│       └── port-scan-wireshark.png
├── zeek/
│   └── port-scan-logs/
└── README.md
```

**Privacy Note:** The original baseline PCAP and baseline Zeek logs are retained locally and excluded from this public repository for privacy reasons.

## 5. Methodology

### A. Baseline Network Traffic Analysis

Captured regular network traffic and processed the PCAP using Zeek.

Investigations included:

- DNS queries and response codes.
- TCP and UDP connection patterns.
- TLS versions and server-name metadata.
- Unusual protocol events recorded in `weird.log`.

### B. TCP SYN Port Scan Simulation

Simulated a TCP SYN scan against the local loopback interface.

Command:

```bash
sudo nmap -sS -p 1-1000 127.0.0.1
```

Captured the generated traffic using tcpdump and analysed it in Wireshark.

### C. Zeek Log Investigation

Processed the captured PCAP files using Zeek and examined:

- `conn.log` – Connection activity.
- `dns.log` – DNS queries and responses.
- `ssl.log` – TLS-related metadata.
- `weird.log` – Unusual protocol events.

## 6. Key Findings

### DNS Analysis

- 30 DNS log records.
- 29 NOERROR responses.
- 1 NXDOMAIN response.
- DNS queries included A, AAAA and HTTPS record types.

### Connection Analysis

- 58 connection records.
- 32 TCP connections.
- 26 UDP connections.
- Destination port 443 was the most frequently observed.

### TLS Analysis

- 35 TLS log records.
- 34 TLS 1.3 records.
- 1 TLS 1.2 record.
- 19 records indicated established TLS connections.

### Unusual Event Analysis

- 3 unusual events recorded in `weird.log`.
- 1 QUIC-related event.
- 2 `bad_HTTP_request` events.

These events were investigated as possible protocol interpretation issues and were not treated as confirmed malicious activity.

### Port Scan Analysis

- 1,000 TCP connection records in Zeek.
- 999 connections recorded with `REJ`.
- 1 connection recorded with `RSTOS0`.
- Wireshark showed repeated SYN probes and a SYN-ACK response from TCP port 22.

## 7. Evidence and Screenshots

### TCP SYN Port Scan

![Port scan traffic in Wireshark](wireshark/screenshots/port-scan-wireshark.png)

### Open SSH Port Detection

![Port 22 open in Wireshark](wireshark/screenshots/port-22-open-wireshark.png)

## 8. Analysis Reports

Detailed investigation reports are available below:

- [DNS Analysis](reports/dns-analysis.txt)
- [Connection Analysis](reports/connection-analysis.txt)
- [TLS Analysis](reports/tls-analysis.txt)
- [Weird Log Analysis](reports/weird-log-analysis.txt)
- [Port Scan Analysis](reports/port-scan-analysis.txt)

## 9. Limitations

- Baseline traffic represents a limited sample of network activity.
- The port scan was performed against the local loopback interface.
- Encrypted TLS application data was not decrypted.
- Unusual protocol events do not necessarily indicate malicious activity.
- Zeek's port scan connection record did not capture the SYN-ACK observed in Wireshark; therefore, port 22 was confirmed using Wireshark evidence.

## 10. Skills Demonstrated

- Network traffic analysis using Wireshark.
- Packet inspection and TCP handshake analysis.
- DNS query and response investigation.
- TLS metadata analysis.
- Zeek structured log analysis.
- TCP SYN port scan investigation.
- Basic network security investigation and reporting.

## 11. Conclusion

This project provided hands-on experience in network traffic capture, packet-level investigation, protocol analysis, and structured log analysis using Wireshark and Zeek.

It demonstrates practical skills relevant to entry-level Security Operations Center (SOC) activities, including identifying unusual traffic patterns and documenting network investigation findings.

## 12. Disclaimer

All scanning activity was performed against the local loopback interface in a controlled lab environment for educational purposes.

## 13. Author

GitHub: [@fahadahmad777](https://github.com/fahadahmad777)

Project: Network Traffic Analysis using Wireshark and Zeek
