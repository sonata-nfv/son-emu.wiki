This example shows how the 5GTANGO lightweight life cycle manager (LLCM) module can be used to directly on-board and instantiate [5GTANGO network service packages](https://github.com/sonata-nfv/tng-schema/wiki/PkgSpec_LATEST) in an emulated multi-PoP environment.

## Example Service

The used example network service contains a service function chain with two VNFs:
```
   +--------+       +--------+
--->  vnf0  <------->  vnf1  ---->
   +--------+       +--------+
```

Each VNF is based on an empty Docker container using the `ubuntu:trusty` image. The entire service is available in the `misc/` folder of the son-emu/vim-emu repository:

* Demo NS 5GTANGO SDK project: [`misc/tango-demo-service-project`](https://github.com/sonata-nfv/son-emu/tree/master/misc)
* Demo NS 5GTANGO pre-packed package: [`misc/eu.5gtango.emulator-example-service.0.1.tgo`](https://github.com/sonata-nfv/son-emu/tree/master/misc)


## Preparation (optional)
If you want, you can create your own 5GTANGO network service package using the 5GTANGO packaging tool. To install this tool, please follow the instructions given in its repository: [tng-sdk-package](https://github.com/sonata-nfv/tng-sdk-package).

```bash
# 1. package the network service project
~/vim-emu$ tng-pkg -p misc/tango-demo-service-project/

# output
2018-08-07 15:36:48 [INFO] [packager.py] Packager created: TangoPackager(e1329c21-542e-4b75-a083-70f37ab6af6e)
2018-08-07 15:36:48 [INFO] [packager.py] Creating 5GTANGO package using project: 'misc/tango-demo-service-project/'
2018-08-07 15:36:48 [INFO] [packager.py] Package created: 'eu.5gtango.emulator-example-service.0.1.tgo'
2018-08-07 15:36:48 [INFO] [packager.py] Packager done (0.2283s): TangoPackager(e1329c21-542e-4b75-a083-70f37ab6af6e)
===============================================================================
P A C K A G I N G   R E P O R T
===============================================================================
Packaged:    misc/tango-demo-service-project/
Project:     eu.5gtango.emulator-example-service.0.1
Artifacts:   3
Output:      eu.5gtango.emulator-example-service.0.1.tgo
Error:       None
Result:      Success.
=============================================================================== 
```

## Example 2: Step-by-step
### Step 1: Start the emulator using a demo topology with two PoPs

```bash
# 1. (Terminal1) start the demo topology with 5GTANGO LLCM
~/vim-emu$ sudo python examples/tango_default_cli_topology_2_pop.py

# output (skipped)
containernet>
```

### Step 2: On-board the 5GTANGO network service package to the 5GTANGO LLCM

```bash
# 2. (Terminal2) push empty service package to dummy gatekeeper
~/vim-emu$ curl -i -X POST -F package=@misc/eu.5gtango.emulator-example-service.0.1.tgo http://127.0.0.1:5000/packages

# output
{
    "error": null,
    "service_uuid": "8c7a9740-4a05-422a-8fa2-2a5fa34b16a0",
    "sha1": "9b64a73fe5889dd5ccefdf93742395d685ca7b25",
    "size": 3513
}
```

### Step 3: Instantiate the on-boarded service
```bash
# 3. (Terminal2) instantiate snort service
~/vim-emu$ curl -X POST http://127.0.0.1:5000/instantiations -d "{}"

# output
{
    "service_instance_uuid": "a0266390-7bcf-40ed-9d53-70fdc0dfc76e"
}
```

### Step 4: Check if VNFs are running

```bash
# 4. (Terminal2) check if all containers are up
~/vim-emu$ vim-emu compute list

# output:
+--------------+-------------+---------------+-------------------+-------------------------------------+
| Datacenter   | Container   | Image         | Interface list    | Datacenter interfaces               |
+==============+=============+===============+===================+=====================================+
| dc2          | vnf0.vdu01        | ubuntu:trusty | mgmt,input,output | dc2.s1-eth2,dc2.s1-eth3,dc2.s1-eth4 |
+--------------+-------------+---------------+-------------------+-------------------------------------+
| dc1          |  vnf1.vdu01        | ubuntu:trusty | mgmt,input,output | dc1.s1-eth2,dc1.s1-eth3,dc1.s1-eth4 |
+--------------+-------------+---------------+-------------------+-------------------------------------+
```

### Step 5: Interact with the VNFs through the interactive emulator CLI

Hint: Hit `ENTER` to have a clean screen in Terminal 1.

```bash
# 5. (Terminal1) lets check the network config of one container
containernet>   vnf0.vdu01 ifconfig

# output (shortened)
input     Link encap:Ethernet  HWaddr 4e:0c:6a:07:9b:62
          inet addr:10.0.0.3  Bcast:10.255.255.255  Mask:255.0.0.0
          RX bytes:648 (648.0 B)  TX bytes:0 (0.0 B)
mgmt      Link encap:Ethernet  HWaddr ba:89:6e:46:49:b3
          inet addr:10.20.0.1  Bcast:10.20.0.255  Mask:255.255.255.0
          RX bytes:648 (648.0 B)  TX bytes:0 (0.0 B)
output    Link encap:Ethernet  HWaddr 92:47:81:80:99:1c
          inet addr:10.30.0.1  Bcast:10.30.0.3  Mask:255.255.255.252
          RX bytes:648 (648.0 B)  TX bytes:0 (0.0 B)

```

### Step 6: Check inter VNF communication and chaining setup
```bash
# 6. (Terminal1) verify that the chained connection between vnf0 and vnf1 works
containernet>  vnf0.vdu01 ping -c 3  vnf1.vdu01

# output
PING 10.20.0.2 (10.20.0.2) 56(84) bytes of data.
64 bytes from 10.20.0.2: icmp_seq=1 ttl=64 time=81.0 ms
64 bytes from 10.20.0.2: icmp_seq=2 ttl=64 time=40.1 ms
64 bytes from 10.20.0.2: icmp_seq=3 ttl=64 time=40.1 ms
--- 10.20.0.2 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2002ms
```

### Step 7: Shutdown the emulator

Note: This will also terminate the service.

```bash
# 8. (Terminal1) shutdown the emulator
containernet> exit
```