The son-emu REST API endpoint is coded in `src/emuvim/rest/rest_api_endpoint.py` 
This REST API is mainly used by the `son-cli` tools to control a deployed service in `son-emu`.
This page gives an overview of implemented REST API commands.

## Datacenter
### `/restapi/datacenter`

#### GET

* Request:
```
curl -X GET http://127.0.0.1:5001/restapi/datacenter
```

* Response
```
[
    {
        "internalname": "dc2",
        "label": "datacenter2",
        "metadata": {},
        "n_running_containers": 0,
        "switch": "dc2.s1"
    },
    {
        "internalname": "dc3",
        "label": "long_data_center_name3",
        "metadata": {},
        "n_running_containers": 0,
        "switch": "dc3.s1"
    },
    {
        "internalname": "dc1",
        "label": "datacenter1",
        "metadata": {},
        "n_running_containers": 0,
        "switch": "dc1.s1"
    },
    {
        "internalname": "dc4",
        "label": "datacenter4",
        "metadata": {
            "mydata": "we can also add arbitrary metadata to each DC"
        },
        "n_running_containers": 0,
        "switch": "dc4.s1"
    }
]
```

### `/restapi/datacenter/<dc_label>`

#### GET

* Request:
```
curl -X GET http://127.0.0.1:5001/restapi/datacenter/datacenter1
```

* Response
```
{
    "internalname": "dc1",
    "label": "datacenter1",
    "metadata": {},
    "n_running_containers": 0,
    "switch": "dc1.s1"
}
```

## Compute 
### `/restapi/compute` and `/restapi/compute/<dc_label>`

#### GET
* Request:
```
TBD
```

* Response
```
TBD
```

### `/restapi/compute/<dc_label>/<compute_name>`

#### GET
* Request:
```
TBD
```

* Response
```
TBD
```

#### PUT
* Request:
```
TBD
```

* Response
```
TBD
```

#### DELETE
* Request:
```
TBD
```

* Response
```
TBD
```

### `/restapi/compute/resources/<dc_label>/<compute_name>`

#### PUT

Control the resource allocation of docker containers, using the same parameters as the docker update command:
[docker HTTP API](https://docker-py.readthedocs.io/en/stable/api.html#module-docker.api.container)

 * methods: `PUT`

 * parameters: `blkio_weight`, `cpu_period`, `cpu_quota`, `cpu_shares`, `cpuset_cpus`,
                        `cpuset_mems`, `mem_limit`, `mem_reservation`, `memswap_limit`,
                        `kernel_memory`, `restart_policy`
 * _special_ parameters: `cpu_bw` (value between 0 and 1 to indicate the percentage of cpu time allocated to this vnf, cpu_quota is derived from this.)


## Network
### `/restapi/network`
Add or remove chains between VNFs. These chain links are implemented as flow entries in the emulated networks' SDN switches.

#### Actions:
* `PUT`
* `DELETE`

#### Parameters:
* `vnf_src_name`: VNF name of the source of the link
* `vnf_dst_name`: VNF name of the destination of the link
* `vnf_src_interface`: VNF interface name of the source of the link
* `vnf_dst_interface`: VNF interface name of the destination of the link
* `weight`: weight of the link (can be useful for routing calculations)
* `match`: OpenFlow match format of the flow entry as string
* `bidirectional`: boolean value if the link needs to be implemented from src to dst and back
* `cookie`: cookie value, identifier of the flow entry to be installed.
* `priority`: integer indicating the priority of the flow entry
* `skip_vlan_tag`: boolean to indicate whether a new vlan tag should be created for this chain, and added to the virtual switch port.
* `monitor`: boolean to indicate whether a new vlan tag should be created for this chain
* `monitor_placement`: 'tx'=place the monitoring flowrule at the beginning of the chain, 'rx'=place at the end of the chain

return: message string indicating if the chain action is successful or not

## Monitoring

### `/restapi/monitor/interface`
Monitor the counters of a VNF interface

#### Actions:
* `PUT`
* `DELETE`

### Parameters:
* `vnf_name`: name of the VNF to be monitored
* `vnf_interface`: name of the VNF interface to be monitored
* `metric`: [tx_bytes, rx_bytes, tx_packets, rx_packets]

return: message string indicating if the monitor action is successful or not

### `/restapi/monitor/flow`
Monitor the counters of a specific flow

#### Actions:
* `PUT`
* `DELETE`

#### Parameters:
* `vnf_name`: name of the VNF to be monitored
* `vnf_interface`: name of the VNF interface to be monitored
* `metric`: [tx_bytes, rx_bytes, tx_packets, rx_packets]
* `cookie`: specific identifier of flows to monitor

return: message string indicating if the monitor action is successful or not

### `/restapi/monitor/link`
Add or remove flow monitoring on chains between VNFs.
These chain links are implemented as flow entries in the networks' SDN switches.
The monitoring is an extra flow entry on top of the existing chain, with a specific match. (preserving the chaining)
The counters of this new monitoring flow are exported
 
#### Actions:
* `PUT`
* `DELETE`

#### Parameters:
* `vnf_src_name`: VNF name of the source of the link
* `vnf_dst_name`: VNF name of the destination of the link
* `vnf_src_interface`: VNF interface name of the source of the link
* `vnf_dst_interface`: VNF interface name of the destination of the link
* `weight`: weight of the link (can be useful for routing calculations)
* `match`: OpenFlow match format of the flow entry
* `bidirectional`: boolean value if the link needs to be implemented from src to dst and back
* `cookie`: cookie value, identifier of the flow entry to be installed.
* `priority`: integer indicating the priority of the flow entry
* `skip_vlan_tag`: boolean to indicate whether a new vlan tag should be created for this chain
* `monitor`: boolean to indicate whether a new vlan tag should be created for this chain
* `monitor_placement`: 'tx'=place the monitoring flowrule at the beginning of the chain, 'rx'=place at the end of the chain
* `metric`: tx_packet_rate, tx_byte_rate, rx_packet_rate, rx_byte_rate

return: message string indicating if the chain action is successful or not