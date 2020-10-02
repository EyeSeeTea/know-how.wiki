# Debug a running DHIS2 instance

To debug a running DHIS2 instance you need:

- A running instance with debug flags set in JAVA_OPTS (can be executed either with jetty-runner or d2-docker)
- An IDE with the source code that attaches to the running instance
- An exposed port that serves as the debugging communication pipe between the instance and the IDE

## Run DHIS2 debug instance

### Run DHIS2 debug instance with jetty-runner

See https://github.com/EyeSeeTea/ESTools/tree/feature/run-dhis2-war-with-debug/DHIS2/jetty_runner

### Run DHIS2 debug instance with d2-docker

- Install d2-docker from the experimental version found on https://github.com/EyeSeeTea/d2-docker/pull/60
- Run ``d2-docker start`` with all the parameters you need and ``--core-debug-port PORT`` with the port you want to expose
- Wait for the instance to boot up

## Attach IDE to running instance

### Debugging core with Visual Studio Code

- Ensure you have both openjdk 11 and openjdk 8 installed in your machine and configure the runtimes with the configuration below (VSCode settings)
- Clone a dhis2-core with the exact build of the WAR you want to debug.
- Even though maybe not necessary, run ``mvn install`` on ``dhis-2`` folder (to speed it up you can add ``-DskipTests`` flag)
- Create a file under ``.vscode/launch.json`` with the configuration below and the port that you have exposed.
- Edit the project name to the maven project you are currently debugging to be able to watch expressions (ie. ``dhis-service-dxf2``)
- Start the debugging session in the relevant menu or by pressing F5

.vscode/launch.json:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "java",
            "name": "Debug (Attach)",
            "request": "attach",
            "hostName": "localhost",
            "port": "INSERT_PORT_HERE",
            "projectName": "MAVEN_PROJECT"
        }
    ]
}
```

settings.json:

```json
{
    "java.home": "/usr/lib/jvm/java-11-openjdk-amd64",
    "java.configuration.runtimes": [
        {
            "name": "JavaSE-1.8",
            "path": "/usr/lib/jvm/java-8-openjdk-amd64",
            "default": true
        },
        {
            "name": "JavaSE-11",
            "path": "/usr/lib/jvm/java-11-openjdk-amd64",
        },
    ]
}
```

### Debugging core with IntelliJ Idea

The bash script automatically opens a debugging port at `$port - 1000`. So, in the previous example, the port 7034 (`8034 - 1000`) will be accesible to debug the WAR. Proposed setup:

- Install Intellij IDEA (the free Community Edition works fine).
- Clone a dhis2-core with the exact build of the WAR you want to debug: `/api/system/info.json`-> revision -> `git checkout $revision`.
- Create an Idea project from the dhis2-core sources.
- Create a new debug configuration: `Run -> Debug -> Edit Configurations -> Remote -> +` 
- Attributes: `Name=dhis2:8034, Debugger model=Attach to remote JVM, Host=localhost, port=7034` -> Apply
- When the WAR is already running: `Run -> Debug -> dhis2:8034`.

Now you should see in the *Debug* panel: `Connected to the target VM, address: 'localhost:7034', transport: 'socket'`. You are now ready to add breakpoints and stop the server wherever you want to debug.

## Inspecting a running instance database with d2-docker

- Install d2-docker from the experimental version found on https://github.com/EyeSeeTea/d2-docker/pull/60
- Run ``d2-docker start`` with all the parameters you need and ``--db-debug-port PORT`` with the port you want to expose (usually 5432)
- Wait for the instance to boot up
- Connect with pgAdmin, IntelliJ Data Grip or psql to ``jdbc:postgresql://localhost:5432/dhis2`` with credentials ``dhis:dhis``