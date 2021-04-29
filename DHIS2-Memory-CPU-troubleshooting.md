Some notes when facing `java.lang.OutOfMemoryError` errors, we need to analyze and isolate which requests are causing the problem.

## Working with d2-docker

Even though you can see running processes within a Docker from the host, JVM utilities communicate with the JAVA process using the filesystem (typically: `/tmp/hsperfdata_USER/PID`), so we need to open a shell console within the docker and install the JDK package (only the JRE is installed by default).

```
$ docker ps | grep core_1
$ docker exec -it d2-docker-eyeseetea-2-33-5-msf_core_1 bash
```

Install the JDK package: 

```
# apk add openjdk8
```

Finally, note that every command communicating with the JVM processes must be run with the same user of the process (`tomcat`). So prefix all commands with `su-exec`. Example:

```
# su-exec tomcat jcmd -l
```

## Find the JAVA process

You can use a typical `ps a` command or the specialized version for Java processes:

```
$ jcmd -l
917 sun.tools.jcmd.JCmd -l
45 org.apache.catalina.startup.Bootstrap start
```

In this case, you would use pid `45` for all following commands.

## Memory usage

(Change `PID` with the actual Java process PID)

There are some other monitoring stats and tools, but reading the object space usage from the `jcmd` output is usually enough:

```
$ jcmd PID GC.heap_info | grep "object space" | xargs | cut -d" " -f1-4
object space 1767424K, 15%

Other tools: `jstat -gcutil PID`, `jstat -gccapacity PID`
```

# Garbage collector

To force the execution of the garbage collector:

```
$ jcmd PID GC.run
```