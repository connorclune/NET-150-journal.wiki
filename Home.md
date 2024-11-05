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

**Lab 4.2 - Simple Routing Lab:**

During this lab, I assigned IP addresses, gateway addresses, default gateways, subnet masks, and observed the moment to moment capture of a ping in Packet Tracer. The only command utilized in this lab was the 'ping' command. To set a gateway address on a Packet Tracer machine, you need to go to the 'Config' tab, then the 'Global > Settings', and on the Settings screen you can find the gateway address for the IPv4/6, in which you can enter what you would like the address to be. Changing the IP and subnet masks on a multilayer switch is also fairly simple. You need to go to the 'Config' tab, then the 'Interface > FastEthernet0/x' where x is the connection for the computer that you want to change the IP and subnet for. Then there is a box for the IP and subnet respectively, and you enter your information there. Entering simulation mode is also simple, as there is a button in the bottom righthand corner that says 'simulation'. Click it to enter simulation mode. Once simulation mode is active, you can toggle all filters on/off, or you can manually edit which filters you would like to view by clicking the 'Edit Filters' button.

**Lab 4.3 - Simple 2-Network Packet Tracer Lab:**

In this lab, I had to place devices and connect them while pinging and observing their internet traffic. One of the first issues I ran into was that my router was not initially connecting to my switches, regardless of the cable and port used. I had to look up what exactly was happening and I was led to a few Reddit posts on the same subject. I was able to figure out that I need to specify in the router's CLI the interface that I wanted, and then after inputting the interface, I needed to input the command 'no shutdown', which effectively powered that interface. I only had to use the 'ping' command throughout the lab. Simulation mode allows the viewing of each individual event in the network. You can trace the packet system by system and inspect the data on the packet like source and destination MAC addresses, or source and destination IP addresses. In order to save configurations on a router, one must navigate to 'Config > Settings', and choose to save the NVRAM. This will save your configuration for the router in the event that it powers off.

**Lab 5.1 - Routing Lab:**

In today's lab, I placed multiple devices including computers, switches, routers, sniffers, and hubs, while also connecting them all and assigning IP addresses to them all, creating multiple networks in the process. Near the end of the lab, I ran into an issue where a sniffer would not show the broadcasting of a packet to the MAC address. I could not fix this, but I do know the expected outcome. I only used the 'ping' command today. When placing the router, I had to turn it off to install the FastEthernet0/X port, which allowed me to connect PCs among other devices to them. I then had to manually create IP addresses and networks for the computers and ports by going into the 'Config > FastEthernet0/X' screen on the routers, and into the 'Config > Settings' screen on the PCs to assign default gateways. I then had to assign each PC an IP address in the same way that I assigned the IP addresses for the networks on the router.

**Lab 6.1 - Subnetting Charts:**

In this lab I created a subnet chart in sheets and noted all of the important information, namely the subnet mask, network address, first and last usable IPs, and the broadcast address. This was a very difficult lab for me and I absolutely would not have been able to do it on my own. I ran into a couple of problems but most of them were from a lack of experience with subnetting, like determining the new Netmask (the new CIDR mask encompassing all of the necessary subnets), and allocating the new subnet masks for each subnet. I only understood this after direct one-on-one help, but eventually I was able to get a tiny grasp on the subject.

**Lab 6.2 - Classful Subnetting:**

This lab was a direct continuation of the previous lab, but in this case, I mapped the entire network out on Packet Tracer. I had to do a lot of tedious work involving labeling IP addresses, setting Default Gateways, labeling subnets, and keeping individual subnet masks the same. I ran into an issue late into the lab, where for some reason it would not let me input the IP address of my Skiff Router to my second Serial DCE port. After about an hour of trying to figure out what was wrong and looking at Cisco forums, I eventually discovered that for some reason I needed to change the Subnet Mask of the router, and then input my IP, and then I could change the Subnet Mask back. Once again I have no idea why this was an issue, nothing that I did faltered from the lab but eventually I got it worked out. This felt like a very rewarding lab to complete, as there were a lot of IP and Mask assignments that needed to be done. I'm not quite sure what RIP is since we haven't mentioned it at all either.

**Lab 7.1 - VLSM:**

I actually thought this lab was much easier than last week's subnetting one since I knew more about subnetting. In this lab we created our own subnets in a tight-knit fashion, listing them at first and then recreating and verifying connection in Packet Tracer. I only used one command in the CLI of routers and it was after I had enabled the RIP function; the command was 'version 2', which enabled version 2 of RIP. I struggled with only one thing in the Packet Tracer portion, and it was that I was accidentally trying to assign the routers the actual Network Address instead of the first usable IP Address, which gave me an error but eventually I realized and had no issues whatsoever in the remainder of the lab. Again, this was a very rewarding lab to finish, as almost all of the information input into the devices was created by me.

**Lab 9.1 - Static Routes:**

This lab was a culmination of subnetting, routing tables, and defining static routes. I had to imitate a setup with four individual networks with devices, and two router networks, and the goal was to be able to ping every device in each network from a "test device" directly wired to a router. It should be noted that the beginning of this lab, i.e. creating the routing table/subnet table, was generally much easier than when I first started learning subnetting. I was able to create the table as I went, as I thought this would be the easiest way of completing the lab. This took two classes to complete, and during the second class I struggled to realize that in order to successfully ping a device in a different network, one must input the path the ping request follows and the destination of each router it comes into contact with, as well as the path the ping reply takes and the destination of each router it comes into contact with. I was able to understand this with the help of Professor Keigwin and the use of simulation mode.

**Lab 10.1 - Packet Tracer RIP Lab:**

A very short lab today, as we worked off either a downloaded premade lab or the previous lab worked on. We needed to use the CLI of the routers in order to assign RIPv2 for each router, allowing for dynamic routes to be enabled. To do this we enabled RIPv2 and individually assigned the networks that the router is directly linked to, for each router. We then had to inspect the RIP packets and analyze the contents, distinguishing all of the information in the RIP portion of the packets. 

**Lab 10.2 - Packet Tracer More RIP Routes:**

Also a very short lab, as today we were given an incomplete network wherein not every default gateway, IP address, and subnet mask were filled in, prompting us to fill in the missing pieces. Along with assigning those addresses and masks, we were also tasked with creating two VLAN databases for a switch, one for each of the laptops directly connected to it. These were titled "my first name" and "my last name" respectively, and were assigned each of the ports the laptops were connected to. Additionally, I had to ping three other PCs in different networks from the test machine, all went smoothly in the actual lab portion, but the file I was supposed to edit was incompatible with my current Packet Tracer version. I used a VM however, and downloaded the most recent Packet Tracer version, which allowed me to complete it.

**Lab 11.1 - VLANs in Packet Tracer Part 1:**

Today's lab was very mechanically short, as all we did was create VLANs on switches ports, assign them to ports, and connect the PCs to the desired ports. In addition to this, we connected three switches together using "Trunk" ports to allow for the PCs to ping one another so long they are on the same network. Creating the VLANs is quite simple as all you do is navigate to the switch's GUI, add a dedicated VLAN number, add a dedicated VLAN title, and change the ports you are using to the desired VLAN. Switches by default assign ports to "Access", which allows only one VLAN to be assigned to the port. In this case with this lab, each port connecting to a PC was an Access port. Trunk ports on the other hand allow for multiple VLANs' traffic flow through them, and in the case of this lab, this involved the ports connecting each switch to one another, as this allowed for our pings from one floor to reach the next switch(es) and then the destination device.