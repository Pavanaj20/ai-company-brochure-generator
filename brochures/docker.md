# Docker: Trust Docker for the Agents You Don't

**Docker securely contains autonomous agents so you can confidently build, ship, and run on trust.**

Docker has long been the platform developers build on. It now extends that foundation to AI agents, giving every app and agent a secure environment to run safely anywhere.

---

## Who Runs on Docker

Companies listed on Docker's site as running on Docker include **Adobe, LEGO, JPMorganChase, Novo Nordisk, Notion, Cloudflare, and Rakuten**.

---

## What Docker Offers

### Docker Sandboxes: Run Agents Safely, Local to Cloud
Docker Sandboxes runs AI coding agents, such as Claude Code and Codex, in isolated environments.

- **A real boundary:** Every agent gets its own microVM with its own kernel, so your files, secrets, and machine stay protected.
- **Fast start:** Sandboxes start near instantly, so isolation doesn't slow down the inner loop.
- **Local to cloud:** Start on your laptop and hand long runs to Docker's cloud. It's the same sandbox and the same CLI, with the same microVM boundary on both sides.
- **Full dev environment:** Docker is included, so agents can build, run, and test like any developer on the team.
- **Your rules, enforced:** Set network and filesystem limits per sandbox. Denied domains don't even resolve.
- **Simple install:** Available for macOS, Windows, and Linux. For example, `winget install Docker.sbx` on Windows, then start an agent with `sbx run claude` or `sbx run codex`.

Docker is currently offering **$250 in cloud credits** for Docker Sandboxes.

### AI Governance: Central Policy for Every Agent
For enterprises that want to say yes to agents on their own terms:

- **Define once, enforce everywhere:** Set network and filesystem rules once, and they apply across every sandbox in your org with no local overrides.
- **Sandbox policies:** Allow and deny rules for domains, IPs, and CIDRs, down to HTTP method, path, and query, plus read-only or read-write filesystem mounts.
- **MCP tool governance:** Admins control which MCP servers and tools are available. Unapproved servers are blocked by default.
- **Audit and visibility:** Every decision is logged with who, when, and which rule applied. Events can be streamed to Splunk, Datadog, or Grafana, or searched in Docker Cloud.
- **No personal-account bypass:** Org sign-in can be required through endpoint management so policy always applies.

### Docker Hardened Images (Now Free)
A secure starting point for your software supply chain:

- **Near-zero CVEs**, transparent signed SBOMs, and SLSA Level 3 provenance
- **Drop-in adoption:** Swap the base image and gain security with minimal workflow changes
- **Open licensing:** Apache 2.0 on open distros, so you can migrate to and from freely
- **Docker-maintained packages:** Built from system packages Docker builds, patches, and maintains from upstream source
- **Extended Lifecycle Support:** Up to five additional years of hardened patching, SBOMs, and provenance after upstream end-of-life, covering images such as Node, Python, and PostgreSQL
- **Community tier:** Free for every developer, with paid enterprise options for stronger SLAs, compliance, and the build service

> *"For the first time, I don't have to worry about what's hiding in our base images. That mental overhead is gone, and we can finally focus on the security challenges that are unique to Attentive."*
> — Jacob Rickerd, Principal Security Engineer, Attentive

Docker also highlights how Attentive cut 90% of its CVEs with Hardened Images.

### Docker Hub and the Trusted Ecosystem
Docker Hub remains the ecosystem where developers push and share images, engineered to minimize decision-making and eliminate danger.

### MCP Enterprise Gateway
Docker also offers a single gateway between your agents and every MCP tool.

---

## Why Docker

- **Trusted autonomy:** Built-in microVM isolation, signed components, and runtime policy let agents work on their own.
- **Ship faster, without the breach:** Give each sandbox only the MCP servers it needs, and keep your keys on the host.
- **Compliant by default:** Start from clean images with near-zero CVEs