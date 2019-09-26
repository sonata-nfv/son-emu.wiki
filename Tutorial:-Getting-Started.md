**This site is not finished yet**

1. create NSDs and VNFDs and package
2. define topology
3. run topology
4. on-board package and instatiante
5. possibly check deployment
6. possibly setup chaining
7. test
8. exit

This example shows how to use son-emu/vim-emu and how to manually deploy some example network service and chain their VNFs.

## Service:
```
+--------+       +--------+
| vnf0   <------->  vnf1  |
+--------+       +--------+
```
Both deployed VNFs are based on an empty `ubuntu:trusty` Docker container.

## Topology definition
```python
import logging
from mininet.log import setLogLevel
from emuvim.dcemulator.net import DCNetwork
from emuvim.api.rest.rest_api_endpoint import RestApiEndpoint
from emuvim.api.tango import TangoLLCMEndpoint

logging.basicConfig(level=logging.DEBUG)
setLogLevel('info')  # set Mininet loglevel
logging.getLogger('werkzeug').setLevel(logging.DEBUG)
logging.getLogger('5gtango.llcm').setLevel(logging.DEBUG)


def create_topology():
    net = DCNetwork(monitor=False, enable_learning=True)
    # create two data centers
    dc1 = net.addDatacenter("dc1")
    dc2 = net.addDatacenter("dc2")
    # interconnect data centers
    net.addLink(dc1, dc2, delay="20ms")
    # add the command line interface endpoint to the emulated DC (REST API)
    rapi1 = RestApiEndpoint("0.0.0.0", 5001)
    rapi1.connectDCNetwork(net)
    rapi1.connectDatacenter(dc1)
    rapi1.connectDatacenter(dc2)
    rapi1.start()
    # add the 5GTANGO lightweight life cycle manager (LLCM) to the topology
    llcm1 = TangoLLCMEndpoint("0.0.0.0", 5000, deploy_sap=False)
    llcm1.connectDatacenter(dc1)
    llcm1.connectDatacenter(dc2)
    # run the dummy gatekeeper (in another thread, don't block)
    llcm1.start()
    # start the emulation and enter interactive CLI
    net.start()
    net.CLI()
    # when the user types exit in the CLI, we stop the emulator
    net.stop()


def main():
    create_topology()


if __name__ == '__main__':
    main()
```
**add an API:**
- instantiate an object (with IP and port) 
- connect Network object (api.connectDCNetwork(net)) (not for TangoLLCMEndpoint)
- connect the datacenters (api.connectDatacenter(dc1))
- start the api (api.start())

## Example 1: Step-by-step

### Step 1: Start the emulator with two PoP topology
```bash
# 1. (Terminal1) start the demo topology
~/vim-emu$ sudo python examples/tango_default_cli_topology_2_pop.py
```

### Step 2: Check available (emulated) PoPs
```bash
# 2. (Terminal 2) datacenter list
vim-emu datacenter list

# output
+---------+-----------------+----------+----------------+--------------------+
| Label   | Internal Name   | Switch   |   # Containers |   # Metadata Items |
+=========+=================+==========+================+====================+
| dc2     | dc2             | dc2.s1   |              0 |                  0 |
+---------+-----------------+----------+----------------+--------------------+
| dc1     | dc1             | dc1.s1   |              0 |                  0 |
+---------+-----------------+----------+----------------+--------------------+
```

### Step 3: Instantiate two VNFs
```bash
# 3. (Terminal2) instantiate two VNFs, one in each PoP
vim-emu compute start -d dc1 -n vnf0 -i ubuntu:trusty
vim-emu compute start -d dc2 -n vnf1 -i ubuntu:trusty
```

### Step 4: Check deployment
```bash
# 4. (Terminal2) compute list
vim-emu compute list

# output
+--------------+-------------+---------------+------------------+-------------------------+
| Datacenter   | Container   | Image         | Interface list   | Datacenter interfaces   |
+==============+=============+===============+==================+=========================+
| dc2          | vnf1        | ubuntu:trusty | emu0             | dc2.s1-eth2             |
+--------------+-------------+---------------+------------------+-------------------------+
| dc1          | vnf0        | ubuntu:trusty | emu0             | dc1.s1-eth2             |
+--------------+-------------+---------------+------------------+-------------------------+
```

### Step 5: Setup chaining between VNFs

Attention: This step is NOT needed as long as `enable_learning=True` in [tango_default_cli_topology_2_pop.py](https://github.com/sonata-nfv/son-emu/blob/master/examples/tango_default_cli_topology_2_pop.py)

```bash
# 5. (Terminal2) do the chain setup
vim-emu network add -b -src vnf0:emu0 -dst vnf1:emu0
```

### Step 6: Test connectivity
```bash
# 4. (Terminal1) check if everything works
containernet> vnf0 ping -c 3 vnf1

# output:
PING 10.0.0.4 (10.0.0.4) 56(84) bytes of data.
64 bytes from 10.0.0.4: icmp_seq=1 ttl=64 time=40.5 ms
64 bytes from 10.0.0.4: icmp_seq=2 ttl=64 time=40.1 ms
64 bytes from 10.0.0.4: icmp_seq=3 ttl=64 time=40.1 ms

--- 10.0.0.4 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2002ms
```

### Step 7: Stop the emulator

This also terminates the VNFs.

```bash
# 7. (Terminal1) shutdown the emulator
containernet> exit
``` 