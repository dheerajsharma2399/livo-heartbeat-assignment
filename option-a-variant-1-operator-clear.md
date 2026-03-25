# Variant 1 — Operator-Clear (most balanced)

This heartbeat should run every 30 minutes while her Mac is active and answer one question: **“Where should I step in now?”**  
The digest should include only five sections: (1) client risk (SLA slips, unresolved escalations, unanswered threads), (2) delivery movement (milestones slipped/shipped, pipeline failures), (3) founder decisions pending (approvals, priority calls), (4) near-term commitments (today’s meetings, promised callbacks), and (5) wins worth reinforcing.

Urgency should be based on **business impact × time**. Mark as urgent when trust, revenue, compliance, or a committed deadline is at risk within 24 hours. Keep informational items visible but compact. To avoid noise, promote alerts only when signals are corroborated across systems (example: negative client Slack thread + Jira blocker).

Use MCP connectors for Gmail, Google Calendar, Slack, and Jira/Linear as the core stack, because these sources directly shape client outcomes and delivery decisions. Add CRM and GitHub as secondary feeds when they materially change risk or timing. Prefer structured API data over logs/scraping for reliability.

Hard tradeoffs: I prioritized decision utility over completeness, and timely heuristics over perfect classification accuracy.
