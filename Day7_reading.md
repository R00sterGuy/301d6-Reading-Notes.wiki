Alexander Echols
19 Mar 2023

# NGINX, What is it good for?
Why is this important? It would seem that NGINX is one of(if not the) best web servers we can use. This is important because web servers are designed out the gate to only handle a few hundred connections and we typically need to be able to handle thousands of connections regularly. We need to utilize software that can work as a proxy server and a load balancer to combate this limitation.

1. Common use cases for NGINX  are a load balancer and proxy server, to handle and direct traffic to slower servers. Also placed between clients & a second web server NGINX can act as an SSL/TLS terminator or web accelerator - according to the reading - 
2. NGINX can Compress data to make it take up less traffic space, cache content to reduce the need to access disk-based storage for every request.
3. The way we pronounce “NGINX” is “engine x” - according to Wikipedia - and on organization would want to use this to expand the amount of people (devices) that can reach their organization.


## Things I wanna know more about.
__C10k problem__ - (Wikipedia) - the problem of optimizing network sockets to handle a large number of clients at the same time. Typically a web server is designed to handle a few hundred connections at a time, thus can become overwhelmed (spoiler alert!!!! More than a few hundred people want to connect to the internet and most web servers regularly). To answer this issue we need a combination of “hardware and software optimizations” - according to GPT - “ using multiple CPU cores, optimizing network I/O, and using asynchronous event-driven programming techniques” Fun fact NGINX(and Apache, though to a lesser degree) are some software that have been designed to address the C10k problem