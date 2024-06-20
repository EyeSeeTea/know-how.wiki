## Setup

See https://app.clickup.com/t/8694c8v7w for context.

```
$ docker build . ubuntu_anyconnect
$ docker run -p 5901:5901 --privileged -it ubuntu_anyconnect
```

Problem: The VPN does not connect, it stops with a very generic error message: "Cisco Secure Client was not able to establish a connection to the specified secure gateway."

## Analysis

https://www.cisco.com/c/en/us/td/docs/security/vpn_client/anyconnect/Cisco-Secure-Client-5/release/notes/release-notes-cisco-secure-client-5-1.html#ID-1454-0000039b__ID-1454-0000041c

These dependencies are not met in the initial docker: iptables, NetworkManager, systemd

However, before installing any dependency or doing more tests, we'd really need to know what the error is. No log files were found anywhere in the system, and the journal is not working:

```
# journalctl
No journal files were found
```

That's because `journal` depends on systemd, which is not active in a normal docker. Let's build then an Ubuntu image with systemd enabled:

```
$ git clone https://github.com/robertdebock/docker-ubuntu-systemd
$ docker build -t ubuntu-systemd:22.04
$ docker run -d --tty --cgroupns=host --tmpfs /tmp --tmpfs /run --tmpfs /run/lock --volume /sys/fs/cgroup:/sys/fs/cgroup --name ubuntu-systemd ubuntu-systemd
```

Setup the Cisco VPN infrastructure and run `journalctl -f`. Now we finally see logs from the vpnagentd. These four lines (shown in reverse order) stand out, as they precede the shutdown process:

```
csc_vpnagent[1541]: Function: main File: ../../vpn/Agent/VpnMgr.cpp Line: 2239 Invoked Function: IHostMgr::enableHostMgr Return Code: -33030135 (0xFE080009) Description: TUNTAPMGR_ERROR_UNEXPECTED
csc_vpnagent[1541]: Function: enableHostMgr File: ../../vpn/Agent/TunTapMgr.cpp Line: 3603 Invoked Function: CTunTapMgr::setDNSInfo Return Code: -33030135 (0xFE080009) Description: TUNTAPMGR_ERROR_UNEXPECTED
csc_vpnagent[1541]: Function: setDNSInfo File: ../../vpn/Agent/TunTapMgr.cpp Line: 2190 Invoked Function: CTunTapMgr::linux_set_dns Return Code: -33030135 (0xFE080009) Description: TUNTAPMGR_ERROR_UNEXPECTED
csc_vpnagent[1541]: Function: linux_set_dns File: ../../vpn/Agent/TunTapMgr.cpp Line: 4548 Invoked Function: rename Return Code: 16 (0x00000010) Description: unknown
```

There is a problem with a `rename` call, but we don't know the details. Let's disassemble the executable:

```
$ apt install radius2
$ r2 -A -c 'aaa; pd $SS > vpnagentd.txt' secureclient/bin/vpnagentd <<< "q"
```

If we search for occurrences of `rename`, we find:

```
│           0x000311eb      0f859f000000   jne 0x31290
│           0x000311f1      488d3507f7..   lea rsi, str._etc_resolv.conf.vpnbackup ; 0xd08ff ; "/etc/resolv.conf.vpnbackup" ; const char *newpath
│           0x000311f8      488d3d1bf7..   lea rdi, str._etc_resolv.conf ; 0xd091a ; "/etc/resolv.conf" ; const char *oldpath
│           0x000311ff      e82c93ffff     call sym.imp.rename         ; int rename(const char *oldpath, const char *newpath)
```

So the problem seems to be the rename /etc/resolv.conf -> /etc/resolv.conf.vpnbackup. Let's use `strace` to confirm:

```
# strace -o strace-vpnagentd -ff -tt /opt/cisco/secureclient/bin/vpnagentd -d

# grep resolv.conf.vpnbackup strace-vpnagentd.*
rename("/etc/resolv.conf", "/etc/resolv.conf.vpnbackup") = -1 EBUSY (Device or resource busy)
```

Indeed. But why?

```
# mv /etc/resolv.conf /etc/resolv.conf.vpnbackup
mv: cannot move '/etc/resolv.conf' to '/etc/resolv.conf.vpnbackup': Device or resource busy

# mountpoint /etc/resolv.conf
/etc/resolv.conf is a mountpoint
```

That's because: "In Docker, the /etc/resolv.conf file is often a bind mount from the host's /etc/resolv.conf. This is done to ensure that the container uses the same DNS settings as the host system, providing consistent DNS resolution."

## Solution

The default behavior of mounting /etc/resolv.conf cannot be changed (AFAIK), but we can always disable the mount point within the container once it's running:

```
# cp /etc/resolv.conf .
# umount /etc/resolf.conf
# cp resolv.conf /etc/
```

And now the VPN connects successfully.

## Notes

### Dependencies

- systemd: A bit overkill (once we have the problem detected, we don't need logs), but it can be done (check the Dockerfile of docker-ubuntu-systemd).
- NetworkManager: Apparently, it's not used. Also, to make it work we'd need to add extra infrastructure to the docker, let's skip it.
- iptables: Even though the agent worked without it, this one is simple: `apt install iptables`. 

### How to clone the VPN infrastructure

The VPN can manually be installed (including the persisted user authorization) by copying these folders:

-   `/opt/cisco/`
-   `/root/.cisco`
-   `/root/.local/share/Cisco*`