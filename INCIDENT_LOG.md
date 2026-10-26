# Incident Log

Group: TELETUBBIES   Members: Aung Myat Phone (Karlos), Kaung Htet Hein (Erik), Theikdi Nyan (Igris), Min Htet Aung (Nick), Lin Khant Pyae (VII), Nay Lin Htin (William)
Company / domain: novapeak / novapeak.lab

Fill in ONE entry per fault you found. Paste real command output -- an entry
without evidence earns little. Copy this block for each fault.

---

## Fault 1 - forward zone points to a missing file
- **Symptom (what we observed):**
  ```
  $ python3 /root/grading/check_lab.py --group lab01 --phase build
    [   1/2 ] C4   named-checkconf -z FAILED; named-checkzone clean

  $ named-checkconf -z
  zone novapeak.lab/IN: loading from master file /etc/bind/db.MISSING failed: file not found
  zone novapeak.lab/IN: not loaded due to errors.
  _default/novapeak.lab/IN: file not found
  zone 19.168.192.in-addr.arpa/IN: loaded serial 2024010101
  ```
- **Hypothesis (what we suspected and why):**
  The error shows that BIND is trying to load the `novapeak.lab` zone from `db.MISSING`, but that file doesn't exist. Because of this, the DNS server cannot load the forward zone or resolve hostnames like ns1, www, mail, and api. The reverse zone loaded successfully, so BIND itself was working. The problem was the incorrect `file` path for the forward zone in `named.conf.local`.
- **Proof (the command that confirmed the cause):**
  ```
  $ grep -n -A3 'zone "novapeak.lab"' /etc/bind/named.conf.local
  1:zone "novapeak.lab" {
  2-    type master;
  3-    file "/etc/bind/db.MISSING";
  4-};

  $ ls -l /etc/bind/db.*
  -rw-r--r-- 1 bind bind 212 Oct 21 17:55 /etc/bind/db.novapeak.lab
  -rw-r--r-- 1 bind bind 233 Oct 21 17:55 /etc/bind/db.novapeak.lab.rev
  ```
- The configuration asks BIND to load `db.MISSING`, but the actual forward-zone file is `db.novapeak.lab`. The file is owned by `bind` and is readable, so file ownership is not the cause.
- **Fix (what we changed):**
  In `/etc/bind/named.conf.local`, changed the file path from `/etc/bind/db.MISSING` to `/etc/bind/db.novapeak.lab`, then restarted BIND with `systemctl restart named`.
- **Confirmation (output showing it now works):**
  ```
  $ named-checkconf -z
  zone novapeak.lab/IN: loaded serial 2024010101

  $ python3 /root/grading/check_lab.py --group lab01 --phase build
  [   2/2 ] C4   named-checkconf -z clean; named-checkzone clean
  TOTAL: 12.0 / 25

  ```
  After correcting the path, C4 passed with 2/2. C1 to C3 were still failing because the firewall issue in Fault 2 was blocking DNS queries.
- **Found/proved by:** VII (recorded lab session)
- **Written up by:** Karlos

---

## Fault 2 - firewall drops DNS traffic

- **Symptom (what we observed):**
  ```
  $ python3 /root/grading/check_lab.py --group lab01 --phase build
     [   0/2 ] C1   client cannot reach named at 192.168.19.10 (timeout/no status). Check listen-on, allow-query, firewall, and that it serves on lan0.

   $ ip netns exec client dig +time=3 +tries=1 @192.168.19.10 www.novapeak.lab
   ;; communications error to 192.168.19.10#53: timed out
   ;; no servers could be reached
  ```
- **Hypothesis (what we suspected and why):**
  The client tried to query the DNS server but received no reply. We suspected that BIND was not listening on the server’s address or that a firewall was dropping the requests. If BIND had received the query and rejected it, the answer would be REFUSED. So we checked both the listening address and the firewall rules.
- **Proof (the command that confirmed the cause):**
  ```
  $ ss -ulnp | grep :53
   UNCONN 0  0  192.168.19.10:53  0.0.0.0:*  users:(("named",pid=2580,fd=25))

   $ cat /etc/bind/named.conf.options
   	listen-on { any; };
   	allow-query { any; };

   $ iptables -L INPUT -n -v --line-numbers
   num   pkts bytes target     prot opt in     out     source               destination
   1        1    85 DROP       17   --  *      *       0.0.0.0/0            0.0.0.0/0            udp dpt:53

   (later, after more queries)
   1        7   602 DROP       17   --  *      *       0.0.0.0/0            0.0.0.0/0            udp dpt:53
  ```
  BIND was listening on 192.168.19.10, and its configuration allowed queries from any client, so those settings did not explain the timeout.
  Firewall rule 1 dropped incoming UDP traffic on port 53, which these DNS queries used. Its packet counter increased from 1 to 7 as more queries were made and that means the firewall was blocking the requests.
- **Fix (what we changed):**
   > Deleted the firewall rule with `iptables -D INPUT 1` and checked the INPUT chain was empty (log lines 139–142). On a real server we would also remove it from the saved firewall rules, so it doesn't come back after a reboot.
