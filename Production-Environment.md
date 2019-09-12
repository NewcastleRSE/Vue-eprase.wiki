The production server is managed and maintained by a third-party NHS services provider - SCC. The server is accessible only within HSCN, the NHS national digital network.

Access has been provided for Mark Turner and Rebecca Osselton, all other users will not be able to connect.

Full connection setup details are provided by SCC, but once setup is complete the steps are as follows.

1. Open the Secure Pulse app and enter your email address
2. Open the RSA Token app on your phone and enter your four-digit PIN number
3. Enter the randomly generated token created by the app into the Secure Pulse login screen
4. Click connect and wait for Secure Pulse to confirm the connection attempt

When connected your machine appears on HSCN and is therefore disconnected from the outside world - including access to internet services. Be prepared for this by opening any websites or guides in advanced of creating a connection.

To connect to the production server, open a new command-line shell and use the following connection string.
```
ssh <scc-username>@192.168.241.18
```
Authentication is done via a password, which is unique to each user and provided during setup by SCC.

Once connected, elevate your user privileges by running `sudo -i`. This then prompts for your user password, which is the same as the one used for the SSH connection.