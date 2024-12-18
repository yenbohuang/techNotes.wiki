# Websites

| URL | Note |
|--|--|
| https://www.netcraft.com | Extract the company’s domains and sub-domains. |
| https://mattw.io/youtube-metadata/ | Collects singular details of a video, its uploader, playlist and its creator or channel. |
| https://www.shodan.io/ | Search IoT devices. |

# Information Gathering on Websites

## theHarvester

This tool gathers emails, subdomains, hosts, employee names, open ports, and banners from different public sources such as search engines, PGP key servers, and the SHODAN computer database as well as uses Google, Bing, SHODAN, etc. to extract valuable information from the target domain.
```
theHarvester -d microsoft.com -l 200 -b baidu
```