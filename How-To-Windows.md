Download the claimIt.exe file to your Windows machine from [Latest Releases](https://github.com/ukdtom/ClaimIt/releases/latest).

Please read the whole page before you begin, including the notes at the bottom of the page, thanks.

---

After downloading the ClaimIt.exe for Windows, locate the file on your system and then double click on it to open the program.

You should be greeted with a window as shown in the following image.

![](https://github.com/ukdtom/ClaimIt/blob/master/Wiki/Windows/Claimit.exe.png)

To use the program type in the following details:

1. **plex.tv login name** - _enter your Plex account login name here_.
2. **plex.tv password** - _enter your Plex account password here_.
3. **plex.tv password repeated** - _re-enter your Plex account password here_.
4. **IP address of your Plex Media Server** - _enter your Plex Media Server's IP address here_.

After entering the required details, click on the ClaimIt button.

---

**Note:** Your IP Address should look something like this `192.168.0.22`. There is no need to add the Plex port number to the IP address EG: `192.168.0.22:32400`.

**Note:** If you are claiming PMS on a NAS, you must enter the IP Address of the NAS and not your PC IP Address.

**Note:** If your Plex Media Server is on a remote machine, you should upload the file to the remote machine and use the local IP Address of the machine running PMS. When running the script directly on the remote PMS server itself, enter an IP address of `127.0.0.1`.

**Note:** If running this on the PMS server itself, it is recommended that you use `127.0.0.1` as the IP address.

**Note:** If running the Windows .exe, then the .Net 4.5 runtime is required. You may be prompted to install the .Net runtime before you are able to run the claimIt.exe file.

**Note:** If you receive a 401 error message (as shown in the image above), this may be due to your server being already claimed.

**Note:** If you recieve any other error message, then please see the [Errors and Troubleshooting](https://github.com/ukdtom/ClaimIt/wiki/Errors-and-Troubleshooting) page.