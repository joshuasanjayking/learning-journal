# Domain 2: Threats, Vulnerabilities and Mitigations

## Threat actors
| Actor | Motive / traits |
|---|---|
| Nation state / APT | Government-backed, well funded, long-running (espionage, disruption) |
| Unskilled attacker | Runs ready-made scripts, can't fix them if they fail |
| Hacktivist | Political or ideological (defacement, DoS, leaks) |
| Insider threat | Employee with legitimate access (revenge, money) |
| Organised crime | Profit, run like a business |
| Shadow IT | Staff set up systems without IT's approval |

Actors differ in **motivation, funding and sophistication**, which shapes how you defend.

## Threat vectors (how they get in)
- **Messaging:** email, SMS, instant messages with bad links or files
- **Images:** SVG files can hold JavaScript
- **Files:** PDFs, zip files, Office macros
- **Voice:** vishing and war dialing
- **Removable media:** dropped or modified USB drives
- **Web apps:** compromise one server, affect every user
- **Unsupported/legacy systems:** no more patches
- **Wireless:** old encryption (WEP/WPA/WPA2), rogue access points
- **Open ports and default credentials:** exposed services, admin/admin
- **Supply chain:** a vendor or service provider is the way in (e.g. the 2013 Target breach through an HVAC contractor)

## Social engineering
- **Phishing:** fake email, text or message to steal credentials
- **Smishing / vishing:** same idea by SMS / phone, often with spoofed caller ID
- **Impersonation and pretexting:** pretend to be someone trusted, invent a story
- **Elicitation:** casually steer a conversation to get information
- **Typosquatting:** look-alike domain with a typo
- **Brand impersonation:** fake sites that use a famous name
- **Watering hole:** compromise a site your targets already visit. Defence in depth helps
- **Misinformation / influence campaigns:** fake accounts to push a story
- **Identity fraud:** using stolen details to open accounts or claim refunds

**Habits that help:** verify callers using a number you look up yourself, never give passwords by phone or email, check the domain.

## Software and system vulnerabilities
- **Memory injection:** malware injects code into a running process. **DLL injection** makes a program load a malicious DLL. It can hide from antivirus and inherit privileges.
- **Buffer overflow:** more data than the space allows spills into nearby memory. Fix: **bounds checking**.
- **Race condition:** two events happen close together and the program doesn't cope. **TOCTOU:** value is checked, changed by something else, then used.
- **Malicious updates:** attackers insert code into a legitimate update. Download from the vendor and verify digital signatures.
- **OS vulnerabilities:** unpatched or end-of-life systems. Keep an inventory and scan for legacy devices.


