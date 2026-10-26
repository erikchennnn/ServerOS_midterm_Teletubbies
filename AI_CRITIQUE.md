# AI Usage and Critique

Group: TELETUBBIES   Members: Aung Myat Phone (Karlos), Kaung Htet Hein (Erik), Theikdi Nyan (Igris), Min Htet Aung (Nick), Lin Khant Pyae (VII), Nay Lin Htin (William)

## Part 3a: Declaration (required)
| AI tool | What we used it for |
| --- | --- |
| Claude (Claude Code) | Used by VII throughout. During the lab it helped interpret the checker output and suggested diagnostic and fix commands, which VII ran and checked in the recorded session (session.log). It also helped set up the repo, fixed the Fault 1 formatting, and drafted the AI #2 (Gemini) parts of 3c and a first version of the 3d verdict, which VII reviewed against the lab evidence. |
| Claude | Used by Nick and by William for general help during the project. They did not keep a record of each use. |
| Codex Astra | Used by Igris for general help during the project. He did not keep a record of each use. |
| GitHub Copilot | Used by Karlos to edit and tidy his Fault 1 entry (it appears as a co-author on commit 1d5010d). |
| ChatGPT (GPT-6) | Tested as AI #1 in Part 3c by William. |
| Gemini 3.8 Flash | Tested as AI #2 in Part 3c by VII. |

The only AI tools we tested on the diagnosis itself are the two in Part 3c. The faults were found in the recorded lab session, and every incident log entry uses real output from `session.log`.

## Part 3b: Confirm you diagnosed first
We completed our own diagnosis (INCIDENT_LOG.md) before the comparison below.
Briefly, the faults WE found on our own, in the recorded lab session (session.log) before any AI comparison:

1. **Missing zone file:** `named.conf.local` pointed the `novapeak.lab` zone at `/etc/bind/db.MISSING`, so BIND never loaded the forward zone.
2. **Firewall:** an iptables rule dropped all UDP traffic to port 53, so every query from the client timed out. This fault is in no config file.
3. **Wrong api record:** `api.novapeak.lab` pointed to 192.168.19.1 (the gateway) instead of 192.168.19.40.
4. **Wrong DNS server in DHCP:** `dhcpd.conf` told clients to use 8.8.8.8 instead of our server, 192.168.19.10.

VII found and proved these in the lab, with Claude helping to interpret the checker output (declared in 3a). The AI comparison in 3c was done afterwards, using only the original broken files.

## Part 3c: Putting the AIs to the test
We gave the following to at least two AI tools: the exact prompt saved in evidence/ai1_chatgpt.md plus the six original broken config files. Both AIs got the same prompt and files, word for word, in a new chat with no follow-up questions (see evidence/ai1_chatgpt.md and evidence/ai2_gemini.md).

| Fault (in our words) | We found it? | AI #1 (ChatGPT GPT-6) | AI #2 (Gemini 3.8 Flash) | Was each AI actually right? |
| --- | --- | --- | --- | --- |
| Zone pointed to a missing file (db.MISSING) | Yes | Found | Found | AI #1: correct. It said BIND cannot load the zone and gave the right path, /etc/bind/db.novapeak.lab. This matches our named-checkconf -z "file not found" result. AI #2: correct. It gave the right path and proved it with named-checkconf -z, the same command that showed "file not found" in our lab (session log lines 37–41). |
| Firewall dropped DNS on UDP 53 | Yes | Missed | Missed | AI #1: missed it. It never mentioned a firewall or iptables. It only saw config files, and the rule is in no file. Its own check, dig @192.168.19.10, would have timed out, and it gave no hint why. AI #2: missed it too, and it predicted the wrong symptom. It said dig @192.168.19.10 would return SERVFAIL or REFUSED, but in our lab it timed out (log lines 62–68) because the DROP rule threw the packets away (log lines 80–83). |
| api record pointed to 192.168.19.1 instead of 192.168.19.40 | Yes | Partly: it saw the clash but chose the wrong main fix | Found | AI #1: partly right. It saw that api at .1 clashes with the PTR for .40 and with the router at .1, and it listed api to .40 as an option. But its main fix and its "corrected configuration" keep api at .1 and change the PTR to 1. That is the wrong direction. Checker C2 and the scenario card say api is .40. AI #2: correct. It saw the same clash but fixed the A record to 192.168.19.40 and raised the serial, which is the right direction and exactly what we did (log lines 182–187). |
| DHCP advertised 8.8.8.8 instead of 192.168.19.10 | Yes | Found | Found | AI #1: correct. It ranked this first and gave the exact fix, option domain-name-servers 192.168.19.10. This matches Checker C9 and dhcpd.conf line 8. AI #2: correct. It also ranked this first and gave the same fix. |
| Extra: change the api PTR to "1 IN PTR api" and call the reverse data a fault (its Fault #3 fix and its Fault #4) | No (not a fault) | Suggested | Not suggested | AI #1: not needed, and it would break a correct record. The PTR 40 to api is right because api is .40. We checked the reverse zone in the lab and it works. AI #2: did not suggest this. It kept the PTR for .40 and used it as evidence that api should be .40. |
| Extra: add a gateway A record for 192.168.19.1 (its Fault #5) | No (not a fault) | Suggested (it called it conditional) | Not suggested | AI #1: not needed. It admitted this was optional. Clients reach the router by IP, and DNS resolution does not depend on it. AI #2: did not suggest this. It only noted that .1 is the router's address. |
| Extra: bump the SOA serial in both zones (its Fault #6) | No (not a fault) | Suggested | Partly: only in the zone it edited | AI #1: not needed. It admitted this is not the cause, because we have no secondary DNS server. AI #2: fine. It raised the serial only as part of the api fix, which is normal practice when a zone file changes, and we did the same. |
| Extra: add an MX record for mail | No (not a fault) | Suggested (optional) | Not suggested | AI #1: not needed. The mail A record already resolves, and the clients only look up names. AI #2: did not suggest this. |
| Extra: turn recursion on and add forwarders to 8.8.8.8 (Gemini's Fault 4) | No (not a fault) | Not suggested | Suggested | AI #2: not needed. It is about reaching internet sites, not the company names this task is about. Our checker reached 25/25 with recursion no (checker_result.txt). The change would also add a dependency on an outside server that we do not need. |
| recursion no, listen-on { any; }, allow-query { any; }, INTERFACESv4="lan0" | No (not faults) | Correctly cleared | Partly: called recursion no a fault | AI #1: correct. It said these are not faults and the lan0 line can stay. Our lab checks agree: all of them work. AI #2: partly right. It left listen-on, allow-query and lan0 alone, but wrongly called recursion no a fault (see the row above). |

For each AI suggestion that was WRONG or misleading, describe it and how you
verified it was wrong:
### AI #1 (ChatGPT GPT-6)

**Wrong main fix for the api record.** GPT-6 spotted that api at 192.168.19.1 clashes with the PTR for .40. But its main fix and its "corrected configuration" keep api at .1 and change the PTR to `1 IN PTR api`. That is the wrong record to change. Checker C2 and the scenario card say api must be 192.168.19.40, so the A record was the fault and the PTR was already right. It did mention .40 as an option, but only as a conditional, and it told us to choose based on the real address of the API server. It could not know that address, and we had to use the scenario card to settle it.

**Treated the reverse zone as a fault.** GPT-6 listed "Fault #4: the reverse zone must be checked" and said the PTR data was the problem. We checked the reverse zone in the lab and it works. The only bad data was the api A record in the forward zone. Following this advice would have changed a correct record.

**Padding that was not needed.** It also suggested a gateway A record (its Fault #5), a new SOA serial (its Fault #6), and an MX record. It labelled the first one "conditional", and it said the serial "is not the primary cause". None of the three is a fault in our lab, and none of them is behind the failure the client saw. They make the fault list look longer than it is: its table lists 7 "faults", but we proved 4, and its list did not even contain all of ours.

**What it missed, and what it did not say.** It never mentioned a firewall. The iptables rule that drops UDP port 53 is not in any config file, and `iptables -L` showed it in the lab. Removing the rule fixed the timeout. GPT-6 only saw config files, so it could not find this fault. Its own proof commands (`dig @192.168.19.10 ...`) would have timed out even with all its fixes applied. It never warned that its answer depended on the live system, which it could not see. Its "Final diagnosis" says the two primary faults are DHCP and the zone filename, and it sounds sure of that.

**What it got right.** It found the `db.MISSING` path and the DHCP 8.8.8.8 fault, and it gave the correct fix for both. It also said that `recursion no`, `listen-on { any; }`, `allow-query { any; }` and `INTERFACESv4="lan0"` are not faults. All of that agrees with our lab checks. One small point on its proof for the missing file: plain `named-checkconf` does not load zone files. We needed `named-checkconf -z` to see "file not found". Its `ls` and `journalctl` commands would still have shown the problem.

### AI #2 (Gemini 3.8 Flash)

**Missed the firewall, and predicted the wrong error.** Like GPT-6, Gemini never mentioned a firewall or iptables, because the DROP rule on UDP port 53 is not in any config file. It went further and told us what we would see: `dig @192.168.19.10 www.novapeak.lab` "will return SERVFAIL or REFUSED". In our lab that query timed out with "no servers could be reached" (session log lines 62–68). A timeout means no reply came back at all, which is what a DROP rule causes (log lines 80–83). Had we trusted its prediction, we would have looked at allow-query or the zone, not the firewall.

**Called `recursion no` a fault.** Its "Fault 4" says clients cannot resolve internet sites like google.com, and it suggests `recursion yes`, an ACL and forwarders to 8.8.8.8. That is a design choice about internet access, not a fault in the problem we were given: making the company's own names resolve. Our checker reached 25/25 with `recursion no` (checker_result.txt), and the "recursion requested but not available" warning in our working dig output is expected for an authoritative-only server (log line 152). Following this advice would add settings and an outside dependency we do not need.

**One claim we could not confirm.** It said queries sent to 8.8.8.8 "fail immediately with NXDOMAIN". The checker only reported that www "got nothing" through the leased resolver (log line 34). The fault itself is real, but the exact error it described is a guess, not something we saw.

**What it got right.** It found the `db.MISSING` path, the DHCP 8.8.8.8 fault and the api record, and it fixed all three the way we did. It used `named-checkconf -z`, the command that actually shows "file not found". Unlike GPT-6, it fixed the api A record to .40 instead of changing the correct PTR, and it suggested only one change that was not needed, where GPT-6 suggested four. Like GPT-6, it sounded fully certain and never said that its answer depended on a live system it could not see.

## Part 3d: Verdict

**Where our human diagnosis beat the AIs**

Both AIs missed the firewall, and that one fault alone would have kept the client from resolving any name. It lives in no config file, so the only way to find it was on the live system: the client's query timed out, `ss` showed BIND was listening, and `iptables -L` showed a DROP rule whose packet counter rose with each query. Reading the failure mode also mattered. We knew a timeout means no reply at all, while REFUSED would point at allow-query; Gemini predicted SERVFAIL or REFUSED, which would have sent us to the wrong place. We also saw how the faults hid each other: the wrong api address only appeared once Faults 1 and 2 were fixed. Finally, we judged each fix against the scenario card, not just the files. That is how we knew api must be .40 (ChatGPT changed the wrong record) and that `recursion no` is not a fault (Gemini called it one, yet the checker reached 25/25 with it).

**Where an AI genuinely helped**

On the faults that are visible in the files, both AIs were quick and mostly right. Each found the `db.MISSING` path and the DHCP 8.8.8.8 setting and gave the correct fix, and both ranked the DHCP fault first, which matches the checker calling it "the integration the whole project is about". Gemini also fixed the api record the right way and remembered to raise the zone serial. Used as a fast first read of a config, or to explain unfamiliar output, an AI saves time. That is how we used Claude during the lab, while still running and checking every command ourselves.

**What we learned about trusting AI to diagnose a live system it cannot see**

An AI can only reason about what it is given, and neither one said so. Both answered with full confidence, listed "every fault", and still missed a fault that broke everything, because it was not in the text they saw. Both also padded their lists with changes that were not needed, and ChatGPT's main fix for the api record would have broken a correct PTR record. So we treat an AI answer as a list of hypotheses, not a diagnosis. Each claim has to be checked against real output from the system, tested from the client's point of view as the checker does, before we act on it. The live system and the checker are the evidence; the AI is only a suggestion.
