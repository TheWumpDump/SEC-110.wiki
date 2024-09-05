# Threat Vectors and Attack Surfaces
## Social Engineering
* Uses Deception and Manipulation of the user.
* Uses the humans behind the screen as the attack vector.
   * Computers are smart, humans typically are not.
### Types of Social Engineering
* Phishing (fake emails, incorrectly attributed messages, etc.)
   * Can be specifically targeted "spear phishing" or "whaling" (such as faking the identity of your boss) or very general (i.e. "Nigerian Prince" scams)
   * Alternate forms include Smishing (over SMS messages) and Vishing (over voice messages)
* Business Email Compromise
   * Takes advantage of stupid C-suite members or finance/accounting people, requesting funds from a seemingly legitimate source.
      * This is a problem for two reasons. 1: Businesses are what pay you. 2: Damage can be major; a simple email hack can lead to much bigger things.
* Impersonation and Brand Impersonation
   * Impersonation is self-explanatory; websites or groups pretending to be another website or group.
   * Brand Impersonation is similar, but specifically for well-known branded products, especially digital ones.
* Mis-/Dis-information
   * Hoaxes or generally bad info, as well as false warnings that can cause chaos.
* Dumpster Diving (Seriously)
   * The amount of stuff major companies throw out is ABSURD, and the data held within is VALUABLE.
      * In the 1980s, Atari threw out all the design documents for some of the first commercially sold video games ever, and it had to be rescued from a dumpster after the office shut down. [(source)](https://www.retrorgb.com/atari-7800-schematics-found-in-dumpster-treasure-trove.html)
      * Invoices and receipts are also extremely valuable but often not shredded or properly disposed.
* Google Dorking
   * Making smart use of google filters can reveal (among other things) credit card lists, username/password files, etc.
* Shoulder Surfing
   * Literally just watching someone enter their credentials and keeping track of them so you can then use them yourself.
## Physical Attacks
* If something can't be attacked through the network or through the employees, there's one more way.
### Perimeter Defenses 
* Making buildings look as generic and non-descript as possible makes them less likely to be attacked.
   * The biggest exception to this is Google's datacenter in Silicon Valley, but that is secured in MANY other ways.
* Barriers, security guards, video cameras, fences, keycards, UAVs, and other ways to keep outsiders out are often used for important buildings in all sectors.
   * Most of these are not remotely necessary for every building, but large corporations will use most if not all of these to some degree.


# Data
## Levels of security
![crappydatadiagram](https://github.com/user-attachments/assets/68257650-3914-4f0a-83d4-5779ced30bcd)
## What is Data?
* Regulated Data
   * needs to have access controlled by some means
* IP Data
   * Data about intellectual property
* Trade Secret Data
   * Self-explanatory
* Legal Data
   * Data related to legal proceedings, often required to be secured.
* Financial Data
   * Almost always required to be secured, includes credit cards and SSNs.
* Human-readable Data
   * plaintext, pdf files, etc.
* Non-Human-Readable Data
   * QR codes, Barcodes, encrypted data, etc.
## How is Data?
### Data in processing
* Data being modified but not moving between devices
### Data in transit
* Data moving from device to device, may or may not be processed as well.
### Data at rest
* Data on a hard drive or other storage device, not being used.
## Where is Data?
### Geolocation
* A term encompassing all methods to identify the physical source of data.
## How to Data?
### Minimization
* keep it simple, stupid.
### Masking
* Hiding the critical data within less critical data.
### Tokenization
* Codewords, baby!
### Segmentation
* Splitting the network to keep things separate.
