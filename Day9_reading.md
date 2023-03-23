Alexander Echols.
22 Mar 2023

# Traffic Mirroring (Who is watching whom?)

This seems pretty important as we want to know who is on our network and we want to know what they are doing. If we have no idea as to who is on the network then how can we be sure there are no nefarious actors on said network.
1. The differences between SPAN and TAP are that SPAN seems to work by monitoring a specific(or a range of) port(s), is less costly to implement, is the only way to capture intra-switch traffic & can be implemented remotely. TAP on the otherhand is a hardware device that is implemented through a cabled connection to monitor network traffic between connected hosts, actually watches for hardware errors as well. 
2. We will use switches, routers, etc to support network traffic mirroring
3. One could use mirroring to monitor who is attempting to log in to your network, if you see a bunch of attempts that keep using the wrong credentials it can be a sign that someone is attempting to hack your network.
4. The legal and ethical considerations of network traffic mirroring apply when mirroring traffic that is part of a network that doesn’t belong to you or if you do not have the authorization to access that network. 

# __Things I wanna know more about:__
Drawbacks include: 
* signigicant CPU resource consumtion
* Risk of dropped packets(media errors)
* since the SPAN process doesn't have priorityif there is traffic at the switch level port mirroring is likely to drop traffic
* passive TAP or an eternet repeater ("hub") may be a better choice depending on the case