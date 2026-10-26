# AI #2: Gemini

- Date: 2026-10-26
- Tool and model: Gemini 3.8 Flash
- Tested by: VII

## Prompt

I run a small company network on Ubuntu with BIND9 (DNS) and isc-dhcp-server (DHCP) on interface lan0, network 192.168.19.0/24. The DNS server is 192.168.19.10. A client that joins the network by DHCP cannot resolve our own names (ns1, www, mail, api in novapeak.lab). Here are our configuration files. Find every fault, explain how you would prove each one, and give the fix.

bind/named.conf.options
```
options {
	directory "/var/cache/bind";
	listen-on { any; };
	allow-query { any; };
	recursion no;
};
```

bind/named.conf.local
```
zone "novapeak.lab" {
	type master;
	file "/etc/bind/db.MISSING";
};

zone "19.168.192.in-addr.arpa" {
	type master;
	file "/etc/bind/db.novapeak.lab.rev";
};
```

bind/db.novapeak.lab
```
$TTL 3600
@ IN SOA ns1.novapeak.lab. admin.novapeak.lab. ( 2024010101 3600 1800 604800 3600 )
@ IN NS ns1.novapeak.lab.
ns1 IN A 192.168.19.10
www IN A 192.168.19.20
mail IN A 192.168.19.30
api IN A 192.168.19.1
```

bind/db.novapeak.lab.rev
```
$TTL 3600
@ IN SOA ns1.novapeak.lab. admin.novapeak.lab. ( 2024010101 3600 1800 604800 3600 )
@ IN NS ns1.novapeak.lab.
10 IN PTR ns1.novapeak.lab.
20 IN PTR www.novapeak.lab.
30 IN PTR mail.novapeak.lab.
40 IN PTR api.novapeak.lab.
```

dhcp/dhcpd.conf
```
option domain-name "novapeak.lab";
default-lease-time 3600;
max-lease-time 7200;

subnet 192.168.19.0 netmask 255.255.255.0 {
	range 192.168.19.104 192.168.19.144;
	option routers 192.168.19.1;
	option domain-name-servers 8.8.8.8;
}
```

default/isc-dhcp-server
```
INTERFACESv4="lan0"
INTERFACESv6=""
```


## Full answer

Here is the complete breakdown of every fault across your BIND9 and ISC-DHCP configurations, how to prove each one with diagnostics/commands, and how to fix them.

Fault 1: DHCP Assigns Public DNS Instead of Your Local DNS Server
(Direct cause of why DHCP clients cannot resolve your internal domain)

Location: dhcp/dhcpd.conf
Fault:
text
option domain-name-servers 8.8.8.8;
The DHCP server instructs joining clients to send their DNS queries directly to Google Public DNS (8.8.8.8). Google has no knowledge of your private .lab top-level domain or local zone, so all queries for *.novapeak.lab fail immediately with NXDOMAIN.
How to prove:
On the client machine, check the assigned DNS resolver:
Linux: resolvectl status or cat /etc/resolv.conf
Windows: ipconfig /all (You will see nameserver 8.8.8.8 instead of 192.168.19.10).
Inspect DHCP lease traffic on the server:
bash
tcpdump -env -i lan0 port 67 or port 68 -vv
Look at the Domain-Name-Server Option 6 in the DHCPACK / DHCPOFFER packets—it will report 8.8.8.8.
Running nslookup www.novapeak.lab from a DHCP client queries 8.8.8.8 and returns:
text
** server can't find www.novapeak.lab: NXDOMAIN
Fix: In dhcp/dhcpd.conf, point option domain-name-servers to your DNS server 192.168.19.10:
text
subnet 192.168.19.0 netmask 255.255.255.0 {
    range 192.168.19.104 192.168.19.144;
    option routers 192.168.19.1;
    option domain-name-servers 192.168.19.10;
}
Fault 2: Zone File Path Mismatch in BIND (Missing Zone File)
(Prevents BIND from loading the forward zone into memory)

Location: bind/named.conf.local
Fault:
text
zone "novapeak.lab" {
    type master;
    file "/etc/bind/db.MISSING";
};
The zone definition for novapeak.lab references /etc/bind/db.MISSING, whereas your zone records are stored in /etc/bind/db.novapeak.lab. Because the specified file does not exist, BIND drops the zone on reload. Even if a client queries 192.168.19.10 directly, it will fail.
How to prove:
Run BIND's built-in zone/configuration checker:
bash
named-checkconf -z
Output:
text
zone novapeak.lab/IN: loading from master file /etc/bind/db.MISSING failed: file not found
zone novapeak.lab/IN: not loaded due to errors.
Check systemd logs:
bash
journalctl -u named -e
Look for error messages: loading from master file /etc/bind/db.MISSING failed: file not found.
Query the local DNS server directly for the domain:
bash
dig @192.168.19.10 www.novapeak.lab
Status will return SERVFAIL or REFUSED.
Fix: In bind/named.conf.local, correct the file path:
text
zone "novapeak.lab" {
    type master;
    file "/etc/bind/db.novapeak.lab";
};
Fault 3: IP Address Mismatch for api and Gateway Collision
(Data inconsistency between forward lookup, reverse lookup, and network topology)

Location: bind/db.novapeak.lab vs bind/db.novapeak.lab.rev & dhcp/dhcpd.conf

Fault:

In bind/db.novapeak.lab: api IN A 192.168.19.1
In bind/db.novapeak.lab.rev: 40 IN PTR api.novapeak.lab.
In dhcp/dhcpd.conf: option routers 192.168.19.1;
There are two issues here:

192.168.19.1 is designated as the default router/gateway. Assigning api to .1 creates an IP conflict or routing confusion unless the gateway router is intentionally hosting the API.
The forward and reverse DNS records do not match: forward maps api to 192.168.19.1, but reverse maps api from 192.168.19.40.
How to prove:

Run forward and reverse queries against BIND:
bash
dig @192.168.19.10 api.novapeak.lab +short
# Returns: 192.168.19.1
dig @192.168.19.10 -x 192.168.19.1 +short
# Returns nothing (NXDOMAIN / no PTR record)
dig @192.168.19.10 -x 192.168.19.40 +short
# Returns: api.novapeak.lab.
Fix: Align the forward record in bind/db.novapeak.lab to match .40 (and increment the zone serial number):

text
api IN A 192.168.19.40
Fault 4: Recursion Disabled on LAN DNS Resolver
(Clients will not be able to resolve external internet sites like google.com)

Location: bind/named.conf.options
Fault:
text
recursion no;
Once DHCP clients are configured to use 192.168.19.10, they will rely on it for all DNS resolution (both internal .lab and external internet domains). Because recursion no; is set and no forwarders are configured, any query for internet domains will be rejected by BIND with REFUSED.
How to prove:
Test an external domain lookup against your DNS server:
bash
dig @192.168.19.10 google.com
Response header will show:
text
status: REFUSED
Fix: In bind/named.conf.options, restrict recursion to your LAN and configure upstream forwarders:
text
acl "lan" {
    192.168.19.0/24;
    localhost;
};
options {
    directory "/var/cache/bind";
    listen-on { any; };
    allow-query { any; };
    recursion yes;
    allow-recursion { lan; };
    forwarders {
        8.8.8.8;
        8.8.4.4;
    };
};
