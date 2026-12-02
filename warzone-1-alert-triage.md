# Warzone 1: IDS/IPS alert triage

Room: https://tryhackme.com/room/warzoneone

## What I did
This room puts you on a SOC shift. An intrusion detection system raises a network alert, and my job was to investigate the traffic, decide if it was a true positive, and pull out the indicators (IP addresses, domains) that should be blocked.

## Where I did it
I practiced every part of this in my own labs:
* **Following the traffic.** In [Network forensics: tracing a harassment email](../network-analysis/network-forensics-email-harassment.md) I started from one public IP, filtered the capture in Wireshark, matched the packets to the email timestamps, found the one internal host behind NAT, and confirmed it in NetworkMiner.
* **Seeing what attackers actually do.** My [DShield honeypot on AWS](../linux-cloud-automation/dshield-honeypot-on-aws.md) logged 633 firewall events and 2 web requests in one day, almost all automated scanning. That showed me what normal background noise looks like compared with a real alert.
* **Seeing it from the network side.** In my [firewall and DMZ assessment](../network-security/firewall-dmz-vulnerability-assessment.md) I scanned a firewall from the attacker machine and saw all 1000 ports come back filtered, then found FTP, SSH and HTTP open on the DMZ web server. That is the kind of activity an IDS alerts on.
* **Reading the evidence in emails.** In my [phishing lab](../network-security/phishing-and-email-spoofing-defense.md) I read the headers of a spoofed email and saw it Blocked by SPF.

## What I concluded and how I confirmed it
In the room I did not trust the alert on its own. I checked the traffic behind it before calling it a true positive and listing the indicators. In my forensics lab I worked the same way: narrow the traffic, find the host, match it to the time, then confirm with a second tool before writing the conclusion.

## Key takeaways
* An alert is a lead, not an answer. The traffic decides.
* Two sources agreeing is much stronger than one.
* Knowing what normal scanning noise looks like (from the honeypot) makes real threats easier to spot.
* The indicators I find are what the team blocks and shares.

## How this applies in the real world
SOC and threat intelligence analysts triage alerts all day. Turning one alert into confirmed indicators is the first step toward blocking the activity and sharing the findings.
