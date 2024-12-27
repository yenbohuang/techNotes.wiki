# EC-Council Websites

| URL | Note |
|--|--|
| https://aspen.eccouncil.org/ | Main portal for certificates, renewal, etc. |
| https://codered.eccouncil.org | Online learning |
| https://cert.eccouncil.org/ece-policy.html | ECE Policy |
| https://bookshelf.vitalsource.com | Training manual |
| https://eccouncil.learnondemand.net/User/Register?OrganizationId=1133 | iLab |
| https://www.eccexam.com/ | Exam center |

# Useful Websites

## General
| URL | Note |
|--|--|
| http://www.certifiedhacker.com | Target website for hacking practice. |
| https://osintframework.com/ | Lists various OSINT tools arranged by category |
| https://www.exploit-db.com/ | CVE compliant archive of public exploits and corresponding vulnerable software. |
| https://www.exploit-db.com/google-hacking-database | Google hacking samples. |
| https://www.cve.org/ | Identify, define, and catalog publicly disclosed cybersecurity vulnerabilities. |

## Information Gathering

| URL | Note |
|--|--|
| https://www.netcraft.com | Extract the company’s domains and sub-domains. |
| https://search.censys.io/?q= | Gather target OS information through passive footprinting. |
| https://centralops.net | Investigate domains and IP addresses, DNS records, traceroute, nslookup, whois searches, etc. |
| http://whois.domaintools.com | Whois lookup |
| http://www.kloth.net/services/nslookup.php | Gather DNS Information |
| https://www.shodan.io/ | Search IoT devices. |
| https://mattw.io/youtube-metadata/ | Collects singular details of a video, its uploader, playlist and its creator or channel. |

# Information Gathering

## Linux

