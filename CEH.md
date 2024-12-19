# EC-Council Websites

| URL | Note |
|--|--|
| https://aspen.eccouncil.org/ | Main portal for certificates, renewal, etc. |
| https://codered.eccouncil.org | Online learning |
| https://cert.eccouncil.org/ece-policy.html | ECE Policy |
| https://bookshelf.vitalsource.com | Training manual |
| https://eccouncil.learnondemand.net/User/Register?OrganizationId=1133 | iLab |
| https://www.eccexam.com/ | Exam center |
| http://www.certifiedhacker.com | Target website for hacking practice. |

# Useful Websites

| URL | Note |
|--|--|
| https://www.netcraft.com | Extract the company’s domains and sub-domains. |
| https://search.censys.io/?q= | Gather target OS information through passive footprinting. |
| https://centralops.net | Investigate domains and IP addresses, DNS records, traceroute, nslookup, whois searches, etc. |
| https://www.shodan.io/ | Search IoT devices. |
| https://mattw.io/youtube-metadata/ | Collects singular details of a video, its uploader, playlist and its creator or channel. |

# Information Gathering on Websites

Gathers names, emails, IPs, subdomains, and URLs by using multiple public resources. https://www.kali.org/tools/theharvester/
```
theHarvester -d microsoft.com -l 200 -b baidu
```

A fast and flexible crawler designed for open source intelligence (OSINT). https://www.kali.org/tools/photon/
```
python3 photon.py -u http://www.certifiedhacker.com
python3 photon.py -u http://www.certifiedhacker.com -l 3 -t 200 --wayback
```

Automates the process of Google Based Recon AKA Google Dorking. https://github.com/TebbaaX/GRecon
```
python3 grecon.py
```

Collect word list for password crackers. https://www.kali.org/tools/cewl/
```
cewl -d 2 -m 5 https://www.certifiedhacker.com
cewl -w wordlist.txt -d 2 -m 5 https://www.certifiedhacker.com
```

# Windows Applications

| URL | Note |
|--|--|
| https://www.httrack.com/ | Easy-to-use offline browser utility. |