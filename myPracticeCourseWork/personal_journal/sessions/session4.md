[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 4

## Topics covered
*What topics were covered in this session*
In this class, I was introduced to PXE (Preboot Execution Environment), which is a technology that enables computer machines to be booted over the network without having an operating system installed locally.
The following were some of the key areas covered:
Configuring a PXE server using Vagrant and VirtualBox.
DHCP and how it assigns IP addresses to network machines.
TFTP and how it transfers boot images over the network.
Utilizing NFS and HTTP for providing Ubuntu installation files.
Booting the client machine over the network.
Automating the configuration and installation of the server through Ansible.

## Personal Notes and research following this session
*Which class sessions and personal research refers to technology in this proposal. Link to examples.*
I have understood that the computer can use the files provided by another computer for booting.
The following are some services that the PXE server provides:
DHCP: Helps the client with the networking configuration.
TFTP: Transmits boot files to the client machine.
NFS: Facilitates the client machine with access to installation files from the server machine.
HTTP: Also helps to download the installation files.
In addition, I have learned that the software like Ansible can help automate the process of software installation and configuration of remote computers.

## Exercises and results
*What exercises did you complete. What results. Screen shots and notes*
Exercise 4.1 – Configuring PXE server and PXE Client
PXE server and PXE Client have been configured using Vagrant and VirtualBox.
I configured the PXE server to support DHCP, TFTP, NFS and Nginx services. I also ensured that the Ubuntu installation files are present in the TFTP folder.
The PXE server has successfully started the services of DHCP, NFS and Nginx. But on running the PXE client boot test, the client gave the error message as,
"No configuration methods succeeded – No more network devices."
It shows that the PXE client was unable to receive the network configuration successfully. The network configuration needs to be troubleshooted further for completing the PXE installation

Exercise 4.2 – Ansible automation
The exercise requires that the students install Ansible on the PXE server, configure the Ansible user and the SSH keys, and use Ansible to install Apache on the Ubuntu client.
The exercise has not yet been performed.
<img width="705" height="163" alt="4s1" src="https://github.com/user-attachments/assets/5065380e-9669-41c4-b1aa-47c6039f08cc" />
<img width="1324" height="672" alt="4s2" src="https://github.com/user-attachments/assets/dda50fed-2064-4c5a-a21a-021fdfe24cff" />
<img width="1142" height="297" alt="4s3" src="https://github.com/user-attachments/assets/2a5b0778-077c-4269-b17a-29200ea303bc" />

## Summary of learning
*What did you learn through these exercises*
From this class, I have been able to learn about how network booting functions and how the server can be used to offer the necessary files for installing an operating system.
I have learned practically about Vagrant and VirtualBox along with the functionality of DHCP, TFTP, NFS and HTTP in PXE booting.
Additionally, I have learned that networking is important because the PXE client must communicate with the server before it can be used to download the boot files.
I still have to fix the DHCP connection on the PXE client as well as the Ansible automation activity in order to complete this class
