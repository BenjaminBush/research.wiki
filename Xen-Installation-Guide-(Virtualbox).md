=Preparing the VM=
== Download ISO ==
Download the Ubuntu Server ISO image here: https://www.ubuntu.com/download/server.
I have been working with 16.0.4-3, but the lab uses 14.04. 
== Virtualbox Configuration ==
1. Create a new VM in Virtualbox named Ubuntu (64-bit Linux Architecture)
2. 8192 MB of RAM
2. Dynamically sized VDI (30 GB)
3. Once the VM is created, open the settings and modify the following options:
     i. System > Processor > 4 CPUs
     ii. Display > Video Memory > 128 MB
     iii. Storage
          a. Add additional dynamically sized VDI (150 GB) to be used for LVM storage
          b. Optical Disk > Ubuntu Server ISO you downloaded in step 1
     iv. Network > Adapter Type = Bridged

Once you've completed these steps, you're ready to install the OS. 
=Installing the OS=
=Post-Install Setup=
=References=
https://help.ubuntu.com/community/Xen
https://wiki.xenproject.org/wiki/Xen_Project_Beginners_Guide
https://www.youtube.com/watch?v=n3POmlMNzvw