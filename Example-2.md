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

## Example 2: Empty demo service package

Deploy SONATA empty demo service package (from `son-examples`) and check if the containers are deployed correctly and the automatic chaining setup works.

### Setup:
```
+--------+     +-------+     +--------+
|  vnf1  <-----> vnf2  <----->  vnf3  |
+--------+     +-------+     +--------+
```

TODO: Code