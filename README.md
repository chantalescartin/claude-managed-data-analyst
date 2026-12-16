# Building a Data Analyst with Claude Managed Agents

**Can an AI agent run a data analysis on its own? And what does it take to trust the result?**

Individual project · Data Analysis (MKT 382), M.S. in Marketing, Texas McCombs · Fall 2026

---

## TL;DR

- **What I built:** a reusable "senior data analyst" agent on Claude Managed Agents, controlled from Google Colab through the Claude API. You give it a CSV and an open question. It writes and runs Python in its own cloud workspace and returns an interactive HTML report.
- **What happened:** on a 55-response class survey, the first report looked polished but had errors. One pie chart showed every continent at 20%, some counts were wrong, missing values were mishandled and some claims went beyond the data. Even after a "final validation" round, I found 7 more issues.
- **Lesson:** polished output is not verified output. Calling the agent a "senior data analyst" shapes its tone and structure, but it adds no way to check the numbers.
- **Best workflow:** the agent does the execution; independent Python or R checks are the source of truth.
- **Cost:** about $0.30 for the first analysis, and $1.87 after all revisions and audits (2.5M input and 41.5K output tokens).

## Methods and tools

- **Agent setup:** a Claude Managed Agent (model, instructions and tools), a cloud environment with pandas and Plotly, and a session with the CSV mounted.
- **API workflow:** Python cells in Google Colab send files, prompts and events to the agent and download its outputs.
- **Prompt design:** an open-ended task with explicit rules: audit data quality, quantify every finding, flag small groups, avoid causal claims and report aggregates only.
- **Validation:** I recomputed the agent's numbers against the CSV and sent targeted corrections.
- **Error analysis:** I sorted every error by type and asked the agent for a postmortem.

Tools: Claude Managed Agents (beta), Claude API, Python, Google Colab, Plotly.

## How it works

```
Me  ──►  Google Colab  ──►  Claude API  ──►  Managed session
         runs the notebook   carries files,    Claude writes and runs Python,
         and API calls       prompts, events   then builds report.html
```

Colab is the control panel, not Claude's computer. The analysis itself runs in Anthropic's cloud. Unlike a regular chat, the instructions are saved once and the same agent can take another dataset without being rebuilt.

## What went wrong, and how I caught it

| Type | What the agent did |
|---|---|
| Rendering | The pie chart showed all five continents at 20%. Its chart library saved the numbers in a format the browser version couldn't read. |
| Arithmetic | It counted 4 Engineering and Science students instead of 6, and reported 25% instead of 12.5% for one group. |
| Missing data | It merged "NA," "N/A" and a truly blank answer, and silently recoded a missing answer as "No." |
| Counting | It found 47 unique favorite bands instead of 46, and 20 questions instead of 19 plus a timestamp. |
| Interpretation | It called the class "entirely" Apple users when 16 of 55 used Windows. It also said AI use started before the program, which the survey never asked, and treated a joke question as a measure of optimism. |
| Quality control | A chart label kept the old group size (43) after the count was corrected to 42. |

**How it unfolded:**
1. **First report:** five interactive charts and recommendations, delivered with confidence.
2. **Chart fix:** I sent the correct counts, and the agent rebuilt the chart.
3. **Final validation:** I sent five confirmed errors. The agent fixed them and found a few more on its own, but still missed seven.
4. **Postmortem:** I asked the agent to explain its errors without editing anything.

Its most useful admission: re-checking numbers it had already written was weaker than checking them for the first time. It fixed what I pointed out but didn't look as hard at everything else.

## What I'd do differently

- **Compute first, write second:** have the agent print every number used in the text, with its source, before writing a sentence.
- **Use a second checker:** a separate script or reviewer that didn't write the report compares every claim against the data.
- **Generate labels from the data:** chart labels and notes come from the same variables as the calculations, so a fix can't leave an old number behind.
- **Never impute without saying so:** missing values are reported as missing unless a stated rule says otherwise.
- **Label interpretation as interpretation:** separate what the data show from what they might mean.

## Three ways to do AI-assisted analysis

| | Claude.ai file analysis | Claude Managed Agent (this project) | ChatGPT Work data agent |
|---|---|---|---|
| Best fit | One-time analysis | Reusable workflow or custom app | Company-wide self-service analytics |
| Interface | Chat | Python and API calls | Chat with connected data |
| Output | Analysis, documents, files | Custom deliverables like this HTML report | Shareable dashboards |

## What's in this repo

- `claude_data_analyst_agent.ipynb`: the full notebook, with every prompt, the agent's audit trail and its postmortem
- `docs/claude-managed-data-analyst-manual.pdf`: my 28-page step-by-step manual, from creating a Console account to validating the report, with screenshots, troubleshooting and recommended production controls

To run it, add an Anthropic API key to Colab Secrets as `ANTHROPIC_API_KEY`, open the notebook in Google Colab and upload any CSV in step 4. Managed Agents was a beta API in September 2026, so names and parameters may have changed since.

**Not included:** the survey data and the generated report, because they contain classmates' answers.

## Credits

Adapted from Anthropic's cookbook [*Build a data analyst agent with Claude Managed Agents*](https://platform.claude.com/cookbook/managed-agents-data-analyst-agent). See also the [Managed Agents overview](https://platform.claude.com/docs/en/managed-agents/overview).

Individual project for Data Analysis (MKT 382), M.S. in Marketing, Texas McCombs, Fall 2026. Delivered as a class presentation with a [step-by-step implementation manual](docs/claude-managed-data-analyst-manual.pdf).

**Chantal Escartin** · [chantalescartin.com](https://chantalescartin.com) · [LinkedIn](https://www.linkedin.com/in/chantal-escartin/)

_Repo set up with help from Claude Code._
