# Agent observability lab

This optional lab builds on the [agent insights lab](../agent-insights/README.md). The insights lab used traces to find and fix what the customer care agent got wrong. This one takes the operator's view: where time, errors, and cost go when a request crosses your own application, an agent you host yourself, and a Foundry agent. It follows the Azure Monitor and Foundry agent observability loop announced at Ignite 2026: observe, investigate, evaluate, protect.

## What you do

| Section | What you do | Azure Monitor or Foundry capability |
| --- | --- | --- |
| Set up | Instrument the notebook as **cocoarynth-storefront** with OpenTelemetry and the Foundry SDK's GenAI tracing | Client-side tracing, W3C trace context propagation |
| 1 | Build **cocoarynth-concierge**, an agent you host yourself that answers stock questions with a tool and delegates product questions to **cocoarynth-care** | OpenTelemetry GenAI semantic conventions |
| 2 | Register the concierge in Foundry | External agents (GA) |
| 3 | Create a continuous safety evaluation for **cocoarynth-care** and an hourly trace evaluation for the concierge | Continuous and scheduled evaluation |
| 4 | Send 48 requests across channels, retailers, and regions | |
| 5 | Follow one request across both agents | Cross-agent debugging (preview), end-to-end transaction simple view |
| 6 | Compare agents, errors, tool calls, and token cost | Application Insights **Agents** view, token consumption, Grafana dashboards |
| 7 | Find the planted slow retailer and failing region across all traces | Azure Monitor traces and **Trace Analytics** (preview): heatmaps, Attribute Analysis, Critical Path Analysis, Span Statistics, trace-derived metrics |
| 8 | Review quality next to behavior, and annotate a trace | **Evaluations (Preview)** in Application Insights, Foundry Monitor tab, annotations |
| 9 | See where prompts and synthetic contact details landed | Protected **AppGenAIContent** table (preview), PII redaction (preview) |
| 10 | Model the workload's health | Azure Monitor **health models** (GA) |
| 11 | Investigate from a coding agent | Azure Observability Skills Plugin, Azure Monitor traces MCP, Grafana MCP, Azure Copilot Observability Agent |

## What it reuses

- **cocoarynth-care**, its knowledge base over the restored indexes, and its project connection, all from sections 1–3 of the agent insights lab. Run those first.
- The Application Insights resource that the agent insights option connects to the Foundry project.
- The lab chat model, as the concierge's model and the evaluation judge.
- The seven mysteries in [questions.yaml](../../data/cocoarynth/questions.yaml), as product questions.
- The root `.venv` and `.env`.

## Provision the extra resources

The agent observability option builds on the agent insights option, and both are off by default:

```sh
azd env set ENABLE_AGENT_INSIGHTS true
azd env set ENABLE_AGENT_OBSERVABILITY true
azd provision
```

This adds:

- An Azure Monitor workspace, its default trace container (30-day trace retention, trace-derived metrics on), and a trace association that copies spans from Application Insights into the workspace for Trace Analytics. During the preview, the workspace must be in `eastus2`, `westeurope`, or `newzealandnorth`. The default is `eastus2`; to change it, run `azd env set TRACES_WORKSPACE_LOCATION <region>`. The Application Insights resource stays in the Foundry location.
- **Monitoring Reader** on the Azure Monitor workspace for you, because access to Application Insights alone doesn't grant access to traces in the workspace.
- **Foundry User** on the Foundry account for the project's managed identity, which evaluation rules run as.

Setup adds `AZURE_MONITOR_WORKSPACE_ID` to `.env` and installs this folder's [requirements](requirements.txt) into the root `.venv`.

## Run the lab

1. Sign in with `az login` as the user that provisioned the environment.
2. Open [agent-observability.ipynb](agent-observability.ipynb) in VS Code, select the root `.venv` as the kernel, and run the cells in order. Sections 5–11 are mostly in the Azure and Foundry portals. The notebook prints links for your environment: Application Insights pages (Application map, Transaction search, Failures, Performance, Logs), the Azure Monitor workspace for Trace Analytics, and Logs links that open with each investigation's query already running and charted.

Plan for about 60 minutes. Sending traffic and ingesting it take about 10 minutes, and the scheduled trace evaluation's first results can take up to an hour.

## Expected results

These screenshots come from one run of the lab. Your counts, durations, scores, and trace IDs will differ, and preview portal pages can change.