| Command | Note |
|--|--|
| `theHarvester -d microsoft.com -l 200 -b baidu` | [theHarvester](https://www.kali.org/tools/theharvester/): Gathers names, emails, IPs, subdomains, and URLs by using multiple public resources. |
| `python3 photon.py -u http://www.certifiedhacker.com -l 3 -t 200 --wayback` | [photon.py](https://www.kali.org/tools/photon/): A fast and flexible crawler designed for open source intelligence (OSINT).|
| `python3 grecon.py` | [grecon.py](https://github.com/TebbaaX/GRecon): Automates the process of Google Based Recon AKA Google Dorking. |
| `cewl -w wordlist.txt -d 2 -m 5 https://www.certifiedhacker.com` | [cewl](https://www.kali.org/tools/cewl/): Collect word list for password crackers. |
| `./dnsrecon.py -r 162.241.216.0-162.241.216.255` | [dnsrecon.py](https://github.com/darkoperator/dnsrecon): Reverse DNS operation is performed to obtain the domain name of a given IP address. |
| `traceroute www.certifiedhacker.com` | Network tracerouting. |
| `domainfy -n www.certifiedhacker.com -t all` | [osrframework](https://www.kali.org/tools/osrframework/): Use domainfy to check with the existing domains using words and nicknames. |
| `python3 billcipher.py` | [BillCipher](https://github.com/bahatiphill/BillCipher): Gather information such as DNS Lookup, Whois lookup, GeoIP Lookup, Subnet Lookup, Port Scanner, Page Links, Zone Transfer, HTTP Header, etc. |

## Windows

| Command | Note |
|--|--|
| `tracert -h 5 www.certifiedhacker.com` | Network tracerouting. |

Querying the DNS to obtain a domain name or IP address mapping or for any other specific DNS record.
```
nslookup

> set type=a
> www.certifiedhacker.com

> set type=cname
> certifiedhacker.com

> set type=a
> ns1.bluehost.com
```

# Network Scanning

## Linux

| Command | Note |
|--|--|
| `unicornscan 10.10.1.22 -Iv` | unicornscan: Perform OS discovery on the target system. |

sx scan command.
```
# Create ARP cache
sx arp 10.10.1.0/24 --json | tee arp.cache

# List all open ports
cat arp.cache | sx tcp -p 1-65535 10.10.1.11

# UDP scan (do not return any code -> port is open)
cat arp.cache | sx udp --json -p 53 10.10.1.11
```

# Enumeration

## Windows

OS commands:
| Command | Note |
|--|--|
| `nbtstat -a 10.10.1.11` | Displaying the NetBIOS name table of a remote computer. |
| `nbtstat -c` | Displaying the contents of the NetBIOS name cache, the table of NetBIOS names, and their resolved IP addresses. |
| `net use` | Connection status, shared folder/drive and network information. |

## Linux

| Command | Note |
|--|--|
| `snmp-check 10.10.1.22` | snmp-check: Listing sensitive information such as System information and User accounts. |

# Tools with a lot of features and deserved a standalone page

| Name | Child Page |
|--|--|
| hping3 | [[CEH_hping3]] |
| recon-ng | [[CEH_recon-ng]] |
| nmap | [[CEH_nmap]] |
| Metasploit | [[CEH_Metasploit]] |

# hping3

## Network Scan

| Command | Note |
|--|--|
| `hping3 -A 10.10.1.22 -p 80 -c 5` | ACK scan (check open port) |
| `hping3 -8 0-100 -S 10.10.1.22 -V` | SYN scan (find port + service) |
| `hping3 -F -P -U 10.10.1.22 -p 80 -c 5` | FIN, PUSH, and URG scan (check open port) |
| `hping3 --scan 0-100 -S 10.10.1.22` | TCP stealth scan (find port + service) |
| `hping3 -1 10.10.1.22 -p 80 -c 5` | ICMP ping scan (check open port) |
| `hping3 -1 10.10.1.0/24 --rand-dest -I eth0` | Entire subnet scan for live host |
| `hping3 -2 10.10.1.22 -p 80 -c 5` | UDP scan |

## Create Custom UDP and TCP Packets to Evade the IDS/Firewall

| Command | Note |
|--|--|
| `hping3 10.10.1.11 --udp --rand-source --data 500` | Send UDP packets with random source mode and fixed packet body size. |
| `hping3 -S 10.10.1.11 -p 80 -c 5` | Send TCP SYN request. |
| `hping3 10.10.1.11 --flood` | Performs TCP flooding. |

# recon-ng

[recon-ng](https://www.kali.org/tools/recon-ng/): Footprinting a Target using Recon-ng.
- Ignore all errors when running the following commands.

## Initialize `recon-ng`

```
recon-ng
marketplace install all
```

## General Commands

| Command | Note |
|--|--|
| `modules search` | Displays all the modules available in recon-ng. |
| `workspaces` | Displays the commands related to the workspaces. |
| `workspaces create CEH` | Create workspace. |
| `workspaces list` | Displays a list of workspaces. |
| `workspaces load CEH` | Use existing workspace. |
| `db insert domains` | Add target domain to DB. |
| `show domains` | Show added domains in DB. |
| `show hosts` | Displays all the hosts that are harvested. |
| `back` | Exit workspace and go back to the attributes terminal. |
| `info command` | View the options required to run this module. |

## Run Modules

Harvest the hosts by brute force.
```
modules load brute
modules load recon/domains-hosts/brute_hosts
run
```

Resolve hosts using the Bing module:
```
modules load recon/domains-hosts/bing_domain_web
run
```

Perform a reverse lookup for each IP address
```
modules load reverse_resolve
modules load recon/hosts-hosts/reverse_resolve
run
```

Prepare a report containing all the hosts:
```
modules load reporting
modules load reporting/html
options set FILENAME /home/attacker/Desktop/results.html
options set CREATOR [your name]
options set CUSTOMER Certifiedhacker Networks
run
```

Uses the ARIN Whois RWS to harvest POC data from Whois queries for the given domain.
```
modules load recon/domains-contacts/whois_pocs
options set SOURCE facebook.com
run
```

To extract a list of subdomains and IP addresses associated with the target URL:
```
modules load recon/domains-hosts/hackertarget
options set SOURCE certifiedhacker.com
run
```

# nmap

## Check if the server is alive?

| Command | Note |
|--|--|
| `nmap -sn -PR 10.10.1.22` | ARP ping scan |
| `nmap -sn -PU 10.10.1.22` | UDP ping scan |
| `nmap -sn -PE 10.10.1.*` | ICMP ECHO ping scan |
| `nmap -sn -PP 10.10.1.22` | ICMP timestamp ping |
| `nmap -sn -PM 10.10.1.22` | ICMP Address Mask Ping Scan |
| `nmap -sn -PS 10.10.1.22` | TCP SYN Ping Scan |
| `nmap -sn -PA 10.10.1.22` | TCP ACK Ping Scan |
| `nmap -sn -PO 10.10.1.22` | IP Protocol Ping Scan |

## Discover open ports/services

| Command | Note |
|--|--|
| `nmap -sV 10.10.1.22` | Find open ports and the version of services. |
| `nmap -sT -v 10.10.1.22` | TCP connect/full open scan |
| `nmap -sS -v 10.10.1.22` | Stealth scan/TCP half-open scan |
| `nmap -sX -v 10.10.1.22` | Xmas scan (have open/filtered ports -> firewall is on) |
| `nmap -sM -v 10.10.1.22` | TCP Maimon scan (have open/filtered ports -> firewall is on) |
| `nmap -sA -v 10.10.1.22` | ACK flag probe scan (have filtered ports -> stateful firewall is on) |
| `nmap -sU -v 10.10.1.22` | UDP scan (no response -> port is open) |
| `nmap -sN -T4 -A -v 10.10.1.9` | Null scan |
| `nmap -sI -v 10.10.1.22` | IDLE/IPID Header Scan |
| `nmap -sY -v 10.10.1.22` | SCTP INIT Scan (INIT+ACK -> port is open) |
| `nmap -sZ -v 10.10.1.22` | SCTP COOKIE ECHO Scan (no response -> port is open) |

## OS Discovery

| Command | Note |
|--|--|
| `nmap -O 10.10.1.22` | OS discovery |
| `nmap --script smb-os-discovery.nse 10.10.1.22` | Determine the OS, computer name, domain, workgroup, and current time over the SMB protocol. |

## Scanning Behind IDS/Firewall

| Command | Note |
|--|--|
| `nmap -f 10.10.1.22` | Split the IP packet into tiny fragment packets. |
| `nmap -g 80 10.10.1.11` | Source port manipulation. |
| `nmap -mtu 8 10.10.1.11` | Specifies the number of MTU. |
| `nmap -D RND:10 10.10.1.11` | Decoy scan. |
| `nmap -sT -Pn --spoof-mac 0 10.10.1.11` | MAC address spoofing. |

## Enumeration

| Command | Note |
|--|--|
| `nmap -sV -v --script nbstat.nse 10.10.1.22` | Detects the service versions by NetBIOS enumeration. |
| `nmap -sU -p 137 --script nbstat.nse 10.10.1.22` | NetBIOS enumeration by UDP scan. |


## You should not use them against target networks without permission!

| Command | Note |
|--|--|
| `nmap -A 10.10.1.*` | Aggressive scan. |

# Metasploit

## Common Steps for Initialize Metasploit
```
service postgresql start
msfconsole
db_status
exit

# Init DB
msfdb init
service postgresql restart
msfconsole
db_status

# Save scan result to "Test" and import to DB
nmap -Pn -sS -A -oX Test 10.10.1.0/24
db_import Test
```

## General commands

| Command | Note |
|--|--|
| `hosts` | List imported hosts from `nmap` report. |
| `services` | List imported services on detected hosts from `nmap` report. |
| `search portscan` | Search modules. |
| `back` | Revert to msf commandline. |
| `hosts -R` | Automatically set RHOSTS with the discovered hosts present in our database (imported from `nmap` report). |

## Run Modules

SYN scan:
```
use auxiliary/scanner/portscan/syn
set INTERFACE eth0
set PORTS 80
set RHOSTS 10.10.1.5-23
set THREADS 50
run
```

TCP scan for open ports:
```
use auxiliary/scanner/portscan/tcp
set RHOSTS 10.10.1.22
run
```

Check "Windows version" and "Samba versions on Linux"
```
use auxiliary/scanner/smb/smb_version
set RHOSTS 10.10.1.5-23
set THREADS 11
run
```

# Useful Applications

## General

| OS | URL | Note |
|--|--|--|
| Linux | [Parrot Security](https://parrotsec.org/) | OS for hackers. |
| Linux | [Kali Linux](https://www.kali.org/) | OS for hackers. |
| Multi-Platform | [WireShark](https://www.wireshark.org/) | Network protocol analyzer. |
| Multi-Platform | [ZAP](https://www.zaproxy.org/) | Web App scanner. |
| Multi-Platform | [Burp Suite](https://portswigger.net/burp) | Web application security testing software. |
| Multi-Platform | [zenmap](https://nmap.org/zenmap/) | Official Nmap Security Scanner GUI. |

## Information Gathering

| OS | URL | Note |
|--|--|--|
| Multi-Platform | [Angry IP Scanner](https://angryip.org/) | Fast and friendly network scanner. |
| Multi-Platform | [HTTracker Website Copier](https://www.httrack.com/) | Easy-to-use offline browser utility. |
| Windows | [FOCA (Fingerprinting Organizations with Collected Archives)](https://github.com/ElevenPaths/FOCA) | Find metadata and hidden information in the documents it scans. | 

## Enumeration

| OS | URL | Note |
|--|--|--|
| Multi-Platform | [SoftPerfect Network Scanner](https://www.softperfect.com/products/networkscanner/) | Ping computers, scan ports, discover shared folders, and retrieve practically any information about network devices via WMI, SNMP, HTTP, SSH, and PowerShell. |