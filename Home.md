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

### So here the target is 10.11.128.11 and the target gateway is 10.11.129.117

![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/48ac5c97-86a1-4da6-8894-f1b31364959e)

### After we set the targets perform ARP poisoning.

![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/ece99d11-1d82-4ebc-8b99-28cf5be594be)

### In the Victim we are logging in on an HTTP

![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/11908e3f-530d-4d9a-9e16-de2444ef2833)

### Splunk logs

![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/383ec96f-a98d-4508-8f02-196af2c2aee3)

## DNS SPOOFING

In a DNS spoofing attack, the attacker exploits vulnerabilities in the DNS resolution process to provide false information to a DNS resolver, which is responsible for translating domain names into IP addresses. The goal of DNS spoofing is to redirect users to a fraudulent website or to intercept sensitive information.

### Performing the attack

So to perform the attack we will be using the DNS spoof plugin that is available in Ettercap that we previously used.

![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/b3219a64-1b23-4a53-abe2-9e5abdbe7047)

![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/78c687da-84a8-4b70-8908-b4916d350cc0)

We have to modify /etc/ettercap/etter.conf file and /etc/ettercap/etter.dns to change to perform the dns spoofing attack.

conf
![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/f127fb25-c159-4059-bd8b-ab65c4d9fd28)
![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/3c2cef5d-26f0-46d1-b836-368b187c97b0)

dns
![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/8e95482a-c535-4fd5-a32e-7f561ffc4c1b)

![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/cadba509-65bd-449a-8bc6-62f7f13ce116)

So first start the dns spoofing using the plugin in the Ettercap plugins.

![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/c53a6793-c380-414b-ba3a-25b766902cab)

So we can see that we have dns_spoof plugin. After starting the dns spoofing we will use Arp poisoning again to make the attack successful.

Now if we try to navigate to the specified website it should goto Apache server running on the attacker machine
![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/72200d32-3f6f-4a65-8ce8-890f02f1c684)

![image](https://github.com/ddeepika42/CYBERLAB_3/assets/59677495/de757cb6-d0c1-462f-a81a-93661d548dd6)









