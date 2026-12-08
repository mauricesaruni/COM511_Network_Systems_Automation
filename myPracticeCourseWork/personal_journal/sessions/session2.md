[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 2

## Topics covered
*What topics were covered in this session*
Vagrant shell provisioning of Ubuntu 24.04 and Rocky Linux 9.6 virtual machines
Configuration of port forwarding from (guest: 80 to host: 8081 and 8082), and serving custom webpages with Apache (Apache2 with Ubuntu and httpd with Rocky Linux
Management of multi-machine Vagrant environments with VirtualBox (`ansible_controller`, `ubuntu_1`, `rocky_1`)
Checking inter-machine SSH connections using password authentification for vagrant user and shared SSH key for ansible user
Vagrant troubleshooting on windows with Linux. 
Set `vb.cpus = 1` for Ubuntu 24.04, and convert CRLF (MSDOS) file endings to LF by using `nano` (`Alt+D`) and `sed`

## Personal Notes and research following this session
*Which class sessions and personal research refers to technology in this proposal. Link to examples.*
 Vagrant
Vagrant is a platform that helps create and maintain virtual machines. This makes it simpler for people to develop and test environments
 VirtualBox
Is an application that enables the running of virtual machines on a user's computer. In this activity, it will be used to run Linux operating systems
Provisioning
Provisioning enables Vagrant to install and configure software when creating virtual machines
Ubuntu and Rocky Linux
Ubuntu and Rocky Linux are Linux operating systems. They both support web servers like Apache

## Exercises and results
*What exercises did you complete. What results. Screen shots and notes*
Exercise 1 – Ubuntu 24.04
The folder containing the Ubuntu 24.04 Vagrant example was opened.
Vagrant up command was used to instantiate and boot the VM.
Allowing Vagrant to provision the VM with Apache installation.
Testing the Apache page using web browser

Exercise 2 - Rocky Linux 9.6
I have opened the Rocky Linux 9.6 Vagrant example folder.
The virtual machine was created and started using vagrant up.
Vagrant was permitted to install and configure Apache

<img width="717" height="407" alt="s2 1" src="https://github.com/user-attachments/assets/4afe8fc7-9ccd-4a4b-9edf-fc0fc379f916" />
<img width="708" height="404" alt="s2 2" src="https://github.com/user-attachments/assets/b655c980-c6b8-4ab4-81f3-0cff306a6e79" />
<img width="709" height="231" alt="s2 2 1" src="https://github.com/user-attachments/assets/1942927b-8d0c-4fb7-8a66-4bf410d22929" />
<img width="568" height="693" alt="s2 2 2" src="https://github.com/user-attachments/assets/960c6282-ebb3-42c2-889e-dbb745150975" />
<img width="643" height="679" alt="s2 2 3" src="https://github.com/user-attachments/assets/fc721d2d-5eab-4702-a77d-e7f08b173316" />
<img width="667" height="427" alt="2s6 1" src="https://github.com/user-attachments/assets/a33f1281-a1d8-4eef-8e60-3cd4d51ca2ad" />
<img width="646" height="174" alt="2s6 2" src="https://github.com/user-attachments/assets/0b4afb51-e579-44fe-b620-0b8584e0d3a8" />
<img width="1156" height="410" alt="2s6 3" src="https://github.com/user-attachments/assets/f7865980-e7a4-4806-928b-97d103ae43ee" />
<img width="1341" height="623" alt="2s6 4" src="https://github.com/user-attachments/assets/cfd77c3a-4281-4e8a-a89f-9415567055e0" />

## Summary of learning
*What did you learn through these exercises*
In this lesson, I have learned how Vagrant and VirtualBox are used to create and manage virtual machines based on Linux. Also, I learned about the provisioning capabilities of Vagrant which help in automatic installation of applications like Apache. Also, I learned that Apache serves the web pages which can be accessed via a browser using localhost and port forwarding
