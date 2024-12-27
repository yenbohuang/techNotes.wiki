hping3: https://www.kali.org/tools/hping3/

# Network Scan

| Command | Note |
|--|--|
| `hping3 -A 10.10.1.22 -p 80 -c 5` | ACK scan (check open port) |
| `hping3 -8 0-100 -S 10.10.1.22 -V` | SYN scan (find port + service) |
| `hping3 -F -P -U 10.10.1.22 -p 80 -c 5` | FIN, PUSH, and URG scan (check open port) |
| `hping3 --scan 0-100 -S 10.10.1.22` | TCP stealth scan (find port + service) |
| `hping3 -1 10.10.1.22 -p 80 -c 5` | ICMP ping scan (check open port) |
| `hping3 -1 10.10.1.0/24 --rand-dest -I eth0` | Entire subnet scan for live host |
| `hping3 -2 10.10.1.22 -p 80 -c 5` | UDP scan |

# Create Custom UDP and TCP Packets to Evade the IDS/Firewall

| Command | Note |
|--|--|
| `hping3 10.10.1.11 --udp --rand-source --data 500` | Send UDP packets with random source mode and fixed packet body size. |
| `hping3 -S 10.10.1.11 -p 80 -c 5` | Send TCP SYN request. |
| `hping3 10.10.1.11 --flood` | Performs TCP flooding. |