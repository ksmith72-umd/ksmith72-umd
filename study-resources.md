![Keith Smith | Defensive Cybersecurity](./banner.png)

# Cybersecurity Study Resources

[Certification Roadmap](./certification-roadmap.md) · [Instagram](https://www.instagram.com/keithsmith.sec/) · [GitHub](https://github.com/ksmith72-umd)

**If you have 20 minutes, start here.** Compare a failed Windows sign-in with a successful one using Microsoft’s two examples. You can do this exercise without installing anything.

## A first Windows log exercise

1. **5 minutes.** Compare Microsoft’s examples for [event 4625, failed sign-in](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625) and [event 4624, successful sign-in](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624). Find the account name, logon type and source address in each example.
2. **10 minutes.** Read this practice case. A lab account records two failures from PC1 at 09:02 and 09:03. The same account records a success from PC2 at 09:04. Write down what changed and what you would verify next.
3. **5 minutes.** Compare your answer with mine. The device changed. The records show that the account logged in successfully on PC2. They don’t tell us who used either PC. I’d check whether the user expected that sign-in and what the account accessed afterward.

## CompTIA exam prep

Start with the exam code on your study plan. Match your videos and practice questions to that version.

**[A+ Core 1 · 220-1201](https://www.professormesser.com/free-a-plus-training/220-1201/220-1201-video/220-1201-training-course/)** covers hardware and networking. Use Professor Messer’s free videos to review a topic, then explain how you’d troubleshoot it.

**[A+ Core 2 · 220-1202](https://www.professormesser.com/free-a-plus-training/220-1202/220-1202-video/220-1202-training-course/)** is my current focus. Pick a topic from the [official objectives](https://comptiacdn.azureedge.net/webcontent/docs/default-source/exam-objectives/comptia-a-220-1202-exam-objectives.pdf) and find the matching lesson. Try [Social Engineering, section 2.5](https://www.professormesser.com/free-a-plus-training/220-1202/220-1202-video/social-engineering-220-1202/) and explain how you’d verify an unexpected support request.

**[Network+ · N10-009](https://www.professormesser.com/network-plus/n10-009/n10-009-video/n10-009-training-course/)** covers networking fundamentals. Pair the DHCP lessons with the Packet Tracer exercise below.

**[Security+ · SY0-701](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/)** covers security concepts and operations. After a lesson on access controls, explain why someone can sign in to a shared folder but can’t edit its files.

## Networking and packet analysis

**[Cisco Networking Basics](https://www.netacad.com/courses/networking-basics)** is a free starting point for IP addresses, switches and routers. Use the [official CCNA page](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccna/index.html) to check which exam topics apply to your test date.

**[Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer)** lets you simulate a network. Try my [small office lab](https://github.com/ksmith72-umd/small-office-network-configuration). Record the address, mask and gateway on each PC. Repeat after switching to DHCP and compare the ping results.

**[Wireshark User’s Guide](https://www.wireshark.org/docs/wsug_html_chunked/)** explains packet analysis. Open a practice capture, apply the display filter `dns` and match a query to its response. Record the name requested and the answer you saw.

## Security operations labs

**[LetsDefend SOC Fundamentals](https://app.letsdefend.io/training/lessons/soc-fundamentals)** is a free introduction to how a security operations center handles alerts. Start here if you’re new to alert triage.

**[TryHackMe SOC Level 1](https://tryhackme.com/path/outline/soclevel1)** offers guided investigations. **[Hack The Box Academy’s SOC Analyst path](https://academy.hackthebox.com/path/preview/soc-analyst)** groups lessons by job role. Pick one path and complete a single case before starting another.

**[CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/)** offers investigation labs with free and premium options. Pick a beginner case and write a timeline using the evidence provided. Some activities on these platforms require a paid plan.

## Searching logs and studying cloud security

**[Splunk’s free courses](https://www.splunk.com/en_us/training/free-courses/overview.html)** introduce search and reporting. Practice turning a set of events into a count by source.

**[Microsoft Learn’s KQL tutorial](https://learn.microsoft.com/en-us/kusto/query/tutorials/learn-common-operators)** uses public sample data. Try `where` to narrow the records and `summarize` to count them by category.

**[Microsoft SC-900](https://learn.microsoft.com/en-us/credentials/certifications/security-compliance-and-identity-fundamentals/)** covers cloud identity and access. **[SC-200](https://learn.microsoft.com/en-us/credentials/certifications/security-operations-analyst/)** focuses on investigating threats with Microsoft security tools. For hands-on defensive training, review the [Blue Team Level 1 syllabus](https://www.centri.org/certifications/blue-team-level-1) before paying for a course.

## Keep a security log

Read one [SANS Internet Storm Center diary entry](https://isc.sans.edu/) or review a new entry in [CISA’s Known Exploited Vulnerabilities data](https://github.com/cisagov/kev-data). Save the original source and separate what happened from when it was reported.

I organize my notes in [Obsidian](https://help.obsidian.md/). You can use the same four prompts in any notes app.

- What question am I investigating?
- Which log entry, packet or source supports my answer?
- What else could explain the result?
- What would I check next?

---

**Keith Smith** · University of Maryland, Class of 2028 · [@keithsmith.sec](https://www.instagram.com/keithsmith.sec/)
