1. Go to http://www.clonezilla.org/clonezilla-SE/ choose USB flash drive method. Click this doc. Choose the On GNU/Linux and the Choice 2 (Manually).
2. Go to http://drbl.org/download/download-sf.php?branch=stable and download the Clonezilla.
3. Insert the USB into one of the servers. Boot from the USB method. Follow the method of http://drbl.org/drbl-live/liveusb.php (Choice 2) to create the start-up USB drive and operate. 
4. Click on the Clonezilla server, set the suitable ethernet information as you need. 
5. Choose the "save-disk" and "sshfs" and input which folder do you want to save your image. (You need to create the folder you want for saving before this procedure.)
6. Keep the USB inserting, then choose another server as the image template. Boot it from the network method. Then follow the instructions on screen and complete the image creation. 
7. Click on the Clonezilla server again, and choose "restore disk" and choose the number of servers you want to install for the CentOS 7 system.
8. Repower the servers needed to let them have the image installation.
9. Finally, modify the IP address of each server.
