Welcome to the NET-150-journal wiki!

**Lab 1.1 - Network Connectivity Testing:**

In this lab, I established my network IPv4 address, pinged multiple devices, and found the IPv4 addresses of some domain names. In doing this I used the 'ipconfig', 'ipconfig /all', 'ping', 'tracert', and 'nslookup' commands in the Windows10 command prompt. Overall a very short and easy lab.

**Lab 2.1 - Intro to Packet Tracer and Deploying/Pinging Devices:**

In today's lab, I placed and wired multiple devices while using a simple ping command in order to determine the success of the connection between them. Deploying devices is as simple as choosing the category of device and then choosing the device itself, and wiring them requires a slight understanding of ports. In order to access the command line on any given PC, one must navigate the PC's options to the 'desktop' option, and then to the command line application.

**Lab 2.2 - Observing LAN Activity:**

In this lab, I used Wireshark to observe the network traffic of command prompt ping requests and replies and recorded important information of the IP addresses and MAC addresses. I used the 'ipconfig', 'ipconfig /all', and 'ping _ip.address.goes.here_' commands in the command prompt. I had no issues with this lab other than simply finding the information on the screen on Wireshark since I am not familiar with it, but it was very easy to get the hang of. MAC addresses are physical addresses that are assigned to NIC cards by the manufacturer of the device. They are assigned in hexadecimal, and the first three pairs of digits identify the manufacturer while the remaining three pairs are unique to that individual device. You can find your MAC address using the 'ipconfig /all' command in command prompt and looking under the 'Ethernet adapter Ethernet' section. Wireshark is the network traffic monitoring software that we used today to view the IP and MAC addresses of the devices and websites we pinged. You can filter by protocol names if you type in exactly what protocol you are looking for in the display filter.

**Lab 3.1 - ARP Observations:**

This lab was all about capturing ARP information via Wireshark and pinging multiple IP addresses. In my Linux VM today, I used the 'sudo ip -s -s neigh flush all' command and the 'ping' command. Using the 'sudo ip -s -s neigh flush all' command will dump your cache, and was utilized a lot in this lab.

**Lab 3.2 - Exploring Broadcast Domains:**

Today, I captured pings using Wireshark and observed the source and destination MAC addresses of said pings. There were no commands used in the command prompt/terminal other than the 'ipconfig/ifconfig' and the 'ping _ip.address.goes.here_' commands. I ran into no issues with this lab, other than failing to ping my partners physical machine, but I then realized I needed to ping their VM.

**Lab 4.1 - Observing ARP in Packet Tracer:**

This lab was very simple today, as all I did was utilize Packet Tracer to assign IP addresses and Subnet Masks to devices and observe a MAC Table after the ARP process had taken place. The only commands used in this lab were the 'ping _ip.address.goes.here_' and 'arp -a' commands for Command Prompt and the 'show mac-address-table' command for CLI on the switch.