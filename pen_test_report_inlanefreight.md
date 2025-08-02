
# 🕵️‍♂️🔍 Penetration Testing Report: Recon & Enumeration on inlanefreight.htb

**Author:** Mkirahmet  
**Read time:** 2 min

---

## Target Overview
- **Primary domain:** inlanefreight.htb

## Objective
Conduct detailed enumeration to answer the given questions while documenting methodology, commands, and reasoning. All sensitive data (answers and IPs) are censored for security.

---

## Questions & Enumeration Details

### Question 1  
**What is the IANA ID of the registrar of the inlanefreight.com domain?**

**Steps Taken:**  
Performed WHOIS lookup to identify the domain registrar and its IANA ID.

```bash
whois inlanefreight.com
```

Looked for the Registrar IANA ID field in the output.

---

### Question 2  
**What HTTP server software is powering the inlanefreight.htb site on the target system?**  
Respond with the name of the software, not the version, e.g., Apache.

**Steps Taken:**  
Sent an HTTP HEAD request to the target domain on the specified port to check the Server header.

```bash
curl -I inlanefreight.htb:[REDACTED]
```

Examined the Server header for the software name.

---

### Question 3  
**What is the API key in the hidden admin directory that you have discovered on the target system?**

**Steps Taken:**  
Used ffuf for subdomain enumeration:

```bash
ffuf -u http://inlanefreight.htb:[REDACTED] -w /path/to/subdomains.txt -mc 200,403 -t 60 -H "Host: FUZZ.inlanefreight.htb" -ac
```

Added discovered subdomain (web1337.inlanefreight.htb) to /etc/hosts.  
Retrieved and reviewed robots.txt for hidden directories:

```bash
curl http://web1337.inlanefreight.htb:[REDACTED]/robots.txt
```

Discovered /admin_h1dd3n directory; enumerated inside it with gobuster:

```bash
gobuster dir -u http://web1337.inlanefreight.htb:[REDACTED]/admin_h1dd3n -w /path/to/common.txt -t 40 -x php,html,txt
```

Found an API key in an index page under that directory.

---

### Question 4  
**After crawling the inlanefreight.htb domain on the target system, what is the email address you have found?**  
Respond with the full email, e.g., mail@inlanefreight.htb.

**Steps Taken:**  
Attempted crawling with ReconSpider on inlanefreight.htb (failed).  
Repeated crawling on web1337.inlanefreight.htb and on dev.web1337.inlanefreight.htb.

```bash
python3 ReconSpider.py 'http://dev.web1337.inlanefreight.htb:[REDACTED]'
```

Extracted discovered emails from results.

---

### Question 5  
**What is the API key the inlanefreight.htb developers will be changing to?**

**Steps Taken:**  
Analyzed HTML comments and other metadata from the crawl results for developer notes.  
Located a comment specifying the new API key to be used.

---

## Summary

| Question                         | Answer (Censored)          |
|---------------------------------|---------------------------|
| Registrar IANA ID               | [REDACTED]                |
| HTTP Server Software            | [REDACTED]                |
| Hidden Admin Directory API Key  | [REDACTED]                |
| Email Found During Crawling     | [REDACTED]                |
| Developer’s Upcoming API Key    | [REDACTED]                |

---

## Recommendations

- Validate discovered API keys for possible misconfigurations or vulnerabilities.
- Monitor and restrict access to hidden directories such as /admin_h1dd3n.
- Rotate API keys regularly and restrict access based on IP whitelisting.
- Harden server software (nginx or otherwise) to reduce information leakage.
- Use discovered emails responsibly and carefully to avoid triggering alarms.
