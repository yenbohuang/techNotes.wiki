Metasploit: https://www.metasploit.com/

# Common Steps for Initialize Metasploit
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

# General commands

| Command | Note |
|--|--|
| `hosts` | List imported hosts from `nmap` report. |
| `services` | List imported services on detected hosts from `nmap` report. |
| `search portscan` | Search modules. |
| `back` | Revert to msf commandline. |
| `hosts -R` | Automatically set RHOSTS with the discovered hosts present in our database (imported from `nmap` report). |

# Run Modules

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