
## Preparation

```bash
# 0. download test container images used for the examples
docker pull registry.sonata-nfv.eu:5000/sonata-empty-vnf
docker pull registry.sonata-nfv.eu:5000/sonata-iperf3-vnf
docker pull registry.sonata-nfv.eu:5000/sonata-snort-ids-vnf
```
or (if no access to SONATA registry):
```
docker pull mpeuster/sonata-empty-vnf
docker pull mpeuster/sonata-iperf3-vnf
docker pull mpeuster/sonata-snort-ids-vnf
```


## Example 1: Manually started VNFs

This example shows a very basic use case of the emulator. It does not use any pre-defined service package but shows how a user can manually start two VNF containers and connect (chain) them.

### Setup:
```
+--------+       +--------+
| client <-------> server |
+--------+       +--------+
```

### Step-by-step example:
```bash
# 1. (Terminal1) start the demo topology
sudo python src/emuvim/examples/sonata_y1_demo_topology_1.py

# 2. (Terminal2) add start two containers in dc2
son-emu-cli compute start -d dc2 -n client -i registry.sonata-nfv.eu:5000/sonata-empty-vnf
son-emu-cli compute start -d dc2 -n server -i registry.sonata-nfv.eu:5000/sonata-empty-vnf

# 3. (Terminal2) do the chain setup
son-emu-cli network add -b -src client:client-eth0 -dst server:server-eth0

# 4. (Terminal1) check if everything works
containernet> client ping -c2 server

# Output:
PING 10.0.0.4 (10.0.0.4): 56 data bytes
64 bytes from 10.0.0.4: icmp_seq=0 ttl=64 time=0.499 ms
64 bytes from 10.0.0.4: icmp_seq=1 ttl=64 time=0.080 ms
--- 10.0.0.4 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max/stddev = 0.080/0.289/0.499/0.210 ms

# 5. (Terminal1) shutdown the emulator
containernet> exit
``` 

## Example 2: Empty demo service package

Deploy SONATA empty demo service package (from `son-examples`) and check if the containers are deployed correctly and the automatic chaining setup works.

### Setup:
```
+--------+     +-------+     +--------+
|  vnf1  <-----> vnf2  <----->  vnf3  |
+--------+     +-------+     +--------+
```

TODO: Code

## Example 3: Snort IDS service package
Deploy Snort IDS service package (from `son-examples`), manually start additional probing containers (iperf client/server), and connect them to the deployed chain. Check if Snort VNF works correctly and monitors traffic sent between client and server container. 

### Setup:
```
+--------+     +-------+     +--------+
| client <-----> snort <-----> server |
+--------+     +-------+     +--------+
```

### Step-by-step example:
```bash
# 1. (Terminal1) start the demo topology
sudo python src/emuvim/examples/sonata_y1_demo_topology_1.py

# 2. (Terminal2) push snort service package to dummy gatekeeper
curl -i -X POST -F package=@sonata-snort-service.son http://127.0.0.1:5000/packages

# 3. (Terminal2) instantiate snort service
curl -X POST http://127.0.0.1:5000/instantiations -d "{}"

# 4. (Terminal2) start additional probing containers (iperf3 client and server)
son-emu-cli compute start -d dc2 -n client -i registry.sonata-nfv.eu:5000/sonata-iperf3-vnf
son-emu-cli compute start -d dc2 -n server -i registry.sonata-nfv.eu:5000/sonata-iperf3-vnf

# 5. (Terminal2) check if all containers are up
son-emu-cli compute list

# Output:
+--------------+-------------+--------------------------------------------------+-----------+---------------+----------+
| Datacenter   | Container   | Image                                            | eth0 IP   | eth0 status   | Status   |
+==============+=============+==================================================+===========+===============+==========+
| dc2          | vnf1        | registry.sonata-nfv.eu:5000/sonata-snort-ids-vnf | 10.0.0.2  | up            | running  |
+--------------+-------------+--------------------------------------------------+-----------+---------------+----------+
| dc2          | server      | registry.sonata-nfv.eu:5000/sonata-iperf3-vnf    | 10.0.0.8  | up            | running  |
+--------------+-------------+--------------------------------------------------+-----------+---------------+----------+
| dc2          | client      | registry.sonata-nfv.eu:5000/sonata-iperf3-vnf    | 10.0.0.6  | up            | running  |
+--------------+-------------+--------------------------------------------------+-----------+---------------+----------+

# 6. (Terminal2) connect probing containers to chain
son-emu-cli network add -b -src client:client-eth0 -dst vnf1:input
son-emu-cli network add -b -src vnf1:output -dst server:server-eth0

# 7. (Terminal1) verify that client can connect to server through IDS VNF
containernet>  client ping -c20 server

# Output:
PING 10.0.0.8 (10.0.0.8): 56 data bytes
64 bytes from 10.0.0.8: icmp_seq=0 ttl=64 time=0.130 ms
... and so on ...

# 8. (Terminal1) verify that the Snort IDS investigated our ping traffic
containernet> vnf1 cat /snort-logs/10.0.0.8/ICMP_ECHO_REPLY

# Output:
...
07/18-13:05:52.868254 10.0.0.8 -> 10.0.0.6
ICMP TTL:64 TOS:0x0 ID:37987 IpLen:20 DgmLen:84
Type:0  Code:0  ID:28  Seq:19  ECHO REPLY
=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+

# 9. (Terminal1) shutdown the emulator
containernet> exit


```