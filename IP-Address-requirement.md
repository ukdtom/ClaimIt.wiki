# NOTE

Currently, the ClaimIt project supports IP V4 addresses only!

# Requirement

In order to claim a Plex Media Server (PMS), both the server itself, as well as the workstation trying to claim it, has to be on the same IP Net, as well as on a [Private Network](https://en.wikipedia.org/wiki/Private_network)

This means, that IP Address of both your PMS as well as the workstation has to be in the following range:

* 10.0.0.0 – 10.255.255.255
* 172.16.0.0 – 172.31.255.255
* 192.168.0.0 – 192.168.255.255	

If above is not so for your environment, or you are running IP V6, then you **MUST** run ClaimIT on the PMS server itself, and use **127.0.0.1** as the IP Address, when prompted for one

