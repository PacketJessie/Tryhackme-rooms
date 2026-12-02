# OWASP Top 10

Room: https://tryhackme.com/room/owasptop10

## What I did
This room covers the OWASP Top 10, the most common and serious web application security risks, with a short challenge for each one.

## Where I did it
I tested several of these risks in my own labs, with screenshots:
* **Injection.** SQL injection on a training app in [Error-based SQL injection](../web-application-security/mutillidae-dvwa-sql-injection.md), and a login bypass plus salary change on an employee app in [SQL injection: attack and defense](../web-application-security/sql-injection-attack-and-defense.md).
* **Cross site scripting.** Stored XSS that showed every visitor's cookie, then used it to act as another user, in [XSS: attack and defense](../web-application-security/xss-attack-and-defense.md).
* **Vulnerable and outdated components.** Nessus flagged an old jQuery version and TLS 1.0 in my [firewall and DMZ assessment](../network-security/firewall-dmz-vulnerability-assessment.md).
* **Security misconfiguration.** Default admin password on the firewall, cleartext FTP on the web server, and SMB signing not required, all in the same assessment.
* **Automated scanning of a web app.** [Wapiti scanner walkthrough](../web-application-security/wapiti-scanner-walkthrough.md).

## What I fixed
* **Injection:** prepared statements, so input can never change the query.
* **XSS:** turned on the HTML sanitizer (HTMLawed) and the other countermeasures in the PHP files.
* **Outdated components and misconfiguration:** recommended patching, turning off TLS 1.0 and FTP, changing default passwords and closing services that are not needed.

## Key takeaways
* The same mistakes keep showing up: trusting user input, old software and default settings.
* Every risk has a clear fix, and knowing the attack makes the fix easier to explain.

## How this applies in the real world
The OWASP Top 10 is the standard checklist for web application reviews. Being able to show the attack and the fix is what reviewers and hiring managers look for.
