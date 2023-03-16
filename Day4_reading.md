Alexander Echols
15 mar 2023
 Qué es muy importante?

This is clearly an important topic as we utilize Virtual box just about every day and we need to fully understand what type of network we need to choose in order to get the results we are shooting for.

If you want to emulate the unplugging of an Ethernet cable I would suggest using the “Not Attached” network mode. Really useful for testing.
I do believe you are wanting to use the “Bridged Adapter” network mode if you are wanting to run a server VM that still has access to your LAN
Promiscuous mode allows a network interface to intercept and read all network traffic that is passed through it. The 3 options for promiscuous mode are:
A. Deny - Default option and the quietest, this will keep all traffic that is not intended for the VM hidden.
B. Allow VMs - only traffic that is transmitted to and from other VMs will be seen
C. Allow All - can see all incoming and outgoing traffic even if the traffic is not intended for the VM.
Port Forwarding is the traffic controller. One can use port forwarding to force traffic and services to go to specific ports.


Things I wanna know more about.
I noticed at the bottom of the reading there was a link to adding Extension packs on VirtualBox. That is what I wanna know more about. 
