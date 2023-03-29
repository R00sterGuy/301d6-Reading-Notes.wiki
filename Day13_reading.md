Alexander Echols
26 Mar 2023

# Active Directory, who's using it and why?

The reason this is important is because if we want to control Windows Domains we need to be able to use Active Directory, ya see, Active Directories core service is known as AD DS(or Active Directory Domain Services).

1. Active Directory is a centralized database built by microsoft for use in Domain Networks. Here are the 5 primary services it provides.
    * First as listed above, we have the Active Directory Domain Services.
    * Second: Active Directory Lightweight Directory Services (AD LDS)
    * Third: Active Directory Certificat Services
    * Forth: Active Directory Federation Services
    * Fifth: Active Directory Rights Management Services
2. A “domain” is a local group of network connected objects(computers). Forest and Tree are both comprised of “domains” however “Forests” consist of domains that have a common schema, config, and global catalog. “Trees” on the otherhand are domains grouped together in a contiguous namespace.
3. Objects can be grouped into a domain by having them in the same active domain, however, you can group those domains by having them in a “Tree” ( common DNS root name) or in a “Forest” (which is a share of trees with a common schema, global catalog, and directory configs)
4. Well Dad!!!!! You can use an active directory to easily log into your username from any device on the directory.  

## Things I wanna know more:
