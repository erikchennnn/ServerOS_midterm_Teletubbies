# Incident Log

Group: TELETUBBIES   Members: Aung Myat Phone (Karlos), Kaung Htet Hein (Erik), Theikdi Nyan (Igris), Min Htet Aung (Nick), Lin Khant Pyae (VII), Nay Lin Htin (William)
Company / domain: novapeak / novapeak.lab

Fill in ONE entry per fault you found. Paste real command output -- an entry
without evidence earns little. Copy this block for each fault.

---

## Fault 1 - forward zone points to a missing file

- **Symptom (what we observed):**
  ```
  <paste the command and its output that showed something was wrong>
  ```
- **Hypothesis (what we suspected and why):**
  <your reasoning>
- **Proof (the command that confirmed the cause):**
  ```
  <paste the command and output that proved it>
  ```
- **Fix (what we changed):**
  <the change>
- **Confirmation (output showing it now works):**
  ```
  <paste the corrected output>
  ```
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
  The client tried to query the DNS server but received no reply. We suspected that BIND was not listening on the server’s address or that a firewall was dropping the requests. If BIND had received the query and rejected it, the answer would be REFUSED. So We checked both the listening address and the firewall rules.
- **Proof (the command that confirmed the cause):**
  ```
  <paste the command and output that proved it>
  ```
- **Fix (what we changed):**
  <the change>
- **Confirmation (output showing it now works):**
  ```
  <paste the corrected output>
  ```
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
  <paste the command and its output that showed something was wrong>
  ```
- **Hypothesis (what we suspected and why):**
  <your reasoning>
- **Proof (the command that confirmed the cause):**
  ```
  <paste the command and output that proved it>
  ```
- **Fix (what we changed):**
  <the change>
- **Confirmation (output showing it now works):**
  ```
  <paste the corrected output>
  ```
- **Found/proved by:** VII (recorded lab session)
- **Written up by:** Erik
