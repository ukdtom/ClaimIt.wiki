**Note: The ClaimIt project currently supports IPv4 addresses only!**

# Requirement

In order to claim a Plex Media Server (PMS), both the server itself, as well as the workstation trying to claim it, must be on the same sub net, as well as on a [Private Network](https://en.wikipedia.org/wiki/Private_network)

This means, that both your PMS as well as the workstation it is running on, must have an IP Address within the following ranges:

* 10.0.0.0 – 10.255.255.255
* 172.16.0.0 – 172.31.255.255
* 192.168.0.0 – 192.168.255.255	

If your IP Address does not fall within the above address ranges, or you are running IPv6, then you **MUST** run ClaimIT on the PMS server itself and use **127.0.0.1** as the IP Address, when prompted.

# Error Messages

1. 401 this usually means your server is already claimed or it may signify that your current IP address does not comply with the requirements outlined above.

