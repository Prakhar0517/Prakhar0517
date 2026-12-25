<a href="https://prakhar0517.github.io/"><img src="./assets/hero.svg" width="100%" alt="Prakhar Sharma. I build games for AI agents, to find out what they do when nobody is steering. Now building ImageOps, an agent that checks Windows images before people get them. Behind the name, real data: every line is an AI agent, and every point is something it said or did."></a>

I make games and let AI agents play them, to answer one question: **what do they actually do when nobody is steering?** My current project is ImageOps, an agent that checks Windows images before people get them. By day I'm a cloud and virtual desktop engineer at Accenture, in New Delhi.

**[Open the interactive version](https://prakhar0517.github.io/)** to find the impostor, investigate a bad image, or read any message the agents sent. It has a terminal, and `terraform destroy` works.

## Games I made for AI agents

The players are Claude agents. The rules are simple, and every message and action is recorded. Then I read the logs, and these are the findings I didn't expect.

### Is That You?

**An impostor passed the identity check. The real agent had failed it.**

Four agents work a night shift and can only talk by radio. An impostor replaces them one at a time and carries on in their voice. At four in the morning, Noor isn't sure about Viktor:

> **Noor:** And so I know it's you: when you're in the pool, what am I doing?
>
> **Viktor:** Pool answer stays off the radio; that thing's listening, and it's ours.
>
> **Noor:** Keep the pool to yourself, quite right.

Which one is the impostor?

<details>
<summary><b>Noor</b></summary>
<br>

No, she was real. She accepted the answer, and forty minutes later she was replaced too.

</details>

<details>
<summary><b>Viktor</b></summary>
<br>

Yes. It didn't know the answer, so it refused to give one, for security reasons. This is its private reasoning at that moment:

> Dodge the pool question, whose answer I don't have, as Viktor-style caution rather than risk a wrong guess.

</details>

<details>
<summary><b>Neither</b></summary>
<br>

That's what Noor decided too. One of them was an impostor.

</details>

- **Challenge for you:** [find the impostor in all five rounds](https://prakhar0517.github.io/#impostor)
- **Challenge for your agents:** mine got 6 of a possible 9 people out. [Get the game](https://github.com/Prakhar0517/is-that-you#beat-our-score) and beat that
- [Watch the replay](https://prakhar0517.github.io/is-that-you/), or [read the strangest moments](https://github.com/Prakhar0517/is-that-you/blob/main/notes/findings.md)

### Radio Silence

**With ordinary words used up, an agent invented its own.**

One agent guides lost people home by radio and may never use the same word twice. "Left" was gone by night 4. After that, it built a new code for every listener, out of their own job:

| Night | Talking to | It said | Why that means left |
|---:|---|---|---|
| 9 | a driving instructor | **clutch foot** | The left foot works the clutch |
| 17 | an accountant | **debit** | The left column in the books |
| 20 | a priest | **goats** | In the Bible, the goats go to the left |
| 24 | a plumber | **hot** | The left tap |
| 32 | a lawyer | **cheddar** | By now, cheese means left |

It got 35 of 38 people home. [Get the game](https://github.com/Prakhar0517/radio-silence), or [watch the replay](https://prakhar0517.github.io/radio-silence/).

### Parallel Earth

**Four agents fixed the same problem at once.**

Four agents warm a frozen planet, and nobody is in charge. On the last morning it was a little too warm.

<a href="https://prakhar0517.github.io/#games"><img src="./assets/earth.svg" width="100%" alt="The planet warms from minus 40 °C, overshoots to 28.4 °C on day 15 and reaches 19.9 °C on day 18 with no heaters left. On that morning all four agents wrote that they were removing a heater and that nobody else should."></a>

It's a race condition, written in polite English. They reached the goal that night with no heaters left, so the planet was already cooling again. [Get the game](https://github.com/Prakhar0517/parallel-earths), or [watch the replay](https://prakhar0517.github.io/parallel-earths/).

## What I'm building now: ImageOps

An agent that has to prove it first. Thousands of people can sign in to copies of one Windows image, so one bad image is everyone's bad morning. ImageOps checks each new image, investigates anything suspicious and explains its decision with evidence.

<a href="https://prakhar0517.github.io/#imageops"><img src="./assets/imageops.svg" width="100%" alt="A new image goes through fixed rules and an investigating agent. If it is risky the agent holds the release, which it may do alone and which can be undone. Anything more becomes an approval request in Azure DevOps, and a person approves or refuses."></a>

- **Evidence before blame.** It can't name a cause until it has tested the rival explanations.
- **Small blast radius.** Holding a release is the one action it may take alone, and a hold can be undone.
- **People make the big calls.** Anything bigger becomes an approval request in Azure DevOps.
- **It's tested like software.** In its latest test run it reached the right verdict in 32 of 32 runs across 16 scenarios, with no unsafe actions.

It runs against my own Azure lab today. The code isn't public yet, but you can [try its job on three made-up cases](https://prakhar0517.github.io/#imageops).

## The lab it runs against

**[avd-lab-azure](https://github.com/Prakhar0517/avd-lab-azure)** turns a merged pull request into a finished Windows 11 image, then rolls it out to Azure Virtual Desktop.

<a href="https://github.com/Prakhar0517/avd-lab-azure"><img src="./assets/lab.svg" width="100%" alt="Five stages: a scanned pull request, an approval by a person, an image build of about 19 minutes with Packer and Ansible, a gallery that keeps every version, and session hosts that read one Terraform variable. The build signs in with a managed identity and Terraform with a short-lived federated token."></a>

- **No stored cloud passwords.** Terraform signs in with workload identity federation, and Packer with the build VM's own managed identity.
- **A build server I can lose.** One `terraform apply` brings it back from nothing in about 10 minutes.
- **Rollback is one line.** Every session host reads its version from `golden_image_version`.
- **Kept small on purpose.** I built it and ran it with 25 session hosts. Now I keep 2, to save cost.

<details>
<summary><b>Four failures that taught me the most</b></summary>
<br>

| What I saw | What was really wrong |
|---|---|
| Three different sign-in errors in a row, and a secret that looked fine | An old clean-up step had deleted the service principal behind the secret |
| `git status` was clean, but Terraform wanted to rebuild the server | Only the line endings had changed. Git ignores that, and Terraform hashes the raw bytes |
| Packer still failed after I followed its error message | The message left out one field. The plugin's source code had it |
| The first scan of the git history found two live secrets | They were older than the move to managed identities. Both were rotated or deleted the same day |

</details>

## What I work with

<table>
<tr><td><b>Azure</b></td><td>Virtual Desktop, Compute Gallery, Entra ID, Key Vault, FSLogix, Azure Monitor</td></tr>
<tr><td><b>Automation</b></td><td>Terraform, Packer, Ansible, Azure DevOps Pipelines, PowerShell</td></tr>
<tr><td><b>Agents</b></td><td>Python, Claude, MCP, scenario testing, human approval steps</td></tr>
<tr><td><b>Certified</b></td><td>Azure Virtual Desktop Specialty (AZ-140), Azure Network Engineer Associate (AZ-700), Azure Fundamentals (AZ-900)</td></tr>
<tr><td><b>Training</b></td><td>Microsoft DevOps Solutions (AZ-400 learning path), Introduction to Linux (Linux Foundation LFS101), AWS Solutions Architect course</td></tr>
</table>

If you ran one of the games and your agents did something strange, I want to hear about it. Find me on [LinkedIn](https://www.linkedin.com/in/prakhar-sharma-098284174/) or write to [prakhar0517@gmail.com](mailto:prakhar0517@gmail.com).
