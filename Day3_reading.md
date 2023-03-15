Alexander Echols
12 Mar 2023

# CIDR Block NOTATION

CIDR notation is important to help understand how to properly segment your network and that is important because it will help to mitigate any damage caused by threat actors on the network. If someone bypasses the first lines of defense(firewall) then you need backup strategies, one of the most effective it would seem is Network Segmentation.

1. CIDR notation is how we represent a CIDR block. A CIDR block is a range of IP addresses. We do this to make sure there is enough available IP addresses for whatever use case you may have
2. There are 4 octets(8 bit decimal numbers) found in an IPv4 address.
3. The range of numbers found in an octet is 0-255.
4. The final digit after a slash in an IPv4 address represents the amount of bits that make up the mask. I was having some trouble understanding so I asked GPT for some clarification. Example is in subnet mask 255.255.255.0 the slash would be /24 as the first 24 bits are used for the network ID, however in a subnet mask of 255.255.0.0 then we get /16 because the first 16 bits are used for the network ID. A Subnet mask is used to divide the IPv4 address into 2 parts: the network ID and the host ID. 
5. The CIDR block 10.0.0.0/24 has 256 ip addresses available. But I was not sure so I asked GPT and they corrected me, it (the CIDR block) has 256 possible IP addresses, however only 254 of them would be available to be used by the hosts on the network, and that is because you need the first address(10.0.0.0) to serve as the network address and the last address (10.0.0.255) to be the broadcast address.


# Network Segmentation.
1. Network segmentation is a secondary line of defense on your network for the inevitability of a threat actor gaining access to said network.
2. I disagree, even if you have a perfectly configured firewall a threat actor could still get in. If a threat actor gains access through some means you didnt calculate, you’d want the added difficulties that might deter the nefarious character.
3. A screened subnet is a type of network segmentation that includes subnetworks that expose externally facing systems - specifically when the handshake takes place on our network.
(other types of Network Segmentation: Users, Guest Network, IT Workstations, Serversby department, VoiP/Communications, Traditional Physical Security, Industrial Control systems, Customer Databases)
4. Cameras, ID card scanners, locked doors and biometrics are a few examples of Traditional Physical Security. these should be in their own network zone due to the potential risk of a physical breach can do more harm than a digital breach.