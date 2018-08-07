## ATTENTION: This example deprecated!
This example is deprecated and does not work anymore. We keep it here for inspiration. No working vTC VNF for Docker containers is available anymore.

## Preparation

```bash
# 0. download test container images used for the examples
docker pull sonatanfv/sonata-iperf3-vnf
docker pull sonatanfv/sonata-vtc-vnf
```

```bash
# 1. package the service-project from the son-examples repository
son-package --project sonata-vtc-service-emu -n sonata-vtc-service
```
Note: Download and package the example service like described [here](https://github.com/sonata-nfv/son-examples#packaging).


Sources:
* Service: [son-examples/service-projects](https://github.com/sonata-nfv/son-examples/tree/master/service-projects/sonata-vtc-service-emu)
* VNF: [son-examples/vnfs](https://github.com/sonata-nfv/son-examples/tree/master/vnfs/sonata-vtc-vnf-docker)

## Example 4: vTC service package

### Setup:
```
+--------+     +-------+     +--------+
| client ------>  vtc  ------> server |
+--------+     +-------+     +--------+
     ^                           |
     '---------------------------'
```

Attention: The vTC VNF forwards traffic only in ONE DIRECTION. This makes it necessary to add an additional SDN rule for the backward path between server and client container.

### Step-by-step example:
Alternative for step 2-3: use the son-access tool: 
see [here](https://github.com/sonata-nfv/son-emu/wiki/Dummy-Gatekeeper-API)

```bash
# 1. (Terminal1) start the demo topology
sudo python src/emuvim/examples/sonata_y1_demo_topology_1.py

# 2. (Terminal2) push snort service package to dummy gatekeeper
curl -i -X POST -F package=@sonata-vtc-service.son http://127.0.0.1:5000/packages

# 3. (Terminal2) instantiate snort service
curl -X POST http://127.0.0.1:5000/instantiations -d "{}"

# 4. (Terminal2) start additional probing containers (iperf3 client and server)
son-emu-cli compute start -d dc2 -n client -i sonatanfv/son-emu-sap
son-emu-cli compute start -d dc2 -n server -i sonatanfv/son-emu-sap

# 5. (Terminal2) check if all containers are up
son-emu-cli compute list

# Output:
+--------------+-------------+-----------------------------------------------+-----------+---------------+----------+
| Datacenter   | Container   | Image                                         | mgmt IP   | mgmt status   | Status   |
+==============+=============+===============================================+===========+===============+==========+
| dc2          | vtc_vnf     | sonatanfv/sonata-vtc-vnf                      | 10.0.10.1 | up            | running  |
+--------------+-------------+-----------------------------------------------+-----------+---------------+----------+
| dc2          | client      | sonatanfv/sonata-iperf3-vnf                   | 10.0.0.6  | up            | running  |
+--------------+-------------+-----------------------------------------------+-----------+---------------+----------+
| dc2          | server      | sonatanfv/sonata-iperf3-vnf                   | 10.0.0.8  | up            | running  |
+--------------+-------------+-----------------------------------------------+-----------+---------------+----------+

# 6. (Terminal2) connect probing containers to chain (attention: backward direction needs a separated path!)
son-emu-cli network add -src client:client-eth0 -dst vtc_vnf:input
son-emu-cli network add -src vtc_vnf:output -dst server:server-eth0
son-emu-cli network add -src server:server-eth0 -dst client:client-eth0

# 7. (Terminal3) attach to vTC container to monitor its outputs
docker attach mn.vtc_vnf
screen -r

# 8. (Terminal1) send test traffic through vTC

containernet> server iperf3 -s &
# Output:
-----------------------------------------------------------
Server listening on 5201
-----------------------------------------------------------

containernet>  client iperf3 -c 10.0.0.8 -t 10
# Output:
Connecting to host 10.0.0.8, port 5201
[  4] local 10.0.0.6 port 53173 connected to 10.0.0.8 port 5201
[ ID] Interval           Transfer     Bandwidth       Retr  Cwnd
[  4]   0.00-1.00   sec   573 KBytes  4.68 Mbits/sec  108   2.83 KBytes       
[  4]   1.00-2.00   sec   171 KBytes  1.40 Mbits/sec   36   1.41 KBytes       
[  4]   2.00-3.00   sec  0.00 Bytes  0.00 bits/sec    4   2.83 KBytes       
[  4]   3.00-4.00   sec   713 KBytes  5.84 Mbits/sec  143   2.83 KBytes       
[  4]   4.00-5.00   sec  2.82 MBytes  23.7 Mbits/sec  453   4.24 KBytes       
[  4]   5.00-6.00   sec  4.14 MBytes  34.7 Mbits/sec  677   2.83 KBytes       
[  4]   6.00-7.00   sec   218 KBytes  1.78 Mbits/sec   41   2.83 KBytes       
[  4]   7.00-8.00   sec   889 KBytes  7.29 Mbits/sec  174   2.83 KBytes   
[  4]   9.00-10.00  sec   246 KBytes  2.02 Mbits/sec   35   5.66 KBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bandwidth       Retr
[  4]   0.00-10.00  sec  12.4 MBytes  10.4 Mbits/sec  2206             sender
[  4]   0.00-10.00  sec  12.3 MBytes  10.3 Mbits/sec                  receiver

# Output vTC (Terminal 3):
Forwarded 1514 bytes packet
Forwarded 255 bytes packet
139 pps


```



### Stop
```bash
# (Terminal1) shutdown the emulator
containernet> exit
```