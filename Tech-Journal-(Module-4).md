# Endpoint Vulnerabilities, Attacks, and Defenses
## Types of Attacks
### Malware
* Any software designed to interfere with a computer's normal function, typically for malicious reasons.
* Can be divided into types
### Kidnap
* Ransomware: Software designed to demand payment to "remove" it, which causes some kind of negative effect.
   * Blocking: prevents use of the computer wholesale.
   * Locking: encrypts files on the system, making them useless.
* Ransomware hackers may release the information they obtain publicly and/or go through a network to affect all computers on it.
* Often considered the highest risk type of malware
### Eavesdrop
* Two common types: Keyloggers and Spyware
   * Keyloggers: tracks all key input to the device, often recording passwords or credit cards.
   * Spyware: gathers malicious telemetry without user's consent or knowledge.
### Masquerade
* Trojans (Yes, like the Trojan Horse)
   * Pretends to be a harmless program while secretly doing damage or stealing files.
   * RATs (Remote Access Trojans) are similar but also can give remote control of the device.
### Launch
* Virus
   * File-based: runs through an executable file.
   * File-less unloads into the RAM directly and hides in the system processes.
* Worm
   * Similar to viruses, but replicate through networks
* Bloatware
   * Software (that can be harmless) that installs without user permission.
      * "Thanks, Microsoft/Apple!"
* Bots
   * Shell networks of computers used for various means, controlled remotely.
   * Similar to RATs.
### Sidestep
* Logic Bomb: code that lies dormant in a program until triggered by some event, can be dangerous.
* Rootkit: basically an invisibility cloak for malware of all types
* Backdoor: allows circumvention of standard security; really bad when on a normal PC, but can be useful if on proprietary hardware (i.e. game consoles)
## Indicators of Attack
* Account lockout
* Concurrent session usage
* Blocked content
* Impossible GeoIP travel
* Abnormal resource consumption (RAM, CPU, etc.)
* Resource inaccessibility (i.e. CPU is suddenly inexplicably throttled)
* Abnormal logs
* The security company told you there's an attack
* Deleted logs (this is a big giveaway)