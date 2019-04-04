# Using premade ISO
The quickest way to start using SmuggleBus is to download the premade ISO from the releases page.

Download: 

`wget https://github.com/addenial/smugglebus/releases/download/1.1/smugglebus.iso.tar.gz`

Extract: 

`tar -zxvf smugglebus.iso.tar.gz`

Image onto your USB drive (`lsblk` or `fdisk -l` to confirm you got the right drive, in below example USB is /dev/sdb):

`dd if=smugglebus.iso of=/dev/sdb bs=4M status=progress`

The premade ISO extracts to 2GB, so if you are using a larger flash drive and would like to use all available storage, I suggest using [GParted](https://gparted.org/) to resize the partition. 

# Building from source
If you would rather build SmuggleBus from scratch, the easiest method is using the tc-install utility on TC CorePlus.

1. Download TC CorePlus (106MB) from http://www.tinycorelinux.net/downloads.html, image it onto your device of choice, then boot into it. 

2. Click on tc-install and select your disk:

      <img src="https://github.com/addenial/smugglebus/blob/master/build%20source/smugglebus/images/s1.png" width="350">

3. Use Ext2 as the partition (no journaling overhead):

      <img src="https://github.com/addenial/smugglebus/blob/master/build%20source/smugglebus/images/s2.png" width="350">

4. Type in "home=sda1 opt=sda1" to make these directories persistent between reboots:

      <img src="https://github.com/addenial/smugglebus/blob/master/build%20source/smugglebus/images/s3.png" width="350">

5. Select “Core Only (Text Based Interface)” for the installation:

      <img src="https://github.com/addenial/smugglebus/blob/master/build%20source/smugglebus/images/s4.png" width="350">

6. Proceed :)

      <img src="https://github.com/addenial/smugglebus/blob/master/build%20source/smugglebus/images/s5.png" width="350">

7. Success screen:

      <img src="https://github.com/addenial/smugglebus/blob/master/build%20source/smugglebus/images/s6.png" width="350">

8. Lastly, plug in your freshly imaged tiny core USB and run the below bash script to convert tiny core linux to smugglebus:


   https://github.com/addenial/smugglebus/blob/master/build%20source/smugglebus/tinycore2smugglebus.sh

```
#!/bin/bash
echo 'Enter device mount point (example "/media/root/960fec6a-fdf0-429d-a35c-5c7f4f6af5a4")'
read mount
	
#download necessary packages
mkdir $mount/tce/optional
wget http://distro.ibiblio.org/tinycorelinux/8.x/x86/tcz/python.tcz  -P $mount/tce/optional/
wget http://distro.ibiblio.org/tinycorelinux/8.x/x86/tcz/openssl.tcz -P $mount/tce/optional/
wget http://distro.ibiblio.org/tinycorelinux/8.x/x86/tcz/ntfs-3g.tcz -P $mount/tce/optional/
	
echo "python.tcz
openssl.tcz
ntfs-3g.tcz" > $mount/tce/onboot.lst

git clone https://github.com/addenial/smugglebus.git
cp -r smugglebus/home/ $mount
	
#fix permissions for the tc user
chown -R 1001:staff $mount/home/tc/. 
chmod +x $mount/home/tc/startup.sh
```

# VMware
SmuggleBus VMDK format can be downloaded from releases page. To avoid driver issues, use USB 2.0 compatibility. SmuggleBus does not currently support SCSI, so if testing in virtual environment make sure to specify SATA for the bus type. 