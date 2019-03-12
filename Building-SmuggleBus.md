
1. Download TC CorePlus (106MB) from http://www.tinycorelinux.net/downloads.html
2. Image onto USB Device (or mount in VMware) then boot into tiny core linux. 
    a) Imaging in Linux example:
	dd if=CorePlus-current.iso of=/dev/sdX bs=64k
    b) Windows: 
        https://etcher.io/
        https://unetbootin.github.io/
    c) VMware:
        To avoid driver issues, use USB 2.0 compatibility. 
3. Once tiny core finished booting, plug in a USB drive run the "TC_Install" installer