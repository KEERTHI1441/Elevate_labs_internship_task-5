# Task 5 – Capture and Analyze Network Traffic Using Wireshark

## Objective
Capture live network packets, identify basic protocols, and analyze their role in communication.

## Tools
- Kali Linux
- Wireshark

## Steps Performed
1. Opened Wireshark from terminal:
   ```bash
   wireshark &
````

2. Selected active network interface (`wlan0`) and started capture.
3. In a terminal, generated traffic:

   ```bash
   ping -c 4 google.com
   ```
4. Stopped the capture after \~1 minute.
5. Applied protocol filters:

   * `icmp`
   * `dns`
   * `arp`
6. Identified protocols and analyzed sample packets.
7. Saved sanitized capture file as `network_task5_safe.pcap`.

## Protocols Observed

* **ICMP** – Ping requests and replies.
* **DNS** – Resolving `google.com` to IP address.
* **ARP** – Resolving IP to MAC address in LAN.

## Outcome

Successfully captured and analyzed basic protocols from a ping test.

## Files in this Repository

* `network_task5_safe.pcap` – Sanitized capture file.
* `report.txt` – Short analysis report.

---
