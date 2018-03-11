At IX, nptdate used to fail erratically, but now fails reliably (:-))

The man page says it's obsolete, and also that one sometimes needs to use an unprivileged port instead of UDP 123 because of firewalls.  Ntpd has been observed to use 123 as both the source and destination port, so blocking incoming packets from port 123 _can_ block synchronization. 

Note this is different from the classic behavior of only using a privileged port as an outgoing destination and providing an unprivileged port for the incoming response to be sent to.

# Hypothesis
ntpdate is buggy

If this is true, it should fail when there is no firewall on port 123, but succeed when using an unprivileged port. On a network where port 123 is allowed, we will therefor run ntpdate with and without -u, and compare the results to those observed from ntpdate --quit, the recommended replacement for ntpdate.

# Expected success behavior: ntpd --quit
Command sudo ntpd  --debug-level --quit 0.centos.pool.ntp.org 

Success, ntpd --quit worked, packets captured as ntpd.pcapng and ntpd.txt and the followig command-line output:
```
$ sudo ntpd  --debug-level --quit 0.centos.pool.ntp.org 
11 Mar 15:49:04 ntpd[7391]: ntpd 4.2.8p10@1.3728-o Fri Aug  4 04:54:25 UTC 2017 (1): Starting
11 Mar 15:49:04 ntpd[7391]: Command line: ntpd --debug-level --quit 0.centos.pool.ntp.org
11 Mar 15:49:04 ntpd[7391]: proto: precision = 0.060 usec (-24)
Finished Parsing!!
<many lines>
...
select: combine offset -0.002148567 jitter 0.000000000
event at 10 158.69.226.90 101a 8a sys_peer
clock_update: at 10 sample 10 associd 51400
11 Mar 16:38:18 ntpd[9190]: ntpd: time slew -0.002149 s
ntpd: time slew -0.002149s
```

# Expected success behavior: ntpdate -q

sudo /sbin/ntpdate -v -q 0.centos.pool.ntp.org 
Success, with packet captures ntpdate-q.pcapng and ntpdate-q.txt and this command-line output:
```
$ sudo /sbin/ntpdate -v -q 0.centos.pool.ntp.org 
11 Mar 16:43:02 ntpdate[9399]: ntpdate 4.2.8p10@1.3728-o Fri Aug  4 04:54:25 UTC 2017 (1)
server 5.9.143.126, stratum 2, offset 0.005664, delay 0.14766
server 196.9.24.88, stratum 2, offset -0.010139, delay 0.30098
server 129.70.132.34, stratum 2, offset 0.008831, delay 0.15231
server 213.5.39.34, stratum 2, offset 0.001006, delay 0.15169
11 Mar 16:43:10 ntpdate[9399]: adjust time server 5.9.143.126 offset 0.005664 sec
```

# Expected failure behavior: ntpdate

sudo /sbin/ntpdate -v 0.centos.pool.ntp.org 
Success, proving the _null_ hypothesis. Packet captures in ntpdate.pcapng and ntpdate.txt and command-line as follows:

```
$ sudo /sbin/ntpdate -v 0.centos.pool.ntp.org
11 Mar 16:52:01 ntpdate[10042]: ntpdate 4.2.8p10@1.3728-o Fri Aug  4 04:54:25 UTC 2017 (1)
11 Mar 16:52:08 ntpdate[10042]: adjust time server 144.217.75.74 offset -0.003162 sec
```


# Conclusion
ntpdate isn't just buggy in the non-firewall case

Next experiment? Do the same on a net where we suspect port 123 may be blocked.