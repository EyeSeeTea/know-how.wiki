# Debug a Running DHIS2 Instance

## Start the Instance with Debug Support

### d2-docker Instance

- Run `d2-docker start` with the option `--debug-port=PORT` (e.g., `7080`). 
- Start IntelliJ IDEA (see the *Setup* section) and navigate to:  
  **Run -> Debug -> DEBUG_PROFILE_FOR_PORT_7080**.

You should see the following message in the *Debug* panel:  
`Connected to the target VM, address: 'localhost:7080', transport: 'socket'`.

At this point, you can add breakpoints and stop the server at specific locations for debugging.

### Tomcat Instance

Add the `-agentlib:jdwp` option to `CATALINA_OPTS` and restart the instance:

```shell
$ echo "export CATALINA_OPTS=\"$CATALINA_OPTS -agentlib:jdwp=transport=dt_socket,address=7080,server=y,suspend=n\"" >> tomcat/bin/setenv.sh
```

## Setup IntelliJ IDEA

1. Install IntelliJ IDEA (the free **Community Edition** works fine): [[Download here](https://www.jetbrains.com/idea/download)](https://www.jetbrains.com/idea/download).
2. Clone the [[dhis2-core](https://github.com/dhis2/dhis2-core)](https://github.com/dhis2/dhis2-core) repository, ensuring you match the exact build of the WAR you are running:
   ```sh
   curl http://localhost:8080/api/system/info.json | jq .revision
   git checkout REVISION
   ```
3. Create an IDEA project from the DHIS2 core sources.
4. Create a new Debug configuration:
   - Navigate to: **Run -> Debug -> Edit Configurations -> Remote -> +**.
   - Set the following options:
     - **Name**: `dhis2:7080`
     - **Debugger Model**: `Attach to remote JVM`
     - **Host**: `localhost`
     - **Port**: `7080`
   - Click **Apply**.

**Note:** There is no need to compile the project—just check out the branch that the WAR file uses, and you're good to go.

## Tunnel

If your Docker or Tomcat instance is running on a remote machine, create an SSH tunnel to access it:

```shell
$ ssh -L 7080:localhost:7080 USER@HOST
```