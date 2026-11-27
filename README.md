# Scaling Account Management with Conversational AI

**Independent ElevenLabs ElevenAgents proof of concept — Thomas Ladreyt**

> Scale proactive customer coverage while preserving human ownership of strategic relationships, complex negotiations and sensitive escalations.

## Explore

- [Live agent interface](https://elevenlabs.io/app/talk-to?agent_id=agent_9001m8ejvrgyebs875j7f2yjt5gj) — public interface; interactive use may be blocked by exhausted free credits.
- [Operating model](docs/operating_model.md)
- [Test observations and limitations](docs/demo_results.md)
- [Data extraction specification](config/data_collection.json)
- [Evaluation criteria](docs/evaluation_criteria.md)

The recorded demonstration is shared separately with the application. It is not hosted in this repository.

## Business concept

Account Managers cannot provide the same high-touch coverage to every customer. An AI-assisted coverage layer could systematically explore customer objectives, check adoption and retention risk, qualify expansion opportunities and prepare prioritized follow-ups for human AMs.

**Workflow:** approved account context → stakeholder-adapted conversation → evidence-based health, expansion and churn analysis → P0–P3 escalation recommendation → human-reviewed briefing.

## What was built

An ElevenAgents voice/text prototype with fictional account context, indexed knowledge-base resources, commercial discovery instructions, 19 configured extraction fields and eight evaluation criteria. One voice test completed using the fictitious TravelConnect account. V1.1 improvements were published but **not retested** because the free-credit quota was exhausted.

The fictional stakeholder proposed multilingual customer-support automation with a conditional **$150,000 annual budget**, a four-week selection horizon and a pilot. This is **scenario input, not real ARR, pipeline or a customer commitment**.

The initial demo established expansion potential and actionable human follow-up. A key weakness was that the agent described account health as healthy without first establishing satisfaction with the existing product. The revised design prohibits that inference.

## Key design principles

- Independently assess **account health**, **expansion potential** and **churn risk**.
- Use only customer-reported or verified, source-labeled evidence; assign unknown/null when evidence is missing.
- Escalate urgent churn, critical blockers or requests for a human immediately.
- Do not pretend to book meetings, notify AMs or update a CRM.
- Measure controllable commercial leading indicators separately from downstream revenue.

## Files

| File | Purpose |
|---|---|
| [Operating model](docs/operating_model.md) | Human / AI roles, workflow, P0–P3 triage and measurement |
| [Playbook](docs/account_management_playbook.md) | Commercial conversation framework |
| [Mock account](docs/mock_customer_accounts.md) | Fictional TravelConnect context |
| [Agent blueprint](config/agent_instruction_blueprint.md) | Reconstructed behavior; **not a verbatim exported prompt** |
| [Data fields](config/data_collection.json) | 19 intended extraction fields |
| [Evaluation](docs/evaluation_criteria.md) | Eight evaluation dimensions |
| [Demo results](docs/demo_results.md) | V1.0 observations, V1.1 changes and validation gaps |

## Provenance and limitations

This is a **retrospective case study and reconstructed configuration documentation**, not a runnable code repository or an exported ElevenLabs project. The underlying proprietary runtime, exact original system prompt, complete original eight knowledge-base files and live CRM integration are not provided. No real account or sensitive employer data is included. This project is independent and not endorsed by ElevenLabs.
