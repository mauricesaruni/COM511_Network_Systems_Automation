[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 3

## Topics covered
*What topics were covered in this session*
Vagrant: Creating and managing virtual machines for networking exercises
Ansible: Automating configuration and management of multiple Linux machines using playbooks
Ansible Inventory: Listing the managed machines and their IP addresses
DHCP: Using Dnsmasq to assign IP addresses to virtual machines
DNS: Configuring DNS services so that computers can communicate using hostnames rather than IP addresses
BIND9: Configuring an authoritative DNS server using Ansible
Forward and Reverse DNS: Setting up hostname to IP and IP to hostname lookup mechanisms

## Personal Notes and research following this session
*Which class sessions and personal research refers to technology in this proposal. Link to examples.*
In this session, I have gotten insight on how network services may be automated rather than being configured manually for each computer.
I have gotten knowledge of the way Ansible identifies its computers through its inventory files and uses the playbooks to do configuration activities. It thus becomes easy to control a number of computers using a single central computer.
I have been doing research on how DHCP differs from DNS. DHCP is the one which automates the provision of IP addresses to devices while DNS converts the domain names and hostnames to IP addresses.
I have found out that Dnsmasq can offer DHCP and DNS while BIND9 is capable of providing DNS, among other functions, such as authoritative forward and reverse lookups.
Also, it becomes necessary to establish SSH connections in order for Ansible to communicate with the virtual machines.

## Exercises and results
*What exercises did you complete. What results. Screen shots and notes*
Exercise 1 – Preparing the Ansible environment
Vagrant was used to create and configure the virtual machines needed for the practical. Access was gained to the Ansible controller and the other machines were managed using the Ansible controller.
Outcome: I gained access to the Ansible controller and used it to control the other machines using Ansible.
Evident from: Screenshot of Vagrant virtual machines and the Ansible controller terminal.

Exercise 2 – Configuring DHCP through Dnsmasq
Ansible was used to install and configure the Dnsmasq service in the controller machine. Dnsmasq provided the DHCP services to other virtual machines.
Checked the DHCP lease file to verify that the virtual machines got the IP addresses.
Outcome: The virtual machines received IP addresses:
ubuntu-1: 192.168.100.10
ubuntu-2: 192.168.100.20

Exercise 3 – Configuration of DNS using Dnsmasq
The DNS server provided by Dnsmasq was configured for the guest machines. I then checked whether the guest machines could resolve the hostnames.
I also checked external DNS resolution by testing Google DNS.
Result: The DNS lookup for the hostname ubuntu-1.lab.example.com was successful. It returned the IP address 192.168.100.10. I was able to successfully perform external DNS resolution.
Evidence: Screenshot of the DNS lookup results.

Exercise 4 – Setup of Authoritative DNS Server Using BIND9
Ansible was used to install and configure BIND9 on the additional DNS Ubuntu virtual machine.
I configured the forward and reverse DNS zone templates using Jinja2. Additionally, I configured the DNS server to forward the DNS requests.
I used Ansible to push the configuration files and started the BIND9 service.
Result: The DNS installation playbook was successfully executed, and the service was started. I performed the DNS lookup tests for the configured network machines.

<img width="705" height="363" alt="3s1" src="https://github.com/user-attachments/assets/5d448705-67c1-452e-b63a-4871d2dbaab6" />
<img width="588" height="630" alt="3s2" src="https://github.com/user-attachments/assets/cae2c5b7-7386-4fb9-b568-64c5dd3e18ba" />
<img width="1134" height="682" alt="3s3" src="https://github.com/user-attachments/assets/cd4f25e2-38e5-4009-8482-7a5fe6eff2e0" />
<img width="1351" height="368" alt="3s4" src="https://github.com/user-attachments/assets/d7c3983c-f49e-4844-82af-3a237952f0f2" />
<img width="871" height="685" alt="3s5" src="https://github.com/user-attachments/assets/ba1c2d07-8ec6-4cae-bee2-94859cd13ae7" />
<img width="696" height="547" alt="3s6" src="https://github.com/user-attachments/assets/2a329cc1-5833-4d24-9312-7ad71ff4b1e2" />
<img width="697" height="679" alt="3s7" src="https://github.com/user-attachments/assets/9ca89132-cdfb-4ae0-93db-1a7aca283025" />
<img width="1354" height="698" alt="3s8" src="https://github.com/user-attachments/assets/22c372c1-2421-460a-ac3f-a88a6c224313" />
<img width="708" height="676" alt="3s9" src="https://github.com/user-attachments/assets/6c3d7b96-147a-4dfe-ae86-a7f67a002cf0" />

## Summary of learning
*What did you learn through these exercises*
In doing so, I have learned how to automate network configurations using Ansible and Vagrant
Moreover, I have learned how to configure DHCP by using Dnsmasq and configuring DNS by using Dnsmasq and BIND9
Now, I am able to understand how DHCP assigns an IP address, how DNS maps hostnames to IP addresses, and how forward and reverse DNS look-ups occur
Finally, I learned how to use Ansible inventory, playbook and templates for automating the installation and configuration of network services
In essence, from this session, I learned how to manage servers and services by using automation tools.