- **Confirmation (output showing it now works):**
  ```
  $ ip netns exec client dig +time=3 +tries=1 @192.168.19.10 www.novapeak.lab
   ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 53740
   ;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
   ;; ANSWER SECTION:
   www.novapeak.lab.	3600	IN	A	192.168.19.20

   $ python3 /root/grading/check_lab.py --group lab01 --phase build
     [   2/2 ] C1   named is authoritative for novapeak.lab and reachable from the client.
     [2.25/3 ] C2   api expected 192.168.19.40 got ['192.168.19.1']
     [   2/2 ] C3   reverse lookup of 192.168.19.10 returns ns1.
     TOTAL: 18.25 / 25
  ```
  After removing the firewall rule, the client received the correct address, 192.168.19.20, instead of timing out. The aa flag means the DNS server answered authoritatively for its own zone. The “recursion requested but not available” warning is expected because the server has recursion no, so it does not show another fault.
  
- **Found/proved by:** VII (recorded lab session)
- **Written up by:** Igris

---

## Fault 3 - wrong address for api.novapeak.lab

- **Symptom (what we observed):**
  ```
  $ python3 /root/grading/check_lab.py --group lab01 --phase build
    [2.25/3 ] C2   api expected 192.168.19.40 got ['192.168.19.1']
  ```
- **Hypothesis (what we suspected and why):**
  This check ran after Faults 1 and 2 were fixed, so the client could finally reach BIND and get real answers back. ns1, www and mail all resolved correctly and only api was wrong, and the server answered normally, just with the wrong address. So this was not a reachability problem but wrong data, and we suspected the `api` record in the zone file.
- **Proof (the command that confirmed the cause):**
  ```
  $ python3 /root/grading/params.py lab01
    DNS zone must contain these A records:
      api.novapeak.lab        -> 192.168.19.40

  $ cat /etc/bind/db.novapeak.lab
  ns1 IN A 192.168.19.10
  www IN A 192.168.19.20
  mail IN A 192.168.19.30
  api IN A 192.168.19.1
  ```
  The specification says api must be 192.168.19.40, but the zone file says 192.168.19.1, which is the gateway's address. `named-checkzone` reported the file as "clean" because the syntax is valid, so only comparing it with the specification catches wrong data like this.
- **Fix (what we changed):**
  In `/etc/bind/db.novapeak.lab`, changed `api IN A 192.168.19.1` to `api IN A 192.168.19.40`, raised the zone serial from 2024010101 to 2024010102 (standard practice whenever a zone file changes), and restarted BIND with `systemctl restart named` (log lines 182–187).
- **Confirmation (output showing it now works):**
  ```
  $ named-checkzone novapeak.lab /etc/bind/db.novapeak.lab
  zone novapeak.lab/IN: loaded serial 2024010102
  OK

  $ ip netns exec client dig +short @192.168.19.10 api.novapeak.lab
  192.168.19.40

  $ python3 /root/grading/check_lab.py --group lab01 --phase build
    [ 3.0/3 ] C2   all four A records correct
    TOTAL: 19.0 / 25
  ```
  The client now gets 192.168.19.40 for api, and all four A records pass.
- **Found/proved by:** VII (recorded lab session)
- **Written up by:** Nick

---

## Fault 4 - DHCP advertises a public DNS server

- **Symptom (what we observed):**
  ```
  $ python3 /root/grading/check_lab.py --group lab01 --phase build
  [   3/3 ] C6   client obtained a lease: 192.168.19.104
  [   0/3 ] C9   DHCP advertises 8.8.8.8, expected the company DNS 192.168.19.10 -- this is the integration the whole project is about
  [   0/3 ] C11  using the leased resolver 8.8.8.8, www did not resolve to 192.168.19.20 (got nothing). If the leased resolver is a public one, that is the integration bug.

  ```
- **Hypothesis (what we suspected and why):**

  The client obtained a DHCP lease successfully, so DHCP was working, but it advertised 8.8.8.8 as the DNS server. This public resolver cannot resolve our private novapeak.lab names, which would prevent company name resolution even if our own DNS server worked correctly. We therefore suspected that the domain-name-servers option in /etc/dhcp/dhcpd.conf pointed to the wrong DNS server.

- **Proof (the command that confirmed the cause):**
  ```
  $ python3 /root/grading/params.py lab01
  DNS server (ns1) IP  : 192.168.19.10   <-- DHCP MUST advertise this

  $ cat /etc/default/isc-dhcp-server
  INTERFACESv4="lan0"

  $ grep -n domain-name-servers /etc/dhcp/dhcpd.conf
  8:	option domain-name-servers 8.8.8.8;

  ```
  The scenario requires DHCP to advertise 192.168.19.10 as the DNS server, but line 8 of dhcpd.conf advertises 8.8.8.8. The DHCP server is configured to serve the correct interface, lan0, so the interface setting does not explain the incorrect DNS address.

- **Fix (what we changed):**

  In /etc/dhcp/dhcpd.conf, changed line 8 to option domain-name-servers 192.168.19.10;, checked the configuration with dhcpd -t -cf /etc/dhcp/dhcpd.conf (no errors), and restarted the service with systemctl restart isc-dhcp-server.

- **Confirmation (output showing it now works):**
  ```
  $ grep -n domain-name-servers /etc/dhcp/dhcpd.conf
  8:	option domain-name-servers 192.168.19.10;

  $ python3 /root/grading/check_lab.py --group lab01 --phase build
  [   3/3 ] C9   DHCP advertises the company DNS (192.168.19.10)
  [   3/3 ] C11  client resolves www via the leased resolver
  TOTAL: 25.0 / 25

  ```
  After this final fix, the client resolved company names using the DNS server supplied by DHCP, and the checker reported 25/25.

- **Found/proved by:** VII (recorded lab session)
- **Written up by:** Erik
