# Awesome SRE Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

AI agents that automate site reliability engineering and DevOps operations.

## Contents

- [Agent Benchmarks](#agent-benchmarks)
- [Incident Response Agents](#incident-response-agents)
- [Platforms of Agents](#platforms-of-agents)
- [SRE Agents](#sre-agents)

## Agent Benchmarks

- [ORCA-bench](https://github.com/ORCA-bench/ORCA-bench) (Open Source) - Benchmark that replays 755 incidents in the OpenTelemetry demo shop and scores agents on finding every root cause ([results for 11 models](https://polylane.com/benchmarks/orca-bench/)).
- [SRE Bench](https://sreben.ch/) - Benchmark suite for evaluating SRE agents on real-world tasks.

## Incident Response Agents

- [Beeps](https://www.beeps.co/) - On-call alert management agent that routes and triages incidents.
- [incident.io](https://incident.io/ai) - AI features within the incident.io platform for response automation.
- [Kura](https://www.usekura.com/) - Agent that investigates and summarizes incidents from runbooks.
- [PrismaLens](https://github.com/prismalens/prismalens) (Open Source) - Incident investigator that runs locally and hands an alert to your own coding agent to read a snapshot of the service's code and write a ranked, evidence-backed report.
- [Rootly AI SRE](https://rootly.com/ai-sre) - Agent that investigates alerts and incidents by correlating telemetry, code changes, and past incidents to identify the likely root cause with supporting evidence.
- [Wild Moose](https://www.wildmoose.ai/) - Automated root-cause analysis agent for production incidents.

## Platforms of Agents

- [Obot](https://github.com/obot-platform/obot) (Open Source) - Platform for building and running AI agents with tool integrations.
- [RunWhen](https://www.runwhen.com/) - Platform for running and managing SRE automation tasks and agents.
- [YYLO](https://github.com/yylo-dev/yylo) (Open Source) - Command-line orchestrator that runs coding agents on typed tasks in dedicated worktrees and gates their changes with validation, risk-based review, and release-readiness boundaries.

## SRE Agents

- [/call-me](https://callmemcp.com) - Phone app and remote MCP server that lets an on-call or incident agent ring the human, read a question aloud and take a spoken go/no-go answer back as text.
- [Agent SRE](https://agentsre.ai/) - Agent trained to perform SRE tasks such as deployments and runbook execution.
- [Aiden for SRE](https://stackgen.com/solutions/sre) - StackGen agent that correlates metrics, logs, traces, and alerts from Grafana, Loki, Prometheus, and Jaeger to triage alerts, find root cause, and run remediation runbooks.
- [Aient AI](https://aient.ai) - OpenTelemetry-native agent that groups logs, metrics, and traces into problems, investigates root cause, and opens a GitHub pull request with a fix.
- [Akmatori](https://github.com/akmatori/akmatori) (Open Source) - Self-hosted agent that investigates alerts from Alertmanager, PagerDuty, Grafana, Datadog, and Zabbix through tools such as SSH and Kubernetes, and puts risky remediation actions behind human approval.
- [AlertOnDown](https://alertondown.com/) - Multi-ASN uptime monitoring platform with a 12-tool Streamable HTTP MCP server and SRE agent skills for automated incident triage, deploy verification, and SSL/domain audits.
- [Anyshift](https://anyshift.io/) - Agent that traces incidents to their root cause across a versioned resource graph of your infrastructure.
- [Aurora](https://github.com/Arvo-AI/aurora) (Open Source) - Self-hosted agent that investigates production incidents across AWS, Azure, GCP, and Kubernetes and returns a structured root-cause analysis.
- [Beamfar](https://beamfar.com/mcp-server) - External website monitoring and incident triage platform with Ask Beam explanations and a hosted 16-tool read-only MCP server for Claude, Cursor, Codex, and Gemini CLI.
- [Cleric](https://cleric.io/) - Agent that monitors infrastructure and answers questions about system state.
- [Corelayer](https://www.corelayer.com/) - Agent that root-causes production incidents in complex, regulated environments.
- [Flinel](https://hoytics.com) - Hoytics agent that answers questions about Google Cloud projects, applies approved changes and verifies the results.
- [Flowhawk](https://flowhawk.dev/) - On-call agent on OpenTelemetry data that investigates incidents per business flow, names the likely deploy or change, and proposes fixes a person approves.
- [heliograph](https://github.com/dbhq-uk/heliograph) (Open Source) - CLI and agent skill for debugging hosts you have no access to, sending diagnostic steps and receiving timestamped logs over a git transport repo, run by an on-site operator or an unattended runner.
- [Holmes GPT](https://github.com/HolmesGPT/holmesgpt) - Agent that diagnoses Kubernetes and cloud alerts using root-cause analysis.
- [JEV Perspective Video Safety Gate MCP](https://github.com/ldc861117/jev-perspective-video-safety-gate-mcp) (Open Source) - Zero-dependency Python 3 stdlib MCP server and SRE outage-cutover toolkit for 2026-12-31 Perspective API sunset migration, featuring idempotent DLQ cursor-checkpoint replay, shadow-canary parity sign-off, and air-gapped CycloneDX/SPDX SBOM & SLSA v1.0 verification.
- [k8s-GPT](https://github.com/k8sGpt-ai/k8sgpt) (Open Source) - CLI tool that scans Kubernetes clusters and explains issues in plain language.
- [KnoxOps](https://knoxops.app/?invite_token=GITHUB26) - Agent for automating operational runbooks and approval workflows.
- [Komodor Klaudia AI](https://komodor.com/) - AI assistant embedded in Komodor for Kubernetes troubleshooting.
- [LogBrew](https://logbrew.co/) - Error tracking with logs and traces that coding agents query through a hosted MCP server and a debug-production skill to investigate a production issue and propose a fix.
- [Metoro](https://www.metoro.io/) - Agent that monitors microservices and surfaces performance regressions.
- [Middleware OpsAI](https://middleware.io/product/ops-ai/) - AI layer within Middleware for correlating metrics, logs, and traces.
- [Monoscope](https://github.com/monoscope-tech/monoscope) (Open Source) - OpenTelemetry-native observability platform whose agent investigates errors and deploys from logs, traces, and API payloads, posts the root cause to Slack, and opens a GitHub pull request with a fix.
- [Nexus Shell Agent Bridge](https://nexusshell.app/agent-bridge) - Local macOS MCP bridge that lets approved AI agents operate visible SSH terminals, transfer files, manage SSH keys, and read server and network monitoring data without receiving stored credentials.
- [NudgeBee](https://github.com/nudgebee/nudgebee) - Self-hosted agent that root-causes incidents across AWS, Azure, GCP, and Kubernetes, surfaces cost and rightsizing waste, and executes approval-gated remediation runbooks.
- [Open SRE Agent](https://github.com/Tracer-Cloud/open-sre-agent) (Open Source) - Open source agent for automating SRE workflows on cloud infrastructure.
- [OpenSRE.in](https://opensre.in) (Open Source) - Self-hosted agent that investigates production incidents from a web console, Slack, or Microsoft Teams and recalls similar past investigations from memory stored in Neo4j.
- [Parity](https://www.tryparity.com/) - Agent that detects and explains production regressions after deploys.
- [Polylane](https://polylane.com/) - Agent that detects production issues, finds the root cause from existing telemetry, and opens a pull request with the fix.
- [Resolve AI](https://resolve.ai) - Agent that investigates alerts and generates incident summaries automatically.
- [RunLore](https://github.com/Smana/runlore) (Open Source) - Agent that investigates Kubernetes incidents using GitOps-exact change diffs and records what it learns as PR-reviewed markdown in a Git knowledge base you own.
- [Safeship](https://safeship.app/mcp) - API monitoring your coding agent operates over MCP: it creates checks, validates the JSON an endpoint returns rather than only its status code, and pulls incident reports carrying the payload that actually failed.
- [Sherlocks.ai](https://www.sherlocks.ai/) - Agent that correlates observability signals to identify incident causes.
- [Squasher](https://squasher.ai) - AI-native observability platform that groups errors, logs, and OpenTelemetry traces into issues, investigates root cause with cited evidence, and verifies fixes after deploy.
- [SRE.ai](https://www.sre.ai/) - AI-assisted SRE platform for on-call automation and incident workflows.
- [Statuser MCP](https://github.com/statuser-cloud/mcp) (Open Source) - Official MCP server that lets AI coding and SRE agents inspect server health, incident diagnostics, and AI root-cause summaries, manage maintenance windows, and publish status page updates on Statuser.cloud.
- [UTU Engine](https://utu-engine.com/) - Free self-hosted AI incident investigation platform that uses application-scoped diagnostics and dependency context to identify likely root causes.
- [Watchtower](https://watchtower.cerebrixos.com) - Scans Azure, AWS and Google Cloud accounts for security, cost and drift findings and opens fixes as pull requests for a person to merge.
- [Zabbix MCP Server](https://github.com/initMAX/zabbix-mcp-server) (Open Source) - Self-hosted MCP server that lets an AI agent read and manage a Zabbix installation: hosts, triggers, current and past problems, graphs and capacity forecasts.

### Archived 
- [IncidentFox](https://github.com/incidentfox/incidentfox) (Open Source) - Agent for automating incident detection and response workflows.

