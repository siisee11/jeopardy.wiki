## What I did

* How to add 'tmem' to kernel parameters?
  - Add 'tmem=1' to /etc/sysctl.conf file. 
    -```sysctl -a | grep tmem``` to check kernel parameter
  - Add parameter to GRUB_CMDLINE_LINUX_DEFAULT of ```/etc/default/grub```
    -```cat /proc/cmdline``` to check kernel command line parameters.
    - IDK

* insmod works. ```dmesg``` to see log

* Networking using tcp/ip. --> it is hard (like concurrent request ?)

* reduce # of get from remote pm --> use bloom filter  --> use string data (ok)
	--> use key and index ( parsing key as unsigned char and add index to first byte. )
