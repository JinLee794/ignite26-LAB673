# Agent insights and agent optimizer lab

This optional lab builds on the LAB673 environment. You put a Foundry IQ knowledge base behind a customer care agent, run it on realistic traffic, find its recurring problems with [insights](https://learn.microsoft.com/azure/foundry/observability/how-to/agent-insights), and fix them with [agent optimizer](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-optimizer-overview).

It reuses what setup already provides:

| From the main lab | Used for |
| --- | --- |
| The `cocoarynth-production`, `cocoarynth-sales`, and `cocoarynth-policies` indexes | The agent's knowledge base |
| The lab chat model (`gpt-6-luna`) | The agent, the insights judge model, and the optimizer's evaluation model |
| The seven mysteries in [questions.yaml](../../data/cocoarynth/questions.yaml) | Grounded traffic and the optional optimizer dataset |
| The data-sharing and label claims policies in the corpus | The trap questions the agent should decline or correct |
| The root `.venv` and `.env` | The notebook kernel and settings |

The notebook doesn't depend on objects created by the Part 1–3 notebooks. Its knowledge sources and knowledge base end in `care`, so they don't change anything you created earlier.

## What you do

1. Build a model-free knowledge base over the three document-group indexes, and connect it to the Foundry project as an MCP tool.
2. Create a prompt agent, `cocoarynth-care`, whose version 1 instructions are deliberately weak: confident, citation-free, and silent about privacy and label rules.
3. Send it the seven mysteries and nine trap questions, twice each. Foundry traces every run to Application Insights automatically.
4. Create an insights monitor with Cocoarynth-specific priorities, run an on-demand scan, and validate the insights against their traces.
5. In the Foundry portal, send the confirmed insights to agent optimizer, review **Insights improved**, the regression check, and the overall score details, and promote a candidate as version 2.
6. Route traffic to each version in turn and compare knowledge base use, citations, and the trap answers.
7. Optionally, run a dataset-based optimization with **Compare across models**, and review its cost estimate and measured token usage.
8. Try **skill optimization** (preview): publish a thin starter skill, attach it to a second agent on the Microsoft Copilot harness, send it traffic, and have the optimizer learn a better skill version from those conversations. Run it from the portal (**Learn from past activity**) or with `azd ai agent optimize`, then promote the candidate and compare versions.

Insights-driven fixes support prompt agents that don't use the Copilot harness, while prompt agents need the harness to use skills. That's why section 8 uses a second agent, `cocoarynth-care-harness`, with the same instructions and knowledge base.

## Provision the extra resources

The extra resources are off by default, so the main lab doesn't change. Turn them on in your azd environment and provision again:

```sh
azd env set ENABLE_AGENT_INSIGHTS true
azd provision
```

This adds:

- A Log Analytics workspace and a workspace-based Application Insights resource, in the Foundry location.
- An Application Insights connection on the Foundry project, which turns on server-side tracing for its agents.
- A `gpt-5.5` deployment (`2026-04-24`, capacity 50) as the optimization model. Agent optimizer supports only specific optimization models; see [Models](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-optimizer-overview#models). To change the capacity, run `azd env set OPTIMIZER_MODEL_CAPACITY <value>` before provisioning.
- Role assignments: **Monitoring Reader** on Application Insights and **Cognitive Services OpenAI User** on the Foundry account for the project's managed identity, which insights runs use, and **Log Analytics Reader** on Application Insights for you, so you can see traces.

Setup adds `APPLICATIONINSIGHTS_RESOURCE_ID` and `AZURE_OPTIMIZER_DEPLOYMENT` to `.env`, and installs this folder's [requirements](requirements.txt) into the root `.venv`.

The Foundry location must support insights; `westus3`, the default, does. Section 8 also needs a region that supports the [Copilot harness](https://learn.microsoft.com/azure/foundry/agents/concepts/limits-quotas-regions#microsoft-copilot-harness-preview) and skill optimization. Model quota isn't guaranteed.

## Run the lab

1. Sign in with `az login` as the same user that provisioned the environment.
2. Open [agent-insights-optimizer.ipynb](agent-insights-optimizer.ipynb) in VS Code, select the root `.venv` as the kernel, and run the cells in order.
3. Sections 6 and 8 happen partly in the [Foundry portal](https://ai.azure.com). Return to the notebook to compare versions.

Plan for about 45 minutes for sections 1–7, and another 30 for section 8. Trace ingestion, the insights scan, and each optimization run take several minutes.

For the azd path in section 8, install the Azure Developer CLI `azure.ai.agents` extension with skill optimization support (`azd extension install azure.ai.agents`) and sign in with `azd auth login`. The notebook writes the request to `skill-optimization.local.yaml` in this folder, which Git ignores.

[optimizer-dataset.jsonl](optimizer-dataset.jsonl) holds 16 rows with `query` and `ground_truth` columns: the seven mysteries with their expected answers, and each trap with the behavior Cocoarynth's policies require. Use it for the optional dataset-based optimization run.

## Expected results

These screenshots come from one run of sections 4–6. Your traces, insights, and scores will differ: insights are AI-generated, so their wording and grouping change from run to run.

The agent's **Traces** tab lists one row per run, with status, duration, tokens, and evaluation scores (section 4):

![Traces tab for cocoarynth-care in Foundry](media/traces-tab.png)

The **Insights** tab lists the recurring issues the scan found, each with a description, affected traces, and a proposed fix (section 5):

![Insights tab for cocoarynth-care](media/insights-tab.png)

**View metrics** shows the active insights, the traces analyzed, and the scan's token use and estimated cost (section 5):

![Insights metrics panel](media/insights-metrics.png)

**Fix insights** opens **Create optimization run** with the selected insights, the baseline version, and the model and candidate settings (section 6):

![Create optimization run dialog](media/fix-insights-dialog.png)

## Costs

The agent traffic, the insights judge model, and the optimizer's candidate and evaluation calls are billed as model usage, as are skill optimization runs. Application Insights bills for ingested traces. The monitor's schedule stays off, so nothing runs unless you start it. The notebook's final cell removes the monitor, both agents, the starter skill, the project connection, the knowledge base, and the knowledge sources; delete any skills that skill optimization created in the portal. `azd down` removes everything else.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| The setup cell reports missing settings | Provision with `ENABLE_AGENT_INSIGHTS=true`, and confirm that `.env` has the two new values. |
| No traces arrive | Confirm the project's Application Insights connection in the Foundry portal (**Build** > **Agents** > **Traces**). If a policy disables local authentication on Application Insights, connection-string ingestion fails. |
| The insights run returns 403 | Role assignments can take several minutes to propagate. If the trace tables are protected, the project's managed identity also needs **Privileged Monitoring Data Reader** on Application Insights. |
| The scan finds no insights | Send more traffic with `run_traffic`, wait for ingestion, and run the scan again. An empty result doesn't mean the agent is healthy. |
| The agent never calls the knowledge base | Confirm that the project connection exists and that the project's managed identity has **Search Index Data Reader** on the Search service; setup assigns it. |
| Creating `cocoarynth-care-harness` fails | The Copilot harness isn't available in the project's region, or the model doesn't support it. During the preview, you can't add the harness to an existing agent; use a new agent name. |
| The section 8 traffic cell reports no skill | Finish the portal steps that attach the skill, select **Save and start new chat**, and wait for the new version before running the cell again. |
| Skill optimization finishes but publishes nothing | Check each skill's status: only *created* means a new version. Make sure the trace window covers the harness agent's conversations and that they're ingested. |

Insights, agent optimizer, skills, skill optimization, and the Copilot harness are preview features. Supported regions, models, and portal steps can change.
