<img src="./assets/header.svg" width="100%" alt="David Gotten. Computer engineering student at HVL. Development, cloud and security.">

<sub>Each dot is a domain someone could register to imitate example.com. The yellow ones use look-alike characters. My <a href="https://github.com/davidbgotten/domain-typosquat-monitor">domain monitor</a> generated all 95.</sub>

Based in Bergen and Sandnes, Norway. Graduating in June 2027, and looking for a job in development, cloud and operations, or security.<br>
**[davidbgotten.github.io](https://davidbgotten.github.io/)** · [LinkedIn](https://www.linkedin.com/in/david-gotten-0753a1397/) · [TryHackMe](https://tryhackme.com/p/Gotten)

## Catching phishing domains early

Phishing often starts with a domain that looks almost right. I built a [command-line tool](https://github.com/davidbgotten/domain-typosquat-monitor) that lists the likely imitations of a domain, finds the ones already live, scores the risk of each, and alerts when a new risky one appears.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/pipeline-dark.svg">
  <img src="./assets/pipeline-light.svg" width="100%" alt="Five steps: generate look-alikes, keep the ones live in DNS, find the registration date through RDAP, score the risk as low, medium or high, alert only when a risky one is new.">
</picture>

| Design choice | Reason |
|:--|:--|
| **Standard library only** | A security tool should not bring in third-party code it can do without. |
| **Network code kept apart** | Generation and scoring never touch the network, so the tests run offline in under a second. |
| **Age weighs the most** | A look-alike registered in the last 30 days adds more risk than any other signal. |
| **Each domain alerts once** | Findings are kept in SQLite, so a scheduled scan only speaks up about something new. |

I'm also working through SOC Level 1 on TryHackMe.

## Built with others

<table>
<tr>
<td width="50%" valign="top">

**[Luseradar](https://github.com/sharoy674281/luserader)**

Warns when a fish farm is likely to pass the sea lice limit in two weeks. On data from 2024 onwards the model caught 62% of breaches, against 26% when assuming nothing changes. The price is more false alarms.

Python, scikit-learn, Streamlit<br>
With Rakhman Ismailov

</td>
<td width="50%" valign="top">

**[RPC middleware](https://github.com/sharoy674281/dat110-project1-rpc-group33)**

Remote procedure calls on top of plain TCP sockets, connecting a simulated temperature sensor, a controller and a display. Built from course starter code.

Java, Maven<br>
Group project in distributed systems

</td>
</tr>
</table>

## Background

Before HVL I served in the Norwegian Royal Guard (2023–2024), in a guard and security company, and was selected for its quick reaction force.

Beyond Java and Python I use SQL, JavaScript, Git, Bash and PowerShell, and have worked with Linux and Windows administration.
