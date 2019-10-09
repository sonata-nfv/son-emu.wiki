The 5GTANGO LLCM allows to load instance-specific environment variables (introduced for 5GTANGO NetSoft'19 demo). The idea is to look for `<container_name>.env.yml` files in a specific folder. If it finds those, it loads the ENVs and injects it into the containers upon start. This allows to simply configure complex service deployments with multiple instances, where each instance has its own config.

Example:

```python
  from emuvim.api.tango.llcm import StaticConfigPlacement
  [...]
  llcm1 = TangoLLCMEndpoint(
        "0.0.0.0", 32002, deploy_sap=False,
        placement_algorithm_obj=StaticConfigPlacement(
            "~/tng-industrial-pilot/emulator-topologies/static_placement.yml"),
        env_conf_folder="~/tng-industrial-pilot/emulator-topologies/envs/")
``` 

Example `envs/` folder:

```
~/tng-industrial-pilot/emulator-topologies/envs$ tree .
.
├── vnf_cc.cdu01.0.env.yml
└── vnf_cc.cdu01.1.env.yml
```

ENV file:

```yml
---
TEST_VAR: "this is some value"
ANOTHER_VAR: 1
```