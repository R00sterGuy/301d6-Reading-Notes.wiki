Alexander Echols
19 Mar 2023

# Computer Network - AAA (Authentication, Authorization, and Accounting)
Why is it important? Because we have interactions of all kinds on the internet and we need to be sure of who we are talking to, that they are honest about their intent, and they are allowed to have access to the information they seek. The only way we can answer all of these questions is to understand the AAA implementation of computer networking
1. Explain 
    * Authentication: Who is allowed to use the network, usually done with a username and password. Just like when you go to costco you have to show that you are allowed to be there with the use of their customer ID cards
    * Authorization: What they are allowed to do. At cosco you as a customer are allowed to shop there, but unless you are an employee you are not “Authorized” to change how things are stocked.
    * Accounting: monitor and verify actions while on the network. While shopping at costco, cameras watch and make sure you don’t do anything you are not allowed to do.
2. In the event that the ACS (access control server) fails to authenticate a user during AAA implementation, the admin should configure a back up authentication method I.E. the local database of the device itself.
3. The role of the NAS(Network Access Server) in ACS seems to be that of a messenger. NAS will send an authentication request to an ACS server, depending on the creditials of the device making the request, the server will then allow or deny access. 
### NAS sends the request
    NAS=====>ACS
### ACS checks permissions
    ACS======>permissions
### ACS sends the info or a denal back
    ACS======>NAS

# __RADIUS Concepts:__

RADIUS ( Remote Authentication Dial-in User Service) is a protocol that centralizes AAA management for users that utilize WI-FI, VPNs or other network services. As aspiring network engineers, it is wise to have an understanding of how various services over the network we administer talk to one another.
1. With RADIUS one can have the convenience of centralized management, making it easy for admins to admin and it improves security of the network. RADIUSs ability to handle large numbers of users and devices makes it scalable. Has strong authentication methods. RADIUSs policies  are customizable(based on roles, locations, etc) 
2. RADIUS stands for “Remote Authentication Dial-in User Service” and it is a networking protocol one uses to centralize AAA management over a network that is running Remote access software.
3. RADIUS obfuscates(meaning: to obscure) passwords using a shared secret created by the MD5(Message Digest 5) and SHA1(hashing algorithm). 

## Things I wanna know more about.
Kerberos: the software not the 3 headed mythical creature. 
MSCHAP Request: 
