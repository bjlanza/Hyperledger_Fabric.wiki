# Enable full read,write access to a shared folder on a Windows host from an Ubuntu guest for a non-root Linux user  

```console
 # how-to add a shared folder on the host
 VBoxManage sharedfolder add "host-name" -name "vshare" -hostpath "C:\var" -automount
```

## 1. Install the Guest Additions prerequisites

Install the Guest Additions prerequisites by issuing the following command: 

```console
sudo apt-get install -y build-essential make gcc  linux-headers-$(uname -r) 
 linux-headers-generic make linux-source  linux-generic linux-signed-generic
```
## 2. Install the Guest Additions
Do not use the .iso file to download and run the installer from there - it will simply not work !!!

```console
sudo apt-get install virtualbox-guest-dkms 
```
## 3. Automount the Share on Boot

Configure the share directory to be automounted on vm boot by adding the following lines to the end of your /etc/fstab file ( note the "vshare" conf , and the uid=10001 ):

```console
/media/sf_vshare /vagrant vboxsf bind,uid=10001,rw,umask=0000 0 0
# eof file: /etc/fstab 

```

## 4. Add yourself to the vboxsf group


```console
# mount
sudo mount -a
sudo usermod -G vboxsf -a you 
```


## 5. Reboot and verify

Reboot the vm and login via ssh to verify the file sharing.
