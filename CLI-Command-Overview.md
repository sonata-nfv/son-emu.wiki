
This page summarized available son-emu-cli commands.

| Command/Example | Description |
| --- | --- | --- |
| `son-emu-cli datacenter` | | 
| `son-emu-cli datacenter list` | List all data centers of running topology | 
| `son-emu-cli datacenter status -d <dc-label>` | Get status data of DC <dc-label> | 
| `son-emu-cli compute` |  |
| `son-emu-cli compute start -d DC1 -n vnf1` | Start a container vnf1 in DC1, returns the status info of the container |
| `son-emu-cli compute start -d DC1 -n vnf1 -i firewall -c ./start.sh ` | start Docker image 'firewall' with startup script './start.sh' ' |
| `son-emu-cli compute start -d DC1 -n vnf1 --image ubuntu --net '(id=input,ip=10.0.0.123/8)'` | More options: define id, ip per interface (eg. specify interface options defined in descriptor) |
| `son-emu-cli compute start -d DC1 -n vnf1 --image ubuntu --net '(id=input,ip=10.0.0.123/8),(id=output1,ip=11.0.0.123/24),(id=output2,ip=12.0.0.123/8)'` | Multiple interfaces |
| `son-emu-cli compute stop -d DC1 -n vnf1` | Stop container vnf1 |
| `son-emu-cli compute list` | List info about all running containers |
| `son-emu-cli compute status -d DC1 -n vnf1` | Get status info of vnf1  |
|`son-emu-cli compute xterm vnf1 vnf2`| start an xterm window that attaches to the CLI of the vnf docker container (does not work yet when accessing son-emu running in an isolated VM)|
| --- | --- |
| `son-emu-cli network`| |
| `son-emu-cli network add -src vnf1:intf1 -dst vnf2:intf2 -w delay` | Setup a directional path from vnf1, interface 1 to vnf2, interface 2 (this sets the openflow entries in the datacenters' switches accordingly). Calculates the shortest path with metric specified in -w (should be given as Link parameter during topology definition) |
| `son-emu-cli network add -src vnf1:intf1 -dst vnf2:intf2 -b` | Setup a bidirectional path from vnf1, interface 1 to vnf2, interface 2 (this sets the openflow entries in the datacenters' switches accordingly). |
| --- | --- |
| `son-emu-cli monitor` ||
| `son-emu-cli monitor setup_metric -vnf vnf1:intf1 --metric tx_packets` | Initializes son-emu to export port statistics of vnf 'vnf1', interface 'intf1' to a Prometheus push gateway. Possible metrics: tx_bytes, rx_bytes, rx_packets, tx_packets|
| `son-emu-cli monitor stop_metric -vnf vnf1:intf1 --metric tx_packets` | Stops the export of previously started metrics|
| `son-emu-cli monitor setup_flow -vnf vnf1:input --metric tx_packets --cookie 10` | Export to a Prometheus pushgateway the transmitted packets count of the flow with cookie = 10.  The monitored flow inputs to the port where the interface 'input' of 'vnf1' is connected to|
| `son-emu-cli monitor stop_flow -vnf vnf1:input --metric tx_packets --cookie 10` | Stop exporting the transmitted packets count of the flow with cookie = 10. The monitored flow inputs to the port where the interface 'input' of 'vnf1' is connected to|