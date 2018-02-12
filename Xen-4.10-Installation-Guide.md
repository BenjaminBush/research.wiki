= Install Tools =
 # apt-get install vim cscope git

 # apt-get install nfs-kernel-server
= Setup SSH = 
 # apt-get install openssh-server openssh-client

 Edit the "/etc/ssh/sshd_config" file to reflect the following options
 PermitRootLogin yes

 # systemctl ssh restart
 # systemctl ssh enable
= Build Xen Dependencies =