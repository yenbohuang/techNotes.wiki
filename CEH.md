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
| https://cwe.mitre.org/ | Community-developed list of common software and hardware weaknesses. |
| https://nvd.nist.gov/ | Security checklist references, security-related software flaws, product names, and impact metrics. |
| https://nvd.nist.gov/vuln-metrics/cvss/v3-calculator | CVSS Calculator |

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

## System Hacking

| URL | Note |
|--|--|
| https://georgeom.net/StegOnline/upload | An image steganography tool that hides data inside images. |

## Malware Threats

| URL | Note |
|--|--|
| https://www.virustotal.com | Analyse suspicious files, domains, IPs and URLs to detect malware and other breaches, automatically share them with the security community. |
| https://www.hybrid-analysis.com | Free malware analysis service for the community that detects and analyzes unknown threats using a unique Hybrid Analysis technology. |

# Using iLab

## Parrot Security VM

- We need to start Apache httpd for sharing/downloading/running malicious files on Windows:

```bash
sudo su
mkdir /var/www/html/share
chmod -R 755 /var/www/html/share
chown -R www-data:www-data /var/www/html/share
cp <malicious files> /var/www/html/share
service apache2 start
```

- We need to connect Windows 11 shared folder for malicious tools provided by CEH training package:
  - Top menu bar -> `Places` -> `Desktop` -> `Network`.
  - Press `Ctrl+L`.
  - `Location` bar -> `smb://10.10.1.11` (the IP address for Windows 11 VM).
  - Enter Windows username/password.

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
| `unicornscan 10.10.1.22 -Iv` | [unicornscan](https://www.kali.org/tools/unicornscan/): Perform OS discovery on the target system. |

[sx](https://github.com/v-byte-cpu/sx) scan command.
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

| Command | Note |
|--|--|
| `nbtstat -a 10.10.1.11` | Displaying the NetBIOS name table of a remote computer. |
| `nbtstat -c` | Displaying the contents of the NetBIOS name cache, the table of NetBIOS names, and their resolved IP addresses. |
| `net use` | Connection status, shared folder/drive and network information. |

DNS zone transfer:
```
nslookup
>> set querytype=soa
>> certifiedhacker.com
>> ls -d ns1.bluehost.com
```

## Linux

| Command | Note |
|--|--|
| `snmp-check 10.10.1.22` | [snmp-check](https://www.kali.org/tools/snmpcheck/): Listing sensitive information such as System information and User accounts. |
| `snmpwalk -v2c -c public 10.10.1.22` | [snmpwalk](http://www.net-snmp.org/docs/man/snmpwalk.html): Display SNMP information (OIDs, server information, user credentials, etc.) |
| `ldapsearch -h 10.10.1.22 -x -s base namingcontexts` | LDAP naming contexts. |
| `ldapsearch -h 10.10.1.22 -x -b "DC=CEH,DC=com"` | More information about LDAP primary domain. |
| `ldapsearch -x -h 10.10.1.22 -b "DC=CEH,DC=com" "objectclass=*"` | All LDAP objects. |
| `echo "10.10.1.19" >> Target.txt; ./superenum` | [SuperEnum](https://github.com/p4pentest/SuperEnum): Enumerate NFS (taking roughly 15 - 20 minutes). Enter IP List filename with path -> Target.txt |
| `python3 rpc-scan.py 10.10.1.19 --rpc` | [RPCScan](https://github.com/hegusung/RPCScan): Enumerate NFS. |
| `./dnsrecon.py -d www.certifiedhacker.com` | [DNSRecon](https://github.com/darkoperator/dnsrecon): Enumerate DNS records. |

[enum4linux](https://www.kali.org/tools/enum4linux/) scan command.

| Command | Note |
|--|--|
| `enum4linux -u <user> -p <password> -n 10.10.1.22` | NetBIOS information. |
| `enum4linux -u <user> -p <password> -U 10.10.1.22` | User list. |
| `enum4linux -u <user> -p <password> -o 10.10.1.22` | OS information. |
| `enum4linux -u <user> -p <password> -P 10.10.1.22` | Password policy information. |
| `enum4linux -u <user> -p <password> -G 10.10.1.22` | Group and member list. |
| `enum4linux -u <user> -p <password> -S 10.10.1.22` | Share policy information. |

Enumerate LDAP by Python [ldap3](https://pypi.org/project/ldap3/):
```python
python3
>>> import ldap3
>>> server=ldap3.Server('10.10.1.22', get_info=ldap3.ALL,port=389)
>>> connection=ldap3.Connection(server)
>>> connection.bind()
>>> server.info
>>> connection.search(search_base='DC=CEH,DC=com', search_filter='(&(objectclass=*))', search_scope='SUBTREE', attributes='*')
>>> connection.entries
>>> connection.search(search_base='DC=CEH,DC=com', search_filter='(&(objectclass=person))', search_scope='SUBTREE', attributes='userpassword')
>>> connection.entries
>>> exit()
```

DNS zone transfer:
```
dig ns www.certifiedhacker.com
dig @ns1.bluehost.com www.certifiedhacker.com axfr
```

# Vulnerability Analysis

## Linux

[nikto](https://github.com/sullo/nikto): web server scanner
```
nikto -h https://www.certifiedhacker.com -Tuning x
nikto -h https://www.certifiedhacker.com -Cgidirs all
nikto -h https://www.certifiedhacker.com -o Nikto_Scan_Results -F txt
```

# System Hacking

## Linux

| Command | Note |
|--|--|
| `nc -nvlp 4444` | Listen on port 4444. |
| `tcpdump -nvvx port 8888 -i lo` | Do tcpdump on port 8888. |

- https://www.kali.org/tools/responder/
- https://github.com/openwall/john

```
# start responder
sudo responder -I eth0

# Wait for Windows user to connect by shared folder.
# Copy hash value into "hash.txt"
# Run John the Ripper and crack password.

john hash.txt
```

### Covert Channels using Covert_TCP

General step: compile `covert_tcp`
```
# Connect to Windows 11 by "smb://10.10.1.11"
# Download from "CEH-Tools\CEHv12 Module 06 System Hacking\Covering Tracks Tools\Covert_TCP\covert_tcp.c"
cc -o covert_tcp covert_tcp.c
```

In Ubuntu
- Messages will not be monitored by `tcpdump`, but it is visible in Wiredshark.
```bash
# Run as "ubuntu"
mkdir ~/Desktop/Receive
cd ~/Desktop/Receive

# Compile "covert_tcp" and run the following commands.
sudo su
./covert_tcp -dest 10.10.1.9 -source 10.10.1.13 -source_port 9999 -dest_port 8888 -server -file /home/ubuntu/Desktop/Receive/receive.txt
```

In Parrot Security
```bash
# Run as "attacker".
mkdir ~/Desktop/Send
cd ~/Desktop/Send
echo "Secret Message" > message.txt

# Compile "covert_tcp" and run the following commands.
sudo su
./covert_tcp -dest 10.10.1.9 -source 10.10.1.13 -source_port 8888 -dest_port 9999 -file /home/attacker/Desktop/Send/message.txt
```

### Clear Linux Machine Logs using the BASH Shell

| Command | Description |
|--|--|
| `export HISTSIZE=0` | Disable bash history. |
| `history -c` | Clear the stored history |
| `history -w` | Delete the history of the "current shell". |
| `shred ~/.bash_history` | Shred the history file, making its content unreadable. |

Clear logs in one line:
```bash
shred ~/.bash_history && cat /dev/null > ~/.bash_history && history -c && exit
```

## Windows

### Hide Files using NTFS Streams
```
# Hide "calc.exe" in "readme.txt"
type c:\magic\calc.exe > c:\magic\readme.txt:calc.exe
del c:\magic\calc.exe

# Create a symbolic link to "calc.exe"
mklink backdoor.exe readme.txt:calc.exe
backdoor.exe
```

### Hide Data using White Space Steganography
- https://darkside.com.au/snow/
- ` E:\CEH-Tools\CEHv12 Module 06 System Hacking\Steganography Tools\Whitespace Steganography Tools\Snow`

```
snow -C -m "My swiss bank account number is 45656684512263" -p "magic" readme.txt readme2.txt
snow -C -p "magic" readme2.txt
```

### Clear Logs to Hide the Evidence of Compromise

View, Enable, and Clear Audit Policies using Auditpol (Run as Administrator)

| Command | Description |
|--|--|
| `auditpol /get /category:*` | View all the audit policies. |
| `auditpol /set /category:"system","account logon" /success:enable /failure:enable` | Enable the audit policies. |
| `auditpol /clear /y` | Clear the audit policies. |

Wipe out the logs of the target system (Run as administrator):
```
E:\CEH-Tools\CEHv12 Module 06 System Hacking\Covering Tracks Tools\Clear_Event_Viewer_Logs.bat\Clear_Event_Viewer_Logs.bat
```

Using `wevtutil`:

| Command | Description |
|--|--|
| `wevtutil el` | Lists event log names. |
| `wevtutil cl [log_name]` | Clear a specific event log (e.g., `system`, `application`, and `security`). |

Securely delete data by overwriting it to prevent recovery. 
```bat
cipher /w:[Drive or Folder or File Location]
```

### Hiding Artifacts

Hide/unhide file or folder:
```bat
attrib +h +s +r <folder or file>
attrib -s -h -r <folder or file>
```

Hide user accounts:
```bat
net user <username> /add
net user <username> /active:yes
net user <username> /active:no
```

# Tools with a lot of features and deserved a standalone page

| Name | Child Page |
|--|--|
| hping3 | [[CEH_hping3]] |
| recon-ng | [[CEH_recon_ng]] |
| nmap | [[CEH_nmap]] |
| Metasploit | [[CEH_Metasploit]] |

# Useful Applications

## General

| OS | URL | Note |
|--|--|--|
| Linux | [Parrot Security](https://parrotsec.org/) | OS for hackers. |
| Linux | [Kali Linux](https://www.kali.org/) | OS for hackers. |
| Multi-Platform | [WireShark](https://www.wireshark.org/) | Network protocol analyzer. |
| Multi-Platform | [ZAP](https://www.zaproxy.org/) | Web App scanner. |
| Multi-Platform | [Burp Suite](https://portswigger.net/burp) | Web application security testing software. |

## Information Gathering

| OS | URL | Shared Drive | Note |
|--|--|--|--|
| Multi-Platform | [Angry IP Scanner](https://angryip.org/) | `Z:\CEHv12 Module 03 Scanning Networks\Ping Sweep Tools\Angry IP Scanner` | Fast and friendly network scanner. |
| Multi-Platform | [HTTracker Website Copier](https://www.httrack.com/) | `Z:\CEHv12 Module 02 Footprinting and Reconnaissance\Website Mirroring Tools\HTTrack Web Site Copier` | Easy-to-use offline browser utility. |
| Windows | [FOCA (Fingerprinting Organizations with Collected Archives)](https://github.com/ElevenPaths/FOCA) | `Z:\CEHv12 Module 02 Footprinting and Reconnaissance\Footprinting Tools\FOCA` | Find metadata and hidden information in the documents it scans. | 

## Enumeration

| OS | URL | Shared Drive | Note |
|--|--|--|--|
| Multi-Platform | [SoftPerfect Network Scanner](https://www.softperfect.com/products/networkscanner/) | `Z:\CEHv12 Module 04 Enumeration\SNMP Enumeration Tools\SoftPerfect Network Scanner` | Ping computers, scan ports, discover shared folders, and retrieve practically any information about network devices via WMI, SNMP, HTTP, SSH, and PowerShell. |
| Windows | [ADExplorer](https://learn.microsoft.com/zh-tw/sysinternals/downloads/adexplorer) | `Z:\CEHv12 Module 04 Enumeration\LDAP Enumeration Tools\Active Directory Explorer` | Advanced Active Directory (AD) viewer and editor. |

## Vulnerability Analysis

| OS | URL | Note |
|--|--|--|
| Linux | [Greenbone OpenVAS](https://www.openvas.org/) | Full-featured vulnerability scanner. |

## System Hacking

| OS | URL | Shared Drive | Note |
|--|--|--|--|
| Windows | [l0phtcrack](https://gitlab.com/l0phtcrack/l0phtcrack) | `Z:\CEHv12 Module 06 System Hacking\Password Cracking Tools\L0phtCrack` | Audit passwords and recover applications. |
| Windows | [Power Spy](https://www.ematrixsoft.com/power-spy-software.php) | `Z:\CEHv12 Module 06 System Hacking\Spyware\General Spyware\Power Spy` |Secretly log all users on a PC while they are unaware. |
| Windows | [Spytech SpyAgent](https://www.spytech-web.com/spyagent.shtml) | `Z:\CEHv12 Module 06 System Hacking\Spyware\General Spyware\Spytech SpyAgent` | Monitor everything users do on a computer in complete stealth mode. |
| Windows | [OpenStego](https://www.openstego.com/) | ` E:\CEH-Tools\CEHv12 Module 06 System Hacking\Steganography Tools\Image Steganography Tools\OpenStego` | Image Steganography: hide information in image. |
| Windows | [CCleaner](https://www.ccleaner.com/) | `E:\CEH-Tools\CEHv12 Module 06 System Hacking\Covering Tracks Tools\CCleaner` | System optimization, privacy, and cleaning tool. |
| Linux | [armitage](https://www.kali.org/tools/armitage/) | | Metasploit GUI tool. |

## Malware Threats

### For bad guys

| OS | URL | Shared Drive | Note |
|--|--|--|--|
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Trojans Types\Remote Access Trojans (RAT)\njRAT` | Gain Control over a Victim Machine using the njRAT RAT Trojan. |
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Crypters\SwayzCryptor` | Hide a Trojan using SwayzCryptor and Make it Undetectable to Various Anti-Virus Programs. |
| Windows || `Z:\CEHv12 Module 07 Malware Threats\Trojans Types\Remote Access Trojans (RAT)\Theef` | Create a Trojan Server using Theef RAT Trojan. |
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Virus Maker\JPS Virus Maker` | Create a Virus using the JPS Virus Maker Tool and Infect the Target System. |

### For good guys

| OS | URL | Shared Drive | Note |
|--|--|--|--|
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Static Malware Analysis Tools\String Searching Tools\BinText` | Extract embedded strings from executable files. |
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Static Malware Analysis Tools\Packaging and Obfuscation Tools\PEid` | Identify signatures associated with over 600 different packers and compilers. |
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Static Malware Analysis Tools\PE Extraction Tools\PE Explorer` | Open, view, and edit a variety of different 32-bit Windows executable file types. |
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Static Malware Analysis Tools\File Dependency Checking Tools\Dependency Walker` | Identify the file dependencies of an executable file. |
| Windows | [IDA](https://hex-rays.com) | Preinstalled on Windows 11. | Decompiler. |
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Static Malware Analysis Tools\Disassembling and Debugging Tools\OllyDbg` | OllyDbg is a debugger that emphasizes binary code analysis. |
| Windows || `Z:\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Dynamic Malware Analysis Tools\Port Monitoring Tools\TCPView` | Shows the detailed listings of all the TCP and UDP endpoints on the system. |
| Windows || `Z:\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Dynamic Malware Analysis Tools\Port Monitoring Tools\CurrPorts` | Displays a list of all the currently open TCP/IP and UDP ports on a local computer. |
| Windows || `Z:\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Dynamic Malware Analysis Tools\Process Monitoring Tools\ProcessMonitor` | Process monitor from sysinternal.|
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Dynamic Malware Analysis Tools\Registry Monitoring Tools\Reg Organizer` | Edit keys and parameters, as well as to delete the content of `.reg` files. |
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Dynamic Malware Analysis Tools\Windows Services Monitoring Tools\Windows Service Manager (SrvMan)\x64` | Detect changes in services and scan for suspicious Windows services. |
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Dynamic Malware Analysis Tools\Windows Startup Programs Monitoring Tools\Autoruns for Windows` | Auto-start the location of any startup monitor, display which programs are configured to run during system bootup or login, and show the entries in the order Windows processes them. |
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Dynamic Malware Analysis Tools\Windows Startup Programs Monitoring Tools\WinPatrol` | Provides the user with 14 different tabs to help in monitoring the system and its files. |
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Dynamic Malware Analysis Tools\Installation Monitoring Tools\Mirekusoft Install Monitor` | Automatically monitors what gets placed on your system and allows you to uninstall it completely. |
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Dynamic Malware Analysis Tools\Files and Folder Monitoring Tools\PA File Sight` | Detect any malware installed and any system file modifications. It detects ransomware attacks coming from a network and stops them. |
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Dynamic Malware Analysis Tools\Device Drivers Monitoring Tools\DriverView` | The DriverView utility displays a list of all device drivers currently loaded on the system. |
| Windows || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Dynamic Malware Analysis Tools\Device Drivers Monitoring Tools\Driver Reviver` | Driver Reviver provides an effective way of scanning your PC to identify out of date drivers. |
| Windows || `Z:\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Dynamic Malware Analysis Tools\DNS Monitoring Tools\DNSQuerySniffer` | DNSQuerySniffer is a network sniffer utility that shows the DNS queries sent on your system. |
| Windows/Linux || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Static Malware Analysis Tools\Packaging and Obfuscation Tools\DIE` | Detects a file’s compiler, linker, packer, etc. using a signature-based detection method. |
| Windows/Linux || `E:\CEH-Tools\CEHv12 Module 07 Malware Threats\Malware Analysis Tools\Static Malware Analysis Tools\Disassembling and Debugging Tools\Ghidra` | Software reverse engineering (SRE) framework that includes a suite of full-featured, high-end software analysis tools that enable users to analyze compiled code on a variety of platforms including Windows, MacOS, and Linux. |
