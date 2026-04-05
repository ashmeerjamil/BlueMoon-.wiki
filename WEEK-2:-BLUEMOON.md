
WEEK 2 TASK: VULNERABILITY ANALYSIS (BLUEMOON)

STEP 1 RECONNAISSANCE 

<img width="771" height="277" alt="image" src="https://github.com/user-attachments/assets/c74e6acb-f4f3-4360-a61b-c586046a6bfd" />

To find the target computer, I executed an ARP ping search on the local network range (192.168.56.0/24)

identified IP 192.168.56.103 as the target.



STEP 2 SCANNING


<img width="765" height="357" alt="image" src="https://github.com/user-attachments/assets/ce30cafc-0168-4545-9706-d135a8a8307c" />


Conducted a Nmap scan (-A -VV), which indicated the computer is running Linux (Debian), with services like SSH and FTP.



<img width="776" height="426" alt="image" src="https://github.com/user-attachments/assets/7c669c37-7160-4e10-b7e4-c3c95f8390e6" />


Used Gobuster with a wordlist to detect hidden files on the web server.




<img width="686" height="710" alt="image" src="https://github.com/user-attachments/assets/9fb85a68-444c-4d32-b07b-4c3e45af226d" />
 


<img width="272" height="265" alt="image" src="https://github.com/user-attachments/assets/1c23235a-9ad2-4ecd-98b7-bbdfb4e66a29" />



<img width="768" height="467" alt="image" src="https://github.com/user-attachments/assets/fd28b165-f138-4c20-8dfc-717f2d6a5a77" />

<img width="710" height="251" alt="image" src="https://github.com/user-attachments/assets/6cde5314-b778-4eb6-bdc1-11d5531c970c" />

A secret QR code picture (QR_C0d3.png) and a directory named "hidden_text" were detected. 
I cracked the QR code to get the FTP credentials which is managed to get  Username: userftp and Password: ftpp@ssword

STEP 3: GAINING ACCESS


<img width="768" height="356" alt="image" src="https://github.com/user-attachments/assets/c0216190-e57b-4dbf-8e1e-a6c36c9d4a1b" />


<img width="772" height="287" alt="image" src="https://github.com/user-attachments/assets/07a49ff8-f19c-4f5b-b1a9-6090cbfffc59" />


<img width="761" height="111" alt="image" src="https://github.com/user-attachments/assets/1f2b0af6-5391-439e-a09e-033febb90266" />


<img width="760" height="147" alt="image" src="https://github.com/user-attachments/assets/e34dcf05-0207-4779-bd43-7864e316ee76" />


<img width="602" height="665" alt="image" src="https://github.com/user-attachments/assets/abaf7f37-c9b9-46f8-b12c-3a245f3ce742" />


<img width="772" height="357" alt="image" src="https://github.com/user-attachments/assets/a29a4f99-263b-4890-b981-125dbbafc1af" />


<img width="783" height="342" alt="image" src="https://github.com/user-attachments/assets/8414f0b7-d3df-4d11-bce3-51039c667dbd" />


<img width="487" height="87" alt="image" src="https://github.com/user-attachments/assets/e38495c5-08a8-4cf7-94ab-fb326d3e92e9" />


I connected to the FTP site and downloaded a password list (p_lists.txt) and a hint file (information.txt).

With the password list and Hydra, I broke the password for user Robin which is k4rv3ndh4nh4ck3.

I entered in over SSH as Robin and captured the first flag.


STEP 4: ESCALATE PRIVILEDGE


<img width="762" height="150" alt="image" src="https://github.com/user-attachments/assets/11e41c3e-4e10-4e6f-b921-b1f889c8133a" />


<img width="580" height="190" alt="image" src="https://github.com/user-attachments/assets/81812d37-7b8d-4095-a349-3c3805663fb0" />



<img width="737" height="385" alt="image" src="https://github.com/user-attachments/assets/19bf42aa-2faa-470b-badf-1fada6b2da0c" />


I looked into sudo permissions (sudo -l) and discovered that Robin may execute a feedback script as Jerry without a password.

By giving /bin/bash as input to the script, I forced it to launch a shell with Jerry's rights.

I managed to access /home/jerry/user2.txt.

I noticed that Jerry is a member of the Docker group.

I utilized a Docker permission escalation approach to mount the full host file system (/) into a container.

Running docker run -v /:/mnt --rm -it alpine chroot /mnt sh gave me complete access to the root directory.