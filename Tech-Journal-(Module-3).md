# Encryption
**(The [Alice and Bob](https://en.wikipedia.org/wiki/Alice_and_Bob) lore)**
## Symmetric
* There is ONE KEY.
   * The hard part is transmitting the key to the intended recipients.
* NOT OPTIMAL FOR SECURITY
## Asymmetric
* Everyone has TWO KEYS, one public, one private.
   * You NEVER have to share your private key, but it is mathematically linked to the public one.
* Used in Signature Verification


![image](https://github.com/user-attachments/assets/cbc38e52-f119-4e51-86eb-b05e14bc28dc)


***

## Software Encryption
* Can encrypt or decrypt a single file
   * Examples: GnuPG, AxCrypt, Folder Lock
* Best for those transferring single files over the internet who desire increased security
## Disk Encryption
### Full-Disk Encryption
* Encrypts the entire drive
   * Example: BitLocker
* Best for those at risk of having the whole drive stolen in the real world
### Volume Encryption
* Can protect a single partition as opposed to the whole drive.
   * Useful for multi-boot systems or to save some (not all) data if a partition is corrupted.
## Database Encryption
### Method 1: Plug N' Play
* attach a physical encryption module to the Database Master System
### Method 2: Transparent Data Encryption (TDE)
* Runs within the database, much lighter on resources.
## Hardware Encryption
* can be embedded in hardware, on both USB drives and Hard/SSD drives
   * "Lock" buttons/switches count for this
   * some drives have digital self-destruct features after a number of failed access attempts.
* SED (Self-Encrypting Drives)
   * Authenticates BEFORE SYSTEM BOOT.
   * Can be configured to either deny access or just delete everything on incorrect password entry.
* Hardware Security Model (HSM)
   * Basically just an add-on external device that can generate keys and such.
* Trusted Platform Module (TPM)
   * An International Standard for crypto processors 
   * Called a "Secure Enclave" on mobile devices.
## Limits of Cryptography
* It protect, but it SLOW THINGS DOWN.
## Methods of Attack
### Collision
* Attempting to find two files that create the same hash, one of which is malicious and is similar in size to the other.
   * needless to say, this is never good.
### Birthday
* based on the "Birthday Paradox", a variant of Collision attacks.