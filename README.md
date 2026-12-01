# fides-copilot

A bank customer service and retention copilot built on Microsoft's data and AI stack: Databricks, Azure Machine Learning, Microsoft Fabric with Power BI, Microsoft Foundry and Copilot Studio.

> **Status:** learning prototype, built in December 2026 to gain hands-on experience across the stack. It is not a production system. The policy documents in `foundry/policies/` are synthetic and describe no real bank.

## What it does

Frontline bank staff ask a Copilot Studio agent about a customer. The agent hands the question to a Foundry agent, which:

1. answers from the bank's (synthetic) product and hardship policies, with citations;
2. calls an Azure ML model to score the customer's likelihood of taking up a term deposit ("next best offer");
3. never gives personal financial advice, and routes hardship cases to a human.

Managers track campaign performance and the model's business value in a Power BI report on Fabric.

## Architecture

| Layer | Service | Role |
|---|---|---|
| Data engineering | Databricks (Free Edition) | Bronze, silver and gold Delta tables built with PySpark |
| Machine learning | Azure Machine Learning | Train, track (MLflow), register and serve the next-best-offer model |
| Analytics | Microsoft Fabric + Power BI | Lakehouse, Direct Lake semantic model, campaign and AI-value report |
| Agent | Microsoft Foundry | Prompt agent with policy knowledge (Azure AI Search), an OpenAPI tool calling the model endpoint, and content filters |
| Front end | Copilot Studio | Staff-facing agent that connects to the Foundry agent and logs follow-ups through an agent flow |

## Repository layout

```
fides-copilot/
├── data/raw/          # dataset files (not committed; see "Data")
├── databricks/        # PySpark notebooks: bronze → silver → gold
├── azureml/           # training, registration and deployment scripts
├── fabric/            # semantic model and report notes
├── foundry/           # agent instructions, evaluation questions
│   └── policies/      # synthetic policy documents used as knowledge
├── copilot-studio/    # agent and agent-flow configuration notes
└── docs/              # architecture diagram and design decisions
```

## Data

Moro, S., Rita, P., & Cortez, P. (2014). Bank Marketing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306.

**Changes made:** the `duration` column is removed before training, because call length is only known after the call ends and would leak the outcome into the model. The data is then transformed into bronze, silver and gold tables. This project is not endorsed by the dataset's authors or by UCI.

To get the data, download `bank-additional.zip` from the UCI page and extract `bank-additional-full.csv` into `data/raw/`.

## Production design (not built here)

The prototype uses free tiers and the simplest working path. A production version would add:

- Azure Databricks with Unity Catalog, mirrored into Fabric (no data copies);
- private networking and Microsoft Entra sign-in for every service and agent;
- API Management as an AI gateway, and provisioned throughput (PTU) where load justifies it;
- Azure ML pipelines with CI/CD, model monitoring and drift alerts;
- Foundry evaluations and tracing run against a larger golden set.

## Costs and clean-up

Most components run on free tiers or trials. The Azure ML online endpoint and Foundry model calls are billed, so the endpoint is deleted after each test. To remove everything:

```bash
az group delete --name rg-fides-dev --yes --no-wait
```

## Licence

Code: MIT (see `LICENSE`). Data: CC BY 4.0, credited above.
