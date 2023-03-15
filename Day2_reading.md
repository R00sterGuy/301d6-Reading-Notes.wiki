Alexander Echols
13 Mar 2023

# Port Scanner (I always feel like someone is watching me!!!)
A port scanner is a program used to check network ports to see if they are open, closed, or filtered. They are a useful tool in determining network and connectivity issues. They are also used by attackers to find possible access points and determin the types of devices on a network.
1. A Port is a Virtual location where networking communication starts and ends. There are two types of ports known as 
2. A port scanner will send a packet of network data to a port in order to check the status.
3. The possible responses are open (Accepted, meaning The computer says “Whats up, I’m accessible as an entryway with no door”), Closes (Not Listening, meaning in use. Computers says “oh, I'm sorry but someone is using that port right now”(Ships voice from Hitchhiker's Guide to the Galaxy)), and Filtered (Dropped, meaning blocked. Computer says… NOT A SINGLE THING!!!!!!! It gives us the silent treatment)
4. TCP(Transmission Control Protocol) is more orderly, sends packets in order, checks for errors, and uses the 3 way handshake to confirm successful packet delivery, while UDP(user datagram protocol) is less orderly, it doesn’t check for errors, is faster (so better for video streaming of any kind), is a connectionless protocol (only sends data, if you miss a packet, you will not see it again)

## Common Ports
* Telnet -23- provides access to virtual terminals specifically for remote sessions on a local area network.
* SSH -22- used to operate securely over unsecured networks
* DNS-53- responsible for attaching names to IP addresses
* SMTP-25- used to securely send, receive, and relay outgoing email 
* HTTP-80- responsible for communications to web servers from web browsers.
* HTTPS-443- responsible for communications to web servers that are secure.

**used Wikipedia as research and checked my understanding with ChatGPT.

# Things I wanna know more!!!
Nmap - one of the most popular port scanners, provides Port Scanning Techniques
Port Scanning Techniques:
Ping Scanner - simplest version of a port scan, looking for any ICMP(Internet Control Message Protocol) echo requests or replies to indicate the target is alive.
TCP Half Open - SYN Scan, fast & sneaky way to find potential open ports on a target device, harder to detect as it never fully completes the TCP 3 way-handshake. Default scan in NMAP
TCP Connect - Same as above accept it completes the handshake, not as utilized as it is noisier.
UDP - Slower than TCP scans, used for DNS exfiltration. Works best when using a specific payload to the target. 
Stealth Scanning
