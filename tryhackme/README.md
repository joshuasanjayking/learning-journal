# TryHackMe Notes

Short notes from TryHackMe rooms I've worked through. Room content belongs to [TryHackMe](https://tryhackme.com); these are my own summaries. I don't post flags or answers.

## Recon and research tools

### dirb (hidden directory scanner)
Tries paths from a wordlist against a web server and reports which ones exist (200 = found, 403 = exists but blocked, 404 = not there). Useful for finding admin pages, backups and unlinked folders. **Only use it on systems you own or have permission to test.**

```
dirb http://target                 # default wordlist
dirb http://target wordlist.txt    # custom wordlist
dirb http://target -o results.txt  # save output
dirb http://target -X .php,.bak    # try extensions
```
In the room I ran it against the practice target and it found a `/bank-transfer` page and an `/images` folder.

![dirb scan against the room's practice target](../assets/thm-dirb-scan.png)

### Shodan
A search engine for internet-connected devices (servers, cameras, industrial systems). It shows what's exposed and where, using filters like `country:`, `port:`, `org:` and `hostname:`.

### VirusTotal
Upload a file, URL, domain or hash and it shows how many of ~70 antivirus engines flag it. Good for a quick reputation check, but a clean result doesn't prove something is safe.

### CVE and CVSS
**CVE** is the standard ID system for known vulnerabilities (e.g. CVE-2025-55182). **CVSS** is the severity score, based on impact, how hard it is to exploit and how exposed it is. The NIST National Vulnerability Database lists them.

## Linux

### Useful directories
- `/etc`: system and program config (e.g. the `sudoers` file says who can use sudo)
- `/var`: data that changes often, including logs in `/var/log`

### Fundamentals part 3
- **Editors:** `nano` (simple, Ctrl+X to exit) and `vim` (more powerful, usually pre-installed)
- **Moving files:** `wget` downloads over HTTP. `scp source user@host:/path` copies over SSH. `python3 -m http.server` serves the current folder on port 8000
- **Processes:** `ps aux` and `top` show what's running. `kill` sends signals: SIGTERM (ask nicely), SIGKILL (force), SIGSTOP (pause). `systemctl start|stop|status|enable|disable` manages services. `&` or Ctrl+Z backgrounds a job and `fg` brings it back
- **Cron:** scheduled jobs with five time fields then a command, edited with `crontab -e`. `@reboot` runs at startup. Example: `0 */12 * * * cp -R ~/Documents /var/backups/` backs up every 12 hours
- **Packages:** `apt update`, `apt install`, `apt remove`. Repository lists live in `/etc/apt/sources.list`. GPG keys check packages are genuine
- **Logs:** everything in `/var/log` (Apache `access.log` and `error.log`, plus fail2ban and UFW firewall logs). Logs are rotated

## Windows fundamentals

- **Home vs Pro:** Pro adds Group Policy, BitLocker management, Remote Desktop hosting, Hyper-V, Sandbox and joining a domain (Active Directory / Entra ID)
- **NTFS:** the modern Windows file system. Journaling, file permissions, large files, compression and encryption (EFS). FAT still appears on USB sticks
- **Alternate Data Streams (ADS):** NTFS files can carry hidden extra data that Explorer doesn't show. Malware can hide data there, and Windows uses it to mark downloaded files
- **System32:** `C:\Windows\System32` holds critical OS files. Don't delete anything in it. `%windir%` is the environment variable for `C:\Windows`
- **Accounts:** administrators can change the system, standard users can't. Manage them with `lusrmgr.msc`
- **UAC (User Account Control):** even admins run without full rights until they approve a prompt, which limits what malware can do
- **Permissions:** Read, Write, Read & Execute, List, Modify and Full Control behave differently on folders and files
