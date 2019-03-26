<img src="https://github.com/addenial/smugglebus/blob/master/logo.png">

SmuggleBus is a USB bootable tool, built on barebones Linux, designed to aid penetration testers and red teamers performing physical social engineering exercises. 

Upon obtaining physical premises access to the target organization, the SmuggleBus can be used to aid in collection of local credentials and implanting backdoors. This is accomplished by taking advantage of unencrypted system hard drives. 

A typical attack flow would consist of the following:

	- Pentester obtains a physical access and identifies a desktop system not in use
            - unattended, conference room, or kiosk 
	- The pentester shutsdown the target system and boots into the SmuggleBus
	- In seconds, SmuggleBus will then:
		- Find and mount the unencrypted system hard drive
		- Copy local hives (SAM, SYSTEM, SECURITY, SOFTWARE) onto the SmuggleBus.
                - Uses a combination of symmetric and asymmetric cryptography to encrypt files prior writing to flashdrive storage (optional)
		- Implant a payload (Meterpreter, Empire, or Cobalt Strike), configured to run as SYSTEM. 
		- The SmuggleBus will then safely shutdown and return to the standard Windows OS boot. 
	- Upon boot the system executes the payload.  Any uploaded or modified files get cleaned up.



## Operating System
The SmuggleBus is built on Tiny Core Linux OS (http://distro.ibiblio.org/tinycorelinux), with only the essential packages loaded in. No networking is loaded to avoid tripping any Network Access Controls. 

Refer to wiki for detailed build instructions or download premade ISO from releases.

When imaged, the following will reside in the SmuggleBus home folder under /home/tc/:

| File | Description |
| --- | --- |
|startup.sh| Executed on boot. Launches smugglebus.py script, restarts the system upon completion.|
|smugglebus.py|	Python code that will identify, mount the Windows OS partition, export the hashes, and setup the backdoor. (Based on HashGrab v2.0 by s3my0n, under GNU General Public License)|
|public_key.pem| Public key used to encrypt the exported hives prior to writing to flash memory. Optional, encrypts if file exists. |
|payload| Placeholder location for the backdoor implant files (spoolsv.exe and start.exe)|
|reged|	Registry editor, export and import tool. (*Placeholder, not used in current version. Part of chntpw, the Offline Windows Password Editor, under GNU Lesser General Public License https://github.com/rescatux/chntpw)|
|.profile| Used to Launch startup.sh when TinyCore is fully loaded|
