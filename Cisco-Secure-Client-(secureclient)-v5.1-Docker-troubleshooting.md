## Setup

See https://app.clickup.com/t/8694c8v7w for details.

```
$ docker build . ubuntu_anyconnect
$ docker run -p 5901:5901 --privileged -it ubuntu_anyconnect
```

Problem: The VPN does not connect, with a very generic error message: "Cisco Secure Client was not able to establish a connection to the specified secure gateway."

## Analysis

https://www.cisco.com/c/en/us/td/docs/security/vpn_client/anyconnect/Cisco-Secure-Client-5/release/notes/release-notes-cisco-secure-client-5-1.html#ID-1454-0000039b__ID-1454-0000041c

The following dependencies are not met in the initial docker: iptables, NetworkManager, systemd

However, before installing any dependency or doing more tests blindingly, we'd to know what's happening. No log files were found anywhere in the system, so we check the journal:

```
# journalctl
No journal files were found
```

That's because `journal` depends on systemd, which is not active in a normal docker. Let's build then an ubuntu image with systemd enabled:

```
$ git clone https://github.com/robertdebock/docker-ubuntu-systemd
$ docker build -t ubuntu-systemd:22.04
$ docker run -d --tty --cgroupns=host --tmpfs /tmp --tmpfs /run --tmpfs /run/lock --volume /sys/fs/cgroup:/sys/fs/cgroup --name ubuntu-systemd ubuntu-systemd
```

Setup the Cisco VPN infrastructure and run `$ journalctl -f`. Now we finally see logs from the vpnagentd. These four lines (shown in reverse order) stand out, as they preceed the shutdown process:

```
csc_vpnagent[1541]: Function: main File: ../../vpn/Agent/VpnMgr.cpp Line: 2239 Invoked Function: IHostMgr::enableHostMgr Return Code: -33030135 (0xFE080009) Description: TUNTAPMGR_ERROR_UNEXPECTED
csc_vpnagent[1541]: Function: enableHostMgr File: ../../vpn/Agent/TunTapMgr.cpp Line: 3603 Invoked Function: CTunTapMgr::setDNSInfo Return Code: -33030135 (0xFE080009) Description: TUNTAPMGR_ERROR_UNEXPECTED
csc_vpnagent[1541]: Function: setDNSInfo File: ../../vpn/Agent/TunTapMgr.cpp Line: 2190 Invoked Function: CTunTapMgr::linux_set_dns Return Code: -33030135 (0xFE080009) Description: TUNTAPMGR_ERROR_UNEXPECTED
csc_vpnagent[1541]: Function: linux_set_dns File: ../../vpn/Agent/TunTapMgr.cpp Line: 4548 Invoked Function: rename Return Code: 16 (0x00000010) Description: unknown
```

There is a problem with a `rename` call, but we don't know the details. Let's install a disassembler to review:

```
$ apt install radius2
$ r2 -A -c 'aaa; pd $SS > vpnagentd.txt' secureclient/bin/vpnagentd <<< "q"
```

If we search for occurrences of rename, we found:

```
│           0x000311eb      0f859f000000   jne 0x31290
│           0x000311f1      488d3507f7..   lea rsi, str._etc_resolv.conf.vpnbackup ; 0xd08ff ; "/etc/resolv.conf.vpnbackup" ; const char *newpath
│           0x000311f8      488d3d1bf7..   lea rdi, str._etc_resolv.conf ; 0xd091a ; "/etc/resolv.conf" ; const char *oldpath
│           0x000311ff      e82c93ffff     call sym.imp.rename         ; int rename(const char *oldpath, const char *newpath)
```

So the problem could be the rename /etc/resolv.conf -> /etc/resolv.conf.vpnbackup. We use now `strace` to confirm that this is what's really happening:

```
# strace -o strace-vpnagentd -ff -tt /opt/cisco/secureclient/bin/vpnagentd -d
# grep -r resolv.conf.vpnbackup resolv.conf.vpnbackup.*
rename("/etc/resolv.conf", "/etc/resolv.conf.vpnbackup") = -1 EBUSY (Device or resource busy)
```

Indeed. But why does this happen?

```
# mv /etc/resolv.conf /etc/resolv.conf.vpnbackup
mv: cannot move '/etc/resolv.conf' to '/etc/resolv.conf.vpnbackup': Device or resource busy

# mountpoint /etc/resolv.conf
/etc/resolv.conf is a mountpoint
```

The reason: "In Docker, the /etc/resolv.conf file is often a bind mount from the host's /etc/resolv.conf. This is done to ensure that the container uses the same DNS settings as the host system, providing consistent DNS resolution."

This default behaviour (AFAIK) cannot be changed, but we can disable the mount point within the container:

```
# cp /etc/resolv.conf .
# umount /etc/resolf.conf
# cp resolv.conf /etc/
```

And now the VPN connects successfully.

## Notes

### Dependencies

- systemd: This one is a bit overkill, once we have the problem detected we don't need logs, but it can be done (check the Dockerfile of docker-ubuntu-systemd).
- NetworkManager: It does not seem to be used. Also, it needs extra infrastructure in the Docker, let's skip it.
- iptables: This one is simple to meet: `apt install iptables`.

### How to clone the VPN infrastructure

The VPN can manually be installed (with the persisted user authorization) by copying these folders:

-   `/opt/cisco/`
-   `/root/.cisco`
-   `/root/.local/share/Cisco*`