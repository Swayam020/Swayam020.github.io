---
layout: post
title: "When a suppression rule hides an attack"
date: 2026-12-12 21:15:00 +0530
---

Every SIEM needs rules that say "ignore this". Without them the real alerts drown. But a rule that ignores the wrong
thing is worse than no rule at all, because it fails silently. In July one of my suppression rules was hiding
level-12 attack alerts, and nothing anywhere showed an error.

## Why suppression is needed

Windows event 4688 fires every time a process starts. On a normal workstation that is a constant stream:
updaters, browsers, services, Windows itself. An alert for each one is unreadable, so you write rules that push the
known-boring ones down to level 0.

On our Wazuh manager, level 0 has a sharp edge. We store alerts at level 3 and above and do not archive raw logs. A
rule that sets an event to level 0 does not just hide it from the dashboard. It leaves **no record anywhere**. If a
suppressor matches an attack, the attack is gone.

## The rules, and the bug

My 4688 rules had detections at level 12: Office starting a shell, PowerShell with encoded arguments, and
living-off-the-land binaries like `mshta` or `rundll32` with suspicious arguments. Next to them was a suppressor,
rule 100304, at level 0: "a program in System32 or Program Files, started by a normal parent such as `explorer.exe`,
is routine".

Every condition in that suppressor was reasonable. But `powershell.exe` lives in System32. So PowerShell launched
from Explorer with an encoded payload, the exact thing rule 100301 exists to catch, matched the suppressor too. And
the suppressor won. The event came out at level 0, and the alert never existed.

## Finding it

It came out of a review of the rules in early July. Windows event-channel logs cannot simply be pasted into
`wazuh-logtest`, because their decoder is built into Wazuh, so we used a bridge: a temporary test rule that lets a
replayed event reach the real rules. Replaying an attack-shaped event, encoded PowerShell started by Explorer, showed
it landing on the suppressor at level 0 instead of the detection at level 12. The fix went in on 2 July.

The lesson I took then was "test suppressors with attack events, not only with the benign events they were written
for". A suppressor tested only on the noise it should hide will always look correct.

## Why the suppressor won

I only understood the *why* properly in December, when I moved these rules into a public test suite and measured how
Wazuh 4.14 chooses between rules that have the same parent and both match an event:

1. a **level-0** rule always wins, wherever it sits in the file and whatever the other rule's level;
2. otherwise the **higher level** wins;
3. at equal level, the rule defined **first** wins.

The suppressor and the detection had the same parent, and the suppressor was level 0. It was going to win every time,
no matter how I ordered the file. Those three rules are now pinned by tests, so a Wazuh upgrade that changes them will
fail the build.

## The fix

The rules are now a tree. Detections at level 12 sit next to a "floor" rule at level 3 that catches every process no
detection matched, and the detections beat the floor by level. Every suppressor is a **child of the floor**, so no
level-0 rule ever shares a parent with a detection. A suppressor can only silence an event that has already failed
every detection.

Two more choices follow from the bug. Dual-use binaries (shells, `rundll32`, `certutil`, `reg`, `schtasks` and so on)
are never suppressed by path, because path alone cannot make them safe. They stay visible on the floor at level 3.
And the suppressor has no command-line condition, because most of our Windows agents do not log the command line,
and in Wazuh a rule that refers to a missing field never matches at all.

## Two more of the same family

On 13 July a detection fired level 12 on ordinary software installs. The pattern looked for `iex` (PowerShell's
Invoke-Expression), and `iex` appears inside `msiexec`. A word boundary, `\biex\b`, fixed it.

And while building the test suite in December, the same precedence rules turned up one more case. The rule that hides
the Wazuh agent's own checks also matched `secedit`, and it sat next to the rule meant to send `secedit` policy writes
to an alert. Both were level 0, so the one defined first won, and a policy change launched by the agent was silenced.
It is fixed in the public rules; the change to production is proposed and waiting for approval.

## Testing on replayed events

The rules are public at
[github.com/Swayam020/wazuh-detection-rules](https://github.com/Swayam020/wazuh-detection-rules), with 41 test cases
replayed through a real Wazuh manager in a container on every push. The repository also keeps the old versions of the
rules, and a script replays the regression events on them: the July rules silence the encoded PowerShell and raise
the false alarm on `msiexec`, and the current rules do neither.

That is the part I would do first next time. A suppression rule is a claim that something is safe. It deserves a test
that tries to prove the claim wrong.
