### Table of Contents

- [Permissions](#section_category_network_ping_permissions)

[fplNetworkPing()](Network-ICMP-ping#ga99e20d9b973fa95a31749225f1affe2b) sends one ICMP echo request to an IPv4 or IPv6 address and waits for the reply.

```c
 loopback = ();
 target = (loopback, 0);
 pingResult;
 result = (&target, 0, 1000, &pingResult);
if (result == ) {
    ("Reply after %llu us, ttl %u\n", (unsigned long long)pingResult., (unsigned)pingResult.);
}
```

- The payload is 32 bytes by default and at most 65500 bytes, the time is measured by FPL around the request in microseconds.
- The time-to-live of the reply is zero when the platform does not report it, as Windows for IPv6.
- The call blocks until the reply arrives or the timeout expires.

# <a name="section_category_network_ping_permissions"></a> Permissions

- Linux uses an unprivileged ICMP datagram socket. It needs the group of the process in the range of net.ipv4.ping_group_range, which is open on most desktop distributions, otherwise only root can ping.
- Windows uses IcmpSendEcho2() and Icmp6SendEcho2(), which work without administrator rights.
- BSD has no unprivileged ICMP sockets, a ping needs root there.

A ping the system does not allow returns [fplNetworkResult_AccessDenied](Network-basics#gga15a23a1dc497f9378be3dfcd57713a54a5854a8a267b3c0139e570ec309411177).
