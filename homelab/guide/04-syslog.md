# 04 - Syslog server (LXC 100)

## Container
| Setting | Value |
|---|---|
| CT ID / hostname | 100 / syslog |
| Template | debian-13-standard, unprivileged |
| Resources | 1 core, 512 MB RAM, 512 MB swap, 8 GB disk (local-lvm) |
| Network | vmbr0, 192.168.1.220/24, gateway 192.168.1.1 |
| Access | SSH key (root), password login disabled by Debian default |

## Receiver (on syslog)
1. `apt update && apt upgrade -y && apt install -y rsyslog`
2. `/etc/rsyslog.d/10-remote.conf`:
```
module(load="imudp")
input(type="imudp" port="514")
module(load="imtcp")
input(type="imtcp" port="514")

template(name="PerHost" type="string" string="/var/log/remote/%FROMHOST-IP%/%PROGRAMNAME%.log")

if ($fromhost-ip != "127.0.0.1") then {
    action(type="omfile" dynaFile="PerHost" createDirs="on")
    stop
}
```
3. `/etc/logrotate.d/remote`: daily, keep 14, compress
4. `systemctl restart rsyslog`
5. Time zone: `dpkg-reconfigure tzdata` → Europe/Athens

## Sender (on pve)
1. `apt install -y rsyslog`
2. `/etc/rsyslog.d/90-forward.conf`:
```
*.* action(type="omfwd" target="192.168.1.220" port="514" protocol="tcp"
           template="RSYSLOG_SyslogProtocol23Format"
           action.resumeRetryCount="-1"
           queue.type="linkedList" queue.size="10000"
           queue.filename="fwd_syslog" queue.saveOnShutdown="on")
```
3. `systemctl restart rsyslog`

## Design choices
- Folders by sender IP, not hostname: devices can report wrong hostnames
- TCP with a disk queue: logs are kept if the receiver is down
- RFC 5424 format: timestamps carry the time zone
- Container clock comes from the pve host (chrony)

## Verification
- `ss -tulnp | grep 514` shows rsyslog on UDP and TCP
- On pve: `logger "test"` → appears in `/var/log/remote/192.168.1.200/` on syslog
- Timestamp shows `+02:00` and matches local time
- `chronyc tracking` on pve: Leap status Normal
