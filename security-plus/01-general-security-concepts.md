# Domain 1: General Security Concepts

## Security controls
Controls are grouped two ways: **category** (what it is) and **type** (what it does).

| Category | Plain English | Example |
|---|---|---|
| Technical | Done by software or hardware | Firewall rule |
| Managerial | Written policy and governance | Onboarding policy |
| Operational | Done by people | Security guard, training |
| Physical | Real-world barriers | Door lock |

| Type | What it does | Example |
|---|---|---|
| Preventive | Blocks it before it happens | Firewall rule, lock |
| Deterrent | Puts people off | Warning sign, login banner |
| Detective | Spots it happening or after | Logs, motion sensor |
| Corrective | Fixes things afterwards | Restore from backup |
| Compensating | Stand-in when the main control isn't possible | Firewall block while waiting for a patch |
| Directive | Tells people what to do | "Authorised personnel only" sign |

**Easy to mix up:** preventive stops it, deterrent only discourages it. Detective notices, corrective repairs. Managerial is the written policy, operational is people doing the work.
**Exam angle:** classify a control by both category and type, and recognise a compensating control (a workaround while a patch is delayed).

## CIA triad
- **Confidentiality:** only the right people see it (encryption, access controls, MFA)
- **Integrity:** data hasn't been changed (hashing, digital signatures)
- **Availability:** systems stay up (redundancy, patching)
- **Non-repudiation:** the sender can't deny sending it (digital signature)

**Easy to mix up:** a hash proves data wasn't altered; a digital signature also proves who sent it.
**Exam angle:** match a control to the right pillar, and spot when non-repudiation points to a digital signature.

## AAA (Authentication, Authorisation, Accounting)
1. **Identification:** say who you are (username)
2. **Authentication:** prove it (password, certificate, MFA)
3. **Authorisation:** what you're allowed to do
4. **Accounting:** log what you did

Edge devices like VPN concentrators pass logins to a central **AAA server** instead of storing credentials. Company laptops can authenticate with a **device certificate** signed by a Certificate Authority. Permissions are easier to manage by **group** than per user.

## Zero trust
Nothing is trusted by default, even inside the network. Every request is checked every time.
- **Data plane:** moves the traffic (forwarding, NAT)
- **Control plane:** sets the rules (routing tables, policies)
- **Policy Enforcement Point (PEP):** the gatekeeper in the traffic path
- **Policy Engine (PE):** decides grant or deny
- **Policy Administrator (PA):** passes the decision to the PEP and issues tokens
- **Adaptive identity:** adjusts how hard it is to log in based on context (location, device, connection)

Flow: request → PEP → PA → PE decides → PA → PEP lets it through (or not).

## Physical security
Bollards stop vehicles. An **access control vestibule** has two interlocking doors so only one opens at a time. Fences can be transparent or opaque. CCTV, guards, ID badges and lighting add layers. **Two-person integrity** means no single person can bypass a procedure alone.
Motion sensors: **infrared** (heat, small areas), **microwave** (large areas), **ultrasonic** (sound reflection), **pressure** (floor).

## Deception and disruption
Fake things to waste attackers' time and give early warning.
- **Honeypot:** one decoy system
- **Honeynet:** a whole decoy network
- **Honeyfile:** fake file (e.g. passwords.txt); any access sets off an alert
- **Honeytoken:** fake data (API key, email, database row) that shows where a leak came from

## Gap analysis
Compare **where you are** with **where you want to be** (a baseline such as NIST SP 800-171 or ISO/IEC 27001). The report shows gaps, cost and priorities, often as a red/yellow/green heatmap. Fix red first.

## Change management
How to change systems safely without causing outages.
- A formal request is reviewed by a **Change Advisory Board** (CAB)
- Test in a **sandbox**, have a **backout plan**, and take a full backup first
- Make changes in a **maintenance window**; a **change freeze** blocks changes in busy periods
- Stay within the documented scope. Update documentation and version control afterwards
- **Allow list:** only listed apps may run. **Deny list:** everything runs except listed items
- Restarts, dependencies and legacy applications are the usual headaches
