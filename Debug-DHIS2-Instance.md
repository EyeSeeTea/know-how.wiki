# Debug a running DHIS2 instance

## d2-docker

- Run `d2-docker start` with the option `--debug-port=PORT`` (example: 7080)
- Start Intellij IDEA: Run -> Debug -> dhis2:7080.

Now you should see (in the *Debug* panel): `Connected to the target VM, address: 'localhost:7080', transport: 'socket'`. You can now add breakpoints and stop the server at the point you want to debug.

--

Setup steps for Intellij IDEA (the free Community Edition works fine):

- Clone [https://github.com/dhis2/dhis2-core](dhis2-core] with the exact build of the WAR you want to debug: `curl http://localhost:8080/api/system/info.json | jq .revision` -> `git checkout REVISION`.
- Create an IDEA project from the dhis2-core sources.
- Create a new debug configuration: `Run -> Debug -> Edit Configurations -> Remote -> +`  -> `Name=dhis2:7080, Debugger model=Attach to remote JVM, Host=localhost, port=7080` -> Apply. 