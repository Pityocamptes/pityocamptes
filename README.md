# Joshua Ziegler

Senior RPA developer in Goshen, Indiana. UiPath certified, former math and programming teacher, U.S. Army veteran. I've built automations for healthcare revenue cycle, insurance and federal agencies. The part I like most is the design: what should be a rule, what should be AI, and what a person should decide.

[LinkedIn](https://www.linkedin.com/in/joshua-ziegler-rpa)

## One problem, six repos

When an insurance payer denies part of a claim, someone has to read the Explanation of Benefits (EOB), work out why, and decide what to do before the deadline. These projects take that from a PDF to a worked denial. All the data is fake.

```mermaid
flowchart TB
  pdf([EOB PDFs]) --> du[Document Understanding]
  pdf --> pa[Power Automate flows]
  du --> uipath[UiPath robots]
  uipath --> agent[Denial agent]
  pa --> agent
  coded[UiPath coded agent] -->|same rules and prompts| agent
  agent -->|settled| report([Report and draft notes])
  agent -->|unsure, or a fact is missing| person([A person decides])
```

| Repo | What it does | Result |
|---|---|---|
| [uipath-eob-document-understanding](https://github.com/Pityocamptes/uipath-eob-document-understanding) | Reads claims and service lines from EOBs, scans included | All 140 header fields and all 324 dollar amounts correct |
| [eob-denial-agent](https://github.com/Pityocamptes/eob-denial-agent) | Decides what to do with each claim line, using rules, guardrails and a local AI model | 129 of 130 correct, 0 wrong actions |
| [uipath-eob-denial-automation](https://github.com/Pityocamptes/uipath-eob-denial-automation) | UiPath dispatcher, performer and reporter, with an Orchestrator queue and Action Center | All 81 lines from 14 PDFs correct |
| [powerautomate-eob-denials](https://github.com/Pityocamptes/powerautomate-eob-denials) | The same process in Power Automate Desktop, with a queue built in Access | 48 of 49 generated denials correct, 0 wrong actions |
| [uipath-denial-coded-agent](https://github.com/Pityocamptes/uipath-denial-coded-agent) | The agent as a UiPath coded agent in LangGraph that stops and waits for a person | 129 of 130 correct, 0 wrong actions |
| [automationanywhere-eob-denials](https://github.com/Pityocamptes/automationanywhere-eob-denials) | A simpler, rules-only version in Automation Anywhere: a TaskBot that routes denials from a lookup table and sends a line to a person when a needed fact is missing | 16-line sample handled as designed, and a rerun added nothing |

Every miss was a line sent to a person that could have been worked. That costs a few minutes. A wrong action can cost the appeal, so that's the number I hold at zero.

## Decisions behind the design

- **Rules first, AI last.** Code settles 104 of the 130 test lines. The model only gets the ones that need judgment, such as reading a payer's free-text remark.
- **A missing fact goes to a person.** The model once guessed "appeal" without being told whether medical records were available. Now code checks for the facts before the model sees the line.
- **I took a job away from the AI.** It used to write the appeal notes. In the last run all 20 passed the checker, but 6 read badly. Templates write them now, faster and without those problems.
- **Every robot is safe to rerun.** Each claim line has a unique reference, so a crash or a second run doesn't lose a line or queue it twice.
- **Every push is tested.** The agent's build fails on a single wrong action, however good the accuracy is. When a reviewer overrides the agent, that line can become a permanent test case.

## What it doesn't prove

The EOBs are made up and come in two layouts, and the billing policy is simplified. The results show the design works from end to end. They don't show how it would do on a real payer's documents.

**Tools:** UiPath (REFramework, Orchestrator, Document Understanding, Action Center), Power Automate Desktop, Automation Anywhere (Community Edition), C#, Python, LangGraph, REST APIs, Microsoft Graph, Azure Document Intelligence, OpenAI, Ollama
