
## Preparation

```bash
# 0. download test container images used for the examples
docker pull mpeuster/sonata-iperf3-vnf
docker pull mpeuster/sonata-snort-ids-vnf
```

## Manually started VNFs

```bash
# 1. (Terminal1) start the demo topology
sudo python src/emuvim/examples/sonata_y1_demo_topology_1.py

# 2. (Terminal2) add start two containers in dc2
son-emu-cli compute start -d dc2 -n client -i registry.sonata-nfv.eu:5000/sonata-iperf3-vnf
son-emu-cli compute start -d dc2 -n server -i registry.sonata-nfv.eu:5000/sonata-iperf3-vnf

# 3. (Terminal 2) do the chain setup
son-emu-cli network add -b -src client:client-eth0 -dst server:server-eth0

``` 