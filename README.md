# not-a-demo

**AI Systems Architect — identity, policy, provenance, and safe agent infrastructure.**

This is my working environment. It runs production workloads. It is not a tutorial, not a portfolio piece, and not a weekend project.

If you build systems where AI agents have to do real work without being able to break things they shouldn't touch, you and I should talk.

---

## Who I am

~30 years in enterprise software, including Microsoft-scale integration work across 685 teams where identity and trust infrastructure had to work across every product that touched `autosuggest`.

I work the way a forward-deployed engineer works — dropped into a messy environment, I make the AI actually function inside the constraints that already exist, safely, and leave behind something the team can run without me.

---

## What this is

A self-hosted control plane built for agentic workloads. Identity, secrets, policy, provenance, observability, and the deployment pipeline are all self-hosted, self-signed, and human-gated.

The whole thing answers one question: *what happens when you hand an AI agent a footgun?*

Nothing — if the control plane won't let it reach the trigger. That's the entire design philosophy in one line.

---

## Control plane

| Layer | Implementation |
|---|---|
| Network boundary | Tailscale / private access plane |
| Name authority | CoreDNS — internal, split-horizon |
| TLS automation | Caddy + Vault-issued certs, scoped per service identity |
| Identity | SecureNet ID — SSO-as-a-service, delegated agent identity, session isolation |
| Source of truth | Gitea — self-hosted, config-provenance tracked |
| Authorization | OPA — policy-as-code, gating content and service access |
| Observability | Grafana / Prometheus — node, filesystem, Docker, and proxy telemetry |
| Development lanes | Worktree-based parallel agent isolation |
| Signing authority | YubiKey + GPG/SSH — human-held, touch-required |
| Release gate | Deployment delay queue — human-stoppable promotion window |
| Improvement queue | Any surface can propose a change; nothing self-modifies without review |
| Recovery | Offline, tamper-evident vault credentials, geographically separated |

---

## Agent development model

Multiple agents work simultaneously across isolated worktree lanes. Each lane runs a strict lifecycle — backlog → in-progress → done — moved between physical directories by deterministic scripts, with human interaction required at the seams.

Agent access is scoped, not granted. No agent holds an SSH key. No agent can push. No agent can promote a release.

Every push requires a GPG-signed commit. Every commit requires a physical YubiKey touch. Every deployment artifact is signed, the test results are signed against that artifact, and the package sits in a delay queue before it goes anywhere. If something looks wrong, there's a stop button — and a human is holding it.

This is the part most teams haven't solved: how to let agents move fast without giving them the keys.

---

## Philosophy

Cloud for what cloud is for. Local for everything else.

Your own Gitea is the source of truth for DNS zones, proxy configs, OPA policies, and deployment artifacts. Back it up. Keep the backup off-cloud. You don't need a vendor to know what your own network looks like.

Vault credentials live on paper — encrypted, sealed, tamper-evident, checked on a schedule, with the passphrase stored somewhere else entirely.

The platform runs local models. The IDE is whatever you like. The agents are whatever you point at the API. Use Keycloak instead of my identity layer if you want; use managed CI if you want. I built mine because I wanted to understand what I was trusting — and kept going because the result was better for agentic work than anything I could assemble from managed services.

---

## Work with me

I take on a small number of engagements and I'm selective about full-time roles. The intersection of identity, policy, provenance, and AI agent infrastructure is where I do my best work.

**Full-time** — Forward-deployed, solutions architecture, or senior platform/security work at teams putting AI agents into real production environments. I bring the trust-infrastructure depth and the agent-safety judgment in the same person.

**Engagements** — Two fixed-scope packages for teams that need this now:
- *Agent Readiness Audit* — where your environment will break when you hand it to agents, and what to do about it.
- *Control Plane Install* — the gated, signed, observable pipeline above, stood up in yours.

**Speaking & training** — I teach AI literacy and agent-safety practices to technical and non-technical audiences.

---

**David M.** · DataTrustLab, Inc.
[datatrustlab.com](https://datatrustlab.com) · david@datatrustlab.com

Copyright (c) 2026 David M. / DataTrustLab, Inc. All rights reserved.