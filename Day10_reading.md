Alexander Echols
23 Mar 2023

# VPC? We can own a cloud?

VPCs(Virtual Private Cloud(s)) are important for us to know as they are more abundant than I realized. If we are to be effective Network Engineers then we MUST know about all types of networks, and as VPCs are used regularly in conjunction with Virtual Public Clouds ( typically, but not always) these are networks that companies use (AWS, Google Cloud Platform, Microsoft Azure, etc…).

1. I am a little confused by the wording of the question. I’m gonna answer the best I can. Due to the fact that a VPC is housed on a public cloud, it has access to all those resources, therefor it can be used to provide many needs to the public.
2. In the publicly accessible part of a VPC one may run across web servers, load balancers & NAT gateways. On the private side we have database, application, and cache servers, as well as internal load balancers.
3. Some of the trade-offs are VPCs are more scalable, can be deployed hybridly, has better performance and security.

## Things I wanna know more about
### __Cloudflare:__ 
software that supports VPCs by providing a single plane of control for performance, security and other services including making sure layer 3 traffic is reliable.
### __Hybrid Cloud Architecture:__