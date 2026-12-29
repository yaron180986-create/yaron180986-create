<p><img src="https://raw.githubusercontent.com/yaron180986-create/yaron180986-create/main/header.svg" alt="Yaron Avital. AI models research, build and check. I decide what goes live. A person fits the last block into a wall." width="100%"></p>

### "Tomorrow's biggest mistake is software that works perfectly and doesn't do what we meant."

I build software with AI models from different companies. Several of them research. In the current setup two of them build, and each one examines what the other built. I choose which models fill which roles, I set the conditions for merging, and I decide what goes live.

When an AI model says "done", it is telling me what it believes. I want to know what ran, on which version, and what nobody checked.

## What I'm building

**[NoBroken AI](https://github.com/NoBroken-AI)** is the team itself: models from different companies that research, build and review software together, with a person in charge. It is in private development, and I am its first user.

I designed it so that it is not tied to one AI company or ecosystem. The roles stay the same, and the models that fill them can change. Agents from four separate environments take part today, and the two builders have already traded places as builder and reviewer. Working with two builders is my choice for now, not a limit of the design. More can join when I choose, once each one is connected.

Inside a job the agents pass work to each other directly, without someone carrying messages between them. The researchers answer separately, challenge each other, and what they cannot settle stays written in the conclusion. The next goal is a system that recommends the best model for each role from measured results.

It works as one connected chain. One request goes in, and one of the models takes it through research, building and a check by a model from another company, up to a pull request, a proposed change to the code. On 27 December 2026, two small changes to its own code went that way in a row, and I merged both. The second took 18 minutes from the request to the pull request. That includes the wait for my approval, but not the preparation of the job.

**GENESIS** looks at the evidence behind AI-written code and says what it does and does not show. The working version is private and still in the lab. A small [public demo](https://www.aicodesafety.com/) shows the basic idea.

## How I work

- I approve the exact wording of a job before it starts. If the wording changes, I approve it again.
- The model that wrote the code doesn't get to approve it.
- "We didn't check that" is a useful answer. "It should be fine" isn't.
- When a run fails, the record says it failed.

## Get in touch

If you work with AI-written code and care about what was really checked, write to [hello@nobrokenai.com](mailto:hello@nobrokenai.com).
