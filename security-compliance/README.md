# Security & Compliance Automation Workflows

A comprehensive collection of **200+ n8n workflow automations** for security operations, compliance management, vulnerability remediation, and incident response. These workflows integrate with industry-leading security tools to automate threat detection, access governance, secret rotation, and audit reporting across your entire infrastructure.

> **Note:** Workflows range from beginner-friendly single-integration setups to advanced multi-tool orchestrations. Complexity is rated as: **Low** (1-3 nodes), **Medium** (4-8 nodes), **High** (9-15 nodes), **Advanced** (16+ nodes).

---

## Table of Contents

1. [Vulnerability Management](#vulnerability-management)
2. [Incident Response](#incident-response)
3. [Access Management](#access-management)
4. [Compliance Automation](#compliance-automation)
5. [Secret Management](#secret-management)
6. [Network Security](#network-security)
7. [Cloud Security](#cloud-security)
8. [Application Security](#application-security)
9. [Security Monitoring](#security-monitoring)
10. [Audit & Reporting](#audit--reporting)

---

## Vulnerability Management

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Snyk Vulnerability Digest | Cron (daily) | Snyk, Slack, Jira | Fetches new critical and high vulnerabilities from Snyk projects and posts a daily digest to Slack with auto-created Jira tickets for critical findings | Medium |
| 2 | Trivy Container Scan on Push | Webhook (Docker Hub) | Trivy, Docker Hub, Slack, PagerDuty | Triggers a Trivy scan when a new container image is pushed to Docker Hub and alerts via PagerDuty if critical CVEs are found | High |
| 3 | SonarQube Security Hotspot Tracker | Cron (hourly) | SonarQube, Jira, Slack | Monitors SonarQube for new security hotspots, creates Jira issues with remediation guidance, and notifies the security channel | Medium |
| 4 | AWS Inspector Finding Aggregator | Cron (every 6 hours) | AWS Security Hub, Slack, Google Sheets | Collects AWS Inspector findings, deduplicates them, logs to Google Sheets, and sends a summary to the security ops Slack channel | Medium |
| 5 | Dependency Vulnerability Auto-PR | Webhook (GitHub) | Snyk, GitHub, Slack | When Snyk detects a fixable vulnerability, automatically opens a GitHub pull request with the dependency upgrade and notifies the team | High |
| 6 | CVE Database Cross-Reference | Cron (daily) | NVD API, Snyk, Slack | Queries the National Vulnerability Database for new CVEs matching your tech stack and cross-references with Snyk scan results | High |
| 7 | Vulnerability SLA Compliance Check | Cron (daily) | Jira, Snyk, Slack, PagerDuty | Checks open vulnerability tickets against SLA deadlines and escalates overdue items via PagerDuty with manager notification | High |
| 8 | Container Image Allow-List Enforcer | Webhook (Kubernetes) | Trivy, Docker Hub, Slack | Validates newly deployed container images against an approved base image list and flags unapproved or vulnerable images | High |
| 9 | Third-Party Library Risk Scorer | Cron (weekly) | Snyk, GitHub, Google Sheets | Evaluates third-party libraries across all repositories for known vulnerabilities, maintenance status, and license risk, then generates a risk score spreadsheet | Advanced |
| 10 | Infrastructure Vulnerability Heatmap | Cron (weekly) | AWS Security Hub, Trivy, Google Sheets, Slack | Aggregates vulnerability data across cloud and container infrastructure to produce a heatmap summary showing risk distribution by service | Advanced |
| 11 | Snyk License Compliance Check | Cron (daily) | Snyk, Jira, Slack | Scans Snyk projects for dependencies with non-compliant licenses and creates Jira issues for legal review | Medium |
| 12 | Zero-Day Alert Rapid Response | Webhook (custom) | NVD API, Snyk, Slack, PagerDuty, Jira | Receives zero-day alert webhooks, immediately scans all repositories for affected components, and triggers incident response if exposure is confirmed | Advanced |
| 13 | Vulnerability Retest Scheduler | Cron (daily) | Jira, Snyk, Trivy, Slack | Identifies vulnerability tickets marked as remediated, triggers a rescan with Snyk or Trivy, and auto-closes tickets if the fix is verified | High |
| 14 | SBOM Generator and Analyzer | Cron (weekly) | GitHub, Snyk, Google Sheets | Generates a Software Bill of Materials for each repository, analyzes component risk, and produces a weekly SBOM report | High |
| 15 | Outdated Package Notifier | Cron (weekly) | npm, PyPI, GitHub, Slack | Checks all project dependencies against latest published versions and notifies developers of severely outdated packages | Medium |
| 16 | Security Advisory RSS Monitor | Cron (every 4 hours) | RSS Feed, Slack, Jira | Monitors vendor security advisory RSS feeds and creates Jira tickets when advisories match your deployed software stack | Medium |
| 17 | Trivy Filesystem Scan Scheduler | Cron (daily) | Trivy, Slack, Google Sheets | Runs Trivy filesystem scans on production server directories and logs results with trend tracking in Google Sheets | Medium |
| 18 | Vulnerability Trend Dashboard Updater | Cron (daily) | Snyk, AWS Security Hub, Google Sheets | Aggregates daily vulnerability counts by severity across all sources and updates a trend dashboard spreadsheet | Medium |
| 19 | Critical CVE Patch Verification | Webhook (Jira) | Jira, Snyk, Trivy, Slack | When a critical vulnerability Jira ticket is moved to Done, automatically runs a verification scan to confirm the patch was applied | High |
| 20 | Open Source Vulnerability Monitor | Cron (every 12 hours) | GitHub Advisory Database, Slack, Jira | Polls the GitHub Advisory Database for new vulnerabilities in open source dependencies used across your projects | Medium |
| 21 | Vulnerability Prioritization Engine | Cron (daily) | Snyk, AWS Security Hub, Jira | Combines CVSS scores, asset criticality, and exploitability data to auto-prioritize vulnerability remediation in Jira | Advanced |
| 22 | Pre-Merge Security Gate | Webhook (GitHub) | Snyk, SonarQube, GitHub, Slack | Runs Snyk and SonarQube checks on pull requests and blocks merge if critical security issues are detected | High |
| 23 | Host Vulnerability Correlation | Cron (daily) | AWS Security Hub, CrowdStrike, Google Sheets | Correlates host-level vulnerability findings from AWS with CrowdStrike endpoint data to identify actively exploitable targets | Advanced |
| 24 | Vulnerability Burndown Report | Cron (weekly) | Jira, Snyk, Slack, Google Sheets | Generates a weekly burndown chart showing vulnerability remediation progress against targets and shares it with leadership | High |
| 25 | Container Registry Vulnerability Audit | Cron (weekly) | Trivy, Docker Hub, Slack, Google Sheets | Scans all images in the Docker registry for vulnerabilities and produces an audit report with aging analysis | High |
| 26 | EPSS Score Enrichment | Cron (daily) | FIRST EPSS API, Snyk, Jira | Enriches open vulnerability tickets with Exploit Prediction Scoring System data to improve remediation prioritization | Medium |
| 27 | Vulnerability Exception Expiry Tracker | Cron (daily) | Jira, Slack | Monitors vulnerability exception records and alerts security leads when risk acceptance deadlines are approaching or expired | Low |

---

## Incident Response

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 28 | PagerDuty Incident Auto-Enrichment | Webhook (PagerDuty) | PagerDuty, AWS Security Hub, CrowdStrike, Slack | When a PagerDuty incident fires, automatically enriches it with related security findings from AWS and CrowdStrike, then posts a summary to the IR channel | High |
| 29 | Phishing Report Processor | Webhook (Email) | Email, CrowdStrike, Slack, Jira | Processes user-reported phishing emails, extracts IOCs, checks them against CrowdStrike threat intel, and creates an IR ticket | High |
| 30 | Malware Detection Response Chain | Webhook (CrowdStrike) | CrowdStrike, Slack, PagerDuty, Jira | When CrowdStrike detects malware, isolates the endpoint, alerts the IR team via PagerDuty, and creates a detailed Jira incident ticket | Advanced |
| 31 | Incident Severity Auto-Classifier | Webhook (custom) | Slack, PagerDuty, Jira, AWS Security Hub | Receives raw security alerts, applies classification rules based on asset criticality and threat type, and routes to appropriate response teams | High |
| 32 | Automated IOC Blocklist Update | Webhook (custom) | Cloudflare, CrowdStrike, Slack | Receives indicators of compromise and automatically updates Cloudflare firewall rules and CrowdStrike custom IOC lists | High |
| 33 | Incident Timeline Builder | Webhook (Jira) | Jira, Slack, Google Sheets | When an incident ticket is updated, automatically maintains a chronological timeline in Google Sheets with all status changes and actions taken | Medium |
| 34 | Runbook Execution Trigger | Webhook (PagerDuty) | PagerDuty, Slack, AWS Lambda | Maps PagerDuty incidents to predefined runbooks and executes automated remediation steps with manual approval gates for destructive actions | Advanced |
| 35 | Post-Incident Review Scheduler | Webhook (Jira) | Jira, Google Calendar, Slack | When an incident is resolved, automatically schedules a post-mortem meeting, creates a review document template, and invites relevant stakeholders | Medium |
| 36 | Threat Intelligence Feed Processor | Cron (every 2 hours) | MISP, CrowdStrike, Cloudflare, Slack | Ingests threat intelligence feeds, normalizes IOCs, distributes them to security tools, and alerts on matches with internal infrastructure | Advanced |
| 37 | Compromised Credential Response | Webhook (custom) | Have I Been Pwned API, Okta, Slack, PagerDuty | When credential exposure is detected, forces password resets in Okta, revokes active sessions, and notifies the affected user and security team | High |
| 38 | DDoS Attack Auto-Mitigation | Webhook (Cloudflare) | Cloudflare, PagerDuty, Slack | Detects DDoS attack patterns from Cloudflare alerts, automatically enables Under Attack mode, adjusts WAF rules, and notifies the incident commander | High |
| 39 | Lateral Movement Detection Alert | Webhook (CrowdStrike) | CrowdStrike, Okta, Slack, PagerDuty | Correlates suspicious authentication patterns from CrowdStrike with Okta login data to detect potential lateral movement and triggers containment | Advanced |
| 40 | Security Incident Communication Hub | Webhook (Jira) | Jira, Slack, Email, PagerDuty | Manages multi-channel incident communications, sending appropriate detail levels to technical teams, leadership, and affected customers | High |
| 41 | Ransomware Response Automator | Webhook (CrowdStrike) | CrowdStrike, Slack, PagerDuty, AWS | Detects ransomware indicators, immediately isolates affected endpoints, triggers backup verification, and initiates the ransomware response playbook | Advanced |
| 42 | Forensic Evidence Collector | Webhook (Jira) | Jira, AWS S3, CrowdStrike, Slack | When a forensic investigation is initiated, automatically collects and preserves relevant logs, memory dumps, and disk images to S3 | Advanced |
| 43 | Incident Cost Tracker | Webhook (Jira) | Jira, Google Sheets, Slack | Tracks time spent, resources consumed, and external costs for each security incident and maintains a running cost analysis | Medium |
| 44 | Alert Fatigue Reducer | Cron (every 15 minutes) | PagerDuty, Slack, CrowdStrike | Correlates and deduplicates security alerts within a time window, suppresses known false positives, and surfaces only actionable incidents | High |
| 45 | Insider Threat Behavior Analyzer | Cron (daily) | Okta, AWS CloudTrail, Slack | Analyzes user behavior patterns including off-hours access, unusual data downloads, and privilege escalation attempts to flag potential insider threats | Advanced |
| 46 | Incident Handoff Automator | Cron (every 8 hours) | PagerDuty, Slack, Jira | Manages incident ownership handoffs between shifts by summarizing current status, open actions, and next steps for the incoming team | Medium |
| 47 | War Room Channel Creator | Webhook (PagerDuty) | PagerDuty, Slack, Jira | Automatically creates a dedicated Slack war room channel for critical incidents, invites relevant responders, and pins the incident summary | Medium |
| 48 | Customer Breach Notification Drafter | Webhook (Jira) | Jira, Google Docs, Slack, Email | When a data breach is confirmed, generates a draft customer notification using templates, routes it for legal review, and prepares the distribution list | High |
| 49 | Incident Playbook Selector | Webhook (PagerDuty) | PagerDuty, Slack, Google Docs | Analyzes incident characteristics and automatically selects the most relevant response playbook, posting it to the incident channel | Medium |
| 50 | Evidence Chain of Custody Logger | Webhook (custom) | AWS S3, Google Sheets, Slack | Maintains an immutable chain of custody log for all digital evidence collected during investigations with timestamps and handler information | Medium |
| 51 | Mean Time to Respond Tracker | Webhook (PagerDuty) | PagerDuty, Google Sheets, Slack | Records timestamps at each incident lifecycle stage to calculate and trend MTTR metrics, alerting when SLAs are at risk | Medium |
| 52 | Automated Threat Hunt Trigger | Cron (daily) | CrowdStrike, MISP, Slack | Generates threat hunting hypotheses based on latest threat intelligence and CrowdStrike telemetry, assigning hunts to analysts | High |

---

## Access Management

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 53 | Okta User Provisioning on Hire | Webhook (HR System) | Okta, Slack, Jira | Automatically creates Okta accounts for new hires with role-based group assignments and sends welcome notifications | Medium |
| 54 | Access Review Campaign Launcher | Cron (quarterly) | Okta, Google Sheets, Slack, Email | Initiates quarterly access reviews by generating user-entitlement reports and distributing review tasks to managers via email | High |
| 55 | Orphan Account Detector | Cron (weekly) | Okta, HR System, Slack, Jira | Compares active Okta accounts against the HR system to identify orphaned accounts from departed employees and creates deprovisioning tickets | Medium |
| 56 | Privilege Escalation Alert | Webhook (Okta) | Okta, Slack, PagerDuty | Alerts security when a user is added to a privileged group in Okta, requiring manager approval confirmation within a time window | Medium |
| 57 | MFA Enforcement Monitor | Cron (daily) | Okta, Slack, Email | Identifies users who have not enrolled in MFA and sends progressive reminder notifications, escalating to management after deadlines | Medium |
| 58 | Service Account Rotation Scheduler | Cron (monthly) | Okta, HashiCorp Vault, Slack | Tracks service account credential ages and triggers automated rotation via Vault, notifying application owners of upcoming changes | High |
| 59 | JIT Access Provisioner | Webhook (Slack) | Slack, Okta, AWS IAM, Jira | Provides just-in-time privileged access via Slack requests, auto-granting time-limited permissions with full audit logging | High |
| 60 | Auth0 Anomaly Detector | Webhook (Auth0) | Auth0, Slack, PagerDuty | Monitors Auth0 anomaly detection events including brute force attempts and breached passwords, triggering appropriate response actions | Medium |
| 61 | Offboarding Access Revocation | Webhook (HR System) | Okta, AWS IAM, GitHub, Slack, 1Password | Immediately revokes all access across Okta, AWS, GitHub, and shared credential vaults when an employee termination is processed | Advanced |
| 62 | Dormant Account Deactivator | Cron (weekly) | Okta, Slack, Email | Identifies accounts with no login activity for 90+ days, sends warning emails, and auto-deactivates after a grace period | Medium |
| 63 | Cross-Platform Permission Auditor | Cron (monthly) | Okta, AWS IAM, GitHub, Google Sheets | Compiles a comprehensive permission matrix across all platforms for each user and flags excessive or inconsistent entitlements | Advanced |
| 64 | Break-Glass Access Logger | Webhook (custom) | Okta, AWS IAM, Slack, PagerDuty, Google Sheets | Logs all emergency break-glass access usage with full context, notifies security leadership, and schedules a review | Medium |
| 65 | Role-Based Access Drift Detector | Cron (weekly) | Okta, Google Sheets, Slack | Compares current user permissions against defined role templates and flags any drift or unauthorized permission additions | High |
| 66 | SSO Configuration Monitor | Cron (daily) | Okta, Slack | Monitors SSO application configurations for unexpected changes and alerts security if federation settings are modified | Low |
| 67 | Guest Account Expiry Manager | Cron (daily) | Okta, Slack, Email | Tracks guest and contractor account expiration dates, sends renewal reminders, and auto-disables expired accounts | Medium |
| 68 | Impossible Travel Detection | Webhook (Okta) | Okta, Slack, PagerDuty | Detects authentication events from geographically impossible locations within short timeframes and triggers account lockdown | High |
| 69 | Admin Console Access Alerter | Webhook (Okta) | Okta, Slack, PagerDuty | Sends real-time alerts whenever any user accesses an administrative console for any integrated application | Low |
| 70 | Conditional Access Policy Enforcer | Cron (hourly) | Okta, Auth0, Slack | Validates that conditional access policies are correctly applied and alerts if any policy is disabled or weakened | Medium |
| 71 | Shared Account Usage Tracker | Cron (daily) | Okta, 1Password, Slack, Google Sheets | Monitors usage of shared service accounts across teams, logging all access events and flagging anomalous usage patterns | Medium |
| 72 | API Key Lifecycle Manager | Cron (weekly) | Okta, AWS IAM, Slack, Jira | Tracks API key creation dates, enforces rotation policies, and auto-creates Jira tickets for keys approaching expiration | Medium |

---

## Compliance Automation

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 73 | SOC 2 Evidence Collector | Cron (daily) | AWS Security Hub, Okta, GitHub, Google Drive | Automatically gathers SOC 2 compliance evidence from multiple sources and organizes it in Google Drive by control objective | Advanced |
| 74 | GDPR Data Subject Request Handler | Webhook (Email) | Email, Jira, Slack, Database | Processes incoming GDPR data subject access requests, creates tracking tickets, and initiates the data discovery workflow | High |
| 75 | PCI-DSS Scan Scheduler | Cron (quarterly) | Trivy, AWS Security Hub, Slack, Google Sheets | Schedules and manages quarterly PCI-DSS vulnerability scans, tracks completion, and generates compliance reports | High |
| 76 | Policy Document Version Tracker | Webhook (Google Drive) | Google Drive, Slack, Email | Monitors security policy documents for updates, notifies stakeholders, and maintains a version history log | Medium |
| 77 | Compliance Training Tracker | Cron (monthly) | HR System, Slack, Email, Google Sheets | Tracks security awareness training completion rates, sends reminders to non-compliant employees, and reports to management | Medium |
| 78 | Data Classification Scanner | Cron (weekly) | AWS S3, Google Drive, Slack, Jira | Scans cloud storage for unclassified data, applies classification rules, and creates tickets for data that requires manual review | High |
| 79 | Regulatory Change Monitor | Cron (daily) | RSS Feed, Slack, Jira | Monitors regulatory bodies for new security and privacy requirements, assesses impact, and creates compliance gap tickets | Medium |
| 80 | Encryption Compliance Checker | Cron (weekly) | AWS Security Hub, Google Sheets, Slack | Verifies that all data stores use required encryption standards, flags non-compliant resources, and tracks remediation | Medium |
| 81 | Privacy Impact Assessment Trigger | Webhook (Jira) | Jira, Google Forms, Slack, Email | Automatically initiates a privacy impact assessment when new projects involving personal data are registered in Jira | Medium |
| 82 | Control Effectiveness Scorer | Cron (monthly) | AWS Security Hub, Okta, Google Sheets, Slack | Evaluates the effectiveness of security controls by analyzing alert volumes, incident rates, and compliance metrics | Advanced |
| 83 | Vendor Security Assessment Initiator | Webhook (Jira) | Jira, Google Forms, Email, Slack | Triggers automated vendor security questionnaires when new third-party integrations are requested and tracks completion status | Medium |
| 84 | Data Retention Policy Enforcer | Cron (weekly) | AWS S3, Database, Slack, Google Sheets | Identifies data that has exceeded retention periods, logs it for review, and auto-archives or deletes per policy after approval | High |
| 85 | HIPAA Compliance Audit Trail | Cron (daily) | AWS CloudTrail, Okta, Google Sheets | Maintains a continuous HIPAA audit trail by aggregating access logs for systems containing protected health information | High |
| 86 | ISO 27001 Gap Analysis Updater | Cron (monthly) | Google Sheets, Jira, Slack | Reviews current security posture against ISO 27001 controls, updates the gap analysis matrix, and creates remediation tasks | High |
| 87 | Cookie Consent Compliance Monitor | Cron (daily) | Custom API, Slack, Jira | Scans web properties for cookie consent compliance, verifies consent banners are functional, and flags violations | Medium |
| 88 | Cross-Border Data Transfer Logger | Cron (daily) | AWS CloudWatch, Google Sheets, Slack | Monitors and logs cross-border data transfers to ensure compliance with data residency requirements and international regulations | Medium |
| 89 | Security Policy Acknowledgment Tracker | Cron (monthly) | Google Forms, Slack, Email, Google Sheets | Distributes updated security policies for employee acknowledgment, tracks completion, and escalates non-responses | Medium |
| 90 | Compliance Dashboard Aggregator | Cron (daily) | AWS Security Hub, Okta, Snyk, Google Sheets | Aggregates compliance metrics from all security tools into a unified dashboard showing overall compliance posture | High |
| 91 | Right to Deletion Workflow | Webhook (custom) | Database, AWS S3, Jira, Slack, Email | Processes data deletion requests across all systems, verifies completion, generates a deletion certificate, and notifies the requester | Advanced |
| 92 | Audit Finding Remediation Tracker | Webhook (Jira) | Jira, Slack, Google Sheets, Email | Tracks remediation of internal and external audit findings against deadlines with automated escalation for overdue items | Medium |
| 93 | Compliance Calendar Manager | Cron (weekly) | Google Calendar, Slack, Jira | Maintains a compliance calendar with upcoming deadlines for assessments, certifications, and regulatory filings with advance reminders | Medium |
| 94 | Third-Party Risk Score Updater | Cron (monthly) | Custom API, Google Sheets, Slack, Jira | Recalculates vendor risk scores based on latest security ratings, breach history, and questionnaire responses | High |
| 95 | Data Processing Agreement Tracker | Cron (monthly) | Google Drive, Email, Slack, Jira | Monitors DPA expiration dates with vendors, initiates renewal processes, and ensures all active vendors have current agreements | Medium |
| 96 | NIST CSF Assessment Automator | Cron (quarterly) | AWS Security Hub, Okta, Google Sheets | Performs automated assessment against NIST Cybersecurity Framework functions and generates a maturity scorecard | Advanced |
| 97 | Compliance Exception Manager | Webhook (Jira) | Jira, Slack, Google Sheets, Email | Manages the lifecycle of compliance exceptions including approval workflows, expiry tracking, and risk acceptance documentation | Medium |

---

## Secret Management

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 98 | Vault Secret Rotation Orchestrator | Cron (based on policy) | HashiCorp Vault, AWS IAM, Database, Slack | Orchestrates automated rotation of database credentials, API keys, and service account passwords stored in Vault | Advanced |
| 99 | GitHub Secret Scanning Alert Handler | Webhook (GitHub) | GitHub, HashiCorp Vault, Slack, PagerDuty | Responds to GitHub secret scanning alerts by immediately revoking exposed credentials, rotating them, and notifying the responsible team | High |
| 100 | 1Password Vault Usage Auditor | Cron (weekly) | 1Password, Google Sheets, Slack | Audits shared vault usage in 1Password, identifies stale credentials, and reports on sharing patterns that may indicate risk | Medium |
| 101 | Certificate Expiry Monitor | Cron (daily) | Cloudflare, AWS ACM, Slack, PagerDuty | Monitors TLS certificate expiration dates across all domains and alerts with progressive urgency as expiry approaches | Medium |
| 102 | Vault Access Policy Reviewer | Cron (monthly) | HashiCorp Vault, Google Sheets, Slack | Reviews Vault access policies for overly permissive configurations and generates a report with recommended policy tightening | Medium |
| 103 | Hardcoded Secret Detector | Webhook (GitHub) | GitHub, SonarQube, Slack, Jira | Scans code commits for hardcoded secrets using pattern matching, blocks the PR if secrets are found, and creates a remediation ticket | High |
| 104 | Secret Sprawl Reporter | Cron (weekly) | HashiCorp Vault, 1Password, AWS Secrets Manager, Google Sheets | Inventories all secrets across multiple stores, identifies duplicates and sprawl, and produces a consolidation recommendation report | High |
| 105 | Dynamic Database Credential Issuer | Webhook (Slack) | Slack, HashiCorp Vault, Database, Google Sheets | Issues time-limited database credentials via Slack request, logging all issuances with expiry tracking and automatic revocation | High |
| 106 | Leaked Credential Dark Web Monitor | Cron (daily) | Have I Been Pwned API, Okta, Slack, PagerDuty | Monitors dark web sources for leaked corporate credentials and initiates immediate password resets for compromised accounts | High |
| 107 | Vault Seal Status Monitor | Cron (every 5 minutes) | HashiCorp Vault, PagerDuty, Slack | Monitors Vault cluster seal status and immediately alerts the infrastructure team if any Vault instance becomes sealed | Low |
| 108 | SSH Key Rotation Enforcer | Cron (monthly) | GitHub, AWS EC2, Slack, Jira | Tracks SSH key ages across GitHub deploy keys and server access keys, enforcing rotation policies with automated ticket creation | Medium |
| 109 | Environment Variable Audit | Cron (weekly) | GitHub, AWS Lambda, Slack, Google Sheets | Audits environment variables across CI/CD pipelines and serverless functions to ensure no secrets are stored in plaintext | High |
| 110 | API Token Usage Anomaly Detector | Cron (hourly) | HashiCorp Vault, AWS CloudWatch, Slack | Analyzes API token usage patterns and alerts when tokens are used from unusual locations or at unusual volumes | High |
| 111 | Secrets Backup Verification | Cron (daily) | HashiCorp Vault, AWS S3, Slack | Verifies that Vault backup snapshots are current, intact, and restorable, alerting if backup age exceeds the threshold | Medium |
| 112 | Cross-Environment Secret Sync Checker | Cron (daily) | HashiCorp Vault, Slack | Validates that secrets required in multiple environments are properly synchronized and that no environment is running stale credentials | Medium |

---

## Network Security

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 113 | Cloudflare WAF Rule Updater | Webhook (custom) | Cloudflare, Slack, Google Sheets | Updates Cloudflare WAF rules based on observed attack patterns, logs all changes, and notifies the security team | Medium |
| 114 | DNS Record Change Monitor | Cron (hourly) | Cloudflare, Slack, PagerDuty | Monitors DNS records for unauthorized changes including subdomain takeover risks and alerts on any modifications | Medium |
| 115 | Firewall Rule Audit | Cron (weekly) | Cloudflare, AWS Security Groups, Google Sheets, Slack | Audits all firewall and security group rules for overly permissive configurations like open 0.0.0.0/0 rules | High |
| 116 | SSL/TLS Configuration Grader | Cron (weekly) | SSL Labs API, Cloudflare, Slack, Google Sheets | Grades TLS configurations for all domains, flags weak cipher suites, and tracks configuration improvements over time | Medium |
| 117 | DDoS Traffic Pattern Analyzer | Cron (every 15 minutes) | Cloudflare, Slack, PagerDuty | Analyzes traffic patterns from Cloudflare analytics to detect early signs of DDoS attacks before they trigger threshold alerts | High |
| 118 | IP Reputation Checker | Cron (hourly) | Cloudflare, AbuseIPDB, Slack | Cross-references incoming traffic IPs against reputation databases and auto-blocks IPs with poor reputation scores | Medium |
| 119 | Network Segmentation Validator | Cron (weekly) | AWS VPC, Cloudflare, Google Sheets, Slack | Validates network segmentation rules are correctly implemented and alerts if any cross-segment communication paths violate policy | High |
| 120 | Subdomain Discovery and Monitor | Cron (daily) | Cloudflare, DNS APIs, Slack, Google Sheets | Discovers all subdomains associated with the organization and monitors for unauthorized additions or dangling DNS records | Medium |
| 121 | Bot Traffic Analyzer | Cron (daily) | Cloudflare, Google Sheets, Slack | Analyzes bot traffic patterns, categorizes bots by intent, and recommends bot management rule adjustments | Medium |
| 122 | Rate Limit Policy Enforcer | Cron (hourly) | Cloudflare, Slack | Monitors API endpoint traffic against defined rate limits and dynamically adjusts Cloudflare rate limiting rules during anomalies | High |
| 123 | VPN Connection Auditor | Cron (daily) | VPN Logs, Okta, Google Sheets, Slack | Audits VPN connections against employee directory, flags connections from terminated users, and identifies unusual connection patterns | Medium |
| 124 | Geo-Blocking Policy Manager | Webhook (custom) | Cloudflare, Slack, Google Sheets | Manages geographic access restrictions based on threat intelligence and business requirements, with change logging | Medium |
| 125 | Open Port Scanner | Cron (weekly) | Shodan API, AWS Security Groups, Slack, Jira | Scans public-facing infrastructure for open ports, compares against approved baselines, and creates tickets for unauthorized exposures | High |
| 126 | CDN Security Header Validator | Cron (weekly) | Cloudflare, Custom HTTP Check, Slack, Google Sheets | Validates that all CDN-served content includes required security headers like HSTS, CSP, and X-Frame-Options | Medium |
| 127 | Network Flow Anomaly Detector | Cron (every 30 minutes) | AWS VPC Flow Logs, Slack, PagerDuty | Analyzes VPC flow logs for unusual traffic patterns including data exfiltration indicators and unauthorized lateral movement | Advanced |
| 128 | DNS Tunneling Detector | Cron (hourly) | Cloudflare, Slack, PagerDuty | Monitors DNS query patterns for signs of DNS tunneling based on query length, frequency, and entropy analysis | High |
| 129 | Expired Domain Monitor | Cron (daily) | Domain Registration API, Slack, Jira | Tracks all organizational domain expiration dates and alerts well in advance to prevent domain hijacking via expiry | Low |
| 130 | Web Application Firewall Log Analyzer | Cron (hourly) | Cloudflare, Google Sheets, Slack | Aggregates and analyzes WAF log entries to identify attack trends, top blocked IPs, and rules that need tuning | Medium |
| 131 | Internal DNS Poisoning Detector | Cron (every 15 minutes) | DNS Resolver, Slack, PagerDuty | Monitors internal DNS resolutions for inconsistencies that could indicate DNS poisoning or man-in-the-middle attacks | High |
| 132 | Egress Traffic Monitor | Cron (hourly) | AWS VPC Flow Logs, Cloudflare, Slack | Monitors outbound traffic destinations and volumes, flagging connections to known malicious IPs or unusual data transfer patterns | High |

---

## Cloud Security

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 133 | AWS Security Hub Finding Router | Webhook (AWS) | AWS Security Hub, Slack, Jira, PagerDuty | Routes AWS Security Hub findings to appropriate teams based on severity, resource type, and compliance framework | High |
| 134 | S3 Bucket Public Access Monitor | Cron (hourly) | AWS S3, Slack, PagerDuty, Jira | Detects S3 buckets with public access enabled, immediately restricts access, and creates an investigation ticket | High |
| 135 | IAM Policy Least Privilege Auditor | Cron (weekly) | AWS IAM, Google Sheets, Slack, Jira | Analyzes IAM policies against actual usage patterns to identify over-provisioned permissions and recommend tightening | Advanced |
| 136 | Cloud Resource Tag Compliance | Cron (daily) | AWS Resource Groups, Slack, Jira | Verifies all cloud resources have required security and ownership tags and creates tickets for untagged resources | Medium |
| 137 | Unused Cloud Resource Detector | Cron (weekly) | AWS EC2, AWS RDS, Google Sheets, Slack | Identifies idle or unused cloud resources that increase attack surface and cost, recommending cleanup or termination | Medium |
| 138 | Cloud Configuration Drift Detector | Cron (daily) | AWS Config, Slack, Jira | Compares current cloud configurations against approved baselines and alerts on any drift that could introduce security risks | High |
| 139 | Cross-Account Access Auditor | Cron (weekly) | AWS IAM, AWS Organizations, Google Sheets, Slack | Maps all cross-account IAM roles and trust relationships, flagging overly broad access or unnecessary cross-account paths | High |
| 140 | Cloud Key Management Auditor | Cron (weekly) | AWS KMS, Google Sheets, Slack | Audits KMS key policies, rotation status, and usage patterns to ensure encryption key management meets security standards | Medium |
| 141 | Serverless Function Security Scanner | Cron (weekly) | AWS Lambda, Snyk, Slack, Jira | Scans serverless function packages for vulnerabilities, checks runtime configurations, and validates execution role permissions | High |
| 142 | Cloud Trail Tampering Detector | Cron (every 30 minutes) | AWS CloudTrail, Slack, PagerDuty | Monitors for CloudTrail logging configuration changes that could indicate an attacker covering their tracks | Medium |
| 143 | Multi-Cloud Security Posture Comparator | Cron (weekly) | AWS Security Hub, Google Sheets, Slack | Compares security posture metrics across multiple cloud accounts or providers and identifies configuration inconsistencies | Advanced |
| 144 | Container Orchestration Security Check | Cron (daily) | Kubernetes API, Trivy, Slack, Jira | Validates Kubernetes cluster security configurations including RBAC, network policies, pod security standards, and image provenance | Advanced |
| 145 | Cloud Storage Encryption Verifier | Cron (daily) | AWS S3, AWS RDS, AWS EBS, Slack | Verifies all cloud storage services have encryption at rest enabled with approved key management configurations | Medium |
| 146 | VPC Peering and Endpoint Auditor | Cron (weekly) | AWS VPC, Google Sheets, Slack | Audits VPC peering connections and endpoints for unnecessary or insecure configurations that could enable unauthorized access | Medium |
| 147 | Cloud Spending Anomaly Detector | Cron (daily) | AWS Cost Explorer, Slack, PagerDuty | Detects sudden spikes in cloud spending that could indicate cryptomining, resource abuse, or compromised credentials | Medium |
| 148 | Elastic IP and Public Resource Tracker | Cron (daily) | AWS EC2, AWS ELB, Slack, Google Sheets | Inventories all publicly accessible cloud resources and validates each has an approved business justification | Medium |
| 149 | Cloud Backup Integrity Verifier | Cron (daily) | AWS Backup, AWS S3, Slack | Verifies cloud backup completeness, tests restore capabilities, and ensures backup retention policies align with requirements | Medium |
| 150 | Instance Metadata Service Hardening Check | Cron (weekly) | AWS EC2, Slack, Jira | Verifies all EC2 instances enforce IMDSv2 to prevent SSRF-based credential theft attacks | Medium |
| 151 | GuardDuty Finding Processor | Webhook (AWS) | AWS GuardDuty, Slack, PagerDuty, Jira | Processes GuardDuty findings with enrichment from asset inventory, auto-suppresses known false positives, and escalates genuine threats | High |
| 152 | Cloud Security Group Change Logger | Webhook (AWS CloudTrail) | AWS CloudTrail, Slack, Google Sheets | Logs all security group modifications in real-time with before and after comparisons for change tracking and rollback | Medium |

---

## Application Security

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 153 | DAST Scan Scheduler | Cron (weekly) | OWASP ZAP API, Slack, Jira | Schedules dynamic application security testing scans against staging environments and creates tickets for discovered vulnerabilities | High |
| 154 | SonarQube Quality Gate Enforcer | Webhook (GitHub) | SonarQube, GitHub, Slack | Enforces SonarQube quality gates on pull requests, blocking merges when security vulnerabilities or code smells exceed thresholds | Medium |
| 155 | API Security Schema Validator | Webhook (GitHub) | GitHub, Swagger, Slack, Jira | Validates API specification changes against security requirements including authentication, rate limiting, and input validation schemas | High |
| 156 | Sentry Error Security Analyzer | Webhook (Sentry) | Sentry, Slack, Jira | Analyzes Sentry error events for security-relevant patterns like injection attempts, authentication failures, and suspicious inputs | High |
| 157 | CORS Configuration Auditor | Cron (weekly) | Custom HTTP Check, Slack, Google Sheets | Tests CORS configurations across all web applications to ensure cross-origin policies are not overly permissive | Medium |
| 158 | Dependency Confusion Detector | Cron (daily) | npm, PyPI, GitHub, Slack | Checks for potential dependency confusion attacks by comparing internal package names against public registries | Medium |
| 159 | Content Security Policy Monitor | Cron (daily) | Custom HTTP Check, Slack, Jira | Monitors CSP headers and violation reports across web properties, recommending policy adjustments to prevent XSS attacks | Medium |
| 160 | Code Signing Verification Pipeline | Webhook (GitHub) | GitHub, Slack, PagerDuty | Verifies that all merged code and build artifacts are properly signed and that signing certificates are valid and trusted | High |
| 161 | OAuth Token Scope Auditor | Cron (weekly) | Auth0, Okta, Google Sheets, Slack | Audits OAuth application registrations for excessive token scopes and identifies applications requesting more permissions than needed | Medium |
| 162 | Static Code Security Analysis Reporter | Webhook (GitHub) | SonarQube, Snyk, GitHub, Slack | Aggregates results from multiple static analysis tools on PR submissions and produces a unified security findings report | High |
| 163 | Subresource Integrity Checker | Cron (weekly) | Custom HTTP Check, Slack, Jira | Verifies that all externally loaded scripts and stylesheets use Subresource Integrity hashes to prevent supply chain attacks | Medium |
| 164 | API Authentication Bypass Tester | Cron (weekly) | Custom HTTP Check, Slack, Jira | Tests API endpoints for authentication bypass vulnerabilities by sending requests without or with modified authentication tokens | High |
| 165 | Security Header Compliance Dashboard | Cron (daily) | Custom HTTP Check, Google Sheets, Slack | Monitors all web applications for required security headers and maintains a compliance dashboard with trend tracking | Medium |
| 166 | Input Validation Rule Reviewer | Webhook (GitHub) | GitHub, SonarQube, Slack | Reviews code changes for proper input validation implementation and flags functions that handle user input without sanitization | High |
| 167 | Application Secrets in Frontend Detector | Cron (weekly) | Custom HTTP Check, Slack, Jira | Scans deployed frontend bundles for accidentally exposed API keys, tokens, and other secrets in client-side code | Medium |
| 168 | JWT Configuration Auditor | Cron (weekly) | Custom HTTP Check, Slack, Google Sheets | Tests JWT implementations for common vulnerabilities including algorithm confusion, weak secrets, and missing expiration | High |
| 169 | Third-Party Script Monitor | Cron (daily) | Custom HTTP Check, Slack, PagerDuty | Monitors third-party JavaScript loaded on web properties for unexpected changes that could indicate supply chain compromise | Medium |
| 170 | GraphQL Security Analyzer | Cron (weekly) | Custom HTTP Check, Slack, Jira | Tests GraphQL endpoints for security issues including introspection exposure, excessive query depth, and authorization bypass | High |
| 171 | Secure Cookie Configuration Checker | Cron (weekly) | Custom HTTP Check, Slack, Google Sheets | Audits cookie configurations across all web applications ensuring Secure, HttpOnly, SameSite, and proper path attributes are set | Medium |
| 172 | Mobile App Binary Security Scanner | Cron (per release) | Custom API, Slack, Jira | Scans mobile application binaries for hardcoded secrets, insecure data storage, and weak cryptographic implementations | High |

---

## Security Monitoring

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 173 | Real-Time Login Anomaly Monitor | Webhook (Okta) | Okta, Slack, PagerDuty | Monitors authentication events in real-time for anomalies including unusual locations, devices, and time-of-day patterns | High |
| 174 | CrowdStrike Detection Triage | Webhook (CrowdStrike) | CrowdStrike, Slack, PagerDuty, Jira | Triages CrowdStrike detections by enriching with asset context, assigns severity, and routes to the appropriate response queue | High |
| 175 | Security Tool Health Dashboard | Cron (every 15 minutes) | CrowdStrike, Snyk, HashiCorp Vault, Cloudflare, Slack | Monitors the operational health of all security tools and alerts if any tool becomes unresponsive or reports errors | High |
| 176 | Failed Authentication Rate Monitor | Cron (every 5 minutes) | Okta, Auth0, Slack, PagerDuty | Tracks failed authentication rates across all identity providers and escalates when rates exceed baseline thresholds indicating attack | Medium |
| 177 | AWS CloudTrail Suspicious Activity Detector | Cron (every 15 minutes) | AWS CloudTrail, Slack, PagerDuty | Monitors CloudTrail for high-risk API calls including IAM changes, security group modifications, and KMS key deletions | High |
| 178 | Endpoint Protection Coverage Tracker | Cron (daily) | CrowdStrike, AWS EC2, Google Sheets, Slack | Verifies all endpoints have CrowdStrike sensor installed and running with current definitions, flagging any coverage gaps | Medium |
| 179 | Data Exfiltration Pattern Detector | Cron (hourly) | AWS VPC Flow Logs, Cloudflare, Slack, PagerDuty | Analyzes outbound data transfer patterns to detect potential data exfiltration based on volume, destination, and timing anomalies | Advanced |
| 180 | Privileged Activity Monitor | Cron (every 15 minutes) | Okta, AWS CloudTrail, Slack | Monitors all privileged user activities across cloud and identity platforms, creating an activity log for review | High |
| 181 | Security Information Deduplication Engine | Cron (every 10 minutes) | PagerDuty, CrowdStrike, AWS Security Hub, Slack | Correlates and deduplicates security alerts from multiple sources to reduce noise and surface truly unique incidents | Advanced |
| 182 | Shadow IT Discovery Scanner | Cron (weekly) | Cloudflare, Okta, Google Sheets, Slack | Discovers unauthorized SaaS applications by analyzing OAuth grants, DNS queries, and network traffic patterns | High |
| 183 | Brute Force Attack Detector | Cron (every 5 minutes) | Okta, Auth0, Cloudflare, Slack, PagerDuty | Detects distributed brute force attacks by correlating authentication failures across multiple accounts and auto-blocks attacking IPs | High |
| 184 | Security Event Correlation Engine | Cron (every 10 minutes) | CrowdStrike, Okta, AWS CloudTrail, Slack | Correlates events from endpoint, identity, and cloud platforms to identify multi-stage attacks spanning different detection domains | Advanced |
| 185 | Canary Token Monitor | Webhook (custom) | Custom API, Slack, PagerDuty, Jira | Monitors canary tokens placed in sensitive locations and immediately alerts with full context when any token is triggered | Medium |
| 186 | External Attack Surface Monitor | Cron (daily) | Shodan API, Cloudflare, Slack, Google Sheets | Continuously maps the external attack surface by discovering internet-facing assets and monitoring for changes or exposures | High |
| 187 | Log Forwarding Health Checker | Cron (every 30 minutes) | AWS CloudWatch, Slack, PagerDuty | Verifies that security log forwarding pipelines are healthy and alerts if any log source stops sending data | Medium |
| 188 | Suspicious Process Execution Alert | Webhook (CrowdStrike) | CrowdStrike, Slack, PagerDuty | Alerts on execution of known attack tools, living-off-the-land binaries, and suspicious process genealogy detected by CrowdStrike | Medium |
| 189 | Dark Web Mention Monitor | Cron (daily) | Dark Web API, Slack, PagerDuty, Jira | Monitors dark web forums and marketplaces for mentions of the organization, leaked data, or planned attacks | High |
| 190 | Anomalous Database Query Detector | Cron (hourly) | Database Audit Logs, Slack, PagerDuty | Analyzes database query patterns for anomalies such as mass data retrieval, unusual table access, and injection signatures | High |
| 191 | Cloud API Abuse Detector | Cron (every 15 minutes) | AWS CloudTrail, Slack, PagerDuty | Detects API abuse patterns including reconnaissance activities, resource enumeration, and privilege escalation attempts | High |
| 192 | Honeypot Interaction Logger | Webhook (custom) | Custom API, Slack, PagerDuty, CrowdStrike | Logs and alerts on interactions with deployed honeypots, enriching alerts with attacker IP reputation and geolocation | Medium |

---

## Audit & Reporting

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 193 | Weekly Security Posture Report | Cron (weekly) | AWS Security Hub, Snyk, CrowdStrike, Slack, Google Sheets | Generates a comprehensive weekly security posture report covering vulnerabilities, incidents, compliance status, and key metrics | Advanced |
| 194 | Executive Security Dashboard Updater | Cron (daily) | AWS Security Hub, Snyk, Okta, Google Sheets | Updates an executive-level security dashboard with KPIs including MTTR, open vulnerability counts, compliance scores, and risk trends | High |
| 195 | Change Management Audit Report | Cron (weekly) | GitHub, AWS CloudTrail, Jira, Google Sheets | Generates a change management audit report linking code changes to approved tickets and tracking unauthorized modifications | High |
| 196 | Privileged Access Audit Report | Cron (monthly) | Okta, AWS IAM, Google Sheets, Slack | Produces a detailed report of all privileged access grants, usage, and anomalies for management review and compliance evidence | High |
| 197 | Security Incident Monthly Report | Cron (monthly) | PagerDuty, Jira, Google Sheets, Slack, Email | Compiles a monthly security incident report with statistics, trends, root causes, and lessons learned for leadership review | High |
| 198 | Vulnerability Management KPI Tracker | Cron (weekly) | Snyk, Jira, Google Sheets, Slack | Tracks vulnerability management KPIs including mean time to remediate, vulnerability density, and scan coverage rates | Medium |
| 199 | Compliance Certification Status Report | Cron (monthly) | Google Sheets, Jira, Slack, Email | Generates a compliance certification status report covering all active certifications, upcoming renewals, and open findings | Medium |
| 200 | User Access Review Completion Report | Cron (quarterly) | Okta, Google Sheets, Slack, Email | Summarizes the results of quarterly user access reviews including review completion rates, access changes made, and exceptions granted | Medium |
| 201 | Cloud Cost and Security Correlation Report | Cron (monthly) | AWS Cost Explorer, AWS Security Hub, Google Sheets, Slack | Correlates security posture improvements with cloud spending changes to demonstrate ROI on security investments | High |
| 202 | Third-Party Risk Summary Report | Cron (quarterly) | Google Sheets, Jira, Slack, Email | Produces a quarterly third-party risk summary showing vendor risk score changes, assessment completion rates, and outstanding issues | Medium |
| 203 | Security Training Effectiveness Report | Cron (quarterly) | Google Sheets, Slack, Email | Analyzes the effectiveness of security awareness training by correlating training completion with phishing simulation results and incident rates | Medium |
| 204 | Patch Management Compliance Report | Cron (weekly) | AWS Systems Manager, Google Sheets, Slack | Reports on patch compliance across all managed systems, tracking patch deployment rates and systems with overdue patches | Medium |
| 205 | Endpoint Security Coverage Report | Cron (monthly) | CrowdStrike, AWS EC2, Google Sheets, Slack | Generates a comprehensive endpoint security report covering agent deployment rates, detection statistics, and sensor health | Medium |
| 206 | Annual Security Program Review Generator | Cron (yearly) | Google Sheets, Jira, PagerDuty, Google Docs, Email | Compiles an annual security program review document summarizing accomplishments, metrics, incidents, and strategic recommendations | Advanced |
| 207 | Board-Level Cyber Risk Report | Cron (quarterly) | AWS Security Hub, Snyk, Google Sheets, Google Docs | Produces a board-ready cyber risk report with business-context risk ratings, incident impact summaries, and investment recommendations | Advanced |

---

## Usage Notes

- **Webhook-triggered workflows** require configuring the source application to send events to your n8n webhook URL.
- **Cron-triggered workflows** run on a schedule; adjust frequency based on your security requirements and API rate limits.
- **API rate limits** vary by integration; implement appropriate retry logic and backoff strategies.
- **Sensitive credentials** for security tool integrations should be stored in n8n's credential management, never hardcoded in workflows.
- **Testing** is strongly recommended in a staging environment before deploying security automation workflows to production.

---

## Contributing

To contribute new security workflows:

1. Follow the naming conventions used in this collection.
2. Include complete workflow JSON exports.
3. Document all required credentials and environment variables.
4. Test thoroughly before submitting.
5. Include rollback procedures for any workflow that makes automated changes.