The concierge appears in Foundry as an external agent, and its **Traces** tab lists its requests (sections 2 and 4):

![Traces tab for cocoarynth-concierge in Foundry](media/foundry-external-agent-traces.png)

A product question is one trace across both agents: the concierge, its delegation, and **cocoarynth-care** with its knowledge base calls and cited answer (section 5):

![Cross-agent trace in Foundry from the concierge into cocoarynth-care](media/foundry-cross-agent-trace.png)

Application Insights **Investigate** > **Agents** charts agent invocations and GenAI errors by type, such as *tool_user_error* from the planted stock timeouts and *rate_limit_exceeded* from the chat model (section 6):

![Agents view in Application Insights](media/appinsights-agents.png)

The notebook's Logs links chart the same signals with KQL. Tokens by role and model (section 6):

![Tokens by role and model](media/logs-tokens-by-model.png)

P95 duration of **check_retailer_stock** by retailer: one retailer stands out at about ten times the others (section 7):

![P95 stock lookup duration by retailer](media/logs-stock-latency-by-retailer.png)

Stock lookup failures by region: all of them fall in one region (section 7):

![Stock lookup failures by region](media/logs-stock-failures-by-region.png)

**cocoarynth-care**'s **Monitor** tab in Foundry shows token usage, the scheduled coherence score, and agent runs and errors over time (section 8):

![Monitor tab for cocoarynth-care in Foundry](media/foundry-care-monitor.png)

## The planted problems

The concierge's **check_retailer_stock** tool is simulated. Lookups for one retailer take 2–3.5 seconds, and lookups for retailers in one region time out about half the time. The notebook asks you to find both from the traces before reading the tool's code. The spans carry *cocoarynth.retailer*, *cocoarynth.region*, *cocoarynth.channel*, and *cocoarynth.intent*, so Attribute Analysis and Span Statistics can compare them.

## Data and privacy

The notebook records message content in telemetry so you can inspect and evaluate it. All of it is synthetic Cocoarynth data, including the email address and phone number that section 9 looks for. Before you record content from real users, protect the **AppGenAIContent** table and consider PII redaction, as section 9 describes. Section 9 only describes those changes; registering the **protectGenAISensitiveData** feature changes content routing for the whole subscription.

## Costs

Model calls from the concierge and **cocoarynth-care**, and evaluator calls from both evaluation rules, are billed as model usage. Application Insights bills for ingested telemetry. Azure Monitor traces bills for the trace copy during the preview according to its pricing. The hourly trace evaluation keeps running until you delete it; the notebook's last cell deletes both rules and the concierge's registration. `azd down` removes the rest.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| The setup cell reports missing settings | Provision with both options on, and confirm that `.env` has `APPLICATIONINSIGHTS_RESOURCE_ID` and `AZURE_MONITOR_WORKSPACE_ID`. |
| The setup cell can't find **cocoarynth-care** | Run sections 1–3 of the agent insights lab. |
| Section 5 shows only **cocoarynth-storefront** spans | Foundry recorded **cocoarynth-care**'s side as a separate trace. Find it on that agent's **Traces** tab by time. |
| **Agents** in Application Insights lists only **cocoarynth-care** | The view lists agents by their *invoke_agent* spans. Compare the concierge with **Filter by agent** or the section 6 Logs links, which query its spans directly. |
| **Traces (preview)** reports *Couldn't find endpoint details in the AMW response* | The Trace Analytics preview isn't available to your subscription yet, even though the trace association exists. Use the section 7 Logs links, which find the same patterns with KQL. |
| **Traces (preview)** in Application Insights is empty | Traces reach the trace store a few minutes after logs. Confirm the trace association with `az monitor trace-association list --resource-uri <application-insights-resource-id>` and that you have **Monitoring Reader** on the Azure Monitor workspace. |
| The concierge doesn't appear in Foundry | Its registration's `otel_agent_id` must match the **gen_ai.agent.id** on its *invoke_agent* spans, which the notebook sets to **cocoarynth-concierge**. |
| Creating an evaluation rule returns 403 | Role assignments can take several minutes to propagate. The project's managed identity needs **Foundry User** on the Foundry account. |
| No evaluation results | Continuous results appear within minutes of new **cocoarynth-care** responses; scheduled trace results appear after the next hourly run. |

Azure Monitor traces and Trace Analytics, cross-agent debugging, the Agents and Evaluations views, protected tables, and PII redaction are previews. Supported regions and portal steps can change.
