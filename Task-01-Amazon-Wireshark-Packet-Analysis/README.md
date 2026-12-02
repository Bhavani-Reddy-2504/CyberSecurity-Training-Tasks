# Task 01 – Amazon Website Packet Analysis Using Wireshark

## Objective
To capture and analyze network packets generated while accessing Amazon.com using Wireshark.

## Website
https://www.amazon.com

## Tools Used
- Wireshark
- Google Chrome
- Windows 11

## Protocols Analyzed
1. DNS – Domain Name System
2. TCP – Transmission Control Protocol
3. TLS – Transport Layer Security

## Display Filters Used
```text
dns
tcp
tls
```

## Key Observations
- DNS queries and responses related to amazon.com were observed.
- Local IP address: 192.168.1.120
- DNS resolver address: 192.168.1.1
- TCP traffic involving port 443 was observed.
- TLS 1.3 Application Data and Server Hello messages were captured.

## Evidence
The practical evidence is included in the PDF report.

1. Wireshark Live Packet Capture
2. DNS Packet Analysis
3. TCP Traffic Analysis
4. TLS Analysis

## Result
Successfully captured and analyzed network traffic using Wireshark while accessing Amazon.com.

## Conclusion
This practical helped me understand DNS resolution, TCP communication and TLS-encrypted website traffic.

## Disclaimer
Performed for educational purposes using authorized network traffic.
