## LAN Based Insider Attack
Using of Ettercap tool to perform ARP Cache Poisoning and ICMP Redirect based attacks in a LAN environment:

### 1. ARP Spoofing
* ARP (Address Resolution Protocol) cache poisoning is a technique used by attackers to intercept network traffic between two hosts on a local network.
* In the context of ettercap, a popular network sniffing and MITM (Man-in-the-Middle) tool, the ARP cache poisoning plugin is used to perform this attack. When the ARP cache poisoning plugin is enabled in ettercap, it sends fake ARP messages to the hosts on the local network, which causes them to update their ARP cache with a fake MAC address for a particular IP address. 
* This allows the attacker to intercept network traffic between two hosts on the local network by redirecting the traffic to their own machine. For this Attack we have to consider 2 system VM.

### Familiarization with tool
![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/8f80a063-a10c-45f1-9f0a-ed335f6d6594)

We set the interface on which have to start sniffing and related attacks. Then we start sniffing on the interface.

### ARP SPOOFING
ARP spoofing is the process of linking an attacker’s MAC address with the IP address of a legitimate user on a local area network using fake ARP messages. Hence, the data sent by the user to the host IP address is instead transmitted to the attacker.

### PERFORMING THE ATTACK
First we discover all the hosts and choose the target on which we want to perform ARP spoofing attack.

![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/ce084858-f088-4a62-8318-bb0b60094bce)



