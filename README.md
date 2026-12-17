# cyber-learning-notes
Learning cyber security: notes and progress log

Learning cyber security from scratch, starting December 2026. Logging what I learn as I go.

## 14 Dec 2026 - TryHackMe: Offensive security Intro 
- What I learned: used Dirbuster to find hidden pages on a fake bank site. Found an unprotected transfer page and transferred money.
- Key learning point: hiding a page isn't security. Sensitive pages require proper permission checks and logins.
- Terms learnt: offensive security (red team) attacking systems with permission to find weakness. Defensive security (blue team) spotting attacks and protecting systems.

## 15 Dec 2026 - TryHackMe: Defensive security intro 
- What I learned: defensive security is about identifying attackers and putting things in place to stop them. In this practice room I found the ip address the attackers were using and also the most recent URL the attackers used these were found through a SIEM where alerts and logs from all over the company are shown in one dashboard. 
- Key terms: SOC (security operations centre), IP address, SIEM (security information and event management).
- One thing to remember: Defenders work backwards by trying to figure out who attacked and what they were after rather than directly attacking back. 

## 16 Dec 2026 - TryHackMe: Careers in Cyber
- Roles that interest me: DevSecOps, Ai Security, Red Team (penetration testing). The careers quiz I completed said I am the red team.
- Jobs to develop towards: SOC analyst, IT support, Junior cloud/DevOps.
- One thing that surprised me: the amount of jobs available in cyber security. 

## 16 Dec 2026 - TryHackMe: Search Skills (Cyber Security 101)
- What I learned: Shodan finds internet-connected devices, VirusTotal
  checks files against many antivirus engines, and CVE databases list
  known software flaws.
- What confused me: What a CVE ID is. It's an ID for one known flaw in
  a piece of software (like a car recall number), not something per
  website. Format: CVE-YEAR-NUMBER, e.g. CVE-2024-21413 (Outlook).
- One thing to remember: Knowing where to look is a core skill.

## 17 Dec 2026 - Python day 1 (Automate the Boring Stuff, chapter 1)
- What I did: Installed VS Code and wrote my first program (hello.py),
  which asks for a name and age.
- What I learned: Values and operators make expressions, which
  evaluate to one value. = stores a value in a variable; == compares.
  input() always gives text, so use int() before doing maths with it.
- What confused me: Running the file from the wrong folder ("No such
  file or directory"). Fixed by using VS Code's own terminal.
- Practice questions: 8.5/10. Missed that bacon + 1 doesn't change
  bacon, because only = stores.
