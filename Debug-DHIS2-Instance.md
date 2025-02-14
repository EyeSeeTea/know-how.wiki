# Debug a running DHIS2 instance

## Start the instance with debug support

### d2-docker instance

- Run `d2-docker start` with the option `--debug-port=PORT` (example: 7080) [branch](https://github.com/EyeSeeTea/d2-docker/pull/120)
- Start IntelliJ IDEA (check the setup section): Run -> Debug -> DEBUG_PROFILE_FOR_PORT_7080.

You should see in the *Debug* panel: `Connected to the target VM, address: 'localhost:7080', transport: 'socket'`. 

You can now add breakpoints and stop the server at the point you want to debug.

### Tomcat instance

TODO

## Setup IntelliJ IDEA

- Install IntelliJ IDEA (the free Community Edition works fine: https://www.jetbrains.com/idea/download)
- Clone [dhis2-core](https://github.com/dhis2/dhis2-core) with the exact build of the WAR you are running:
  - `$ curl http://localhost:8080/api/system/info.json | jq .revision`
  - `$ git checkout REVISION`.
- Create an IDEA project from the DHIS2 core sources.
- Create a new Debug configuration: 
  - `Run -> Debug -> Edit Configurations -> Remote -> +` 
  - `Name=dhis2:7080, Debugger model=Attach to remote JVM, Host=localhost, port=7080`
  - `Apply`.

Note that there is no need to compile the project. Just checkout the branch the WAR uses and that's it.

