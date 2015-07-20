# Welcome to the home-controller wiki
## Deploy and installation instructions
You can use the fabric file to deploy the application in a remote server (e.g. a raspberry) using the command:

`fab deploy` 

from your sources folder.

_First remember to change the user and destination IP address, and to enable sshd on the remote server_

### Enable auto start
Once deployed you can copy the file 

`init.d/home-controller` 

into 

`/etc/init.d/` 

folder on server

Then use the command 

`update-rc.d home-controller defaults`

in order to enable auto-start.