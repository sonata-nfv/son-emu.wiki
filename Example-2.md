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

```bash
# 1. package the service-project from the son-examples repository
son-package --project sonata-empty-service -n sonata-empty-service
```
Note: Download and package the example service like described [here](https://github.com/sonata-nfv/son-examples#packaging).


## Example 2: Empty demo service package

Deploy SONATA empty service package (from `son-examples`) and check if the containers are deployed correctly and the automatic chaining setup works.

Note: Download and package the example service like described [here](https://github.com/sonata-nfv/son-examples#packaging).

### Setup:
```
+--------+     +-------+     +--------+
|  vnf1  <-----> vnf2  <----->  vnf3  |
+--------+     +-------+     +--------+
```

### Step-by-step example:
```bash
# 1. (Terminal1) start the demo topology
sudo python src/emuvim/examples/sonata_y1_demo_topology_1.py

# 2. (Terminal2) push empty service package to dummy gatekeeper
son-push http://127.0.0.1:5000 -U sonata-empty-service.son 
(alternative: curl -i -X POST -F package=@sonata-empty-service.son http://127.0.0.1:5000/packages)

# 3. (Terminal2) instantiate snort service
son-push http://127.0.0.1:5000 -D last
(alternative: curl -X POST http://127.0.0.1:5000/instantiations -d "{}")

# 4. (Terminal2) check if all containers are up
son-emu-cli compute list

# Output:
+--------------+-------------+----------------------------------------------+-----------+---------------+----------+
| Datacenter   | Container   | Image                                        | eth0 IP   | eth0 status   | Status   |
+==============+=============+==============================================+===========+===============+==========+
| dc2          | empty_vnf2  | registry.sonata-nfv.eu:5000/sonata-empty-vnf | 10.0.0.6  | up            | running  |
+--------------+-------------+----------------------------------------------+-----------+---------------+----------+
| dc2          | empty_vnf3  | registry.sonata-nfv.eu:5000/sonata-empty-vnf | 10.0.0.10 | up            | running  |
+--------------+-------------+----------------------------------------------+-----------+---------------+----------+
| dc2          | empty_vnf1  | registry.sonata-nfv.eu:5000/sonata-empty-vnf | 10.0.0.2  | up            | running  |
+--------------+-------------+----------------------------------------------+-----------+---------------+----------+



# 5. (Terminal1) lets check the network config of one container
containernet>  empty_vnf2 ifconfig

# Output (shortened)
eth0      Link encap:Ethernet  HWaddr 02:42:ac:11:00:03  
          inet addr:172.17.0.3  Bcast:0.0.0.0  Mask:255.255.0.0
input     Link encap:Ethernet  HWaddr 36:b6:49:55:b2:00  
          inet addr:200.0.0.2  Bcast:200.0.0.255  Mask:255.255.255.0
lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
mgmt      Link encap:Ethernet  HWaddr 06:c6:4e:ce:98:db  
          inet addr:10.0.0.6  Bcast:10.255.255.255  Mask:255.0.0.0
output    Link encap:Ethernet  HWaddr 32:9c:0e:57:4a:d4  
          inet addr:201.0.0.1  Bcast:201.0.0.255  Mask:255.255.255.0

# 6. (Terminal1) verify that the chained connection between vnf1 and vnf2 works
containernet> empty_vnf1 ping -c 2 200.0.0.2

# Output
PING 200.0.0.2 (200.0.0.2): 56 data bytes
64 bytes from 200.0.0.2: icmp_seq=0 ttl=64 time=1.066 ms

# 7. (Terminal1) verify that the chained connection between vnf2 and vnf3 works
containernet> empty_vnf2 ping -c 2 201.0.0.2

# Output
PING 201.0.0.2 (201.0.0.2): 56 data bytes
64 bytes from 201.0.0.2: icmp_seq=0 ttl=64 time=0.964 ms

# 8. (Terminal1) shutdown the emulator
containernet> exit

```