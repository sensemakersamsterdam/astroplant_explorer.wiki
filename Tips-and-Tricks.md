## Mount your RasPi as a disk
We can run the Samba server on the RasPi and export a folder. You then can mount this folder on your desktop or laptop and use files on both platforms.
Caveats:
* You need a reasonably fast connection. WiFi is OK.
* If you use Windows as a host, you may end up with CR/LF as line separator if you edit on Windows, whereas Linux/Raspian expects just a LF.  Good editors can handle this.
* Would recommend to just use this as a development aid, not for data transfer in production.

SO here is the recipe, with thanks to [[raspberry-pi-samba article]](https://pimylifeup.com/raspberry-pi-samba/).

1. Update your package indices.

   `sudo apt update`
1. If required upgrade packages.

    `sudo apt upgrade`
1. Install Samba while getting a cup of tea. You may get a dialog about WINS. Just accept the default.

   `sudo apt install samba samba-common-bin`
1. Now we need some assumptions:
    * I assume you will export your complete $home directory for user "pi".  This normally is /home/pi. But you can use any other. So in the below I'll assume "/home/pi"
    * Your desktop needs the IP address or DNS name of your Pi. Each time when you open the share after reboot. So the address should be stable. If you use DHCP, make sure the server reserves the IP address for your RasPi. If you use a local DNS, you may also enter the IP address there, and use a local name (perhaps the hostname of your Pi), but working with the IP address is ok too. Below I'll use "172.1.1.1".
    * You'll need the hostname of the Pi for logon to the share. So if you have planned to change it, do it now.  In the below I'll assume "raspberrypi". To read your hostname you can use `hostname -I`.
    * The share needs a name. I'll use "ae_pi_home".
1.  Now **sudo**-edit the Samba config file `/etc/samba/smb.conf` with your favorite editor. Add the following stuff **at the end**.

```[ae_pi_home]
path = /home/pi
writeable=Yes
create mask=0777
directory mask=0777
public=no
```
6. Create a Samba username (pi) and password.

    `sudo smbpasswd -a pi`
7. Restart Samba and get the share going.

    `sudo systemctl restart smbd`
8. Now on your host machine it is time to mount and test-drive the share.
   * On Windows you can use "map a network drive". The share name would be
    `\\172.1.1.1\ae_pi_home`
    You would need to use "connect using different credentials". The user-name will be
    `\raspberrypi\pi` and when prompted for the password, use the one from stap 6.
   * On Mac **Mac guru wanted to try and document**
   * On linux **Someone invited to figure this out and document. You'll need "cifs" support in the kernel and get the "cifs-util" package with apt.**
   * On WSL-1 (with Ubuntu) under Windows 10.  First mount the share as described under Windows. Then in WSL add the following line (in the example disk j is used) in /etc/fstab.
`j:      /mnt/j  drvfs    rw,noatime,uid=1000,gid=1000   0       0`
