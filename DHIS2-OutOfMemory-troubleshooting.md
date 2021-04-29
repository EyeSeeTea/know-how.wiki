Some notes whenever we are facing `java.lang.OutOfMemoryError` errors.

## Working with d2-docker

Even though we see running processes within a Docker from the host, the JVM communicates with the processes using the filesystem (typically: `/tmp/hsperfdata_USER/PID`), so we need to get into the docker:

```
$ docker ps | grep core_1
$ docker exec -it d2-docker-eyeseetea-2-33-5-msf_core_1 bash
```

And now install the JDK package (only the JRE is installed by default): 

```
# apk add openjdk8
```

Finally, note that every command communicating with the JVM processes must be run with the same user of the process (`tomcat`). So prefix all commands with `su-exec`. An example:

```
# su-exec tomcat jcmd -l
```

## Find the PID

You can use a typical `ps a` command or the specialized version for Java processes:

```
$ jcmd -l
917 sun.tools.jcmd.JCmd -l
45 org.apache.catalina.startup.Bootstrap start
```

In this case, you would use pid `45` for all the following commands. Alternative command: `jps -lvm`

## Memory usage

(Change `PID` with the actual Java process PID)

There are some other monitoring stats and tools, but reading the object space usage from the `jcmd` output is usually enough:

```
$ jcmd PID GC.heap_info | grep "object space" | xargs | cut -d" " -f1-4
object space 1767424K, 15%
```

Other tools: `jstat -gcutil PID`, `jstat -gccapacity PID`.

A complete example, within a docker, using a while-loop to see the history: 

```
# while true; do su-exec tomcat jcmd "$(su-exec tomcat jcmd -l | grep catalina | awk '{print $1}')" GC.heap_info | grep "object space" | xargs | cut -d" " -f1-4; sleep 1; done
```

# Garbage collector

The JVM garbage collector has its own policy, but you can force the execution at any time:

```
$ jcmd PID GC.run
```

## JVM memory options

Typically, the only option we should use is `-Xmx`, which sets the maximum memory that a process can take. If you need to tweak further, check these links:

https://www.oracle.com/java/technologies/javase/vmoptions-jsp.html

https://docs.oracle.com/javase/10/gctuning/factors-affecting-garbage-collection-performance.htm

## Some extra notes

Usually, we need to isolate which requests are causing the problem. An approach: execute the scenario that causes a memory increase in a browser, and save it to a file:

https://developer.chrome.com/blog/new-in-devtools-76/#HAR

A HAR is a JSON-format file containing all the network info (body request and responses included). Check this gist, as a simple template for your custom analysis: https://gist.github.com/tokland/bef28cd748841334aa49a79987196ca3

Note that by simply using `jq` and `curl` you may perform some basic operations from a HAR. Just as an example for GET requests (POST are a bit trickier, but doable):

```
cat all.har | jq '.log.entries[].request | select(.method = "GET") | .url' -r | grep "/api/dataSets" | while read url; do echo -n "$(echo "$url" | head -c 80) - "; curl -I -X GET -sS -g -u 'USER:PASS' "$url" | grep ^HTTP; done | cat -n
```

If things get out of hand, you can always create a JS/TS script that uses axios or fetch. TS types for HAR are already defined here: https://www.npmjs.com/package/@types/har-format