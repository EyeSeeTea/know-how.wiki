## Notes of the session (2025/02/12)

- remote session: screen / tmux

```shell
    $ screen -DR
    # sudo apt install screen
    $ create a sane ~/.screenrc

    Shortcuts:
        Exit/Dettach: control + a + d
        Create tab: control + a + c
        Previous tab: control + a + p
        Next tab: control + a + n

    A simple wrapper sshs (ssh + screen):

    cat /usr/local/bin/sshs
    #!/bin/bash
    exec ssh -t "$@" screen -DR "$SESSION"
```

- shell tools (pipes): 

```shell
    cat -n 
    cat file | vi -
    cat -A file # Get terminals and non-printable (tabs, ...)

    file FILE
    
    grep -P # Use perl-regexp
    grep -f words /etc/hosts
    grep -v PATTERN FILE # Negative match
    cat -n /etc/hosts | grep rds.ocg.msf.org -C3
    
    cat /etc/hosts | cut -d" " -f2
    cat /etc/hosts | awk '{print $2}'

    awk
    cat /usr/local/bin/summation
    awk 'BEGIN {sum = 0} {sum += $1} END {print sum}'

    cat /usr/local/bin/histogram 
    #!/bin/sh
    sort | uniq -c | sort -n
    
    echo "local123" | sed "s/local/remote/"
    
    head / tail
    cat -n values | tail -n+3 # start from line number 3

    wc # count lines, words and characters
    
    cat values | grep 1 | tee out1 | grep 2

    cat db.sql | pv | gzip # pipe viewer

    less -R long-file.log

    diff --color -u values values2 | less -R  
    diff -u <(cat a.json | jq) <(cat b.json | jq) | less -R

    comm: # compare file1 file2 (lines that are ONLY in file1, ONLY in file2 or COMMON)
    comm -23 <(sort values) <(sort values2)
```

## TODO

Next day: Ina to provide some metadata json, let's diff the IDs.

Maybe: think of some use case that you may have.

- history: history command in bashrc + helper script h
- xargs
- How to debug DHIS2 core?
- curl-xyz + jq vs postman (example with pipes)
- Networking, in particular, in WIDP. Example: nc -l -p 80
- Process automation
- How to read and parse Linux logs and audit systems. Example: tail -f /var/log/httpd/*log
- Current challenges: Ina and Nazar are setting a horizontal scaling with a load balancer at WIDP. The load balancer is giving some CORS problems when entering the second instance
- Process Automation (Ansible, Infrastructure as Code) https://github.com/dhis2/dhis2-server-tools
- Docker in detail. docker vs kubernetes (docker is not in red hat repository, podman, kubernetes, related technology)
- Python for sysadmins. Best practices and standard. Example: requirements.txt
- Performance in Postgresql and tomcat
- run-remote.sh (OCG)
- bash scripts, best practices