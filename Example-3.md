## ATTENTION: This example deprecated!
This example is deprecated and does not work anymore. We keep it here for inspiration.

## Preparation

```bash
# 0. download test container images used for the examples
docker pull sonatanfv/sonata-empty-vnf
docker pull sonatanfv/sonata-iperf3-vnf
docker pull sonatanfv/sonata-snort-ids-vnf
```

```bash
# 1. package the service-project from the son-examples repository
son-package --project sonata-snort-service-emu -n sonata-snort-service
```
Note: Download and package the example service like described [here](https://github.com/sonata-nfv/son-examples#packaging).


## Example 3: Snort IDS service package
Deploy Snort IDS service package (from `son-examples`), manually start additional probing containers (iperf client/server), and connect them to the deployed chain. Check if Snort VNF works correctly and monitors traffic sent between client and server container. 

### Setup:
```
+--------+     +-------+     +--------+
| client <-----> snort <-----> server |
+--------+     +-------+     +--------+
```

### Step-by-step example:
Alternative for step 2-3: use the son-access tool: 
see [here](https://github.com/sonata-nfv/son-emu/wiki/Dummy-Gatekeeper-API)

```bash
# 1. (Terminal1) start the demo topology
sudo python src/emuvim/examples/sonata_y1_demo_topology_1.py

# 2. (Terminal2) push snort service package to dummy gatekeeper
curl -i -X POST -F package=@sonata-snort-service.son http://127.0.0.1:5000/packages

# 3. (Terminal2) instantiate snort service
curl -X POST http://127.0.0.1:5000/instantiations -d "{}"

# 4. (Terminal2) start additional probing containers (iperf3 client and server)
son-emu-cli compute start -d dc2 -n client -i sonatanfv/sonata-iperf3-vnf
son-emu-cli compute start -d dc2 -n server -i sonatanfv/sonata-iperf3-vnf

# 5. (Terminal2) check if all containers are up
son-emu-cli compute list

# Output:
+--------------+-------------+--------------------------------------------------+-----------+---------------+----------+
| Datacenter   | Container   | Image                                            | eth0 IP   | eth0 status   | Status   |
+==============+=============+==================================================+===========+===============+==========+
| dc2          | snort_vnf   | sonatanfv/sonata-snort-ids-vnf                   | 10.0.0.2  | up            | running  |
+--------------+-------------+--------------------------------------------------+-----------+---------------+----------+
| dc2          | server      | sonatanfv/sonata-iperf3-vnf                      | 10.0.0.8  | up            | running  |
+--------------+-------------+--------------------------------------------------+-----------+---------------+----------+
| dc2          | client      | sonatanfv/sonata-iperf3-vnf                      | 10.0.0.6  | up            | running  |
+--------------+-------------+--------------------------------------------------+-----------+---------------+----------+

# 6. (Terminal2) connect probing containers to chain
son-emu-cli network add -b -src client:client-eth0 -dst snort_vnf:input
son-emu-cli network add -b -src snort_vnf:output -dst server:server-eth0

# 7. (Terminal1) verify that client can connect to server through IDS VNF
containernet>  client ping -c20 server

# Output:
PING 10.0.0.8 (10.0.0.8): 56 data bytes
64 bytes from 10.0.0.8: icmp_seq=0 ttl=64 time=0.130 ms
... and so on ...

# 8. (Terminal1) verify that the Snort IDS investigated our ping traffic
containernet> snort_vnf cat /snort-logs/10.0.0.8/ICMP_ECHO_REPLY

# Output:
...
07/18-13:05:52.868254 10.0.0.8 -> 10.0.0.6
ICMP TTL:64 TOS:0x0 ID:37987 IpLen:20 DgmLen:84
Type:0  Code:0  ID:28  Seq:19  ECHO REPLY
=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+=+



```


### Extension:

Instead of closing the emulator you can also do some `iperf3`-based experiments, like described in the following:

```bash
# 9. (Terminal1) Start iperf3 server in server container
containernet> server iperf3 -s &

# 10. (Terminal1) Start iperf3 client and send TCP traffic for 10 seconds
containernet> client iperf3 -c 10.0.0.8 -t 10

# Output:
[ ID] Interval           Transfer     Bandwidth       Retr
[  4]   0.00-10.00  sec  11.1 GBytes  9.53 Gbits/sec  407             sender
[  4]   0.00-10.00  sec  11.1 GBytes  9.52 Gbits/sec                  receiver

# Note: The high transfer rate is caused by the fact that we didn't specify any artificial link delay in our demo topology.

# 11. (Terminal1) The snort logs for the iperf traffic can be found in:
containernet> snort_vnf ls /snort-logs/10.0.0.6

# Output:
ICMP_ECHO  TCP:50204-5201  TCP:50205-5201

```

### Extension II (Y1 demo example):

This extension should showcase how a possible demo could look like. The story is:

1. Start the Snort VNF with simple rules (e.g. alert for SSH connections on tcp:22)
2. Argue: This is not sufficient, people might try for SSH on other ports, we want also detect these attempts
3. Modify the Snort rules at runtime (add rule that checks for SSH in the packet content)
4. Show that the updated VNF can detect SSH on all ports now


```bash
# (Terminal 3) Attach to VNF container to monitor alerts
docker exec -it mn.snort_vnf /bin/bash
tail -f /snort-logs/alert

# (Terminal 1) Try a normal SSH connection on port 22
client ssh server

# (Terminal 3) Output:
[**] [1:9999998:1] Attention! Some bad guy wants to SSH into your network (tcp:22)! [**] [Priority: 0] {TCP} 10.0.0.6:37990 -> 10.0.0.8:22

# (Terminal 1) Lets try SSH on another port
server ncat -k -l 12345 & 
client ssh -o ConnectTimeout=1 -p 12345 server

# (Terminal 3) No output! We don't detect it. Lets add a rule to our Snort config to do DPI-based detection
vim /etc/snort/snort.conf
# uncomment last line:
alert tcp any any -> any any (msg:"Attention! Some bad guy wants to SSH into your network!";content:"SSH-";sid:9999999;rev:1)
# save, restart snort and start monitoring again
sh restart_snort.sh 
tail -f /snort-logs/alert

# (Terminal 1) Lets try SSH on another port again
client ssh -o ConnectTimeout=1 -p 12345 server

# (Terminal 3) Now we detect SSH connections an any port:
[**] [1:9999999:1] Attention! Some bad guy wants to SSH into your network! [**] [Priority: 0] {TCP} 10.0.0.6:60131 -> 10.0.0.8:12345

```

### Stop
```bash
# (Terminal1) shutdown the emulator
containernet> exit
```