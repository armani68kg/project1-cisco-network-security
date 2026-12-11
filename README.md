# Project 1: Building and Securing a Small Enterprise Network in Cisco Packet Tracer

This was my first project in a self-driven portfolio series, moving on from certs and guided labs into actually designing and building something from scratch. The brief I gave myself: build a small 3-department enterprise network, then lock it down properly and prove the security actually works instead of just configuring it and hoping.

## What I built

- 1 router (R1), doing router-on-a-stick inter-VLAN routing
- 2 switches (SW1 and SW2)
- 1 server
- 6 PCs, split across three departments

**VLANs:**
- VLAN 10 — Sales — 192.168.10.0/24
- VLAN 20 — IT — 192.168.20.0/24
- VLAN 30 — Management — 192.168.30.0/24
- VLAN 999 — Parking (every unused port gets dumped here and shut down)

The server sits in the IT VLAN with a static IP; everything else pulls DHCP from R1.

## Security I put on it

It's not enough to just get devices pinging each other, so I added:

- SSH only for remote management — no Telnet at all
- Local admin account + encrypted enable secret + login banner
- Port security on every access port (sticky MAC, max 1 address, shuts the port down if anything else tries to use it)
- All unused ports shut down and parked on an unused VLAN
- An ACL stopping Sales from reaching Management
- A second ACL + access-class restricting SSH on the router to the Management subnet only

## How it actually went (because it wasn't smooth)

I'm documenting the mess-ups too, because honestly that's most of where the learning happened.

**Typed a command into the wrong device.** Early on I tried to rename a switch to SW2 but was still sitting in the router's own terminal — ended up renaming the router by accident instead. Easy mistake when you've got multiple CLI tabs open; just had to rename it back and actually click into the right device icon.

**`crypto key generate rsa modulus 1024` doesn't work as one line** on this IOS image — it throws an invalid input error. You have to run `crypto key generate rsa` with nothing after it and let it ask you interactively for the bit size.

**Pasting a long ACL line broke it in half.** The terminal cut `access-list 110 deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255` into two separate commands when I pasted the whole config block at once. Had to slow down and type/paste one command at a time instead of dumping a whole block in.

**R1 lost its entire config** after I left and came back later — booted straight into the "would you like to enter basic setup" wizard, meaning `write memory` either didn't take or the Packet Tracer file wasn't saved right after. Had to rebuild the whole router config from scratch. This time I made sure to hit Ctrl+S immediately after every `write memory`, not just at the end of the session.

![Early topology with a wrong direct router-to-switch cable](images/01-first-wrong-cabling.jpg)

**Cabling was wrong for a while.** At one point there was a direct cable from the router straight to the second switch, which isn't part of the design at all — the router should only ever touch one switch, with the second switch reached through a trunk between the switches. Had to delete that extra cable and add the actual switch-to-switch trunk link, which had been missing the whole time.

![Fixing the switch-to-switch cabling](images/02-deleted-bad-cable.jpg)
![Link coming up green after the fix](images/03-switch-to-switch-fixed.jpg)

**Native VLAN mismatch.** Once the switches were linked correctly, I got a `%CDP-4-NATIVE_VLAN_MISMATCH` warning. Turned out the cable had landed on a port (Gi0/2) that had never actually been configured as a trunk — only Gi0/1 had the trunk settings, so Gi0/2 was still sitting on default VLAN 1. Fixed it by applying the trunk config to the actual port the cable was using, rather than moving the cable again.

![The CLI logs showing the mismatch and the fix, plus R1's full config for reference](images/12-cli-logs-native-vlan-mismatch.jpg)

**Mixed up which switch was which.** I'd planned on paper for the switch wired to the router to be the Management switch, but it turned out to actually be the one holding the Sales/IT/Server config instead — the opposite of what I expected. Rather than fight the diagram, I just checked `show running-config | include hostname` directly on the device and went with what was physically true instead of what I'd planned on paper.

### Connectivity testing — the part that actually proves it works

Once everything was up, I ran through a deliberate set of tests instead of just assuming the config was right:

- **Same VLAN (PC0 → PC1):** worked first try, 4/4 pings.
- **Cross-VLAN, allowed (PC0 Sales → Server0 in IT):** mostly worked — first packet timed out (normal ARP delay the first time R1 routes between VLANs), then succeeded. Proved inter-VLAN routing was actually working.
- **Cross-VLAN, blocked (PC0 Sales → PC4 Management):** 100% loss, and R1 itself replied "Destination host unreachable" — that's the ACL actively rejecting it, not just a broken link. Exactly what it's supposed to do.
- **SSH from Sales:** refused outright.
- **SSH from Management:** worked, logged straight into R1, banner and all.

![PC0 confirming DHCP and gateway via ipconfig](images/04-pc0-ipconfig-dhcp.jpg)

### Proving port security actually works

This one took the most back-and-forth, so I'm documenting it properly because the troubleshooting was half the lesson.

The plan: unplug the legitimate PC from a port, plug in a different one, and watch the port shut itself down because the "sticky" MAC address no longer matches.

First attempt didn't trigger anything — violation count stayed at 0. Turned out the original PC was never actually unplugged, so the switch was still only ever seeing the MAC it already trusted. I checked this properly instead of guessing, using `show port-security address` and `show mac address-table` to see exactly which MAC was locked to which port.

![Checking the topology to see exactly what was plugged in where](images/05-pc4-topology-check.jpg)

Also noticed the replacement PC (PC6) had no IP address at all when I checked `ipconfig /all` — it had never actually been switched to DHCP.

Fixed properly this time: deleted the original PC's cable completely, ran a fresh cable from the replacement PC straight into the same port, set it to DHCP, then pinged. That one frame was all it took — the port shut itself down instantly (`Secure-shutdown`), logged the intruding MAC address, and the violation counter went to exactly 1.

Then I made one more mistake trying to recover it: ran `shutdown` / `no shutdown` on the port while the "intruder" PC's cable was still plugged in — the port came back up, immediately saw the same wrong MAC again, and shut itself straight back down a second time. Lesson learned: you have to physically unplug the offending device *before* cycling the port, not after.

![Recovery log showing the port shutting back down because the intruder was still plugged in](images/06-portsec-recovery-pc6-still-plugged.jpg)
![Full recovery log](images/07-portsec-recovery-log.jpg)

Did it properly the second time — unplugged the intruder, reconnected the original PC, then cycled the port — and it came back clean: `Secure-up`, correct MAC, violation count back to 0.

![Final topology, fully recovered and back to normal](images/08-topology-clean-after-recovery.jpg)

## What this actually proves

By the end of this I had real evidence, not just a config file, that:

1. VLAN segmentation and inter-VLAN routing both work
2. DHCP is correctly scoped per department
3. Sales genuinely cannot reach Management — the router actively blocks it
4. Only Management can SSH into the router — everyone else is refused
5. Plugging an unrecognised device into an access port genuinely takes that port down

## Files in this folder

- `README.md` — this write-up
- `project1-notes.txt` — my raw working notes: every command, every mistake, every fix, written while I was actually doing it
- `images/` — screenshots referenced above

## What's next

This was project 1 of 9 in a series — next up is capturing and analysing ARP traffic, then straight into Wireshark.
