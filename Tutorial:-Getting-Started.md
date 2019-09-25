This example shows how to use son-emu/vim-emu and how to manually deploy some example network service and chain their VNFs.

## Service:
```
+--------+       +--------+
| vnf0   <------->  vnf1  |
+--------+       +--------+
```
Both deployed VNFs are based on an empty `ubuntu:trusty` Docker container.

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