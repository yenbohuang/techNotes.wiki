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

| URL | Note |
|--|--|
| http://www.certifiedhacker.com | Target website for hacking practice. |
| https://www.netcraft.com | Extract the company’s domains and sub-domains. |
| https://search.censys.io/?q= | Gather target OS information through passive footprinting. |
| https://centralops.net | Investigate domains and IP addresses, DNS records, traceroute, nslookup, whois searches, etc. |
| http://whois.domaintools.com | Whois lookup |
| http://www.kloth.net/services/nslookup.php | Gather DNS Information |
| https://www.shodan.io/ | Search IoT devices. |
| https://mattw.io/youtube-metadata/ | Collects singular details of a video, its uploader, playlist and its creator or channel. |

# Information Gathering on Websites

## Linux

[theHarvester](https://www.kali.org/tools/theharvester/): Gathers names, emails, IPs, subdomains, and URLs by using multiple public resources.
```
theHarvester -d microsoft.com -l 200 -b baidu
```

[photon.py](https://www.kali.org/tools/photon/): A fast and flexible crawler designed for open source intelligence (OSINT).
```
python3 photon.py -u http://www.certifiedhacker.com
python3 photon.py -u http://www.certifiedhacker.com -l 3 -t 200 --wayback
```

[grecon.py](https://github.com/TebbaaX/GRecon): Automates the process of Google Based Recon AKA Google Dorking.
```
python3 grecon.py
```

[cewl](https://www.kali.org/tools/cewl/): Collect word list for password crackers.
```
cewl -d 2 -m 5 https://www.certifiedhacker.com
cewl -w wordlist.txt -d 2 -m 5 https://www.certifiedhacker.com
```
[dnsrecon.py](https://github.com/darkoperator/dnsrecon): Reverse DNS operation is performed to obtain the domain name of a given IP address.

```
./dnsrecon.py -r 162.241.216.0-162.241.216.255
```

## Windows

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

# Windows Applications

| URL | Note |
|--|--|
| https://www.httrack.com/ | Easy-to-use offline browser utility. |