The son-emu REST API endpoint is coded in `src/emuvim/rest/rest_api_endpoint.py` 
This REST API is mainly used by the `son-cli` tools to control a deployed service in `son-emu`.
This page gives an overview of implemented REST API commands.

# Compute 
* `/restapi/compute`
* `/restapi/compute/<dc_label>`
* `/restapi/compute/<dc_label>/<compute_name>`
* `/restapi/compute/<dc_label>/<compute_name>/<resource>/<value>`
* `/restapi/datacenter/<dc_label>`
* `/restapi/datacenter`


# Network
* `/restapi/network`
Add or remove chains between VNFs. These chain links are implemented as flow entries in the emulated networks' SDN switches.

### Actions:
* `PUT`
* `DELETE`

### Parameters:
* `vnf_src_name`: VNF name of the source of the link
* `vnf_dst_name`: VNF name of the destination of the link
* `vnf_src_interface`: VNF interface name of the source of the link
* `vnf_dst_interface`: VNF interface name of the destination of the link
* `weight`: weight of the link (can be useful for routing calculations)
* `match`: OpenFlow match format of the flow entry as string
* `bidirectional`: boolean value if the link needs to be implemented from src to dst and back
* `cookie`: cookie value, identifier of the flow entry to be installed.
* `priority`: integer indicating the priority of the flow entry
* `skip_vlan_tag`: boolean to indicate whether a new vlan tag should be created for this chain
* `monitor`: boolean to indicate whether a new vlan tag should be created for this chain
* `monitor_placement`: 'tx'=place the monitoring flowrule at the beginning of the chain, 'rx'=place at the end of the chain

return: message string indicating if the chain action is successful or not

# Monitoring
* `/restapi/monitor/interface`
* `/restapi/monitor/flow`
* `/restapi/monitor/link`