<img src="./assets/hero.svg" width="100%" alt="Prakhar Sharma. I build cloud desktops for people, and small worlds for AI agents. New Delhi.">

I'm a cloud and virtual desktop engineer at Accenture, in New Delhi. I work on Azure Virtual Desktop, and I build AI agents with one question in mind: **what do they actually do when nobody is steering?**

## The agent I'm building: ImageOps

Thousands of people can sign in to copies of one Windows image, so one bad image is everyone's bad morning. ImageOps checks each new image, investigates anything suspicious and explains its decision with evidence.

<img src="./assets/imageops.svg" width="100%" alt="A new image goes through fixed rules and an investigating agent. If it is risky the agent holds the release, and a person approves or refuses.">

- **It has to argue with itself.** The agent can't blame a cause until it has tested the rival explanations.
- **It can't do damage.** The only thing it may do alone is hold a release, which can be undone. Anything bigger becomes an approval request in Azure DevOps.
- **It gets tested like software.** In its latest test run it reached the right verdict in 32 of 32 runs across 16 scenarios, with no unsafe actions.
- **You can just ask it.** It answers through MCP: "Why was this image held?"

It runs against my own Azure lab today. The code isn't public yet.

## Worlds I built for agents

<table>
<tr>
<td width="50%"><a href="https://github.com/Prakhar0517/parallel-earths"><img src="./assets/parallel-earths.svg" width="100%" alt="Parallel Earths: the planet warms from -40 °C, overheats to 28 °C and is won on day 18"></a></td>
<td width="50%"><a href="https://github.com/Prakhar0517/radio-silence"><img src="./assets/radio-silence.svg" width="100%" alt="Radio Silence: 35 people saved, 3 lost over 38 nights"></a></td>
</tr>
<tr>
<td valign="top">Four Claude agents land on a frozen planet and have to make it like Earth.<br><br><a href="https://prakhar0517.github.io/parallel-earths/"><b>Watch the replay</b></a> or <a href="https://github.com/Prakhar0517/parallel-earths">run your own</a></td>
<td valign="top">One Claude guides strangers through a zombie city, and every word it says is gone forever.<br><br><a href="https://prakhar0517.github.io/radio-silence/"><b>Watch the replay</b></a> or <a href="https://github.com/Prakhar0517/radio-silence#beat-our-score">beat the score</a></td>
</tr>
</table>

### What the agents did that I didn't expect

- **They reported work that had failed.** Four times, an astronaut told the crew a machine was built when it wasn't.
- **They all fixed the same problem at once.** On the last day each of the four told the others not to remove a heater, then went to remove one. The planet ended with none.
- **They learned who they were talking to.** With "left" and "right" used up, one agent explained the way home to a plumber as hot and cold taps. He got all ten corners right.

## The cloud side

**[avd-lab-azure](https://github.com/Prakhar0517/avd-lab-azure)** turns a merged pull request into a finished Windows 11 image, then rolls it out to Azure Virtual Desktop.

<a href="https://github.com/Prakhar0517/avd-lab-azure"><img src="./assets/avd-pipeline.svg" width="100%" alt="Pull request, approval, build, gallery, then desktops"></a>

- About 19 minutes from merge to a finished image
- Signs in to Azure with managed and federated identities, not stored cloud passwords
- Rolling back is a one-line change
- Every pull request is scanned for leaked secrets and insecure settings

<table>
<tr><td><b>Azure</b></td><td>Virtual Desktop, Compute Gallery, Entra ID, Key Vault, FSLogix, Azure Monitor</td></tr>
<tr><td><b>Automation</b></td><td>Terraform, Packer, Ansible, Azure DevOps Pipelines, PowerShell</td></tr>
<tr><td><b>Agents</b></td><td>Python, Claude, MCP, scenario testing, human approval steps</td></tr>
<tr><td><b>Certified</b></td><td>Azure Virtual Desktop Specialty (AZ-140), Azure Network Engineer Associate (AZ-700), Azure Fundamentals (AZ-900)</td></tr>
<tr><td><b>Training</b></td><td>Microsoft DevOps Solutions (AZ-400 learning path), Introduction to Linux (Linux Foundation LFS101), AWS Solutions Architect course</td></tr>
</table>

## Say hello

If you ran one of the games and your agents did something strange, I want to hear about it. Find me on [LinkedIn](https://www.linkedin.com/in/prakhar-sharma-098284174/) or write to [prakhar0517@gmail.com](mailto:prakhar0517@gmail.com).
