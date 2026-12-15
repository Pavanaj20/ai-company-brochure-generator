# Streamlit: The Agent-Native Data App Framework for Python

Turn your data into interactive apps and dashboards, written in plain Python by you or your coding agent. People use the apps in the browser. Agents use the same apps as tools over MCP, with the same numbers and access rules.

```
pip install streamlit
```

Streamlit is open source.

---

## What Streamlit Does

- **One app, two audiences.** People work with an app in the browser. Agents call it as a tool, using the same query, the same cached data and the same access rules. There is no second API.
- **Plain Python.** There is no separate frontend, API layer or contract to write. The logic sits next to the data it produces.
- **Great by default.** Native charts, maps, tables and filters, a modern theme in your brand, dashboard templates, agent skills, and built-in accessibility and agent access.

## Adoption

Streamlit describes itself as the No. 1 Python framework for data apps and dashboards, used by millions of people at thousands of companies, from two-person startups to global enterprises.

- **1M+** GitHub repositories depend on it (GitHub dependents page, November 2026)
- **No. 1** library for creating dashboards (Python Developers Survey 2024, PSF and JetBrains)
- **22** downloads in the last month (PyPI via pypistats.org, December 2026)

At Snowflake alone, more than 500 production Streamlit apps serve teams from finance to security.

---

## Why Streamlit

Agents have made generating an app cheap, but owning it is not. Most stacks leave you maintaining a frontend, a backend and an API. Streamlit's approach rests on four beliefs:

1. **The logic belongs next to the data.** Forecasts, models, approvals and AI calls are Python, and Streamlit provides the interface layers once for every app.
2. **Opinionated on design.** Design decisions are made once, and well, so agents can spend their effort on logic.
3. **Write the logic once, for people and agents.** One app packages queries, calculations, definitions and rules about who may see what.
4. **Freedom for developers, guardrails for the enterprise.** Developers write any business logic in Python, while security and platform teams review the framework once for hundreds of apps.

## What Teams Build

- **Dashboards:** KPI, product and operating dashboards with drill-down, cross-filtered views over large tables and live monitoring, with Python logic, writeback and AI behind every number.
- **Forecasting apps:** What-if levers, scenario planning, pricing and demand simulators, and churn and risk models. The computation and the interface are the same code.
- **Workflow apps:** Review and approval queues, forecast sign-offs, data-quality triage and planning input, using editable tables, forms, validation and writeback.

Live demos run on Community Cloud.

---

## Built for the Enterprise

- **Security and authentication:** Authenticate people with any OpenID Connect provider (`st.login`, `st.user`) and use their identity in your app's logic.
- **Review once, run a fleet:** The framework is scanned and patched centrally, so each app's own review stays small.
- **Upgrades, not migrations:** Breaking changes are extremely rare. One version bump updates the frontend and dependencies for every app. Deprecations come with warnings well in advance and a clear path to a replacement.
- **Consistent branding:** Theme Streamlit once with your colors, fonts, chart palettes and spacing, and every app follows.
- **Runs where your data lives:** One Python process with no build step, on Snowflake, in your own cloud or on Community Cloud.

---

## Streamlit Community Cloud

Share your apps with the world, free of charge.

1. Sign in with GitHub
2. Pick a repo, branch and file
3. Click Deploy

Features include one-click deployment (live in under a minute), code that stays in your GitHub repo, instant updates on every `git push`, secure connections to data sources, per-app viewer allow-lists, and a community where you can build a profile and explore and fork other users' apps.

Deploying at work? Streamlit in Snowflake lets you code in the browser, collaborate with Git and deploy in one click, with the security and reliability of Snowflake.

---

## Community

Streamlit Creator applications are open. Apply by Jan 15 for a chance to join a global group of leaders who teach and inspire the community.

## Get Started

- Install with `pip install streamlit`
- Set up your coding agent
- Try the demos at