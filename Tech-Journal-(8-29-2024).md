The biggest trade-off for security is convenience. As security increases, convenience decreases.
- Example: not every user can have admin-level (or in some cases any) install privileges.

***
# The principles of security

## CIA TRIAD 
### Confidentiality
- Making sure ONLY the correct people can see the data.
### Integrity
- Making sure no unauthorized changes occur to the data.
### Availability
- Making sure that when the right people want to see the data, they can.

## AAA Triad
### Authentication
- Ensuring only the right user can access their data. (Example: usernames and passwords)
### Authorization
- Ensuring certain users have the right levels of access. (Example: Admins/Superusers/Users)
### Accounting
- Recording what happens so mistakes can be traced back to the right user. (Example: Logs)

## Types of security controls:
- Deterrent (Discouraging data theft to begin with)
- Preventive (Making data theft as hard as possible)
- Detective (Knowing when data theft is done ASAP)
- Compensating (Creating safety measures to allow old systems to work safely)
- Corrective (Knowing what to fix)
- Directive (Telling users what to or what not to do)

# Defense in Depth
## "Like an onion, [it has] layers" - _Shrek_, 2001

# Threat Actors
## Who
### Unskilled Attackers (Script Kiddies)
- Minimal experience
- Very ambitious
- Typically uses readily available tools
- May have no idea when/how to stop or exfiltrate
### Organized Crime
- Motivation: MONEY
- May be funded by foreign governments
- Ransomware is common
### Insider Threats
- Always blame the contractors first, they have no loyalty.
- Other external groups working with a given company can also be risky.
- Normal employees can also be a risk if adequately aggravated (or adequately bribed)
### Hacktivist
- Almost always politically motivated
- "Robin Hood" types
- Examples include Anonymous, SiegedSec, and NullBulge (Note to the professor: for your own sanity, don't google that second one)
- Nobody is paying them, and their actions are illegal.
### Nation-State Actors
- 100% funded by foreign powers
- Russia, North Korea, Iran, etc.
- Can and will attack military, industrial, medical, finance, or any other critical sectors.
- APT (Advanced Persistent Threats)
- May or may not be officially/legally linked to their respective country.
## How
### Open-Source Software
- Easy to manipulate or add code to
### Software vulnerabilities
- Apps, downloads, websites, etc.
### Hardware vulnerabilities
- Faulty chips, buffer overflow, outdated OS/tech etc.
### Misconfigurations
- Whoops, someone forgot to install/turn on the firewall on the Samsung Smart Fridge!
- Leaving ports open
### Zero-Day
- Recently discovered, hackers already know
- No advance warning, no fix available.
- May be easy to abuse, should be patched ASAP. **VERY SERIOUS**.
