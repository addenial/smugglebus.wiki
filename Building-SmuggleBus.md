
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




```
#!/bin/bash
echo 'Enter device mount point (example "/media/root/960fec6a-fdf0-429d-a35c-5c7f4f6af5a4")'
read mount
	
#download necessary packages
mkdir $mount/tce/optional
wget http://distro.ibiblio.org/tinycorelinux/8.x/x86/tcz/python.tcz  -P $mount/tce/optional/
wget http://distro.ibiblio.org/tinycorelinux/8.x/x86/tcz/openssl.tcz -P $mount/tce/optional/
wget http://distro.ibiblio.org/tinycorelinux/8.x/x86/tcz/ntfs-3g.tcz -P $mount/tce/optional/
wget http://distro.ibiblio.org/tinycorelinux/8.x/x86/tcz/scsi-4.8.17-tinycore.tcz -P $mount/tce/optional/
	
echo "python.tcz
openssl.tcz
ntfs-3g.tcz
scsi-4.8.17-tinycore.tcz" > $mount/tce/onboot.lst

git clone https://github.com/addenial/smugglebus.git
cp -r smugglebus/home/ $mount
	
#fix permissions for the tc user
chown -R 1001:staff $mount/home/tc/. 
chmod +x $mount/home/tc/startup.sh
```