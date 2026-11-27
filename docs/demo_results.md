# Prototype test evidence and limitations

## V1.0 test: fictional TravelConnect account

- **Format:** Voice conversation, approximately ten minutes, 27 messages; ended at configured duration limit.
- **Observed:** Context retrieval, stakeholder-specific questioning, workflow discovery, commercial qualification and suggested next steps.
- **Simulated customer facts:** 80,000 monthly support contacts, 30% automation target, 5,000-contact pilot, conditional $150,000 annual budget, CTO/CFO involvement, four-week vendor decision.
- **No real execution:** No booking, CRM update, human notification, qualified CRM pipeline or signed customer commitment.
- **Good boundary:** Agent explicitly said it could not schedule/notify an AM from this demonstration.

## Observed quality gaps

The agent suggested the account was healthy without sufficient evidence about its existing TTS satisfaction. Some questions were double-barrelled and internal retrieval mechanics surfaced in the dialogue. The analysis UI exposed only four fields: `stakeholder_role`, `account_health_status`, `expansion_opportunity_detected` and `key_feedback_summary`. It **did not** generate a verified complete score set or executive briefing. 'Healthy' was therefore an **unsupported classification**.

## V1.1 published, not validated

Improved evidence-only health scoring; independent health/expansion/churn assessments; unknown/null handling; mandatory existing-product discovery where possible; silent retrieval; concise questions; better structured briefing.

A follow-up test **failed before agent response**, showing `[quota_exceeded] You've run out of credits.` V1.1 improvements have not been demonstrated in runtime.

## Interpretation

The fictional discussion suggests **P1 follow-up** for a qualified expansion and technical-commercial discussion; existing-product health and churn **remain unknown**. The conditional $150,000 is not real ARR or a booked opportunity.

## What remains to test

Scenario-level accuracy, end-to-end extraction of all 19 fields, credible escalation precision, actual human handoff integration, privacy and consent controls, ROI and user experience.

The edited MP3 recording exists separately in the application materials. It is not included in this archive.
