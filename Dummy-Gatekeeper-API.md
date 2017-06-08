### Use the Dummy Gatekeeper's API directly to push a package to the emulator
moved to: [Repository](https://github.com/sonata-nfv/son-emu/tree/master/src/emuvim/api/sonata)


### Use the SONATA toolset to push a package to the emulator
The REST API of the Dummy Gatekeeper can be used to deploy a SONATA service package.
The `son-access` tool has a feature to push a SONATA service package either to a SONATA MANO platform or to the `son-emu` emulator in the SDK environment.
To push a package to the emulator:
1) Initialize a workspace: `son-workspace --init` 

2) Add a configuration entry for the emulator by providing the Dummy Gatekeeper URL:  
`son-access config --platform_id emu --new --url http://127.0.0.1:5000 --default`

3) Push the package: `son-access -p emu push --upload sonata-service.son`

4) Deploy the latest pushed package: `son-access -p emu push --deploy latest`  
This last step can be omitted if the Dummy Gatekeeper is configured to automatically deploy pushed package, see explanation of the `auto_deploy` flag [here](https://github.com/sonata-nfv/son-emu/wiki/son-emu-topology-file).


