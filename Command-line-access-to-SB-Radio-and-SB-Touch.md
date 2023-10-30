## Firmware version 7.x:

You may need to use **legacy algorithms and ciphers** to log in or for secure copying:<br>
- **log in:**<br>`ssh -o KexAlgorithms=+diffie-hellman-group1-sha1 -c aes256-cbc root@deviceIPaddress`<br><br>
- **secure copy:**<br>`scp -o KexAlgorithms=+diffie-hellman-group1-sha1 -c aes256-cbc /path/to/file root@deviceIPaddress:/path/to/folder_on_device/`<br>

<br>

## Firmware version 8.x:

I'm not sure you still need to use the above options for SB Radio/SB Touch devices running firmware versions 8.x.<br><br>
But you may need to use the `-O` option with `scp` if copying files/folders to the SBRadio/Touch returns an error like `subsystem request failed on channel 0`. I think it's supposed to force the use of the legacy SCP protocol for file transfers instead of the SFTP protocol.<br><br>

- **secure copy:**<br>`scp -O /path/to/file root@deviceIPaddress:/path/to/folder_on_device/`<br>
<br><br>