# AI Usage and Critique

Group: <name>   Members: <names>

## Part 3a: Declaration (required)
| AI tool | What we used it for |
| --- | --- |
| | |
| | |

(If you used no AI, write "None" and say how you worked instead.)

## Part 3b: Confirm you diagnosed first
We completed our own diagnosis (INCIDENT_LOG.md) before the comparison below.
Briefly, the faults WE found on our own: <list>

## Part 3c: Putting the AIs to the test
We gave the following to at least two AI tools: the exact prompt saved in evidence/ai1_chatgpt.md plus the six original broken config files.

| Fault (in our words) | We found it? | AI #1 (ChatGPT GPT-6) | AI #2 (<name>) | Was each AI actually right? |
| --- | --- | --- | --- | --- |
| Zone pointed to a missing file (db.MISSING) | Yes | Found | | AI #1: correct. It said BIND cannot load the zone and gave the right path, /etc/bind/db.novapeak.lab. This matches our named-checkconf -z "file not found" result. |
| Firewall dropped DNS on UDP 53 | Yes | Missed | | AI #1: missed it. It never mentioned a firewall or iptables. It only saw config files, and the rule is in no file. Its own check, dig @192.168.19.10, would have timed out, and it gave no hint why. |
| api record pointed to 192.168.19.1 instead of 192.168.19.40 | Yes | Partly: it saw the clash but chose the wrong main fix | | AI #1: partly right. It saw that api at .1 clashes with the PTR for .40 and with the router at .1, and it listed api to .40 as an option. But its main fix and its "corrected configuration" keep api at .1 and change the PTR to 1. That is the wrong direction. Checker C2 and the scenario card say api is .40. |
| DHCP advertised 8.8.8.8 instead of 192.168.19.10 | Yes | Found | | AI #1: correct. It ranked this first and gave the exact fix, option domain-name-servers 192.168.19.10. This matches Checker C9 and dhcpd.conf line 8. |
| Extra: change the api PTR to "1 IN PTR api" and call the reverse data a fault (its Fault #3 fix and its Fault #4) | No (not a fault) | Suggested | | AI #1: not needed, and it would break a correct record. The PTR 40 to api is right because api is .40. We checked the reverse zone in the lab and it works. |
| Extra: add a gateway A record for 192.168.19.1 (its Fault #5) | No (not a fault) | Suggested (it called it conditional) | | AI #1: not needed. It admitted this was optional. Clients reach the router by IP, and DNS resolution does not depend on it. |
| Extra: bump the SOA serial in both zones (its Fault #6) | No (not a fault) | Suggested | | AI #1: not needed. It admitted this is not the cause, because we have no secondary DNS server. |
| Extra: add an MX record for mail | No (not a fault) | Suggested (optional) | | AI #1: not needed. The mail A record already resolves, and the clients only look up names. |
| recursion no, listen-on { any; }, allow-query { any; }, INTERFACESv4="lan0" | No (not faults) | Correctly cleared | | AI #1: correct. It said these are not faults and the lan0 line can stay. Our lab checks agree: all of them work. |

For each AI suggestion that was WRONG or misleading, describe it and how you
verified it was wrong:
### AI #1 (ChatGPT GPT-6)

**Wrong main fix for the api record.** GPT-6 spotted that api at 192.168.19.1 clashes with the PTR for .40. But its main fix and its "corrected configuration" keep api at .1 and change the PTR to `1 IN PTR api`. That is the wrong record to change. Checker C2 and the scenario card say api must be 192.168.19.40, so the A record was the fault and the PTR was already right. It did mention .40 as an option, but only as a conditional, and it told us to choose based on the real address of the API server. It could not know that address, and we had to use the scenario card to settle it.

**Treated the reverse zone as a fault.** GPT-6 listed "Fault #4: the reverse zone must be checked" and said the PTR data was the problem. We checked the reverse zone in the lab and it works. The only bad data was the api A record in the forward zone. Following this advice would have changed a correct record.

**Padding that was not needed.** It also suggested a gateway A record (its Fault #5), a new SOA serial (its Fault #6), and an MX record. It labelled the first one "conditional", and it said the serial "is not the primary cause". None of the three is a fault in our lab, and none of them is behind the failure the client saw. They make the fault list look longer than it is: its table lists 7 "faults", but we proved 4, and its list did not even contain all of ours.

**What it missed, and what it did not say.** It never mentioned a firewall. The iptables rule that drops UDP port 53 is not in any config file, and `iptables -L` showed it in the lab. Removing the rule fixed the timeout. GPT-6 only saw config files, so it could not find this fault. Its own proof commands (`dig @192.168.19.10 ...`) would have timed out even with all its fixes applied. It never warned that its answer depended on the live system, which it could not see. Its "Final diagnosis" says the two primary faults are DHCP and the zone filename, and it sounds sure of that.

**What it got right.** It found the `db.MISSING` path and the DHCP 8.8.8.8 fault, and it gave the correct fix for both. It also said that `recursion no`, `listen-on { any; }`, `allow-query { any; }` and `INTERFACESv4="lan0"` are not faults. All of that agrees with our lab checks. One small point on its proof for the missing file: plain `named-checkconf` does not load zone files. We needed `named-checkconf -z` to see "file not found". Its `ls` and `journalctl` commands would still have shown the problem.

## Part 3d: Verdict
- Where our human diagnosis beat the AIs:
- Where an AI genuinely helped:
- What we learned about trusting AI to diagnose a live system it cannot see:
