---
layout: post
title: "The alert that wasn't blocked: a VPN password spray"
date: 2026-12-12
---

For three weeks our SIEM told us it was blocking an attack. Every hour it raised an alert, and every time it
"blocked" the attacker. More than a thousand blocks. The dashboard looked like a defence that was working.
It wasn't, and finding out why taught me more than any alert I had triaged before.

## What the dashboard showed

I work in a security operations team, and part of my day is triaging alerts from our Wazuh SIEM. In early
December one alert stood out because it never went away: a brute-force rule on our VPN portal, firing about
once an hour, every hour. 163 times in seven days.

Looking at the events behind it, this was not one attacker guessing one password. It was a distributed
password spray that had been running since the middle of November. In the alert samples from 30 days I counted
193 source IP addresses and 671 different usernames, and that is a lower bound, because only the events
attached to alerts were visible. The usernames were generic ones like `administrator`, test accounts, and other
companies' e-mail addresses. Someone was running a leaked list against every VPN they could find, and ours was
on it.

A rule that fires every hour carries no information. You stop looking at it. That is the first problem.

## Where the "block" really ran

The brute-force rule was wired to an active response called `firewall-drop`: when it fires, Wazuh adds the
attacker's IP to a firewall block list. That sounds right. So I traced where the block was applied.

The VPN portal is on our perimeter firewall. The firewall sends its logs to the Wazuh manager as syslog. To
Wazuh, those events come from the manager itself, not from an agent on the firewall. So `firewall-drop` ran
where the event came from: on the **manager**. Every "block" added the IP to the SIEM server's own iptables.
The attackers never touched that machine. The firewall they were hitting never received a single block.

And each block covered only the IP in the last event that triggered the rule, one address out of hundreds. Over
a thousand entries in the active-response log, and none of them did anything.

## What was missing

The more serious problem was something we could not see at all. Our manager only stores alerts at level 3 and
above, and it does not archive raw logs. A single failed VPN login was a level-2 event: counted, never stored.
A **successful** VPN login was a stock rule at level 2 as well. Also never stored.

So the question that matters most in a password spray, did any password work, could not be answered from the
SIEM. There were zero success events in the alerts. Not because nobody got in, but because the SIEM had no way
to say.

## The rules I added

I made three changes, with backups taken first and each one tested in `wazuh-logtest` against the real format of
a successful login from earlier archives:

1. **Removed the brute-force rule from the active response.** A block that runs on the wrong host is worse than
   no block, because it makes the dashboard look defended.
2. **A level-3 rule that stores every successful VPN login.** Nobody at the company uses that VPN, so any
   success there is suspicious by itself, and now there is a record of it.
3. **A level-12 rule for a success from an address that failed in the last 15 minutes.** That is what a
   successful spray looks like.

In testing, a success alone gave the level-3 alert, a failure followed by a success from the same address gave
level 12, a success from a different address did not, and the brute-force rule still fired on repeated
failures. The rule has a known limit: a spray that succeeds on its first try from a fresh address will not
trigger the level-12 rule. The level-3 rule still records it.

## The real fix was not in the SIEM

Detection is not enforcement. The place to stop a password spray is where the passwords are checked, so I
proposed multi-factor authentication on the firewall itself. My senior approved it, and it is now deployed.
With MFA, a correct password from a leaked list is not enough to get in.

## What I took from it

A quiet dashboard is not a defence. The SIEM showed an alert and a block every hour, and that looked like
control. What mattered was where the block ran, and what the SIEM could not see. Now when I look at an automated
response, the first thing I check is where it actually executes and what it actually touches. And when an alert
fires so often that nobody reads it, I treat that as a finding in itself.
