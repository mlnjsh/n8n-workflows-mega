# DevOps & IT Automation Workflows

A comprehensive collection of **350+ production-ready n8n workflows** for DevOps engineers, SREs, platform teams, and IT operations professionals. These workflows automate the full software delivery lifecycle -- from code commit to production monitoring -- integrating with the tools your team already uses.

Whether you need to orchestrate CI/CD pipelines, respond to incidents automatically, manage cloud infrastructure costs, or enforce compliance policies, this collection provides battle-tested automation patterns that reduce toil and improve reliability.

**Key integrations covered:** GitHub, GitLab, Bitbucket, Docker Hub, Kubernetes, AWS, GCP, Azure, Terraform, Jenkins, CircleCI, Datadog, PagerDuty, Sentry, Grafana, New Relic, Cloudflare, Vercel, Netlify, Prometheus, Ansible, HashiCorp Vault, Splunk, Elasticsearch, OpsGenie, and many more.

---

## Table of Contents

1. [CI/CD Pipeline](#cicd-pipeline)
2. [Monitoring & Alerting](#monitoring--alerting)
3. [Incident Management](#incident-management)
4. [Infrastructure Management](#infrastructure-management)
5. [Security Operations](#security-operations)
6. [Cloud Cost Management](#cloud-cost-management)
7. [Container & Kubernetes](#container--kubernetes)
8. [Database Operations](#database-operations)
9. [Deployment & Release](#deployment--release)
10. [Developer Experience](#developer-experience)
11. [Compliance & Audit](#compliance--audit)
12. [Network & DNS](#network--dns)

---

## CI/CD Pipeline

Automate build, test, and deployment pipelines with intelligent triggers, parallel execution, and cross-platform coordination.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | PR Build Validator | GitHub Webhook | GitHub, Jenkins, Slack | Triggers Jenkins build on pull request creation, posts build status back as PR comment and Slack notification | Medium |
| 2 | Multi-Branch Pipeline Orchestrator | GitLab Webhook | GitLab, Jenkins, Docker Hub | Detects branch push events, selects appropriate Jenkins pipeline based on branch naming convention, triggers parallel builds | High |
| 3 | Automated Merge Queue | GitHub Webhook | GitHub, CircleCI, Slack | Manages a merge queue for main branch, runs CI checks sequentially, auto-merges when checks pass | High |
| 4 | Build Artifact Publisher | Jenkins Webhook | Jenkins, AWS S3, Slack | Captures Jenkins build artifacts, uploads to versioned S3 bucket, notifies team with download links | Medium |
| 5 | Monorepo Change Detector | GitHub Webhook | GitHub, CircleCI, Slack | Analyzes changed files in monorepo commits, triggers only affected service pipelines in CircleCI | High |
| 6 | Flaky Test Reporter | CircleCI Webhook | CircleCI, GitHub, Jira, Slack | Identifies tests that pass on retry, creates Jira tickets for flaky tests, generates weekly flaky test report | Medium |
| 7 | Pipeline Duration Monitor | Cron (hourly) | Jenkins, Datadog, Slack | Collects pipeline execution times, sends metrics to Datadog, alerts when builds exceed P95 duration | Medium |
| 8 | Dependency Update Pipeline | Cron (weekly) | GitHub, npm Registry, Snyk, Slack | Checks for outdated dependencies, runs Snyk vulnerability scan, creates grouped PR with changelog | High |
| 9 | Cross-Repo CI Trigger | GitHub Webhook | GitHub, CircleCI, Slack | When a shared library repo is updated, triggers CI in all dependent repos and aggregates results | High |
| 10 | Build Cache Warmer | Cron (daily) | AWS S3, Docker Hub, Jenkins | Pre-warms build caches for common dependencies, pushes updated cache layers to S3 and Docker registries | Medium |
| 11 | GitLab MR Auto-Labeler | GitLab Webhook | GitLab, OpenAI | Analyzes merge request diff using AI, automatically applies labels based on change type and affected components | Medium |
| 12 | Parallel Test Splitter | GitHub Webhook | GitHub Actions, AWS S3 | Splits test suite into balanced parallel shards based on historical run times, distributes across CI runners | High |
| 13 | Release Branch Creator | Cron (bi-weekly) | GitHub, Slack, Jira | Automatically creates release branch from develop, generates changelog from Jira tickets, notifies release manager | Medium |
| 14 | CI Environment Provisioner | GitHub Webhook | GitHub, Terraform, AWS | Spins up ephemeral test environments for PRs using Terraform, tears down after PR merge or close | High |
| 15 | Build Failure Root Cause Analyzer | Jenkins Webhook | Jenkins, OpenAI, Slack | Parses build failure logs with AI to identify root cause, suggests fix, posts analysis to Slack thread | Medium |
| 16 | Pipeline Config Validator | GitHub Webhook | GitHub, YAML Parser | Validates CI config files (Jenkinsfile, .gitlab-ci.yml, etc.) on PR, blocks merge if syntax errors found | Low |
| 17 | Automated Changelog Generator | GitHub Webhook | GitHub, Notion | On release tag creation, generates changelog from conventional commits, publishes to Notion release notes page | Medium |
| 18 | CI Secrets Rotation Notifier | Cron (monthly) | HashiCorp Vault, GitHub, Slack | Checks age of CI secrets and tokens, alerts teams whose secrets are approaching expiration deadline | Medium |
| 19 | Multi-Cloud Build Matrix | GitHub Webhook | GitHub Actions, AWS, GCP, Azure | Triggers parallel builds across AWS CodeBuild, GCP Cloud Build, and Azure Pipelines for cross-cloud validation | High |
| 20 | PR Size Checker | GitHub Webhook | GitHub, Slack | Calculates PR size metrics (lines changed, files touched), warns when PRs exceed team size limits, suggests splitting | Low |
| 21 | Automated Code Review Assigner | GitHub Webhook | GitHub, Slack | Assigns code reviewers based on file ownership rules and current reviewer workload, notifies assignees via Slack | Medium |
| 22 | Build Notification Router | Jenkins Webhook | Jenkins, Slack, Microsoft Teams, Email | Routes build notifications to the correct team channel based on project, severity, and team preferences | Medium |
| 23 | CI Quota Monitor | Cron (every 6 hours) | CircleCI, GitHub Actions, Slack | Tracks CI minutes usage across all projects, warns when approaching plan limits, suggests optimization targets | Low |
| 24 | Lint and Format Gate | GitHub Webhook | GitHub, ESLint, Prettier | Runs linting and formatting checks on PR files, auto-fixes trivial issues and commits back to the branch | Medium |
| 25 | Test Coverage Gate | GitHub Webhook | GitHub, Codecov, Slack | Enforces minimum test coverage thresholds on PRs, blocks merge if coverage drops, generates coverage delta report | Medium |
| 26 | Binary Release Builder | GitHub Webhook (tag) | GitHub, GoReleaser, AWS S3 | On version tag push, builds binaries for multiple OS/arch combos, creates GitHub release with checksums | High |
| 27 | Feature Flag CI Integration | GitHub Webhook | GitHub, LaunchDarkly, Slack | Detects feature flag references in code changes, validates flags exist in LaunchDarkly, warns on stale flag usage | Medium |
| 28 | CI Dashboard Updater | Jenkins Webhook | Jenkins, Google Sheets, Slack | Updates a shared Google Sheet dashboard with build results, trends, and team health metrics after each build | Low |
| 29 | Commit Message Enforcer | GitHub Webhook | GitHub | Validates commit messages against conventional commits spec, blocks PR merge if messages do not conform | Low |
| 30 | Automated Backport Creator | GitHub Webhook | GitHub, Slack | When a PR is merged to main with a backport label, automatically cherry-picks and creates PRs to release branches | High |
| 31 | Docker Image Tag Manager | Docker Hub Webhook | Docker Hub, GitHub, Slack | On new image push, applies semantic version tags, updates latest tag, notifies teams of new available versions | Medium |
| 32 | Pipeline Retry Handler | Jenkins Webhook | Jenkins, Slack | Detects transient build failures (network timeouts, flaky infra), automatically retries up to 3 times before alerting | Medium |
| 33 | Dependency License Scanner | GitHub Webhook | GitHub, FOSSA, Slack | Scans dependencies for license compliance on PRs, blocks merge if disallowed licenses are detected | Medium |
| 34 | CI Runner Health Checker | Cron (every 15 min) | GitHub Actions, Jenkins, Slack | Monitors self-hosted CI runner status, restarts unhealthy runners, alerts when runner pool capacity is low | Medium |
| 35 | Smoke Test Runner | Webhook | Postman/Newman, Slack, PagerDuty | Runs Postman collection as smoke tests post-deployment, triggers PagerDuty incident if critical tests fail | Medium |
| 36 | GitLab Pipeline Migration Assistant | Manual Trigger | GitLab, GitHub Actions | Reads GitLab CI YAML configs and generates equivalent GitHub Actions workflow files for migration planning | High |
| 37 | Pre-Merge Integration Test | GitHub Webhook | GitHub, Docker Compose, Slack | Spins up full service stack via Docker Compose, runs integration test suite, reports results on PR | High |
| 38 | CI Metrics Exporter | Cron (every 30 min) | Jenkins, CircleCI, Prometheus | Collects build metrics from multiple CI systems, exports in Prometheus format for unified Grafana dashboards | Medium |
| 39 | Automated Release Notes Drafter | GitHub Webhook | GitHub, Slack | Maintains a running draft release notes document, updates automatically as PRs are merged to main | Low |
| 40 | Build Approval Gate | Slack Interactive | Slack, Jenkins, GitHub | Sends approval request to Slack with build details, waits for authorized approver click, then triggers deploy stage | Medium |
| 41 | Security Scan Gate | GitHub Webhook | GitHub, Snyk, Trivy, Slack | Runs parallel security scans (Snyk for deps, Trivy for containers) on PRs, blocks merge on critical findings | High |
| 42 | Nightly Regression Runner | Cron (nightly) | Jenkins, TestRail, Slack | Triggers full regression suite nightly, syncs results to TestRail, generates comparison report against last run | Medium |
| 43 | CI Config DRY Enforcer | GitHub Webhook | GitHub, YAML Parser | Detects duplicated configuration blocks across CI files in monorepo, suggests shared template extraction | Medium |
| 44 | Bitbucket Pipeline Trigger | Bitbucket Webhook | Bitbucket, Jenkins, Slack | Bridges Bitbucket Cloud events to Jenkins pipelines for teams using Bitbucket with on-premise Jenkins | Medium |
| 45 | Ephemeral Preview Deployer | GitHub Webhook | GitHub, Vercel, Slack | Deploys PR branches to unique Vercel preview URLs, posts preview link as PR comment, cleans up on merge | Medium |
| 46 | Pipeline SLA Tracker | Cron (daily) | Jenkins, CircleCI, Google Sheets, Slack | Tracks pipeline SLA compliance (build times, success rates), generates weekly SLA report for engineering leadership | Medium |
| 47 | Automated Dependency Grouper | Cron (weekly) | GitHub, Dependabot, Slack | Groups multiple Dependabot PRs into logical batches (security, minor, major), creates combined upgrade PRs | High |

---

## Monitoring & Alerting

Proactive monitoring, intelligent alert routing, and automated observability workflows to catch issues before users do.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Multi-Channel Alert Router | Webhook | Datadog, Slack, PagerDuty, Email | Receives alerts from Datadog, routes to appropriate channel based on severity, team, and on-call schedule | Medium |
| 2 | Alert Deduplication Engine | Webhook | PagerDuty, Slack | Deduplicates incoming alerts within a time window, groups related alerts, creates single incident with context | High |
| 3 | Uptime Status Page Updater | Cron (every 1 min) | HTTP Request, Statuspage.io, Slack | Pings critical endpoints, updates Statuspage.io component status, notifies team on state changes | Medium |
| 4 | Error Rate Anomaly Detector | Cron (every 5 min) | Datadog, Slack, PagerDuty | Queries error rate metrics, compares against rolling baseline, triggers alert when anomaly score exceeds threshold | High |
| 5 | SSL Certificate Expiry Monitor | Cron (daily) | HTTP Request, Slack, Email | Checks SSL certificate expiry for all domains, sends escalating alerts at 30, 14, 7, and 1 day thresholds | Low |
| 6 | Log Pattern Alert | Webhook | Elasticsearch, Slack, PagerDuty | Watches Elasticsearch log indices for specific error patterns, triggers alerts with log context and suggested runbook | Medium |
| 7 | Synthetic Transaction Monitor | Cron (every 5 min) | HTTP Request, Datadog, Slack | Executes synthetic user journeys (login, checkout, etc.), measures latency, alerts on failures or degradation | High |
| 8 | Infrastructure Health Dashboard | Cron (every 10 min) | AWS CloudWatch, GCP Monitoring, Grafana | Aggregates health metrics from multiple clouds, updates unified Grafana dashboard, alerts on cross-cloud issues | High |
| 9 | On-Call Rotation Syncer | Cron (weekly) | PagerDuty, Google Calendar, Slack | Syncs PagerDuty on-call schedules to shared Google Calendar, sends weekly on-call summary to Slack | Low |
| 10 | Alert Fatigue Analyzer | Cron (weekly) | PagerDuty, Google Sheets, Slack | Analyzes alert volume and noise ratios, identifies top noisy alerts, generates tuning recommendations report | Medium |
| 11 | Custom Metric Alerter | Cron (every 5 min) | Prometheus, Slack, PagerDuty | Queries Prometheus for custom business metrics, evaluates complex alert rules, fires multi-channel notifications | Medium |
| 12 | Third-Party Service Monitor | Cron (every 5 min) | HTTP Request, Slack | Monitors third-party API dependencies for availability and latency, maintains internal dependency health report | Low |
| 13 | Disk Space Alert | Cron (every 15 min) | AWS CloudWatch, Slack, PagerDuty | Monitors disk utilization across EC2 fleet, alerts at warning and critical thresholds, suggests cleanup actions | Low |
| 14 | Memory Leak Detector | Cron (every 30 min) | Datadog, Slack, Jira | Tracks memory usage trends for services, detects monotonic increases suggesting leaks, creates Jira investigation tickets | Medium |
| 15 | SLO Burn Rate Calculator | Cron (hourly) | Datadog, Google Sheets, Slack | Calculates SLO error budget burn rates, alerts when burn rate threatens monthly SLO target | High |
| 16 | Dead Service Detector | Cron (daily) | AWS, Datadog, Slack | Identifies services with zero traffic but still consuming resources, recommends decommissioning to team | Medium |
| 17 | Alert Correlation Engine | Webhook | PagerDuty, Datadog, Slack | Correlates alerts from different systems within time windows, identifies likely root cause service, enriches incidents | High |
| 18 | Grafana Alert to Slack Bridge | Webhook | Grafana, Slack | Receives Grafana alert webhook, formats rich Slack message with graph snapshot, metric values, and runbook link | Low |
| 19 | Response Time Percentile Monitor | Cron (every 5 min) | New Relic, Slack | Tracks P50, P95, P99 response times per service, alerts when percentiles breach defined thresholds | Medium |
| 20 | Cron Job Failure Detector | Cron (every 10 min) | AWS CloudWatch, Datadog, Slack | Monitors scheduled jobs for missed executions or failures, alerts with job details and last successful run time | Medium |
| 21 | Sentry Error Spike Alerter | Sentry Webhook | Sentry, Slack, PagerDuty | Detects sudden spikes in Sentry error events, triggers PagerDuty if spike exceeds threshold, posts Sentry link | Medium |
| 22 | Multi-Region Latency Monitor | Cron (every 5 min) | HTTP Request (multi-region), Datadog, Slack | Tests endpoint latency from multiple geographic regions, alerts on region-specific degradation | Medium |
| 23 | Database Connection Pool Monitor | Cron (every 5 min) | AWS RDS, PostgreSQL, Slack | Monitors active connections vs pool limits, alerts when connection pool utilization exceeds 80% | Medium |
| 24 | Queue Depth Alerter | Cron (every 5 min) | AWS SQS, RabbitMQ, Slack, PagerDuty | Monitors message queue depths, alerts when queues back up beyond configured thresholds, tracks consumer lag | Medium |
| 25 | API Error Budget Tracker | Cron (hourly) | Datadog, Google Sheets, Slack | Tracks API error rates against monthly error budgets per service, sends daily budget status report | Medium |
| 26 | Container Restart Alerter | Cron (every 5 min) | Kubernetes API, Slack, PagerDuty | Detects pods in CrashLoopBackOff or with excessive restarts, alerts with pod logs and event history | Medium |
| 27 | CDN Performance Monitor | Cron (every 10 min) | Cloudflare, Datadog, Slack | Monitors CDN cache hit ratios, origin response times, and error rates, alerts on performance degradation | Medium |
| 28 | Scheduled Maintenance Window Manager | Cron (daily) | PagerDuty, Statuspage.io, Slack | Manages upcoming maintenance windows, auto-suppresses alerts during maintenance, updates status page | Medium |
| 29 | Browser Error Monitor | Webhook | Sentry, Slack | Captures client-side JavaScript errors from Sentry, groups by browser and version, creates weekly frontend health report | Medium |
| 30 | Network Latency Baseline Tracker | Cron (hourly) | Datadog, AWS CloudWatch, Slack | Maintains rolling baselines for inter-service network latency, detects and alerts on significant deviations | High |
| 31 | Cloud Resource Quota Monitor | Cron (daily) | AWS, GCP, Azure, Slack | Checks resource quota usage across all cloud accounts, warns when approaching limits to prevent provisioning failures | Medium |
| 32 | Log Volume Anomaly Alerter | Cron (every 15 min) | Elasticsearch, Slack | Monitors log ingestion volumes per service, alerts when volumes spike or drop abnormally, suggests investigation | Medium |
| 33 | Health Check Endpoint Aggregator | Cron (every 2 min) | HTTP Request, Slack, Statuspage.io | Hits health check endpoints for all microservices, aggregates results into unified health view, updates status page | Medium |
| 34 | Alert Acknowledgment Enforcer | Cron (every 5 min) | PagerDuty, Slack | Monitors unacknowledged alerts, sends escalating reminders to on-call, auto-escalates to backup after timeout | Medium |
| 35 | Real User Monitoring Alerter | Cron (every 10 min) | New Relic, Slack | Analyzes Real User Monitoring data for performance regressions, alerts on Core Web Vitals threshold breaches | Medium |
| 36 | Terraform Drift Detector | Cron (daily) | Terraform Cloud, Slack, Jira | Runs terraform plan to detect infrastructure drift from declared state, creates Jira ticket for remediation | High |
| 37 | Service Dependency Health Map | Cron (every 10 min) | Datadog, Slack | Builds real-time service dependency map with health status, alerts when upstream dependency health degrades | High |
| 38 | Webhook Delivery Monitor | Cron (every 5 min) | HTTP Request, Datadog, Slack | Monitors webhook delivery success rates for outgoing webhooks, alerts and retries on persistent failures | Medium |
| 39 | Alert Runbook Linker | Webhook | PagerDuty, Confluence, Slack | Automatically attaches relevant runbook links to alerts based on alert type and service, enriches incident context | Low |
| 40 | Monthly Reliability Report Generator | Cron (monthly) | Datadog, PagerDuty, Google Sheets, Email | Generates comprehensive monthly reliability report with uptime, incident count, MTTR, and SLO compliance | High |
| 41 | Canary Deployment Monitor | Webhook | Datadog, Kubernetes API, Slack | Monitors canary deployment metrics in real-time, auto-rolls back if error rates or latency exceed baseline | High |
| 42 | External Dependency SLA Tracker | Cron (daily) | HTTP Request, Google Sheets, Slack | Tracks uptime and performance of external vendor APIs against their published SLAs, generates compliance reports | Medium |

---

## Incident Management

Streamline incident detection, response, communication, and post-mortem processes with automated workflows.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Incident Auto-Declaration | PagerDuty Webhook | PagerDuty, Slack, Statuspage.io | On critical PagerDuty alert, auto-creates Slack incident channel, posts to status page, pages on-call | High |
| 2 | War Room Bootstrapper | Slack Command | Slack, PagerDuty, Zoom, Jira | Creates dedicated incident Slack channel, starts Zoom bridge, creates Jira incident ticket, invites responders | High |
| 3 | Incident Timeline Logger | Slack Event | Slack, Google Docs | Captures all messages in incident channel, maintains a running incident timeline document in Google Docs | Medium |
| 4 | Stakeholder Communication Bot | Cron (every 30 min during incident) | Slack, Email, Statuspage.io | Sends periodic stakeholder updates during active incidents, pulls latest status from incident channel | Medium |
| 5 | Post-Mortem Template Generator | Slack Command | Slack, Google Docs, Jira | Generates post-mortem document from incident timeline, pre-fills with metrics, creates follow-up Jira tickets | Medium |
| 6 | Incident Severity Auto-Classifier | Webhook | PagerDuty, Datadog, Slack | Analyzes incoming alert metadata and affected service criticality to auto-assign incident severity level | Medium |
| 7 | On-Call Escalation Chain | PagerDuty Webhook | PagerDuty, Slack, Phone (Twilio) | Implements multi-level escalation: Slack message, then PagerDuty page, then phone call via Twilio if unacknowledged | High |
| 8 | Incident Metrics Collector | Webhook | PagerDuty, Datadog, Google Sheets | Tracks MTTA, MTTR, MTTD for every incident, maintains historical metrics spreadsheet for trend analysis | Medium |
| 9 | Customer Impact Assessor | Webhook | Datadog, Intercom, Slack | During incidents, queries affected user count and revenue impact, posts impact assessment to incident channel | High |
| 10 | Automated Rollback Trigger | Webhook | Datadog, Kubernetes API, Slack | When incident is linked to a recent deployment, auto-triggers rollback to last known good version | High |
| 11 | Incident Runbook Executor | PagerDuty Webhook | PagerDuty, Confluence, Slack | Fetches relevant runbook from Confluence based on alert type, posts step-by-step guide to incident channel | Medium |
| 12 | Status Page Auto-Updater | Slack Event | Slack, Statuspage.io | Monitors incident channel for status keywords, automatically updates Statuspage.io component status and message | Medium |
| 13 | Post-Mortem Action Item Tracker | Cron (weekly) | Jira, Slack | Tracks completion status of post-mortem action items, sends weekly digest of overdue items to engineering leads | Low |
| 14 | Incident Communication Drafter | Webhook | OpenAI, Slack, Email | Uses AI to draft customer-facing incident communications based on technical details from the incident channel | Medium |
| 15 | Similar Incident Finder | Webhook | Elasticsearch, Slack | When a new incident is declared, searches historical incidents for similar patterns and surfaces relevant post-mortems | Medium |
| 16 | Incident Channel Archiver | Cron (daily) | Slack, Google Drive | Archives resolved incident channels after 7 days, exports full conversation to Google Drive for compliance | Low |
| 17 | Incident Role Assigner | Slack Event | Slack, PagerDuty | Auto-assigns incident commander, communications lead, and scribe roles based on team rotation and availability | Medium |
| 18 | Dependency Failure Correlator | Webhook | PagerDuty, Datadog, Slack | When multiple services alert simultaneously, correlates failures to identify common upstream dependency as root cause | High |
| 19 | Incident Cost Calculator | Webhook | Datadog, Stripe, Google Sheets | Estimates financial impact of incidents using traffic loss data and revenue per request metrics | High |
| 20 | Recovery Verification Runner | Webhook | HTTP Request, Datadog, Slack | After incident resolution, runs automated recovery verification checks and confirms metrics have returned to baseline | Medium |
| 21 | Incident Retrospective Scheduler | Webhook | Google Calendar, Slack | Automatically schedules post-mortem meeting 48 hours after incident resolution, invites all responders | Low |
| 22 | Change-Incident Correlator | Webhook | GitHub, PagerDuty, Slack | Correlates incidents with recent deployments and config changes to identify potential causation | High |
| 23 | Incident SLA Monitor | Cron (every 5 min) | PagerDuty, Slack | Monitors active incident response times against SLAs, escalates when SLA breach is imminent | Medium |
| 24 | Cross-Team Incident Notifier | PagerDuty Webhook | PagerDuty, Slack | When incident affects shared services, notifies dependent team channels with impact assessment | Medium |
| 25 | Incident Learning Digest | Cron (monthly) | Google Docs, Slack, Email | Compiles monthly digest of all post-mortems with themes, patterns, and systemic improvement recommendations | Medium |
| 26 | Automated Diagnostics Runner | PagerDuty Webhook | PagerDuty, AWS, Kubernetes API, Slack | On incident creation, runs automated diagnostic scripts (health checks, log queries, metric snapshots), posts results | High |
| 27 | Customer Notification Pipeline | Webhook | Statuspage.io, Intercom, Email (SES) | Manages customer notifications across multiple channels during incidents based on customer tier and preference | High |
| 28 | Incident Priority Queue Manager | Webhook | PagerDuty, Slack | Manages multiple concurrent incidents, prioritizes based on severity and customer impact, prevents responder overload | Medium |
| 29 | Service Ownership Resolver | Webhook | GitHub, PagerDuty, Slack | Identifies the owning team for affected services, pages the correct on-call, provides team contact information | Medium |
| 30 | Incident Blameless Culture Bot | Slack Event | Slack | Monitors incident channels for blame language, gently reminds participants about blameless culture practices | Low |
| 31 | Failover Trigger Workflow | PagerDuty Webhook | AWS Route 53, Cloudflare, Slack | Automatically triggers DNS failover to backup region when primary region incident severity reaches critical | High |
| 32 | Incident Knowledge Base Updater | Webhook | Google Docs, Confluence, Slack | After post-mortem is finalized, extracts key learnings and updates the incident knowledge base in Confluence | Medium |
| 33 | Major Incident Bridge Coordinator | PagerDuty Webhook | PagerDuty, Zoom, Slack, OpsGenie | For major incidents, creates dedicated Zoom bridge, invites all relevant responders, posts join link to channels | Medium |
| 34 | Alert-to-Incident Promoter | PagerDuty Webhook | PagerDuty, Slack | Promotes persistent alerts to full incidents when alert persists beyond threshold, initiating full incident process | Medium |
| 35 | Incident Handoff Manager | Cron (at shift change) | PagerDuty, Slack, Google Docs | Manages incident handoffs between time zones, generates handoff document with current status and next steps | Medium |

---

## Infrastructure Management

Automate provisioning, configuration, scaling, and lifecycle management of infrastructure across clouds and environments.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Terraform Plan Reviewer | GitHub Webhook | GitHub, Terraform Cloud, Slack | On Terraform PR, triggers plan, posts plan output as PR comment, requires approval before apply | High |
| 2 | Auto-Scaling Policy Manager | Cron (every 10 min) | AWS Auto Scaling, CloudWatch, Slack | Evaluates custom scaling metrics beyond standard CloudWatch, adjusts ASG desired capacity with notification | High |
| 3 | Infrastructure Drift Remediation | Cron (daily) | Terraform Cloud, GitHub, Slack | Detects drift between Terraform state and actual infrastructure, auto-creates PR to reconcile differences | High |
| 4 | Unused Resource Cleaner | Cron (weekly) | AWS, Slack | Identifies unattached EBS volumes, unused Elastic IPs, idle load balancers, and sends cleanup report to team | Medium |
| 5 | EC2 Instance Scheduler | Cron (morning/evening) | AWS EC2, Slack | Starts tagged dev/staging EC2 instances at 8am, stops at 7pm to reduce costs during off-hours | Low |
| 6 | AMI Lifecycle Manager | Cron (weekly) | AWS EC2, Slack | Creates weekly AMIs from golden instances, prunes AMIs older than 90 days, maintains AMI inventory list | Medium |
| 7 | DNS Record Sync | GitHub Webhook | GitHub, Cloudflare, AWS Route 53 | Syncs DNS records from a git-managed zone file to Cloudflare and Route 53 on commit | High |
| 8 | SSL Certificate Auto-Renewer | Cron (daily) | AWS ACM, Let's Encrypt, Slack | Checks certificate expiry dates, triggers renewal for certificates expiring within 30 days, updates load balancers | Medium |
| 9 | VPC Peering Auditor | Cron (weekly) | AWS VPC, Slack | Audits all VPC peering connections, validates against approved topology, alerts on unauthorized peerings | Medium |
| 10 | Infrastructure Tagging Enforcer | Cron (daily) | AWS, Slack, Jira | Scans all resources for required tags (owner, environment, cost-center), creates Jira tickets for non-compliant resources | Medium |
| 11 | Cross-Account Resource Inventory | Cron (weekly) | AWS Organizations, Google Sheets | Inventories resources across all AWS accounts, generates consolidated spreadsheet with cost and ownership data | High |
| 12 | Terraform Module Versioner | GitHub Webhook | GitHub, Terraform Registry, Slack | On module repo tag push, publishes to private Terraform registry, notifies teams using the module | Medium |
| 13 | Security Group Rule Auditor | Cron (daily) | AWS EC2, Slack | Audits security group rules for overly permissive access (0.0.0.0/0), alerts security team on violations | Medium |
| 14 | Spot Instance Manager | Cron (every 5 min) | AWS EC2 Spot, Slack | Monitors spot instance interruption notices, gracefully drains workloads, requests replacement capacity | High |
| 15 | Environment Cloner | Manual Trigger | Terraform, AWS, Slack | Clones complete environment (staging to QA) by templating Terraform configs and applying with new parameters | High |
| 16 | S3 Bucket Policy Enforcer | Cron (daily) | AWS S3, Slack | Audits S3 bucket policies and ACLs, blocks public access configurations, alerts on policy violations | Medium |
| 17 | Load Balancer Health Monitor | Cron (every 5 min) | AWS ALB/NLB, Slack | Monitors load balancer target health, alerts when healthy target count drops below minimum threshold | Medium |
| 18 | Infrastructure Documentation Generator | Cron (weekly) | AWS, Terraform, Confluence | Auto-generates infrastructure documentation from Terraform state and AWS API calls, publishes to Confluence | High |
| 19 | GCP Project Provisioner | Webhook | GCP, Terraform, Slack | Provisions new GCP projects with standardized settings, networking, IAM roles, and monitoring configuration | High |
| 20 | Azure Resource Group Manager | Webhook | Azure, Slack | Creates and manages Azure resource groups with naming conventions, tags, RBAC assignments, and budget alerts | Medium |
| 21 | Multi-Cloud Inventory Sync | Cron (daily) | AWS, GCP, Azure, Airtable | Consolidates resource inventory from all cloud providers into a single Airtable base for visibility | High |
| 22 | Ansible Playbook Runner | Webhook | Ansible, GitHub, Slack | Triggers Ansible playbooks for configuration management tasks, reports execution results to Slack | Medium |
| 23 | IAM Role Cleanup | Cron (monthly) | AWS IAM, Slack | Identifies unused IAM roles and policies not accessed in 90 days, proposes cleanup with safety checks | Medium |
| 24 | Disaster Recovery Test Scheduler | Cron (quarterly) | AWS, Terraform, Slack, PagerDuty | Orchestrates quarterly DR failover tests, validates backup restoration, generates compliance test report | High |
| 25 | CDN Cache Purge Workflow | Webhook | Cloudflare, AWS CloudFront, Slack | Provides unified cache purge interface across CDN providers, logs purge events, confirms propagation | Medium |
| 26 | Infrastructure Change Request Approver | Slack Interactive | Slack, Terraform Cloud, Jira | Manages infrastructure change approval workflow via Slack interactive messages with audit trail in Jira | Medium |
| 27 | Elastic IP Manager | Cron (weekly) | AWS EC2, Slack | Identifies Elastic IPs not associated with running instances, alerts team to release or document their purpose | Low |
| 28 | Subnet Capacity Planner | Cron (weekly) | AWS VPC, Slack | Monitors IP address utilization in subnets, warns when available IPs drop below threshold for growth | Medium |
| 29 | Cloud Formation Stack Drift Detector | Cron (daily) | AWS CloudFormation, Slack | Runs drift detection on all CloudFormation stacks, reports drifted resources for reconciliation | Medium |
| 30 | Instance Type Optimizer | Cron (monthly) | AWS Compute Optimizer, Slack | Analyzes instance utilization data, recommends right-sizing for over-provisioned or under-provisioned instances | Medium |
| 31 | Backup Verification Runner | Cron (daily) | AWS RDS, AWS S3, Slack | Verifies backup integrity by restoring to test environment, validates data, tears down test restore | High |
| 32 | Network ACL Auditor | Cron (weekly) | AWS VPC, Slack | Reviews Network ACL rules for compliance with network security policies, reports deviations to security team | Medium |
| 33 | Reserved Instance Utilization Tracker | Cron (daily) | AWS Cost Explorer, Slack | Tracks reserved instance utilization, alerts when utilization drops below 80%, recommends modifications | Medium |
| 34 | Service Mesh Configuration Syncer | GitHub Webhook | GitHub, Istio/Linkerd, Kubernetes API | Syncs service mesh configuration from git to clusters, validates config before applying, rolls back on errors | High |
| 35 | Cloud Account Vending Machine | Webhook | AWS Organizations, Terraform, Slack | Automates new cloud account creation with guardrails, networking, and baseline security configuration | High |

---

## Security Operations

Automate vulnerability management, access control, secret rotation, and threat detection workflows.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Vulnerability Scan Orchestrator | Cron (daily) | Snyk, Trivy, GitHub, Slack | Runs daily vulnerability scans across repos and container images, aggregates findings, creates prioritized report | High |
| 2 | Secret Rotation Automator | Cron (monthly) | HashiCorp Vault, AWS Secrets Manager, Slack | Rotates API keys, database passwords, and service tokens, updates all consuming services, verifies connectivity | High |
| 3 | GitHub Secret Scanning Alerter | GitHub Webhook | GitHub, Slack, PagerDuty | On secret detection in code push, immediately revokes compromised credential, alerts security team, creates incident | High |
| 4 | Access Review Automator | Cron (quarterly) | AWS IAM, Okta, Google Sheets, Slack | Generates access review reports for all users, sends to managers for approval, removes access for terminated users | High |
| 5 | Container Image Security Gate | Webhook | Docker Hub, Trivy, Slack | Scans container images on push to registry, blocks deployment of images with critical vulnerabilities | Medium |
| 6 | Failed Login Alert | Webhook | AWS CloudTrail, Slack, PagerDuty | Monitors CloudTrail for failed login attempts, alerts on brute force patterns, blocks suspicious IP ranges | Medium |
| 7 | Dependency CVE Monitor | Cron (every 6 hours) | NVD API, GitHub, Slack | Checks National Vulnerability Database for new CVEs affecting project dependencies, creates urgent PR if critical | Medium |
| 8 | Cloud Security Posture Check | Cron (daily) | AWS Config, GCP Security Command Center, Slack | Evaluates cloud security configuration against CIS benchmarks, reports non-compliant resources | High |
| 9 | SSH Key Rotation Manager | Cron (quarterly) | AWS EC2, GitHub, Slack | Rotates SSH keys across fleet, updates GitHub deploy keys, verifies access, removes old keys | High |
| 10 | WAF Rule Updater | Cron (daily) | Cloudflare, AWS WAF, Slack | Updates WAF rules based on threat intelligence feeds, blocks newly identified malicious IP ranges | Medium |
| 11 | Penetration Test Finding Tracker | Webhook | Jira, Slack | Imports pentest findings into Jira with severity labels, tracks remediation progress, generates status reports | Medium |
| 12 | SIEM Alert Enricher | Webhook | Splunk, VirusTotal, Slack | Enriches SIEM alerts with threat intelligence from VirusTotal, provides analyst with context for investigation | Medium |
| 13 | MFA Compliance Monitor | Cron (daily) | Okta, AWS IAM, Slack | Checks all user accounts for MFA enrollment, sends reminders to non-compliant users, escalates after deadline | Medium |
| 14 | Data Classification Scanner | Cron (weekly) | AWS S3, AWS Macie, Slack | Scans S3 buckets for PII and sensitive data using Macie, alerts data owners about misclassified data | High |
| 15 | Security Patch Compliance Tracker | Cron (daily) | AWS Systems Manager, Slack | Tracks patch compliance across EC2 fleet, identifies instances missing critical security patches, schedules patching | Medium |
| 16 | Threat Intelligence Feed Aggregator | Cron (every 6 hours) | STIX/TAXII feeds, Elasticsearch, Slack | Aggregates threat intelligence from multiple feeds, deduplicates indicators, updates security tooling | High |
| 17 | Cloud Trail Anomaly Detector | Cron (hourly) | AWS CloudTrail, OpenAI, Slack | Uses AI to analyze CloudTrail events for anomalous API call patterns indicating potential compromise | High |
| 18 | Certificate Authority Monitor | Cron (daily) | CT Log API, Slack | Monitors Certificate Transparency logs for unauthorized certificates issued for company domains | Medium |
| 19 | Firewall Rule Change Auditor | Webhook | AWS, GCP, Slack | Captures all firewall and security group changes, validates against security policy, reverts unauthorized changes | High |
| 20 | Incident Evidence Collector | Webhook | AWS CloudTrail, AWS S3, Slack | During security incidents, automatically collects and preserves forensic evidence (logs, snapshots, configs) | High |
| 21 | API Key Usage Auditor | Cron (weekly) | AWS IAM, GitHub, Slack | Audits API key usage patterns, identifies unused keys older than 90 days, recommends deactivation | Medium |
| 22 | Open Port Scanner | Cron (daily) | AWS EC2, Nmap, Slack | Scans external-facing infrastructure for unexpected open ports, alerts security team on findings | Medium |
| 23 | Secrets in Code Detector | GitHub Webhook | GitHub, TruffleHog, Slack | Runs TruffleHog on every PR to detect hardcoded secrets, blocks merge until secrets are removed | Medium |
| 24 | Compliance Evidence Exporter | Cron (monthly) | AWS Config, AWS CloudTrail, Google Drive | Exports compliance evidence (config snapshots, access logs, change records) for SOC 2 audit preparation | High |
| 25 | GitHub Repository Security Scorer | Cron (weekly) | GitHub, Slack | Scores repositories on security practices (branch protection, CODEOWNERS, signed commits), generates improvement report | Medium |
| 26 | Phishing Domain Monitor | Cron (daily) | DNS APIs, VirusTotal, Slack | Monitors for newly registered domains similar to company domain, alerts security team on potential phishing domains | Medium |
| 27 | Service Account Privilege Reviewer | Cron (monthly) | AWS IAM, GCP IAM, Slack | Reviews service account permissions against least-privilege principle, recommends permission reductions | High |
| 28 | Encrypted Storage Auditor | Cron (weekly) | AWS S3, AWS EBS, Slack | Verifies all storage resources have encryption enabled, alerts and auto-enables encryption on non-compliant resources | Medium |
| 29 | DDoS Alert Response | Webhook | Cloudflare, AWS Shield, Slack, PagerDuty | Detects DDoS attack patterns, auto-enables enhanced protection rules, pages security on-call team | High |
| 30 | OAuth Token Lifecycle Manager | Cron (daily) | Okta, GitHub, Slack | Monitors OAuth token ages and usage, revokes stale tokens, notifies owners to re-authorize if needed | Medium |

---

## Cloud Cost Management

Optimize cloud spending with automated cost monitoring, resource right-sizing, and budget enforcement workflows.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Daily Cloud Spend Report | Cron (daily at 9am) | AWS Cost Explorer, Slack | Generates daily cost report with day-over-day and week-over-week comparisons, highlights anomalous spending | Medium |
| 2 | Budget Threshold Alerter | Cron (every 6 hours) | AWS Budgets, Slack, Email | Monitors budget consumption at 50%, 75%, 90%, and 100% thresholds, escalates to finance at over-budget | Medium |
| 3 | Idle Resource Finder | Cron (weekly) | AWS CloudWatch, AWS Cost Explorer, Slack | Identifies resources with near-zero utilization, calculates potential savings, sends optimization report | Medium |
| 4 | Reserved Instance Recommender | Cron (monthly) | AWS Cost Explorer, Google Sheets, Slack | Analyzes usage patterns to recommend Reserved Instance or Savings Plan purchases with projected savings | High |
| 5 | Tag-Based Cost Allocator | Cron (daily) | AWS Cost Explorer, Google Sheets | Allocates cloud costs to teams based on resource tags, generates per-team cost breakdowns for chargeback | Medium |
| 6 | Spot Instance Cost Tracker | Cron (daily) | AWS EC2 Spot, Google Sheets, Slack | Tracks spot instance savings vs on-demand pricing, reports monthly spot savings and interruption rates | Medium |
| 7 | Unattached Resource Janitor | Cron (weekly) | AWS, Slack | Finds and reports unattached EBS volumes, unused snapshots, orphaned ENIs with associated costs | Medium |
| 8 | Cost Anomaly Detector | Cron (hourly) | AWS Cost Explorer, Slack, PagerDuty | Detects unexpected cost spikes using historical baseline comparison, alerts on anomalies exceeding threshold | High |
| 9 | Multi-Cloud Cost Aggregator | Cron (daily) | AWS, GCP, Azure, Google Sheets, Slack | Consolidates cost data from all cloud providers into a single view with currency normalization | High |
| 10 | S3 Storage Class Optimizer | Cron (monthly) | AWS S3, Slack | Analyzes S3 object access patterns, recommends lifecycle policies to move infrequently accessed data to cheaper tiers | Medium |
| 11 | Dev Environment Cost Capper | Cron (hourly) | AWS, Slack | Monitors dev environment spending, auto-stops resources when daily or weekly cost cap is reached | Medium |
| 12 | Rightsizing Report Generator | Cron (monthly) | AWS Compute Optimizer, Google Sheets, Slack | Generates comprehensive rightsizing report with specific instance type change recommendations and projected savings | Medium |
| 13 | Data Transfer Cost Monitor | Cron (daily) | AWS Cost Explorer, Slack | Monitors data transfer costs across regions and out to internet, identifies unexpected transfer cost increases | Medium |
| 14 | Savings Plan Coverage Tracker | Cron (weekly) | AWS Cost Explorer, Slack | Tracks Savings Plan coverage and utilization rates, recommends additional purchases for uncovered usage | Medium |
| 15 | Monthly Cost Review Report | Cron (monthly) | AWS, GCP, Azure, Google Sheets, Email | Generates executive-level monthly cloud cost review with trends, forecasts, and optimization recommendations | High |
| 16 | Container Resource Efficiency Analyzer | Cron (weekly) | Kubernetes API, Datadog, Slack | Analyzes container CPU and memory requests vs actual usage, recommends right-sized resource limits | Medium |
| 17 | Orphaned Resource Detector | Cron (weekly) | Terraform, AWS, Slack | Cross-references cloud resources against Terraform state to find manually created or orphaned resources | High |
| 18 | Cost Per Customer Calculator | Cron (monthly) | AWS Cost Explorer, Stripe, Google Sheets | Calculates infrastructure cost per customer using resource tagging and billing data for unit economics | High |
| 19 | Weekend/Holiday Resource Scheduler | Cron (Friday evening / Monday morning) | AWS, GCP, Slack | Stops non-production resources on weekends and holidays, restarts on next business day, reports savings | Medium |
| 20 | License Cost Tracker | Cron (monthly) | AWS Marketplace, Google Sheets, Slack | Tracks software license costs from cloud marketplace subscriptions, alerts on unused or underutilized licenses | Medium |
| 21 | EBS Volume Type Optimizer | Cron (monthly) | AWS EBS, CloudWatch, Slack | Analyzes EBS volume IOPS and throughput patterns, recommends volume type changes (gp3 vs gp2) for savings | Medium |

---

## Container & Kubernetes

Manage containerized workloads, Kubernetes cluster operations, and container registry lifecycle.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Pod Crash Loop Responder | Cron (every 2 min) | Kubernetes API, Slack, PagerDuty | Detects pods stuck in CrashLoopBackOff, collects logs and events, alerts with diagnostic information | Medium |
| 2 | Horizontal Pod Autoscaler Monitor | Cron (every 5 min) | Kubernetes API, Datadog, Slack | Monitors HPA scaling events, alerts when pods are consistently at max replicas or unable to scale | Medium |
| 3 | Container Image Cleanup | Cron (weekly) | Docker Hub, AWS ECR, Slack | Removes old, untagged, and unused container images from registries to manage storage costs | Medium |
| 4 | Kubernetes Node Health Monitor | Cron (every 5 min) | Kubernetes API, Slack | Monitors node conditions (memory pressure, disk pressure, PID pressure), cordons unhealthy nodes, alerts team | Medium |
| 5 | Helm Release Auditor | Cron (daily) | Kubernetes API, Slack | Lists all Helm releases across clusters, identifies outdated chart versions, recommends upgrades | Medium |
| 6 | Namespace Resource Quota Monitor | Cron (every 15 min) | Kubernetes API, Slack | Monitors namespace resource quota utilization, warns teams approaching limits before workloads are rejected | Medium |
| 7 | Kubernetes RBAC Auditor | Cron (weekly) | Kubernetes API, Slack | Audits ClusterRoles and RoleBindings for overly permissive access, generates least-privilege recommendations | High |
| 8 | Container Vulnerability Patcher | Cron (weekly) | Trivy, Docker Hub, GitHub, Slack | Scans base images for vulnerabilities, auto-creates PRs to update Dockerfiles with patched base images | High |
| 9 | Pod Resource Usage Analyzer | Cron (daily) | Kubernetes API, Prometheus, Slack | Compares pod resource requests/limits against actual usage, identifies over-provisioned deployments | Medium |
| 10 | Kubernetes Upgrade Planner | Cron (monthly) | Kubernetes API, GitHub, Slack | Checks current cluster version against latest releases, identifies deprecated APIs in use, generates upgrade plan | High |
| 11 | Docker Build Optimizer | GitHub Webhook | GitHub, Docker, Slack | Analyzes Dockerfiles in PRs for best practices (layer caching, multi-stage builds, image size), posts suggestions | Medium |
| 12 | Service Mesh Health Monitor | Cron (every 5 min) | Istio/Linkerd, Prometheus, Slack | Monitors service mesh sidecar injection, proxy errors, and mTLS certificate status across the mesh | High |
| 13 | Kubernetes Event Watcher | Cron (every 2 min) | Kubernetes API, Slack | Watches for warning-level Kubernetes events (failed scheduling, image pull errors, evictions), posts to Slack | Medium |
| 14 | Container Registry Mirror Sync | Cron (every 6 hours) | Docker Hub, AWS ECR, GCR | Mirrors critical container images from public registries to private registry for availability and compliance | Medium |
| 15 | Deployment Rollout Monitor | Webhook | Kubernetes API, Slack | Tracks deployment rollout progress, alerts if rollout stalls or fails, provides rollback command | Medium |
| 16 | Kubernetes Secret Rotator | Cron (monthly) | Kubernetes API, HashiCorp Vault, Slack | Rotates Kubernetes secrets sourced from Vault, triggers rolling restarts of affected deployments | High |
| 17 | Node Pool Scaling Advisor | Cron (daily) | Kubernetes API, AWS/GCP, Slack | Analyzes node pool utilization and pending pod demand, recommends scaling adjustments or new node pools | Medium |
| 18 | Ingress Configuration Auditor | Cron (weekly) | Kubernetes API, Slack | Audits ingress configurations for TLS settings, rate limiting, and routing correctness, reports findings | Medium |
| 19 | Container Log Aggregation Monitor | Cron (every 10 min) | Kubernetes API, Elasticsearch, Slack | Monitors log aggregation pipeline health, alerts when log ingestion drops or falls behind | Medium |
| 20 | Kubernetes Network Policy Enforcer | Cron (daily) | Kubernetes API, Slack | Verifies that all namespaces have network policies defined, alerts on namespaces with default-allow networking | Medium |
| 21 | Pod Disruption Budget Validator | Cron (daily) | Kubernetes API, Slack | Checks that all production deployments have PodDisruptionBudgets configured, alerts on unprotected workloads | Low |
| 22 | Container Runtime Security Monitor | Cron (every 10 min) | Falco, Kubernetes API, Slack | Processes Falco runtime security alerts from containers, correlates with pod metadata, escalates critical events | High |
| 23 | Multi-Cluster Config Sync | Cron (every 30 min) | Kubernetes API, GitHub, Slack | Syncs common configurations (ConfigMaps, RBAC, network policies) across multiple Kubernetes clusters from git | High |
| 24 | Kubernetes Cost per Namespace Reporter | Cron (daily) | Kubernetes API, Prometheus, Slack | Calculates infrastructure cost per namespace based on resource consumption, generates team chargeback reports | Medium |
| 25 | Init Container Failure Alerter | Cron (every 5 min) | Kubernetes API, Slack | Detects pods stuck in Init state due to init container failures, alerts with init container logs for debugging | Medium |
| 26 | StatefulSet Volume Monitor | Cron (every 15 min) | Kubernetes API, Prometheus, Slack | Monitors persistent volume usage for StatefulSets, alerts when volumes approach capacity limits | Medium |

---

## Database Operations

Automate database maintenance, backup verification, performance monitoring, and migration workflows.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Automated Backup Verifier | Cron (daily) | AWS RDS, PostgreSQL, Slack | Restores latest backup to test instance, runs data integrity checks, tears down test instance, reports results | High |
| 2 | Slow Query Alerter | Cron (every 15 min) | PostgreSQL, Slack | Queries pg_stat_statements for slow queries exceeding threshold, alerts with query plan and optimization suggestions | Medium |
| 3 | Database Migration Runner | GitHub Webhook | GitHub, PostgreSQL, Slack | On merge to main, detects new migration files, runs migrations in staging first, then production with approval | High |
| 4 | Connection Pool Monitor | Cron (every 5 min) | PostgreSQL, Datadog, Slack | Monitors active connections, idle transactions, and connection pool saturation across all database instances | Medium |
| 5 | Index Usage Analyzer | Cron (weekly) | PostgreSQL, Slack | Identifies unused indexes consuming storage and write performance, recommends safe removal with impact analysis | Medium |
| 6 | Replication Lag Monitor | Cron (every 2 min) | PostgreSQL, AWS RDS, Slack, PagerDuty | Monitors replication lag across read replicas, alerts when lag exceeds thresholds, pages on critical lag | Medium |
| 7 | Table Bloat Detector | Cron (weekly) | PostgreSQL, Slack | Detects tables and indexes with excessive bloat, schedules maintenance windows for VACUUM or REINDEX operations | Medium |
| 8 | Database Size Growth Tracker | Cron (daily) | PostgreSQL, AWS RDS, Google Sheets, Slack | Tracks database and table size growth trends, forecasts when storage limits will be reached, alerts on anomalies | Medium |
| 9 | Automated Failover Tester | Cron (monthly) | AWS RDS, PostgreSQL, Slack | Tests database failover to standby, measures failover duration, verifies application reconnection, reports results | High |
| 10 | Schema Change Reviewer | GitHub Webhook | GitHub, PostgreSQL, Slack | Analyzes SQL migration files in PRs for risky operations (column drops, type changes), posts safety assessment | Medium |
| 11 | Long Running Transaction Killer | Cron (every 10 min) | PostgreSQL, Slack | Identifies transactions running longer than threshold, alerts with transaction details, offers safe termination | Medium |
| 12 | Database User Access Auditor | Cron (weekly) | PostgreSQL, Slack | Audits database user permissions, identifies overly privileged accounts, generates access review report | Medium |
| 13 | Query Performance Regression Detector | Cron (daily) | PostgreSQL, Datadog, Slack | Compares query performance metrics against historical baselines, alerts on queries with degraded performance | High |
| 14 | Database Certificate Rotator | Cron (monthly) | AWS RDS, PostgreSQL, Slack | Rotates SSL certificates for database connections, updates connection strings in application configs | High |
| 15 | Partition Management Automator | Cron (weekly) | PostgreSQL, Slack | Creates future partitions for partitioned tables, drops expired partitions based on retention policy | Medium |
| 16 | Redis Memory Monitor | Cron (every 5 min) | Redis, Slack, PagerDuty | Monitors Redis memory usage, eviction rates, and hit ratios, alerts when memory usage exceeds threshold | Medium |
| 17 | Database Configuration Drift Detector | Cron (weekly) | PostgreSQL, AWS RDS, Slack | Compares database parameter configurations against defined baseline, reports drifted settings | Medium |
| 18 | Data Retention Policy Enforcer | Cron (daily) | PostgreSQL, MongoDB, Slack | Enforces data retention policies by archiving or deleting expired data according to compliance requirements | High |
| 19 | MongoDB Collection Stats Monitor | Cron (daily) | MongoDB, Slack | Monitors collection sizes, document counts, and index sizes, alerts on unexpected growth patterns | Medium |
| 20 | Database Upgrade Path Planner | Cron (monthly) | AWS RDS, PostgreSQL, Slack | Checks current database engine versions against available upgrades, generates upgrade plan with compatibility notes | Medium |
| 21 | Read Replica Autoscaler | Cron (every 10 min) | AWS RDS, CloudWatch, Slack | Scales read replicas up or down based on query load patterns, maintains minimum replica count during scale-down | High |
| 22 | Cross-Region Backup Replicator | Cron (daily) | AWS RDS, AWS S3, Slack | Copies database backups to secondary region for disaster recovery, verifies backup integrity in target region | Medium |
| 23 | Database Lock Monitor | Cron (every 5 min) | PostgreSQL, Slack | Detects long-running locks and deadlocks, alerts with blocking query details and kill recommendations | Medium |
| 24 | Elasticsearch Cluster Health Monitor | Cron (every 5 min) | Elasticsearch, Slack, PagerDuty | Monitors Elasticsearch cluster health, shard allocation, disk usage, and JVM heap pressure with tiered alerting | Medium |
| 25 | Database Secret Rotation Workflow | Cron (quarterly) | HashiCorp Vault, AWS RDS, Kubernetes API, Slack | Rotates database credentials in Vault, updates Kubernetes secrets, triggers rolling restart of consuming services | High |

---

## Deployment & Release

Automate deployment strategies, release management, feature flag coordination, and environment promotion workflows.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Blue-Green Deployment Orchestrator | Webhook | AWS ALB, Kubernetes API, Datadog, Slack | Orchestrates blue-green deployment with traffic shifting, health validation, and automatic rollback on errors | High |
| 2 | Canary Release Manager | Webhook | Kubernetes API, Datadog, Slack | Manages progressive canary rollout (1%, 5%, 25%, 50%, 100%) with automated metric validation at each stage | High |
| 3 | Feature Flag Deployment Coordinator | GitHub Webhook | GitHub, LaunchDarkly, Slack | Coordinates deployment with feature flag activation, enables flags post-deploy, disables on rollback | High |
| 4 | Environment Promotion Pipeline | Slack Interactive | Slack, Kubernetes API, Datadog | Promotes deployments from dev to staging to production with approval gates and health checks at each stage | High |
| 5 | Deployment Freeze Enforcer | Cron (check on deploy) | GitHub, Kubernetes API, Slack | Enforces deployment freeze windows during holidays and critical periods, blocks deploys and notifies deployer | Medium |
| 6 | Release Version Bumper | GitHub Webhook | GitHub, npm/PyPI, Slack | On merge to main, determines version bump type from commit messages, updates version files, creates release tag | Medium |
| 7 | Deployment Notification Hub | Webhook | Kubernetes API, Slack, Datadog | Sends rich deployment notifications to all stakeholders with version diff, changelog, and monitoring dashboard links | Medium |
| 8 | Rollback Automation | Webhook | Kubernetes API, Datadog, Slack | Provides one-click rollback capability, reverts to previous deployment, validates health, notifies team | High |
| 9 | Deployment Window Scheduler | Slack Interactive | Slack, Google Calendar, Jira | Manages deployment scheduling to avoid conflicts, reserves deployment windows, notifies affected teams | Medium |
| 10 | Database Migration Deployment Coordinator | Webhook | Kubernetes API, PostgreSQL, Slack | Coordinates database migration execution with application deployment, ensures migration runs before new code deploys | High |
| 11 | Multi-Service Deployment Orchestrator | Webhook | Kubernetes API, Slack | Orchestrates ordered deployment of multiple interdependent services with dependency-aware sequencing | High |
| 12 | Serverless Function Deployer | GitHub Webhook | GitHub, AWS Lambda, Slack | Deploys Lambda functions on merge, manages versioning and aliases, runs smoke tests post-deploy | Medium |
| 13 | CDN Deployment Sync | Webhook | Vercel, Netlify, Cloudflare, Slack | Syncs static asset deployments across CDN providers, invalidates caches, verifies asset availability | Medium |
| 14 | Deployment Health Checker | Webhook | HTTP Request, Datadog, Slack | Runs comprehensive health checks after every deployment (endpoint tests, metric validation, error rate check) | Medium |
| 15 | Deployment Changelog Publisher | GitHub Webhook | GitHub, Slack, Confluence | Generates and publishes deployment changelog with PR links, JIRA ticket references, and author attribution | Medium |
| 16 | Progressive Delivery Controller | Webhook | Argo Rollouts, Datadog, Slack | Controls Argo Rollouts progressive delivery steps, auto-promotes or aborts based on analysis results | High |
| 17 | Hotfix Fast-Track Deployer | GitHub Webhook | GitHub, Jenkins, Kubernetes API, Slack | Fast-tracks hotfix PRs through abbreviated CI pipeline directly to production with post-deploy verification | High |
| 18 | Dark Launch Manager | Webhook | LaunchDarkly, Datadog, Slack | Manages dark launches where code is deployed but not activated, monitors shadow traffic metrics | Medium |
| 19 | Deployment Dependency Checker | GitHub Webhook | GitHub, Kubernetes API, Slack | Before deploying a service, verifies all upstream dependencies are at compatible versions, blocks if incompatible | High |
| 20 | Release Train Coordinator | Cron (weekly) | GitHub, Jira, Slack | Manages weekly release trains, collects merged features, creates release branch, coordinates testing sign-off | High |
| 21 | A/B Test Deployment Manager | Webhook | Kubernetes API, LaunchDarkly, Datadog, Slack | Deploys A/B test variants, configures traffic splitting, monitors experiment metrics, reports significance | High |
| 22 | Vercel Preview Deployment Notifier | Vercel Webhook | Vercel, Slack, GitHub | Notifies team of Vercel preview deployments, posts preview URL to PR and Slack, runs Lighthouse checks | Medium |
| 23 | Configuration Deployment Pipeline | GitHub Webhook | GitHub, Kubernetes API, Slack | Manages config-only deployments (ConfigMaps, environment variables) separate from code deployments | Medium |
| 24 | Deployment Metrics Dashboard Updater | Webhook | Datadog, Google Sheets | Updates deployment metrics dashboard with deployment frequency, lead time, change failure rate, and MTTR | Medium |
| 25 | Infrastructure-as-Code Deployer | GitHub Webhook | GitHub, Terraform Cloud, Slack | Triggers Terraform applies on merge to infrastructure repo, monitors apply progress, reports results | High |
| 26 | Mobile App Release Manager | GitHub Webhook (tag) | GitHub, App Store Connect, Google Play, Slack | Automates mobile app submission to app stores on release tag, tracks review status, notifies on approval | High |
| 27 | Edge Function Deployer | GitHub Webhook | GitHub, Cloudflare Workers, Slack | Deploys Cloudflare Workers on merge, runs edge-location tests, monitors error rates post-deployment | Medium |
| 28 | Service Deprecation Manager | Cron (daily) | GitHub, Slack, Datadog | Tracks deprecated service traffic, sends migration reminders to consuming teams, plans decommissioning timeline | Medium |
| 29 | Deployment Quota Manager | Webhook | Kubernetes API, Slack | Enforces deployment quotas (max deploys per hour, per team), prevents deployment storms during busy periods | Medium |
| 30 | Multi-Region Deployment Sequencer | Webhook | Kubernetes API, AWS, Datadog, Slack | Orchestrates multi-region deployments in sequence with health validation between regions, supports pause and rollback | High |

---

## Developer Experience

Automate developer onboarding, tooling, documentation, and productivity workflows to reduce friction.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | New Developer Environment Setup | Webhook | GitHub, Slack, Okta, Jira | Automates new developer onboarding: creates accounts, grants repo access, assigns starter Jira tickets, sends welcome guide | High |
| 2 | PR Review Reminder Bot | Cron (twice daily) | GitHub, Slack | Sends friendly reminders for PRs awaiting review longer than 24 hours, tracks review turnaround times | Low |
| 3 | Documentation Freshness Checker | Cron (weekly) | GitHub, Confluence, Slack | Identifies documentation pages not updated in 6 months, notifies owning teams to review and update | Low |
| 4 | Development Environment Health Checker | Cron (every 30 min) | HTTP Request, Slack | Monitors shared dev and staging environment health, alerts developers when environments are down or degraded | Medium |
| 5 | API Documentation Auto-Generator | GitHub Webhook | GitHub, Swagger, Confluence | On API route changes, regenerates OpenAPI documentation, publishes updated docs to Confluence | Medium |
| 6 | Code Ownership Reporter | Cron (monthly) | GitHub, Google Sheets, Slack | Generates code ownership report showing file coverage by CODEOWNERS, identifies unowned code areas | Medium |
| 7 | Development Metrics Dashboard | Cron (weekly) | GitHub, Jira, Google Sheets, Slack | Compiles developer productivity metrics (PR cycle time, review time, deploy frequency) into weekly report | Medium |
| 8 | Stale Branch Cleaner | Cron (weekly) | GitHub, Slack | Identifies branches with no activity for 30+ days, notifies branch owners, auto-deletes after confirmation period | Low |
| 9 | Dependency Update Digest | Cron (weekly) | GitHub, Dependabot, Slack | Creates weekly digest of pending dependency updates across all repos, prioritized by security severity | Low |
| 10 | Meeting-Free Focus Time Protector | Cron (daily) | Google Calendar, Slack | Identifies developers with no focus time blocks, suggests calendar rearrangement, protects designated focus hours | Low |
| 11 | Tech Debt Tracker | Cron (weekly) | GitHub, Jira, Slack | Scans codebase for TODO/FIXME/HACK comments, creates or updates Jira tickets, generates tech debt trend report | Medium |
| 12 | Development Tool Version Checker | Cron (weekly) | GitHub, Slack | Checks team development tool versions (Node, Python, Go, Docker) against recommended versions, sends update reminders | Low |
| 13 | Sprint Velocity Calculator | Cron (end of sprint) | Jira, Google Sheets, Slack | Calculates sprint velocity, burn-down trends, and completion rate, generates sprint summary for retrospective | Medium |
| 14 | Repository Template Enforcer | GitHub Webhook | GitHub, Slack | Validates new repositories against organization template standards (README, CI config, license, CODEOWNERS) | Medium |
| 15 | Developer Feedback Collector | Cron (bi-weekly) | Slack, Google Forms, Google Sheets | Sends developer experience surveys, collects feedback on tools and processes, generates improvement insights | Low |
| 16 | Local Development Config Syncer | Webhook | GitHub, Slack | Distributes updated local development configuration files (.env.example, docker-compose) to team via Slack | Low |
| 17 | Code Quality Trend Reporter | Cron (weekly) | SonarQube, GitHub, Slack | Tracks code quality metrics (coverage, duplication, complexity) over time, alerts on declining trends | Medium |
| 18 | Internal Package Release Notifier | GitHub Webhook (tag) | GitHub, npm, Slack | Notifies consuming teams when internal shared packages release new versions with changelog highlights | Low |
| 19 | Developer Onboarding Checklist Tracker | Webhook | Notion, Slack | Creates personalized onboarding checklist in Notion for new developers, sends daily progress reminders | Medium |
| 20 | Architecture Decision Record Manager | GitHub Webhook | GitHub, Confluence, Slack | On ADR file creation, publishes to Confluence, notifies architecture guild, adds to ADR index page | Medium |
| 21 | GitHub Copilot Usage Reporter | Cron (monthly) | GitHub, Google Sheets, Slack | Tracks GitHub Copilot adoption and usage metrics across the organization, generates ROI assessment report | Medium |
| 22 | Cross-Team Dependency Mapper | Cron (monthly) | GitHub, Google Sheets, Slack | Analyzes import statements and API calls to map inter-team dependencies, visualizes dependency graph | High |
| 23 | Error Budget Policy Enforcer | Cron (daily) | Datadog, Jira, Slack | When error budget is exhausted, auto-creates deployment freeze, shifts team focus to reliability work items | Medium |
| 24 | IDE Configuration Distributor | GitHub Webhook | GitHub, Slack | Distributes standardized IDE configurations (VS Code settings, ESLint configs, Prettier rules) on repo updates | Low |
| 25 | Pull Request Template Updater | Cron (quarterly) | GitHub, Slack | Reviews PR template effectiveness based on review feedback, suggests template improvements to team leads | Low |

---

## Compliance & Audit

Automate compliance monitoring, audit evidence collection, and regulatory requirement enforcement.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | SOC 2 Evidence Collector | Cron (daily) | AWS Config, GitHub, Google Drive | Automatically collects and organizes SOC 2 compliance evidence (access logs, change records, security configs) | High |
| 2 | GDPR Data Subject Request Handler | Webhook | Email, PostgreSQL, Slack | Processes GDPR data subject access and deletion requests, queries databases, generates data export or confirms deletion | High |
| 3 | Access Log Aggregator | Cron (daily) | AWS CloudTrail, GCP Audit Logs, Elasticsearch | Aggregates access logs from all cloud providers into centralized audit-ready Elasticsearch index | Medium |
| 4 | Policy Compliance Scanner | Cron (daily) | AWS Config, Open Policy Agent, Slack | Evaluates infrastructure against compliance policies (CIS, NIST), generates non-compliance report with remediation steps | High |
| 5 | Change Management Record Creator | GitHub Webhook | GitHub, Jira, Slack | Auto-creates change management records in Jira for all production deployments with audit trail details | Medium |
| 6 | License Compliance Auditor | Cron (weekly) | GitHub, FOSSA, Slack | Scans all repositories for open-source license compliance, flags licenses incompatible with company policy | Medium |
| 7 | Data Retention Compliance Monitor | Cron (daily) | AWS S3, PostgreSQL, Slack | Monitors data storage against retention policies, identifies data exceeding retention period, triggers archival or deletion | High |
| 8 | Encryption Compliance Checker | Cron (weekly) | AWS, GCP, Slack | Verifies all data-at-rest and data-in-transit encryption requirements are met across cloud infrastructure | Medium |
| 9 | Audit Trail Integrity Verifier | Cron (daily) | AWS CloudTrail, Slack | Verifies audit trail logs have not been tampered with, validates log file digests, alerts on integrity failures | High |
| 10 | Vendor Security Assessment Tracker | Cron (monthly) | Google Sheets, Slack, Email | Tracks third-party vendor security assessment status, sends reminders for expiring assessments, maintains vendor register | Medium |
| 11 | PCI DSS Scope Monitor | Cron (daily) | AWS, Datadog, Slack | Monitors PCI DSS cardholder data environment scope, alerts when resources enter or leave scope boundaries | High |
| 12 | Compliance Training Tracker | Cron (weekly) | LMS API, Slack | Tracks employee compliance training completion, sends reminders for overdue training, reports completion rates | Low |
| 13 | Security Incident Reporting for Compliance | Webhook | PagerDuty, Jira, Google Drive | Generates compliance-formatted security incident reports, maintains incident register for audit review | Medium |
| 14 | Data Processing Agreement Monitor | Cron (monthly) | Google Sheets, Slack, Email | Tracks DPA expiration dates with third-party processors, initiates renewal workflow 60 days before expiry | Low |
| 15 | Infrastructure Change Approval Workflow | Webhook | Jira, Slack, Terraform Cloud | Enforces change approval board process for production infrastructure changes, maintains approval audit trail | High |
| 16 | Regulatory Update Monitor | Cron (weekly) | RSS/Web Scraping, Slack | Monitors regulatory bodies for new compliance requirements, summarizes changes relevant to the organization | Medium |
| 17 | Business Continuity Plan Tester | Cron (quarterly) | AWS, Slack, Google Docs | Orchestrates quarterly BCP tests, validates recovery procedures, generates compliance test documentation | High |
| 18 | Privacy Impact Assessment Trigger | GitHub Webhook | GitHub, Jira, Slack | Detects code changes touching PII-handling services, triggers privacy impact assessment workflow in Jira | Medium |
| 19 | Compliance Dashboard Generator | Cron (weekly) | AWS Config, Google Sheets, Slack | Generates executive compliance dashboard showing control status, risk metrics, and remediation progress | High |
| 20 | Evidence Request Responder | Webhook | Email, AWS, Google Drive, Slack | Processes auditor evidence requests, automatically gathers requested evidence from systems, packages for delivery | High |

---

## Network & DNS

Automate DNS management, network configuration, CDN operations, and network security workflows.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | DNS Record Change Notifier | Cloudflare Webhook | Cloudflare, Slack | Monitors DNS record changes, notifies team with before/after comparison, logs changes for audit trail | Low |
| 2 | DNS Propagation Monitor | Webhook | DNS APIs, Slack | After DNS changes, monitors propagation across global resolvers, confirms completion or alerts on failures | Medium |
| 3 | Cloudflare WAF Event Analyzer | Cron (hourly) | Cloudflare, Slack | Analyzes Cloudflare WAF events, identifies attack patterns, recommends rule adjustments to reduce false positives | Medium |
| 4 | CDN Cache Hit Ratio Optimizer | Cron (daily) | Cloudflare, AWS CloudFront, Slack | Analyzes cache hit ratios by content type and path, recommends caching rule improvements for better performance | Medium |
| 5 | Network Connectivity Tester | Cron (every 5 min) | HTTP Request, Slack | Tests connectivity between critical service pairs, alerts on connectivity failures or latency increases | Medium |
| 6 | DNS Health Monitor | Cron (every 5 min) | DNS APIs, Slack, PagerDuty | Monitors DNS resolution for critical domains, alerts on resolution failures or unexpected record changes | Medium |
| 7 | VPN Tunnel Status Monitor | Cron (every 5 min) | AWS VPN, Slack | Monitors site-to-site VPN tunnel status across all connections, alerts when tunnels go down, tracks uptime | Medium |
| 8 | Subdomain Takeover Prevention | Cron (daily) | DNS APIs, AWS, Cloudflare, Slack | Scans for dangling DNS records pointing to deprovisioned resources that could be hijacked | Medium |
| 9 | Network Bandwidth Utilization Tracker | Cron (every 15 min) | AWS VPC Flow Logs, Datadog, Slack | Monitors network bandwidth utilization per VPC, alerts when approaching provisioned bandwidth limits | Medium |
| 10 | Cloudflare Page Rules Manager | GitHub Webhook | GitHub, Cloudflare, Slack | Manages Cloudflare page rules via git-committed configuration, applies changes on merge, validates after apply | Medium |
| 11 | DNS Failover Controller | Cron (every 1 min) | HTTP Request, AWS Route 53, Cloudflare, Slack | Active health checking with automatic DNS failover to backup endpoints when primary becomes unhealthy | High |
| 12 | Network Security Group Diff Reporter | Cron (daily) | AWS, GCP, Slack | Generates daily diff report of all network security group changes, highlights rule additions and removals | Medium |
| 13 | Content Delivery Latency Monitor | Cron (every 10 min) | Cloudflare, AWS CloudFront, Datadog | Monitors CDN edge latency from multiple regions, detects CDN-level performance degradation | Medium |
| 14 | Internal DNS Registry Manager | Webhook | AWS Route 53, Kubernetes API, Slack | Syncs Kubernetes service endpoints to internal DNS, maintains service discovery registry | High |
| 15 | Rate Limiting Policy Enforcer | Cron (hourly) | Cloudflare, AWS API Gateway, Slack | Monitors rate limiting triggers across APIs, identifies clients exceeding limits, adjusts thresholds as needed | Medium |
| 16 | Network Peering Cost Optimizer | Cron (monthly) | AWS, GCP, Google Sheets, Slack | Analyzes cross-region and cross-cloud network transfer costs, recommends peering or transit gateway optimizations | High |
| 17 | Load Balancer Certificate Monitor | Cron (daily) | AWS ALB/NLB, Slack | Monitors SSL/TLS certificates on all load balancers, alerts when certificates are approaching expiration | Low |
| 18 | Cloudflare Bot Management Reporter | Cron (daily) | Cloudflare, Slack | Generates daily report of bot traffic patterns, blocked threats, and false positive rates from Cloudflare bot management | Medium |
| 19 | Private Link Endpoint Monitor | Cron (every 15 min) | AWS PrivateLink, Slack | Monitors AWS PrivateLink endpoint status and connectivity, alerts on endpoint failures or rejected connections | Medium |
| 20 | Network Topology Documenter | Cron (weekly) | AWS VPC, GCP VPC, Confluence | Auto-generates network topology documentation from cloud VPC configurations, publishes updated diagrams to Confluence | High |
| 21 | BGP Route Monitor | Cron (every 5 min) | BGP APIs, Slack, PagerDuty | Monitors BGP route announcements for company IP prefixes, alerts on route hijacking or origin changes | High |

---

## Summary

| Category | Workflow Count |
|---|---|
| CI/CD Pipeline | 47 |
| Monitoring & Alerting | 42 |
| Incident Management | 35 |
| Infrastructure Management | 35 |
| Security Operations | 30 |
| Cloud Cost Management | 21 |
| Container & Kubernetes | 26 |
| Database Operations | 25 |
| Deployment & Release | 30 |
| Developer Experience | 25 |
| Compliance & Audit | 20 |
| Network & DNS | 21 |
| **Total** | **357** |

---

## Getting Started

1. Browse the category that matches your use case
2. Import the workflow JSON into your n8n instance
3. Configure the required credentials for each integration
4. Customize trigger conditions and thresholds for your environment
5. Test in a staging environment before enabling in production

## Contributing

Have a DevOps workflow to share? Please submit a pull request with your workflow JSON and a brief description following the table format above.

## License

This collection is open source and available under the MIT License.
