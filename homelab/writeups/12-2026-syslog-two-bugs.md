# Syslog server: two tests that lied

## 1. The test that tested the wrong thing
I sent a test message with `logger -n 192.168.1.220 "test from pve"` and it arrived.
But the log folder was `192.168.1.220`, and the hostname was `syslog`.
I had run the command on the syslog container itself, so it logged a message
from itself. Nothing had come from pve.

**Lesson:** a test has to prove the message came from the right source,
not just that something arrived.

## 2. The timestamp that was two hours off
After setting up forwarding, pve's logs arrived like this:
`2026-12-13T02:19:07+00:00`
02:19 was local time (Athens, +02:00), but it was labelled as UTC.

**Cause:** rsyslog forwards in the old RFC 3164 format by default, which has
no time zone. The receiver assumed UTC.

**Fix:** forward in RFC 5424 with `template="RSYSLOG_SyslogProtocol23Format"`.
Result: `2026-12-13T02:25:17.892447+02:00`

**Lesson:** when matching up logs across devices, a wrong time zone
is worse than no log, because it points you at the wrong moment.
