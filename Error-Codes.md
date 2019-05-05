On this page, you'll find some errors, that can be produced when running ClaimIt

# 401

Error 401 means access denied, and is most likely shown due to either the server is already claimed by a user, or you are not using an IP Address allowed by Plex for claiming a server

### Already claimed

To see if your server is already claimed, you need to follow this:
https://support.plex.tv/articles/204281528-why-am-i-locked-out-of-server-settings-and-how-do-i-get-in/

### IP Address allowed to claim

Plex will only allow you to claim a server, if you are using what is known as [Private Address Space](https://en.wikipedia.org/wiki/Private_network) for both your server and your workstation.
After the Claim, you can access from everywhere.

So if you are not using [Private Address Space](https://en.wikipedia.org/wiki/Private_network) then run this on the server itself, and when asked for an IP Address, enter `127.0.0.1`

