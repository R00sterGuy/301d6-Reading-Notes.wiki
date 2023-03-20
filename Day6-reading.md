Alexander Echols
18 Mar 2023

# NATurally we want to know more about NAT!!!

Why is this important? As network administrators we are tasked with maintaining a network, one of the issues with that is the sheer volume of people that will want to access this network. Utilizing Network Address Translation (or NAT) can help to handle the amount of devices(people) that will want to access this network.

1. The main purpose for implementing NAT on a network would be to allow multiple devices the ability to access the internet with a single public IP address that is then translated into multiple private IP addresses inside the internal network. 
2. The layer of the OSI model that NAT typically functions at is the 3rd (or Network) layer. I believe it could also be on the 4th layer if it happens to be functioning at a firewall on the transport layer.
3. When NAT runs out of available addresses it drops the packets and sends an ICMP(Internet Control Message Protocol) host unreachable packet instead.
4. Some of the disadvantages of NAT are;
 * Translation results in switching path delays: as a NAT device passes packets through, it has to has to change the IP address and/or the port number, this extry step can cause an increase in latency and/or slower network performance.
 * Certain applications will not function while Nat is enabled: often times applications have IP addresses/port numbers in there protocols, if these applications are expecting a specific port number or ip address and NAT changes these values they can cause the application to fail.
 * Complicates tunneling protocols such as IPsec: NAT can break the security protocols IPsec uses to establish secure connections because NAT changes IP addresses or port numbers.
 * As a router is a network layer device, it shouldn’t tamper with port numbers (which is a transport layer issue), however NAT requires the tampering of port numbers

## Things I wanna know more about.
NAT inside & outside addresses
 1. Inside - addresses that must be translated
    * Inside Local Address: how a host (device) is seen from inside the local network. Private IP address
    * Inside Global Address: an IP address that represents one or more inside local IPs to the outside world
 2. Outside - addresses not under control of the organization. 
    * Outside Local Address: the actual IP address of the destination host in a local network after it has been translated.
    * Outside Global Addresses: how the outside host is seen from the outside network. IP of outside destination pre-translation.
3. The 3 ways to configure NAT:
 * Static - one to one mapping of private/public or local/global IP addresses, typically a web hosting functionality. 
 * Dynamic - maps a range of private ip addresses to a smaller range of public ip addresses. - (Chat GPT. I had trouble understanding how it was written in the reading)
 * Port Address Translation(PAT) - uses a specific port number for each device this way a bunch of devices can use the same IP address as the router will differentiate each device via a specific port number.

