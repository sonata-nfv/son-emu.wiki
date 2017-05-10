# Execute code inside the VNFs
In order to execute CLI commands inside a deployed Docker VNF in son-emu, different options exist:
* execute the CLI command from the containernet prompt in son-emu.  
`containernet> vnf_name command`  

* A terminal window can be started for a VNF using the Docker CLI:  
`docker exec -it vnf_name /bin/bash`

* An xterm terminal window can be started by using son-cli:
`son-monitor xterm -n vnf_name1 vnf_name2`  

* An xterm window can be started via the REST API of son-emu:
`GET http://<son-emu-rest-api>/restapi/monitor/term`

* By double-clicking on a VNF in the son-emu dashboard, a call to the son-emu REST api described above is done.  
xterm windows can be forwarded using X11. The detailed configuration is described below.

## X11 settings for forwarding xterm windows
Inside the SONATA SDK VM, a started xterm window can be forwarded using X11.
## SONATA SDK VM settings

## Host settings:
* Windows:  
An X server needs to be running, eg. Xming Server  
The ip address of the SONATA VM must be allowed to connect to Xming by adding the ip to: `C:\Program Files\xming\X0.hosts`
* Linux: 