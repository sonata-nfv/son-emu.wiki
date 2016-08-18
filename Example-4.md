## Preparation

TBD

## Example 4: vTC service package

### Setup:
```
+--------+     +-------+     +--------+
| client <----->  vtc  <-----> server |
+--------+     +-------+     +--------+
```

### Step-by-step example:
```bash
# 1. (Terminal1) start the demo topology
sudo python src/emuvim/examples/sonata_y1_demo_topology_1.py

# 2. (Terminal2) push snort service package to dummy gatekeeper
son-push http://127.0.0.1:5000 -U sonata-vtc-service.son 
(alternative: curl -i -X POST -F package=@sonata-vtc-service.son http://127.0.0.1:5000/packages)

# 3. (Terminal2) instantiate snort service
son-push http://127.0.0.1:5000 -D last
(alternative: curl -X POST http://127.0.0.1:5000/instantiations -d "{}")

# 4. (Terminal2) start additional probing containers (iperf3 client and server)
son-emu-cli compute start -d dc2 -n client -i registry.sonata-nfv.eu:5000/sonata-iperf3-vnf
son-emu-cli compute start -d dc2 -n server -i registry.sonata-nfv.eu:5000/sonata-iperf3-vnf

# 5. (Terminal2) check if all containers are up
son-emu-cli compute list

# Output:
+--------------+-------------+-----------------------------------------------+-----------+---------------+----------+
| Datacenter   | Container   | Image                                         | eth0 IP   | eth0 status   | Status   |
+==============+=============+===============================================+===========+===============+==========+
| dc2          | vtc_vnf     | registry.sonata-nfv.eu:5000/sonata-vtc-vnf    | 10.0.10.1 | up            | running  |
+--------------+-------------+-----------------------------------------------+-----------+---------------+----------+
| dc2          | client      | registry.sonata-nfv.eu:5000/sonata-iperf3-vnf | 10.0.0.6  | up            | running  |
+--------------+-------------+-----------------------------------------------+-----------+---------------+----------+
| dc2          | server      | registry.sonata-nfv.eu:5000/sonata-iperf3-vnf | 10.0.0.8  | up            | running  |
+--------------+-------------+-----------------------------------------------+-----------+---------------+----------+

# 6. (Terminal2) connect probing containers to chain
son-emu-cli network add -src client:client-eth0 -dst vtc_vnf:input
son-emu-cli network add -src vtc_vnf:output -dst server:server-eth0
son-emu-cli network add -src server:server-eth0 -dst client:client-eth0

# X. (Terminal3)
docker attach mn.vtc_vnf
screen -r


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



```



### Stop
```bash
# (Terminal1) shutdown the emulator
containernet> exit
```