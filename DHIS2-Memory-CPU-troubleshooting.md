Some notes whenever we are facing `java.lang.OutOfMemoryError` errors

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

A complete example would use docker or a while-loop to see the history. An example within a docker: 

```
# while true; do su-exec tomcat jcmd "$(su-exec tomcat jcmd -l | grep catalina | awk '{print $1}')" GC.heap_info | grep "object space" | xargs | cut -d" " -f1-4; sleep 1; done
```

# Garbage collector

The Garbage collector has its own policy, but you can force the execution of the garbage collector at any time with this command:

```
$ jcmd PID GC.run
```

## JVM memory options

Typically, the only option you should set is `-Xmx`, which sets the maximum memory that a process can take. If you need to tweak further, check these links:

https://www.oracle.com/java/technologies/javase/vmoptions-jsp.html

https://docs.oracle.com/javase/10/gctuning/factors-affecting-garbage-collection-performance.htm

## Some extra notes

Usually, we need to isolate which requests are causing the problem. Execute the scenario that causes a memory increase and save it:

https://developer.chrome.com/blog/new-in-devtools-76/#HAR

A HAR is a JSON-format file containing all the network info (body request and responses included). Check this gist, as a simple template for your tests: https://gist.github.com/tokland/bef28cd748841334aa49a79987196ca3

Note that simply using `jq` and `curl` you may perform some basic operations from a HAR. Just as an example:

```
cat all.har | jq '.log.entries[].request | select(.method = "GET") | .url' -r | grep "/api/dataSets" | while read url; do echo -n "$(echo "$url" | head -c 80) - "; curl -I -X GET -sS -g -u 'USER:PASS' "$url" | grep ^HTTP; done | cat -n
```