# Customer Support Automation Workflows

> **300+ production-ready n8n workflows** for automating ticket management, AI-powered responses, multi-channel support, SLA enforcement, quality assurance, and every other customer support operation your team handles daily.

Whether you are a two-person support team answering emails or a 200-agent operation spanning live chat, phone, and social media, these workflows reduce response times, eliminate repetitive tasks, and ensure no customer request goes unanswered.

---

## Integrations

[Zendesk](https://www.zendesk.com/) | [Intercom](https://www.intercom.com/) | [Freshdesk](https://freshdesk.com/) | [HelpScout](https://www.helpscout.com/) | [Crisp](https://crisp.chat/) | [Front](https://front.com/) | [Gorgias](https://www.gorgias.com/) | [WhatsApp Business](https://business.whatsapp.com/) | [Twilio](https://www.twilio.com/) | [Slack](https://slack.com/) | [Gmail](https://mail.google.com/) | [OpenAI](https://openai.com/) | [Notion](https://www.notion.so/) | [Airtable](https://airtable.com/)

---

## Table of Contents

1. [Ticket Management](#ticket-management)
2. [AI-Powered Support](#ai-powered-support)
3. [Knowledge Base](#knowledge-base)
4. [Customer Feedback](#customer-feedback)
5. [SLA Management](#sla-management)
6. [Multi-Channel Support](#multi-channel-support)
7. [Self-Service](#self-service)
8. [Agent Productivity](#agent-productivity)
9. [Support Analytics](#support-analytics)
10. [Escalation & Routing](#escalation--routing)
11. [Quality Assurance](#quality-assurance)
12. [Getting Started](#getting-started)

---

## Ticket Management

Automate the full ticket lifecycle from creation through resolution and follow-up. These workflows handle ticket creation, assignment, prioritization, status updates, and closure across all support channels.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Auto-Create Ticket from Email | Email trigger | Gmail, Zendesk, Airtable | Creates a Zendesk ticket for every inbound support email, extracts customer info, sets priority based on keywords, and logs to Airtable | Medium |
| 2 | Ticket Priority Auto-Classifier | Zendesk webhook | Zendesk, OpenAI, Slack | Uses OpenAI to analyze ticket content and automatically assign priority (low, normal, high, urgent) based on sentiment and impact keywords | High |
| 3 | Duplicate Ticket Detector and Merger | Zendesk webhook | Zendesk, Airtable | Detects duplicate tickets from the same customer within a 24-hour window based on subject similarity and merges them into a single ticket | Medium |
| 4 | Ticket Status Change Notifier | Zendesk webhook | Zendesk, Slack, Gmail | Notifies the assigned agent on Slack and the customer via email whenever a ticket status changes (open, pending, solved) | Low |
| 5 | Auto-Close Stale Tickets | Cron (daily) | Zendesk, Gmail | Identifies tickets in "pending" status with no customer response for 7 days, sends a final check-in email, and auto-closes after 3 more days | Medium |
| 6 | Ticket Tag Auto-Applier | Zendesk webhook | Zendesk, OpenAI | Analyzes new ticket content with OpenAI and applies relevant tags (billing, bug, feature-request, how-to, account) for reporting and routing | Medium |
| 7 | VIP Customer Ticket Flagger | Zendesk webhook | Zendesk, Airtable, Slack | Cross-references new tickets against a VIP customer list in Airtable and flags them with a VIP tag while alerting the team lead on Slack | Medium |
| 8 | Ticket Follow-Up Scheduler | Zendesk webhook | Zendesk, Gmail | Schedules automatic follow-up emails 48 hours after a ticket is solved to confirm the issue is fully resolved | Low |
| 9 | Bulk Ticket Updater for Incidents | HTTP webhook | Zendesk, Slack | Updates all open tickets related to a known incident with a status message and links them to a parent incident ticket | Medium |
| 10 | Ticket Reassignment Handler | Zendesk webhook | Zendesk, Slack | Notifies the new assignee on Slack when a ticket is reassigned, including a summary of the ticket history and current status | Low |
| 11 | Freshdesk Ticket Auto-Creator | Email trigger | Gmail, Freshdesk | Creates Freshdesk tickets from incoming support emails with automatic contact lookup and field population | Medium |
| 12 | Intercom Conversation to Ticket Converter | Intercom webhook | Intercom, Zendesk | Converts Intercom conversations that require engineering follow-up into Zendesk tickets with full conversation history attached | Medium |
| 13 | Ticket SLA Timer Starter | Zendesk webhook | Zendesk, Airtable | Starts SLA countdown timers in Airtable for every new ticket based on priority level and customer tier | Medium |
| 14 | Weekend and Holiday Ticket Acknowledgment | Zendesk webhook | Zendesk, Gmail | Sends an immediate acknowledgment email to customers who submit tickets outside business hours with expected response time | Low |
| 15 | Ticket Sentiment Updater | Zendesk webhook | Zendesk, OpenAI | Analyzes each customer reply with OpenAI to update a custom sentiment field (positive, neutral, negative, angry) on the ticket | Medium |
| 16 | Child Ticket Creator for Complex Issues | HTTP webhook | Zendesk, Slack | Creates linked child tickets for multi-part issues so different teams can work on their respective components simultaneously | Medium |
| 17 | Ticket Resolution Summary Generator | Zendesk webhook | Zendesk, OpenAI, Notion | Generates a concise resolution summary using OpenAI when a ticket is solved and stores it in a Notion knowledge base | Medium |
| 18 | Ticket Aging Alert System | Cron (every 4 hours) | Zendesk, Slack | Alerts the support channel on Slack about tickets approaching or exceeding their age thresholds with current assignee and status | Medium |
| 19 | Customer Ticket History Enricher | Zendesk webhook | Zendesk, Airtable | Enriches new tickets with the customer's support history including total tickets, average satisfaction score, and last interaction date | Medium |
| 20 | Gorgias Ticket Auto-Tagger | Gorgias webhook | Gorgias, OpenAI | Tags incoming Gorgias tickets with product, issue type, and sentiment using OpenAI classification for e-commerce support teams | Medium |
| 21 | Ticket Merge Request Handler | HTTP webhook | Zendesk, Slack | Processes agent requests to merge tickets, validates that they belong to the same customer and issue, and performs the merge | Medium |
| 22 | HelpScout Conversation Organizer | HelpScout webhook | HelpScout, Airtable | Organizes HelpScout conversations into Airtable for cross-team visibility with status tracking and assignment management | Medium |
| 23 | Ticket Reopen Detector | Zendesk webhook | Zendesk, Slack, Airtable | Detects when a previously solved ticket is reopened, alerts the original assignee, and logs the reopen reason for pattern analysis | Medium |
| 24 | Batch Ticket Import from CSV | HTTP webhook | Google Sheets, Zendesk | Imports tickets in bulk from a CSV upload for migration scenarios, mapping fields and creating tickets with proper categorization | High |
| 25 | Ticket Custom Field Validator | Zendesk webhook | Zendesk, Slack | Validates that required custom fields are populated before a ticket can be moved to certain statuses and reminds agents of missing data | Low |
| 26 | Multi-Brand Ticket Router | Zendesk webhook | Zendesk, Airtable | Routes tickets to the correct brand queue in a multi-brand Zendesk instance based on the originating email address or form | Medium |
| 27 | Ticket Lifecycle Timeline Builder | Zendesk webhook | Zendesk, Airtable | Builds a detailed timeline of every ticket event (created, assigned, replied, escalated, solved) for SLA auditing and process improvement | Medium |
| 28 | Front Inbox to Zendesk Ticket Bridge | Front webhook | Front, Zendesk | Creates Zendesk tickets from Front conversations that require formal tracking while maintaining the Front thread for agent communication | Medium |
| 29 | Auto-Archive Solved Tickets | Cron (weekly) | Zendesk, Airtable | Archives solved tickets older than 90 days to an Airtable database for long-term storage and historical analysis | Medium |
| 30 | Ticket Requester Language Detector | Zendesk webhook | Zendesk, OpenAI | Detects the language of incoming ticket content and sets a language field to facilitate routing to the appropriate language-skilled agent | Medium |
| 31 | Spam Ticket Auto-Rejector | Zendesk webhook | Zendesk, OpenAI | Uses OpenAI to classify incoming tickets as spam or legitimate, automatically rejecting spam and logging false-positive rates | Medium |
| 32 | Ticket Workload Balancer | Cron (every 30 minutes) | Zendesk, Slack | Monitors per-agent open ticket counts and redistributes tickets when imbalances exceed configurable thresholds | High |
| 33 | End-of-Day Ticket Summary | Cron (6 PM daily) | Zendesk, Slack | Posts an end-of-day summary to Slack showing total tickets handled, open count, average resolution time, and satisfaction scores | Medium |
| 34 | Ticket Attachment Virus Scanner | Zendesk webhook | Zendesk, Slack | Scans ticket attachments for known malicious file types and quarantines suspicious files while alerting the security team | Medium |
| 35 | Proactive Outreach Ticket Creator | Cron (daily) | Airtable, Zendesk, Gmail | Creates proactive support tickets for customers flagged in Airtable as at-risk and sends a wellness check email | Medium |
| 36 | Ticket Field Auto-Populator | Zendesk webhook | Zendesk, Airtable | Auto-populates ticket fields (product, plan, account manager) by looking up the customer in an Airtable CRM table | Medium |
| 37 | Internal Note Reminder System | Cron (daily) | Zendesk, Slack | Scans tickets with internal notes containing reminder dates and sends Slack notifications to agents when reminders come due | Medium |
| 38 | Ticket Export for Legal Review | HTTP webhook | Zendesk, Google Drive, Gmail | Exports a complete ticket thread including all attachments to Google Drive for legal team review upon request | Medium |
| 39 | Crisp Conversation Ticket Sync | Crisp webhook | Crisp, Zendesk | Converts Crisp live chat conversations into Zendesk tickets when they require follow-up beyond the chat session | Medium |
| 40 | Ticket Satisfaction Survey Trigger | Zendesk webhook | Zendesk, Gmail | Sends a customized satisfaction survey email 24 hours after ticket resolution with a direct rating link | Low |
| 41 | Related Ticket Finder | Zendesk webhook | Zendesk, OpenAI | Uses OpenAI to find semantically related tickets when a new ticket is created and links them for agent reference | High |

---

## AI-Powered Support

Leverage AI to draft responses, classify issues, summarize conversations, and assist agents. These workflows augment your team's capabilities without replacing the human touch.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | AI Draft Reply Generator | Zendesk webhook | Zendesk, OpenAI | Generates a draft reply for every new ticket using OpenAI, drawing from the knowledge base context, and saves it as an internal note for agent review | High |
| 2 | Conversation Summarizer | Zendesk webhook | Zendesk, OpenAI | Creates a concise summary of long ticket conversations when they exceed 5 replies, helping agents who inherit tickets get up to speed quickly | Medium |
| 3 | Sentiment Analysis Pipeline | Zendesk webhook | Zendesk, OpenAI, Airtable | Runs every customer reply through OpenAI sentiment analysis, tracks sentiment changes over the ticket lifecycle, and flags negative trends | Medium |
| 4 | AI-Powered Ticket Categorizer | Zendesk webhook | Zendesk, OpenAI | Categorizes tickets into predefined issue types (billing, technical, product, account) using OpenAI with 95%+ accuracy for routing | Medium |
| 5 | Smart Canned Response Selector | Zendesk webhook | Zendesk, OpenAI, Notion | Analyzes the ticket question and selects the most relevant canned response from a Notion database, adapting it to the specific context | High |
| 6 | AI Escalation Predictor | Zendesk webhook | Zendesk, OpenAI, Slack | Predicts which tickets are likely to escalate based on content analysis and customer history, alerting leads before escalation occurs | High |
| 7 | Multi-Language Reply Translator | Zendesk webhook | Zendesk, OpenAI | Detects non-English ticket replies, translates them for the agent, generates an English draft response, and translates the reply back to the customer's language | High |
| 8 | AI Knowledge Gap Identifier | Cron (weekly) | Zendesk, OpenAI, Notion | Analyzes unanswered or poorly-rated tickets to identify knowledge gaps where new help articles should be created | High |
| 9 | Customer Intent Extractor | Zendesk webhook | Zendesk, OpenAI, Airtable | Extracts the primary customer intent from ticket content (cancel, upgrade, report bug, ask question, request feature) and logs it for product analytics | Medium |
| 10 | AI Quality Score Predictor | Zendesk webhook | Zendesk, OpenAI | Predicts the likely customer satisfaction score based on ticket content, response quality, and resolution time before the survey is sent | High |
| 11 | Automated FAQ Responder | Zendesk webhook | Zendesk, OpenAI, Notion | Answers common FAQ-type tickets automatically using OpenAI with knowledge base context, flagging the response for agent review before sending | High |
| 12 | Conversation Tone Adjuster | HTTP webhook | OpenAI, Zendesk | Rewrites agent draft replies to match a configurable tone (friendly, professional, empathetic) while preserving the technical content | Medium |
| 13 | AI Ticket Triage Bot | Zendesk webhook | Zendesk, OpenAI, Slack | Performs comprehensive ticket triage including priority, category, sentiment, estimated effort, and suggested assignee all in a single AI analysis pass | High |
| 14 | Product Feedback Extractor | Zendesk webhook | Zendesk, OpenAI, Airtable | Identifies and extracts product feedback, feature requests, and bug reports embedded in support conversations and logs them to Airtable | Medium |
| 15 | AI-Generated Ticket Title Improver | Zendesk webhook | Zendesk, OpenAI | Rewrites vague or unhelpful ticket subjects (e.g., "Help!" or "Problem") into descriptive titles that help agents triage faster | Low |
| 16 | Response Time Estimator | Zendesk webhook | Zendesk, OpenAI, Gmail | Estimates the time needed to resolve a ticket based on its complexity and communicates an expected resolution time to the customer | Medium |
| 17 | AI-Powered Macro Suggestion Engine | Zendesk webhook | Zendesk, OpenAI | Suggests the three most relevant macros to apply to each ticket based on AI analysis of the issue described | Medium |
| 18 | Technical Issue Diagnostic Assistant | Zendesk webhook | Zendesk, OpenAI | Generates a diagnostic checklist for technical support tickets, asking targeted questions to narrow down the root cause | High |
| 19 | Customer Communication Style Adapter | Zendesk webhook | Zendesk, OpenAI | Analyzes the customer's communication style (formal, casual, technical, non-technical) and adapts draft responses to match | Medium |
| 20 | AI Root Cause Analyzer | Cron (weekly) | Zendesk, OpenAI, Airtable | Analyzes resolved tickets from the week to identify common root causes and groups them into actionable categories for engineering | High |
| 21 | Proactive Issue Detector from Logs | HTTP webhook | OpenAI, Slack, Zendesk | Processes application error logs, identifies patterns that will likely generate support tickets, and creates proactive tickets before customers report | High |
| 22 | AI Agent Performance Coach | Cron (weekly) | Zendesk, OpenAI, Gmail | Analyzes each agent's replies for quality indicators (clarity, empathy, accuracy, completeness) and sends personalized coaching suggestions | High |
| 23 | Customer Churn Risk Scorer from Support Data | Cron (weekly) | Zendesk, OpenAI, Airtable | Calculates a churn risk score based on support interaction patterns (frequency, sentiment, issue severity) and flags high-risk customers | High |
| 24 | AI-Powered Merge Candidate Finder | Cron (every 2 hours) | Zendesk, OpenAI | Scans open tickets to find potential merge candidates where multiple tickets describe the same underlying issue | Medium |
| 25 | Smart Reply Approval Workflow | Zendesk webhook | Zendesk, OpenAI, Slack | Generates an AI reply, posts it to Slack for agent approval, and sends the reply to the customer only after one-click agent confirmation | High |
| 26 | AI Handoff Summary Generator | Zendesk webhook | Zendesk, OpenAI | Creates a structured handoff summary when a ticket is transferred between teams, highlighting key context, attempted solutions, and remaining questions | Medium |
| 27 | Intercom AI Resolution Bot | Intercom webhook | Intercom, OpenAI, Notion | Attempts to resolve Intercom conversations automatically using OpenAI with knowledge base context before routing to a human agent | High |
| 28 | AI-Driven Bug Report Formatter | Zendesk webhook | Zendesk, OpenAI, Notion | Extracts bug report details from unstructured customer messages and formats them into a standardized bug report template in Notion | Medium |
| 29 | Customer Education Content Recommender | Zendesk webhook | Zendesk, OpenAI, Notion | Recommends relevant help articles, video tutorials, and documentation links based on the customer's ticket content and history | Medium |
| 30 | AI Outage Communication Drafter | HTTP webhook | OpenAI, Slack, Gmail | Drafts customer-facing outage communications in multiple tones (initial notice, update, resolution) for team review and distribution | Medium |
| 31 | Ticket Complexity Scoring Engine | Zendesk webhook | Zendesk, OpenAI | Assigns a complexity score (1-5) to each new ticket based on the technical depth, number of systems involved, and customer context | Medium |
| 32 | AI-Powered Internal Escalation Brief | Zendesk webhook | Zendesk, OpenAI, Slack | Generates a concise escalation brief with context, impact assessment, and suggested next steps when a ticket is escalated to engineering | Medium |
| 33 | Sentiment-Triggered VIP Alert | Zendesk webhook | Zendesk, OpenAI, Slack | Triggers an immediate Slack alert to the support manager when AI detects strongly negative sentiment from a VIP customer | Medium |
| 34 | AI Conversation Closing Assistant | Zendesk webhook | Zendesk, OpenAI | Suggests a warm, personalized closing message when an agent marks a ticket as solved, referencing specific details from the conversation | Low |
| 35 | Freshdesk AI Auto-Responder | Freshdesk webhook | Freshdesk, OpenAI, Notion | Generates and sends initial AI responses to Freshdesk tickets for common questions while routing complex issues to agents | High |
| 36 | AI Ticket Deduplication Engine | Cron (hourly) | Zendesk, OpenAI | Uses semantic similarity analysis to identify duplicate tickets across different subjects and phrasing that simple keyword matching would miss | High |

---

## Knowledge Base

Build, maintain, and leverage your knowledge base automatically. These workflows keep documentation current, identify gaps, and surface the right content at the right time.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Ticket-to-Article Converter | Zendesk webhook | Zendesk, OpenAI, Notion | Converts frequently asked ticket questions into draft knowledge base articles in Notion using OpenAI to generate polished content | High |
| 2 | Knowledge Base Gap Detector | Cron (weekly) | Zendesk, OpenAI, Airtable | Analyzes tickets that took the longest to resolve or had the lowest satisfaction to identify missing knowledge base content | High |
| 3 | Article Staleness Checker | Cron (monthly) | Notion, Slack | Reviews knowledge base articles for staleness based on last-updated date and flags articles older than 90 days for review | Low |
| 4 | Popular Article Tracker | Cron (weekly) | Notion, Airtable, Slack | Tracks which knowledge base articles are referenced most frequently in ticket resolutions and reports the top 10 weekly | Medium |
| 5 | Article Feedback Aggregator | HTTP webhook | Notion, Airtable, Slack | Collects thumbs-up/thumbs-down feedback on knowledge base articles, aggregates scores, and flags poorly-rated articles for rewriting | Medium |
| 6 | Product Release Article Generator | HTTP webhook | Notion, OpenAI, Slack | Generates draft knowledge base articles for new product features based on release notes and product documentation | Medium |
| 7 | KB Search Analytics Processor | Cron (weekly) | Airtable, Slack | Analyzes knowledge base search queries that returned zero results to identify content that needs to be created | Medium |
| 8 | Automated Article Translation Pipeline | HTTP webhook | Notion, OpenAI | Translates knowledge base articles into multiple languages using OpenAI and publishes them as localized versions in Notion | High |
| 9 | Internal KB Sync to External Help Center | Notion webhook | Notion, Zendesk | Syncs approved internal knowledge base articles from Notion to the external Zendesk Help Center maintaining formatting and images | Medium |
| 10 | Article Version History Tracker | Notion webhook | Notion, Airtable | Maintains a version history log for every knowledge base article change including author, date, and description of changes | Low |
| 11 | Related Articles Linker | Cron (weekly) | Notion, OpenAI | Uses OpenAI to analyze article content and automatically add related article links to improve cross-referencing and discoverability | Medium |
| 12 | Knowledge Base Content Calendar | Cron (monthly) | Airtable, Slack, Gmail | Generates a monthly content calendar for knowledge base updates based on identified gaps, feedback scores, and upcoming product changes | Medium |
| 13 | Agent Knowledge Assessment Quiz Builder | Cron (monthly) | Notion, OpenAI, Gmail | Creates monthly knowledge assessment quizzes for support agents based on new and updated knowledge base content | High |
| 14 | Article Screenshot Refresh Reminder | Cron (monthly) | Notion, Slack | Identifies knowledge base articles containing screenshots that may be outdated based on recent UI changes and flags them for refresh | Medium |
| 15 | Ticket Resolution to KB Update Trigger | Zendesk webhook | Zendesk, Notion, Slack | Detects when a ticket resolution reveals information not in the knowledge base and creates a KB update task in Notion | Medium |
| 16 | KB Article Readability Scorer | Cron (monthly) | Notion, OpenAI | Scores knowledge base articles for readability using OpenAI analysis and recommends simplification for articles that score poorly | Medium |
| 17 | Customer FAQ Auto-Generator | Cron (monthly) | Zendesk, OpenAI, Notion | Generates a dynamic FAQ page by analyzing the most common ticket questions from the past month and drafting clear answers | High |
| 18 | KB Import from Google Docs | HTTP webhook | Google Drive, Notion | Imports formatted support documents from Google Drive into the Notion knowledge base, preserving structure and formatting | Medium |
| 19 | Article Ownership Assigner | HTTP webhook | Notion, Slack | Assigns ownership of knowledge base articles to subject matter experts and sends quarterly review reminders | Low |
| 20 | Knowledge Base Metrics Dashboard | Cron (weekly) | Notion, Airtable, Slack | Updates a metrics dashboard with article count, coverage score, average feedback rating, and content freshness percentage | Medium |
| 21 | Chatbot Training Data Exporter | Cron (weekly) | Notion, Airtable | Exports knowledge base content in a structured format suitable for training AI chatbots and customer-facing help widgets | Medium |
| 22 | Deprecated Feature Article Archiver | HTTP webhook | Notion, Slack | Archives knowledge base articles related to deprecated features and redirects users to updated content | Low |
| 23 | KB Content Audit Report Generator | Cron (quarterly) | Notion, Airtable, Gmail | Generates a comprehensive content audit report covering coverage, accuracy, freshness, and engagement metrics for the entire knowledge base | High |
| 24 | Support Runbook Auto-Publisher | HTTP webhook | Notion, Slack | Publishes internal support runbooks from engineering documentation into the support team's Notion workspace with proper formatting | Medium |
| 25 | AI Knowledge Base Article Improver | HTTP webhook | Notion, OpenAI | Rewrites existing knowledge base articles using OpenAI to improve clarity, structure, and completeness based on configurable style guidelines | Medium |
| 26 | Video Tutorial Link Embedder | HTTP webhook | Notion, Airtable | Automatically embeds relevant video tutorial links into knowledge base articles based on topic matching | Low |

---

## Customer Feedback

Collect, analyze, and act on customer feedback from every touchpoint. These workflows close the loop between feedback and action.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Post-Resolution CSAT Survey Sender | Zendesk webhook | Zendesk, Gmail, Airtable | Sends a customized CSAT survey 24 hours after ticket resolution and logs responses in Airtable with ticket context | Medium |
| 2 | NPS Survey Campaign Manager | Cron (quarterly) | Airtable, Gmail, Google Sheets | Manages quarterly NPS survey campaigns, sending surveys in batches, tracking responses, and calculating the overall NPS score | High |
| 3 | Negative Feedback Escalation Pipeline | HTTP webhook | Airtable, Slack, Gmail | Immediately escalates negative survey responses (1-2 star CSAT, detractors on NPS) to the support manager with full context | Medium |
| 4 | Feedback Theme Analyzer | Cron (weekly) | Airtable, OpenAI, Slack | Analyzes all customer feedback from the week using OpenAI to identify recurring themes and posts a categorized summary to Slack | High |
| 5 | App Store Review Monitor | Cron (daily) | HTTP, Slack, Airtable | Monitors app store reviews for new entries, logs them in Airtable, and alerts the team about negative reviews requiring response | Medium |
| 6 | Social Media Mention Tracker | Cron (every 2 hours) | HTTP, Slack, Airtable | Monitors social media for brand mentions, sentiment-scores them, and routes negative mentions to the support team for response | Medium |
| 7 | Customer Feedback to Product Board | HTTP webhook | Airtable, Notion, Slack | Routes actionable customer feedback to the product team's Notion board with categorization, frequency, and customer impact data | Medium |
| 8 | Survey Response Rate Optimizer | Cron (weekly) | Airtable, Gmail | Identifies customer segments with low survey response rates and adjusts survey timing and messaging for better engagement | Medium |
| 9 | Feature Request Voting Aggregator | HTTP webhook | Airtable, Slack | Collects and aggregates feature request votes from support tickets, feedback forms, and community posts into a ranked list | Medium |
| 10 | CSAT Score Alert System | HTTP webhook | Airtable, Slack | Sends alerts when the rolling 7-day CSAT score drops below a configurable threshold with trend analysis and contributing factors | Medium |
| 11 | Feedback Loop Closer | HTTP webhook | Airtable, Gmail | Notifies customers who submitted feedback when their suggestion is implemented, closing the feedback loop and building loyalty | Medium |
| 12 | Agent-Specific CSAT Tracker | Cron (weekly) | Zendesk, Airtable, Gmail | Tracks CSAT scores per agent over time, identifies trends, and sends weekly performance summaries to each agent privately | Medium |
| 13 | Product Feedback Digest for Engineering | Cron (weekly) | Airtable, Slack | Compiles a weekly product feedback digest from support interactions, prioritized by frequency and customer impact, for the engineering team | Medium |
| 14 | Testimonial and Praise Collector | Zendesk webhook | Zendesk, OpenAI, Airtable | Identifies tickets containing customer praise or testimonials and archives them in Airtable for marketing use with customer permission tracking | Medium |
| 15 | Customer Effort Score Tracker | HTTP webhook | Airtable, Gmail | Measures customer effort score (CES) after support interactions, tracking how easy it was for the customer to get help | Medium |
| 16 | Feedback Sentiment Trend Reporter | Cron (monthly) | Airtable, Google Sheets, Slack | Generates monthly sentiment trend reports across all feedback channels showing improvement areas and emerging concerns | Medium |
| 17 | Churned Customer Exit Survey | HTTP webhook | Gmail, Airtable, Slack | Sends exit surveys to recently churned customers, collects responses, and routes actionable feedback to the retention team | Medium |
| 18 | Community Forum Feedback Scraper | Cron (daily) | HTTP, Airtable, Slack | Monitors community forum posts for product feedback and suggestions, extracting and categorizing them for the product team | Medium |
| 19 | Survey A/B Test Manager | Cron (weekly) | Airtable, Gmail | Runs A/B tests on survey formats, questions, and timing to optimize response rates and feedback quality | High |
| 20 | Customer Advisory Board Feedback Tracker | HTTP webhook | Airtable, Notion, Gmail | Tracks feedback from customer advisory board sessions, assigns follow-up actions, and reports progress back to the board | Medium |
| 21 | Real-Time Feedback Wall for Office Display | Cron (every 15 minutes) | Airtable, Google Sheets | Pushes the latest positive customer feedback to a display dashboard for team morale and visibility | Low |
| 22 | Product Review Aggregator | Cron (weekly) | HTTP, Airtable, Slack | Aggregates product reviews from multiple third-party review sites, scores sentiment, and creates a unified weekly review report | Medium |
| 23 | Feedback-Driven Priority Scorer | Cron (weekly) | Airtable, Notion | Calculates priority scores for feature requests based on feedback volume, customer revenue weight, and strategic alignment | High |
| 24 | Onboarding Experience Feedback Collector | Cron (daily) | Airtable, Gmail | Sends targeted feedback requests at key onboarding milestones (day 1, day 7, day 30) to new customers | Medium |
| 25 | Beta Feature Feedback Pipeline | HTTP webhook | Airtable, Slack, Gmail | Manages feedback collection from beta program participants with structured surveys, bug reports, and feature impressions | Medium |
| 26 | Customer Health Score from Feedback | Cron (weekly) | Airtable, Google Sheets | Calculates a customer health score combining CSAT, NPS, CES, support frequency, and sentiment data into a single actionable metric | High |

---

## SLA Management

Monitor, enforce, and report on service level agreements. These workflows ensure every commitment is tracked and breaches are caught before they impact the customer relationship.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | SLA Timer Initialization | Zendesk webhook | Zendesk, Airtable | Starts SLA timers for new tickets based on the customer's contracted SLA tier (platinum, gold, silver, bronze) with correct target times | Medium |
| 2 | First Response SLA Monitor | Cron (every 15 minutes) | Zendesk, Slack | Checks all open tickets for approaching first-response SLA deadlines and sends escalating alerts at 50%, 75%, and 90% of the time limit | Medium |
| 3 | Resolution SLA Breach Detector | Cron (every 30 minutes) | Zendesk, Slack, Gmail | Detects tickets that have breached their resolution SLA, alerts the team lead on Slack, and notifies the account manager via email | Medium |
| 4 | SLA Compliance Dashboard Updater | Cron (hourly) | Zendesk, Google Sheets | Updates a real-time SLA compliance dashboard showing current compliance rates by tier, priority, and team | Medium |
| 5 | SLA Breach Root Cause Logger | Zendesk webhook | Zendesk, Airtable, Slack | Requires agents to log a root cause when an SLA is breached and tracks breach reasons for process improvement | Medium |
| 6 | Customer SLA Report Generator | Cron (monthly) | Airtable, Google Sheets, Gmail | Generates monthly SLA performance reports per customer showing compliance percentage, breach details, and improvement trends | High |
| 7 | Business Hours SLA Calculator | Zendesk webhook | Zendesk, Airtable | Calculates SLA deadlines accounting for business hours, weekends, and holidays based on the customer's timezone and schedule | High |
| 8 | SLA Pause and Resume Handler | Zendesk webhook | Zendesk, Airtable | Pauses SLA timers when a ticket enters "waiting on customer" status and resumes when the customer responds | Medium |
| 9 | SLA Tier Assignment on New Customer | HTTP webhook | Airtable, Zendesk | Automatically assigns the correct SLA tier to a new customer's Zendesk organization based on their contract details in Airtable | Medium |
| 10 | Proactive SLA Warning System | Cron (every 15 minutes) | Zendesk, Slack | Identifies tickets trending toward SLA breach based on current resolution rate and alerts the team to intervene early | High |
| 11 | Quarterly SLA Review Deck Builder | Cron (quarterly) | Airtable, Google Sheets, Gmail | Compiles quarterly SLA performance data into a presentation-ready format for customer business reviews | High |
| 12 | SLA Breach Compensation Calculator | Zendesk webhook | Zendesk, Airtable, Slack | Calculates service credit amounts owed for SLA breaches based on contractual penalty terms and logs them for billing adjustment | High |
| 13 | Multi-Channel SLA Normalizer | Zendesk webhook | Zendesk, Intercom, Airtable | Applies consistent SLA timers across all support channels (email, chat, phone) adjusted for channel-specific expectations | High |
| 14 | SLA Holiday Schedule Manager | Cron (monthly) | Airtable, Zendesk | Updates SLA business-hours schedules with upcoming holidays for each supported region to ensure accurate SLA calculations | Low |
| 15 | Real-Time SLA Scoreboard for Agents | Cron (every 5 minutes) | Zendesk, Google Sheets | Maintains a real-time SLA compliance scoreboard visible to the support team showing current status for all active tickets | Medium |
| 16 | SLA Trend Analyzer | Cron (weekly) | Airtable, Google Sheets, Slack | Analyzes SLA compliance trends over the past 12 weeks, identifies degrading metrics, and recommends staffing or process adjustments | Medium |
| 17 | After-Hours SLA Adjustment Workflow | Zendesk webhook | Zendesk, Airtable | Applies extended SLA targets for tickets received outside business hours and ensures correct deadline calculation when the next business day starts | Medium |
| 18 | SLA Exception Request Handler | HTTP webhook | Airtable, Slack, Gmail | Manages requests for SLA exceptions (pauses, extensions) with an approval workflow and audit trail | Medium |
| 19 | First-Reply Time Optimization Report | Cron (weekly) | Zendesk, Google Sheets, Slack | Analyzes first-reply times by hour, day, and agent to identify optimal scheduling and response time improvements | Medium |
| 20 | SLA-Based Auto-Prioritizer | Zendesk webhook | Zendesk, Airtable | Automatically escalates ticket priority when the SLA breach window approaches, ensuring the most time-critical tickets get attention first | Medium |
| 21 | Enterprise SLA Contractual Tracker | HTTP webhook | Airtable, Google Sheets, Gmail | Tracks enterprise customer SLA commitments, monitors uptime obligations, and generates compliance certificates for contract renewals | High |

---

## Multi-Channel Support

Unify support across email, chat, phone, social media, and messaging platforms. These workflows ensure a consistent experience regardless of how the customer reaches out.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | WhatsApp Message to Ticket Converter | WhatsApp webhook | WhatsApp Business, Zendesk, Airtable | Converts incoming WhatsApp Business messages into Zendesk tickets, maintaining conversation threading and media attachments | High |
| 2 | SMS Support Channel via Twilio | Twilio webhook | Twilio, Zendesk | Creates and updates Zendesk tickets from incoming SMS messages via Twilio, handling the bidirectional message flow | High |
| 3 | Intercom to Zendesk Escalation Bridge | Intercom webhook | Intercom, Zendesk, Slack | Escalates complex Intercom conversations to Zendesk with full chat transcript, customer context, and agent notes | Medium |
| 4 | Social Media DM to Ticket Router | HTTP webhook | Slack, Zendesk, Airtable | Routes social media direct messages from a monitoring queue into Zendesk tickets with the originating platform tagged | Medium |
| 5 | Omnichannel Customer Context Enricher | Zendesk webhook | Zendesk, Intercom, Airtable | Enriches every new ticket with the customer's cross-channel interaction history including chat, email, phone, and social touchpoints | High |
| 6 | Live Chat Transcript Archiver | Intercom webhook | Intercom, Notion, Airtable | Archives completed live chat transcripts to Notion with metadata (duration, satisfaction, resolution) for quality review | Medium |
| 7 | Channel-Specific Auto-Reply Configurator | Zendesk webhook | Zendesk, Gmail, WhatsApp Business | Sends channel-appropriate auto-replies (different tone and format for email vs chat vs WhatsApp) when tickets are created | Medium |
| 8 | Phone Call Follow-Up Ticket Creator | HTTP webhook | Twilio, Zendesk, Gmail | Creates a follow-up ticket after phone support calls with the call recording link, duration, and agent notes | Medium |
| 9 | Crisp Chat to Email Handoff | Crisp webhook | Crisp, Gmail, Zendesk | Hands off Crisp live chat conversations to email support when issues require investigation, sending the customer a seamless transition email | Medium |
| 10 | Unified Customer Timeline Builder | Zendesk webhook | Zendesk, Intercom, Airtable | Builds a unified customer interaction timeline across all channels in Airtable for a complete view of the customer relationship | High |
| 11 | WhatsApp Template Message Sender | HTTP webhook | WhatsApp Business, Airtable | Sends approved WhatsApp template messages for order updates, appointment reminders, and support notifications | Medium |
| 12 | Cross-Channel Ticket Deduplicator | Cron (hourly) | Zendesk, Airtable | Identifies when a customer contacts support through multiple channels about the same issue and merges the tickets | High |
| 13 | Slack Customer Community Support Bridge | Slack webhook | Slack, Zendesk | Converts questions posted in a Slack customer community channel into Zendesk tickets when they cannot be resolved by the community | Medium |
| 14 | Email-to-Chat Channel Switcher | Zendesk webhook | Zendesk, Intercom | Detects when email tickets would benefit from a real-time chat and sends the customer an invitation to switch to live chat | Medium |
| 15 | Gorgias Multi-Channel Order Lookup | Gorgias webhook | Gorgias, Airtable | Provides instant order details to Gorgias agents regardless of which channel the customer uses to inquire about their order | Medium |
| 16 | Voice of Customer Channel Analyzer | Cron (weekly) | Zendesk, Airtable, Slack | Compares support volume, satisfaction, and resolution metrics across channels to identify which channels need improvement | Medium |
| 17 | Video Support Session Scheduler | HTTP webhook | Zendesk, Gmail, Google Sheets | Schedules video support sessions for complex issues that benefit from screen sharing and creates calendar invitations | Medium |
| 18 | Channel Preference Tracker | Zendesk webhook | Zendesk, Airtable | Tracks each customer's preferred support channel based on historical usage and routes responses through that channel when possible | Medium |
| 19 | WhatsApp Business Catalog Integration | WhatsApp webhook | WhatsApp Business, Airtable, Zendesk | Handles product inquiries via WhatsApp by looking up product details from Airtable and responding with rich media catalog messages | High |
| 20 | Multi-Language Channel Router | Zendesk webhook | Zendesk, OpenAI | Routes tickets to language-specific support queues based on the detected language and the channel of origin | Medium |
| 21 | Facebook Messenger Support Connector | HTTP webhook | HTTP, Zendesk, Airtable | Connects Facebook Messenger conversations to the Zendesk ticketing system with automatic customer identification and threading | High |
| 22 | Channel Capacity Load Balancer | Cron (every 15 minutes) | Zendesk, Slack | Monitors real-time support volume per channel and recommends agent reallocation when one channel is overloaded | Medium |
| 23 | In-App Chat to Ticket Converter | HTTP webhook | Crisp, Zendesk | Converts in-app Crisp chat conversations to Zendesk tickets when the issue requires backend investigation or follow-up | Medium |
| 24 | Twilio IVR Call Routing Logger | Twilio webhook | Twilio, Airtable, Zendesk | Logs IVR menu selections and call routing decisions from Twilio for analysis and creates tickets for calls requiring follow-up | Medium |
| 25 | Omnichannel CSAT Normalizer | Cron (weekly) | Zendesk, Airtable, Google Sheets | Normalizes CSAT scores across channels accounting for response bias (chat tends higher, email tends lower) for fair comparison | Medium |
| 26 | Emergency Broadcast Multi-Channel Sender | HTTP webhook | Gmail, WhatsApp Business, Slack, Intercom | Sends emergency support communications (outage notices, security alerts) across all channels simultaneously | High |
| 27 | Front Shared Inbox to Zendesk Sync | Front webhook | Front, Zendesk | Syncs Front shared inbox conversations to Zendesk when formal ticket tracking is required while keeping Front as the agent interface | Medium |
| 28 | Customer Communication Preference Manager | HTTP webhook | Airtable, Zendesk | Manages customer communication preferences (opt-in/opt-out for channels, preferred contact times) and enforces them across all workflows | Medium |
| 29 | Support Channel Performance Benchmark | Cron (monthly) | Zendesk, Airtable, Google Sheets, Gmail | Generates monthly channel performance benchmarks comparing response time, resolution rate, and CSAT across all support channels | High |
| 30 | HelpScout Multi-Mailbox Router | HelpScout webhook | HelpScout, Slack | Routes conversations across multiple HelpScout mailboxes based on topic, language, and customer segment with overflow handling | Medium |

---

## Self-Service

Empower customers to find answers and resolve issues without contacting support. These workflows reduce ticket volume by guiding customers to the right resources proactively.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Smart Help Widget Content Updater | Cron (daily) | Zendesk, Notion, Airtable | Updates the in-app help widget with the most relevant articles based on current trending support topics and product changes | Medium |
| 2 | Self-Service Success Rate Tracker | Cron (daily) | Airtable, Google Sheets | Tracks self-service success rates by measuring help article views vs subsequent ticket creation to quantify deflection effectiveness | Medium |
| 3 | Password Reset Self-Service Flow | HTTP webhook | Airtable, Gmail | Manages the self-service password reset flow including token generation, email delivery, expiration handling, and completion confirmation | High |
| 4 | Account Settings Change Automator | HTTP webhook | Airtable, Gmail | Processes self-service account changes (email update, plan change, billing info) with verification and confirmation workflows | High |
| 5 | Order Status Self-Lookup Bot | HTTP webhook | Airtable, WhatsApp Business | Provides automated order status lookups via WhatsApp, giving customers real-time shipping and delivery information | Medium |
| 6 | Chatbot Fallback to Human Handoff | HTTP webhook | Crisp, Zendesk, Slack | Detects when a chatbot conversation is not resolving the customer's issue and smoothly hands off to a human agent with full context | High |
| 7 | Self-Service Portal Usage Analyzer | Cron (weekly) | Airtable, Google Sheets, Slack | Analyzes self-service portal usage patterns to identify which features are most used and which need better discoverability | Medium |
| 8 | Automated Troubleshooting Guide Router | HTTP webhook | Notion, Gmail | Routes customers to the correct troubleshooting guide based on their product, issue type, and answers to diagnostic questions | Medium |
| 9 | Status Page Update Automator | HTTP webhook | Slack, Gmail, Airtable | Automates status page updates when incidents are detected, keeping customers informed without manual intervention | Medium |
| 10 | Self-Service Onboarding Checklist Manager | HTTP webhook | Airtable, Gmail | Manages a self-guided onboarding checklist for new customers, sending milestone emails and offering help when progress stalls | Medium |
| 11 | Community Forum Auto-Moderator | Cron (every 30 minutes) | HTTP, OpenAI, Slack | Monitors community forum posts for spam, inappropriate content, and unanswered questions, taking appropriate automated actions | High |
| 12 | Billing Self-Service Portal Sync | HTTP webhook | Stripe, Airtable | Syncs billing information to a self-service portal so customers can view invoices, update payment methods, and manage subscriptions | Medium |
| 13 | Product Tour Trigger Based on Behavior | HTTP webhook | Airtable, Intercom | Triggers contextual product tours when customer behavior patterns suggest they are struggling with a feature | Medium |
| 14 | Self-Diagnostic Tool Results Processor | HTTP webhook | Airtable, Zendesk | Processes results from self-diagnostic tools and either provides an automated solution or creates a pre-populated support ticket | Medium |
| 15 | Knowledge Base Search Optimizer | Cron (weekly) | Notion, Airtable, OpenAI | Analyzes failed knowledge base searches to improve article titles, tags, and synonyms for better search results | Medium |
| 16 | Cancellation Self-Service Flow with Save Offers | HTTP webhook | Stripe, Airtable, Gmail | Manages the self-service cancellation flow with intelligent save offers (discounts, plan changes, pause options) based on customer value | High |
| 17 | Return and Exchange Self-Service Handler | HTTP webhook | Airtable, Gmail | Automates the return and exchange process for e-commerce customers including eligibility verification, label generation, and tracking | High |
| 18 | Self-Service Feedback Form Processor | HTTP webhook | Airtable, Slack | Processes self-service feedback form submissions, routes them to the appropriate team, and tracks response rates | Low |
| 19 | Automated Webinar Registration and Reminder | HTTP webhook | Airtable, Gmail | Manages self-service webinar registration for training sessions with confirmation emails, calendar invites, and reminder sequences | Medium |
| 20 | Interactive FAQ Builder from Ticket Data | Cron (monthly) | Zendesk, OpenAI, Notion | Builds an interactive FAQ with decision-tree navigation based on the most common ticket patterns from the previous month | High |
| 21 | Self-Service API Key Manager | HTTP webhook | Airtable, Gmail | Enables customers to generate, rotate, and revoke API keys through a self-service portal with proper security logging | High |
| 22 | Appointment Booking Self-Service | HTTP webhook | Airtable, Gmail, Google Sheets | Allows customers to book support appointments through a self-service interface with availability management and confirmation | Medium |
| 23 | Product Documentation Version Switcher | HTTP webhook | Notion, Airtable | Provides version-aware documentation that automatically shows content relevant to the customer's product version | Medium |
| 24 | Self-Service Data Export Handler | HTTP webhook | Airtable, Gmail | Processes customer data export requests through a self-service interface with verification, generation, and secure delivery | High |
| 25 | Chatbot Conversation Analytics | Cron (daily) | Airtable, Google Sheets, Slack | Analyzes chatbot conversations to identify common failure points, successful resolution patterns, and improvement opportunities | Medium |
| 26 | Self-Service Ticket Deflection Tracker | Cron (weekly) | Zendesk, Airtable, Slack | Measures ticket deflection achieved by self-service resources, calculating cost savings and identifying further deflection opportunities | Medium |

---

## Agent Productivity

Boost agent efficiency with automation that handles repetitive tasks, surfaces relevant information, and streamlines daily workflows. These workflows let agents focus on solving problems rather than administrative work.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Agent Morning Briefing | Cron (8 AM daily) | Zendesk, Slack | Sends each agent a personalized morning briefing with their assigned tickets, SLA deadlines, and any overnight escalations | Medium |
| 2 | One-Click Ticket Macro Executor | HTTP webhook | Zendesk, Slack | Enables agents to execute complex multi-step ticket macros (tag, assign, respond, set status) with a single Slack slash command | Medium |
| 3 | Customer Context Sidebar Auto-Loader | Zendesk webhook | Zendesk, Airtable, Intercom | Automatically loads relevant customer context (subscription details, recent interactions, health score) into the ticket sidebar when an agent opens a ticket | High |
| 4 | Agent Workload Dashboard Updater | Cron (every 30 minutes) | Zendesk, Google Sheets | Updates a real-time agent workload dashboard showing open tickets, average handle time, and queue depth per agent | Medium |
| 5 | Shift Handoff Report Generator | Cron (shift change times) | Zendesk, Slack | Generates a shift handoff report summarizing active tickets, pending escalations, and known issues for the incoming shift | Medium |
| 6 | Agent Performance Scoreboard | Cron (daily) | Zendesk, Google Sheets, Slack | Calculates and posts daily agent performance metrics including tickets closed, average reply time, and CSAT score to a team channel | Medium |
| 7 | Ticket Timer and Time Tracking | Zendesk webhook | Zendesk, Airtable | Tracks time spent on each ticket by monitoring agent activity, creating detailed time logs for staffing analysis and billing | Medium |
| 8 | Snooze and Reminder System | HTTP webhook | Zendesk, Slack | Allows agents to snooze tickets for a specified duration and receive Slack reminders when the snooze period expires | Medium |
| 9 | Bulk Reply Template Manager | HTTP webhook | Zendesk, Notion | Enables agents to search and apply reply templates from a centralized Notion library with variable substitution for customer details | Medium |
| 10 | Agent Availability Tracker | HTTP webhook | Slack, Google Sheets | Tracks agent availability status (available, busy, break, meeting) and adjusts ticket routing based on real-time availability | Medium |
| 11 | Quick Ticket Note Adder via Slack | Slack webhook | Slack, Zendesk | Allows agents to add internal notes to tickets directly from Slack without switching to the Zendesk interface | Low |
| 12 | Agent PTO and Schedule Manager | HTTP webhook | Google Sheets, Zendesk, Slack | Manages agent PTO requests, updates schedules, and automatically reassigns tickets when agents go on leave | High |
| 13 | Ticket Response Quality Checker | Zendesk webhook | Zendesk, OpenAI, Slack | Reviews agent draft responses for completeness, tone, and accuracy before they are sent, suggesting improvements when needed | High |
| 14 | Agent Onboarding Task Tracker | HTTP webhook | Airtable, Slack, Gmail | Manages the onboarding process for new support agents with a structured task list, mentor assignments, and progress tracking | Medium |
| 15 | Keyboard Shortcut Cheat Sheet Distributor | HTTP webhook | Notion, Gmail | Distributes updated keyboard shortcut and workflow efficiency tips to agents when new features are added to the support tools | Low |
| 16 | Agent Skill Matrix Updater | Cron (monthly) | Airtable, Zendesk | Updates each agent's skill matrix based on the types of tickets they successfully resolve, informing future routing decisions | Medium |
| 17 | Multi-Ticket Bulk Action Processor | HTTP webhook | Zendesk, Slack | Enables agents to perform bulk actions (close, reassign, tag, merge) on multiple tickets matching specified criteria | Medium |
| 18 | Agent Burnout Indicator Monitor | Cron (weekly) | Zendesk, Airtable, Slack | Monitors indicators of agent burnout including handle time increases, CSAT drops, and workload spikes, alerting management proactively | High |
| 19 | Support Tool Downtime Notifier | Cron (every 5 minutes) | HTTP, Slack | Monitors the health of support tools (Zendesk, Intercom, etc.) and immediately notifies agents on Slack when an outage is detected | Medium |
| 20 | Ticket Bookmark and Follow System | HTTP webhook | Zendesk, Airtable, Slack | Allows agents to bookmark interesting or educational tickets and receive notifications about their progress for learning purposes | Low |
| 21 | Agent Daily Goal Tracker | Cron (hourly) | Zendesk, Slack | Tracks each agent's progress toward daily goals (tickets resolved, first response time) and sends encouraging updates | Low |
| 22 | Cross-Training Ticket Router | Cron (daily) | Zendesk, Airtable | Routes a configurable percentage of tickets to agents in cross-training to expand their skill set while monitoring quality closely | High |
| 23 | Agent Feedback Request Automator | Cron (weekly) | Zendesk, Gmail | Requests feedback from agents about common pain points, tool issues, and process improvement suggestions on a weekly basis | Low |
| 24 | Ticket Draft Auto-Saver | Zendesk webhook | Zendesk, Airtable | Auto-saves agent draft responses periodically so work is not lost if the browser crashes or the session times out | Low |
| 25 | Support Queue Health Monitor | Cron (every 15 minutes) | Zendesk, Slack | Monitors overall queue health metrics (wait time, depth, agent utilization) and alerts when metrics cross warning thresholds | Medium |
| 26 | Agent Certification Tracker | Cron (monthly) | Airtable, Gmail, Slack | Tracks agent certifications, expiration dates, and continuing education requirements, sending renewal reminders automatically | Medium |

---

## Support Analytics

Measure, visualize, and report on every aspect of support operations. These workflows turn raw data into actionable insights for improving customer experience and team performance.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Daily Support Metrics Dashboard Updater | Cron (7 AM daily) | Zendesk, Google Sheets | Updates a comprehensive daily metrics dashboard with ticket volume, resolution rate, first reply time, and CSAT scores | Medium |
| 2 | Weekly Support Performance Report | Cron (Monday 8 AM) | Zendesk, Google Sheets, Gmail | Generates and emails a weekly performance report to the support leadership team with key metrics and week-over-week comparisons | Medium |
| 3 | Ticket Volume Forecaster | Cron (weekly) | Zendesk, Google Sheets | Forecasts ticket volume for the upcoming week based on historical patterns, seasonality, and known events to guide staffing decisions | High |
| 4 | First Contact Resolution Rate Tracker | Cron (daily) | Zendesk, Google Sheets | Calculates the first contact resolution (FCR) rate by identifying tickets resolved in a single agent interaction | Medium |
| 5 | Support Cost Per Ticket Calculator | Cron (monthly) | Zendesk, Google Sheets | Calculates the average cost per ticket incorporating agent salaries, tool costs, and overhead for budget planning | Medium |
| 6 | Ticket Category Trend Analyzer | Cron (weekly) | Zendesk, Google Sheets, Slack | Analyzes ticket category trends over time to identify emerging issues before they become major problems | Medium |
| 7 | Agent Utilization Report | Cron (weekly) | Zendesk, Google Sheets | Measures agent utilization rates (productive time vs available time) to optimize staffing and workload distribution | Medium |
| 8 | Customer Satisfaction Trend Report | Cron (monthly) | Zendesk, Airtable, Google Sheets, Gmail | Generates a monthly CSAT trend report with breakdowns by team, channel, category, and agent with actionable recommendations | High |
| 9 | Ticket Backlog Burndown Tracker | Cron (every 4 hours) | Zendesk, Google Sheets, Slack | Tracks the ticket backlog burndown rate and projects when the queue will be cleared at the current pace | Medium |
| 10 | Mean Time to Resolution Analyzer | Cron (weekly) | Zendesk, Google Sheets | Calculates MTTR segmented by ticket priority, category, team, and complexity to identify bottlenecks in the resolution process | Medium |
| 11 | Support Staffing Model Calculator | Cron (monthly) | Zendesk, Google Sheets | Builds a staffing model based on ticket volume trends, handle time averages, and target SLA compliance rates | High |
| 12 | Ticket Reopen Rate Analyzer | Cron (weekly) | Zendesk, Google Sheets, Slack | Tracks ticket reopen rates by agent, category, and resolution type to identify quality issues in ticket resolution | Medium |
| 13 | Channel Volume Distribution Report | Cron (weekly) | Zendesk, Intercom, Google Sheets | Reports on support volume distribution across channels (email, chat, phone, social) with trend analysis | Medium |
| 14 | Support ROI Calculator | Cron (quarterly) | Zendesk, Google Sheets, Gmail | Calculates the return on investment for support automation initiatives by comparing cost savings against investment | High |
| 15 | Peak Hours Analysis Report | Cron (weekly) | Zendesk, Google Sheets | Analyzes ticket submission and resolution patterns by hour and day to identify peak periods and optimize agent scheduling | Medium |
| 16 | Escalation Rate Trend Monitor | Cron (weekly) | Zendesk, Google Sheets, Slack | Tracks the percentage of tickets that require escalation over time and identifies trends by category and agent | Medium |
| 17 | Customer Segment Support Analysis | Cron (monthly) | Zendesk, Airtable, Google Sheets | Analyzes support metrics by customer segment (plan tier, industry, company size) to identify segment-specific patterns | High |
| 18 | Self-Service vs Agent Resolution Comparison | Cron (monthly) | Zendesk, Airtable, Google Sheets | Compares resolution rates, satisfaction, and cost between self-service and agent-assisted support for optimization | Medium |
| 19 | Support Team Capacity Planner | Cron (monthly) | Zendesk, Google Sheets, Slack | Plans team capacity for the upcoming month based on forecasted volume, planned PTO, and target service levels | High |
| 20 | Bug vs Feature Request Ratio Tracker | Cron (weekly) | Zendesk, Google Sheets, Slack | Tracks the ratio of bug reports to feature requests over time as an indicator of product quality and customer expectations | Low |
| 21 | Handle Time Distribution Analysis | Cron (weekly) | Zendesk, Google Sheets | Analyzes the distribution of ticket handle times to identify outliers and potential process improvements | Medium |
| 22 | Support Benchmark Comparison Report | Cron (quarterly) | Zendesk, Google Sheets, Gmail | Compares internal support metrics against industry benchmarks for companies of similar size and stage | Medium |
| 23 | Agent Ramp-Up Performance Tracker | Cron (weekly) | Zendesk, Airtable, Google Sheets | Tracks new agent performance during their ramp-up period comparing their metrics to team averages and expected benchmarks | Medium |
| 24 | Ticket Deflection Impact Report | Cron (monthly) | Zendesk, Airtable, Google Sheets | Measures the impact of each deflection initiative (KB articles, chatbot, self-service tools) on overall ticket volume | Medium |
| 25 | Monthly Executive Support Summary | Cron (1st of month) | Zendesk, Stripe, Google Sheets, Gmail | Generates a C-suite-ready executive summary covering support performance, customer sentiment, team productivity, and operational costs | High |
| 26 | Cohort-Based Support Analysis | Cron (monthly) | Zendesk, Airtable, Google Sheets | Analyzes support patterns by customer signup cohort to understand how support needs evolve with customer maturity | High |
| 27 | Real-Time Support Command Center Feed | Cron (every 5 minutes) | Zendesk, Google Sheets | Feeds a real-time command center display with live ticket queue depth, active chats, waiting times, and agent status | Medium |
| 28 | Support Impact on Retention Report | Cron (quarterly) | Zendesk, Stripe, Airtable, Google Sheets | Correlates support interactions with customer retention and churn to quantify the revenue impact of support quality | High |
| 29 | Agent Efficiency Score Calculator | Cron (weekly) | Zendesk, Google Sheets | Calculates a composite efficiency score for each agent combining tickets handled, quality metrics, and adherence to schedule | Medium |
| 30 | Support Operations Health Scorecard | Cron (weekly) | Zendesk, Google Sheets, Slack | Produces a weekly operations health scorecard with red/amber/green status indicators across all key support metrics | Medium |
| 31 | Predicted vs Actual Volume Accuracy Report | Cron (weekly) | Google Sheets, Slack | Compares predicted ticket volume from the forecasting model to actual volume and tracks forecast accuracy over time | Medium |

---

## Escalation & Routing

Route tickets to the right people at the right time with intelligent escalation rules. These workflows prevent bottlenecks and ensure critical issues reach decision-makers fast.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Skill-Based Ticket Router | Zendesk webhook | Zendesk, Airtable | Routes tickets to agents with the matching skill set (billing, technical, product, integrations) based on AI-classified ticket content | High |
| 2 | Priority-Based Escalation Engine | Zendesk webhook | Zendesk, Slack, Gmail | Escalates urgent and high-priority tickets through defined chains: agent to team lead (15 min), team lead to manager (30 min), manager to director (1 hour) | High |
| 3 | Customer Tier Routing System | Zendesk webhook | Zendesk, Airtable | Routes tickets to dedicated support pods based on customer tier (enterprise, growth, startup, free) with different SLA targets | Medium |
| 4 | Engineering Escalation Workflow | HTTP webhook | Zendesk, Slack, Notion | Escalates technical tickets to engineering with a structured bug report, reproduction steps, and customer impact assessment in Notion | High |
| 5 | Manager Override Escalation | HTTP webhook | Zendesk, Slack, Gmail | Enables customers to request manager involvement, creates an escalation ticket, and alerts the support manager immediately | Medium |
| 6 | Round-Robin Ticket Distributor | Zendesk webhook | Zendesk, Airtable | Distributes new tickets among available agents using a weighted round-robin algorithm accounting for current workload and skills | High |
| 7 | Timezone-Based Routing | Zendesk webhook | Zendesk, Airtable | Routes tickets to agents in the timezone closest to the customer for faster responses during business hours | Medium |
| 8 | Escalation SLA Enforcer | Cron (every 15 minutes) | Zendesk, Slack | Monitors escalated tickets for response from the escalation target and re-escalates if the escalation SLA is not met | Medium |
| 9 | Executive Complaint Handler | Zendesk webhook | Zendesk, Slack, Gmail | Detects complaints from executive-level contacts (CEO, CTO, VP) and routes them to senior support leadership with immediate Slack notification | High |
| 10 | Product-Specific Team Router | Zendesk webhook | Zendesk, Airtable | Routes tickets to product-specific support teams (payments, API, mobile, integrations) based on the product area identified in the ticket | Medium |
| 11 | Overflow Queue Manager | Cron (every 15 minutes) | Zendesk, Slack | Detects when a team's queue exceeds capacity and routes overflow tickets to backup agents or partner teams with appropriate context | Medium |
| 12 | Escalation Reason Tracker | Zendesk webhook | Zendesk, Airtable | Tracks reasons for every escalation (complexity, authority, knowledge, SLA breach) to identify systemic issues and training needs | Medium |
| 13 | VIP Customer Direct-to-Senior Router | Zendesk webhook | Zendesk, Airtable, Slack | Bypasses the standard queue for VIP customers and routes their tickets directly to senior agents with a Slack notification to the account team | Medium |
| 14 | Legal and Compliance Escalation | Zendesk webhook | Zendesk, Slack, Gmail | Detects tickets with legal implications (data requests, privacy concerns, regulatory inquiries) and escalates to the legal team | High |
| 15 | Billing Dispute Escalation Path | Zendesk webhook | Zendesk, Slack, Airtable | Routes billing disputes through a specialized escalation path: support agent to billing team to finance manager to CFO based on dispute amount | High |
| 16 | After-Hours Escalation Handler | Zendesk webhook | Zendesk, Twilio, Slack | Handles urgent tickets received after hours by sending SMS alerts to on-call agents and creating a Slack incident channel | High |
| 17 | Escalation De-Escalation Workflow | Zendesk webhook | Zendesk, Airtable | Provides a structured de-escalation path when an escalated issue is resolved at a lower level, updating all tracking records | Medium |
| 18 | Cross-Team Collaboration Router | HTTP webhook | Zendesk, Slack, Notion | Routes tickets requiring input from multiple teams (engineering + design, or sales + support) creating a shared Slack thread for collaboration | High |
| 19 | Auto-Escalation for Negative Sentiment | Zendesk webhook | Zendesk, OpenAI, Slack | Automatically escalates tickets when AI detects escalating negative sentiment in customer replies before the customer explicitly requests escalation | High |
| 20 | Geographic Region Router | Zendesk webhook | Zendesk, Airtable | Routes tickets to region-specific support teams based on the customer's geographic location for localized support | Medium |
| 21 | Escalation History and Pattern Reporter | Cron (weekly) | Zendesk, Airtable, Google Sheets, Slack | Reports on escalation patterns including volume, reasons, resolution rates, and time-to-resolve at each escalation level | Medium |
| 22 | Security Incident Escalation Pipeline | Zendesk webhook | Zendesk, Slack, Gmail, Notion | Detects potential security incidents in support tickets and triggers the security incident response workflow with proper documentation | High |
| 23 | Customer Success to Support Handoff | HTTP webhook | Airtable, Zendesk, Slack | Manages the handoff when a customer success manager routes a technical issue to the support team with full account context | Medium |
| 24 | Churn Risk Escalation to Retention Team | Cron (daily) | Airtable, Zendesk, Slack | Identifies tickets from customers flagged as churn risks and routes them to the retention team with customer health data | Medium |
| 25 | Escalation Approval Gate | HTTP webhook | Zendesk, Slack | Requires team lead approval before certain escalation types proceed, preventing unnecessary escalations while enabling legitimate ones | Medium |
| 26 | Partner and Integration Support Router | Zendesk webhook | Zendesk, Airtable | Routes tickets related to partner integrations to the correct partner support team or internal integration specialist | Medium |

---

## Quality Assurance

Maintain and improve the quality of support interactions through automated reviews, calibration, and coaching. These workflows build a culture of continuous improvement.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Random Ticket QA Sampler | Cron (daily) | Zendesk, Airtable, Slack | Selects a random sample of resolved tickets for QA review, assigns them to reviewers, and tracks completion of reviews | Medium |
| 2 | AI-Assisted Quality Scoring | Zendesk webhook | Zendesk, OpenAI, Airtable | Scores every resolved ticket across quality dimensions (accuracy, tone, completeness, timeliness) using OpenAI analysis | High |
| 3 | QA Review Assignment Distributor | Cron (weekly) | Airtable, Slack | Distributes QA review assignments evenly among quality reviewers ensuring each agent gets reviewed proportionally | Medium |
| 4 | Agent Coaching Session Scheduler | Cron (monthly) | Airtable, Gmail, Google Sheets | Schedules one-on-one coaching sessions based on QA results, preparing talking points from recent review data | Medium |
| 5 | Quality Trend Dashboard Updater | Cron (weekly) | Airtable, Google Sheets | Updates a quality trend dashboard showing scores by agent, team, category, and time period with improvement trajectories | Medium |
| 6 | Critical Error Alert System | Zendesk webhook | Zendesk, OpenAI, Slack | Detects critical quality errors (wrong information, policy violations, inappropriate tone) in real time and alerts the QA team | High |
| 7 | QA Calibration Session Preparer | Cron (monthly) | Airtable, Slack, Gmail | Prepares monthly QA calibration sessions by selecting sample tickets, collecting pre-ratings from all reviewers, and identifying scoring discrepancies | High |
| 8 | Customer Complaint Root Cause Tracker | HTTP webhook | Zendesk, Airtable, Slack | Categorizes customer complaints by root cause (product, process, people, policy) and tracks remediation efforts | Medium |
| 9 | Response Template Quality Auditor | Cron (monthly) | Notion, OpenAI | Reviews canned responses and macros for accuracy, clarity, and alignment with current policies, flagging outdated ones for update | Medium |
| 10 | Agent Quality Score Trend Reporter | Cron (weekly) | Airtable, Gmail | Sends each agent a private weekly report of their quality scores with trend data and specific areas for improvement | Medium |
| 11 | New Agent QA Intensive Tracker | Zendesk webhook | Zendesk, Airtable, Slack | Applies intensive QA review (100% of tickets) for new agents during their first 30 days with rapid feedback cycles | High |
| 12 | QA Dispute Resolution Workflow | HTTP webhook | Airtable, Slack | Manages disputes when agents disagree with QA scores, routing them through a structured review and resolution process | Medium |
| 13 | Support Policy Compliance Checker | Cron (daily) | Zendesk, OpenAI, Airtable | Scans resolved tickets for policy compliance violations (unauthorized discounts, incorrect refund handling, data sharing) | High |
| 14 | Quality-Based Bonus Calculator | Cron (monthly) | Airtable, Google Sheets | Calculates quality-based bonus eligibility for agents using a weighted combination of CSAT, QA scores, and productivity metrics | Medium |
| 15 | Peer Review Assignment System | Cron (weekly) | Airtable, Slack | Assigns peer review pairs for cross-team learning, distributing sample tickets and collecting structured feedback | Medium |
| 16 | QA Report for Leadership | Cron (monthly) | Airtable, Google Sheets, Gmail | Generates a monthly quality assurance report for support leadership with team scores, trends, top performers, and improvement areas | High |
| 17 | First Contact Quality Analyzer | Cron (weekly) | Zendesk, OpenAI, Airtable | Analyzes the quality of first contact interactions specifically, since these have the highest impact on customer satisfaction | Medium |
| 18 | Knowledge Accuracy Verifier | Cron (weekly) | Zendesk, Notion, OpenAI | Cross-references agent responses with knowledge base articles to verify that agents are providing accurate, up-to-date information | High |
| 19 | Tone and Empathy Scorer | Zendesk webhook | Zendesk, OpenAI, Airtable | Evaluates every agent response for appropriate tone and empathy using OpenAI, tracking scores over time for coaching purposes | Medium |
| 20 | QA Improvement Action Tracker | HTTP webhook | Airtable, Slack | Tracks improvement actions assigned during coaching sessions and monitors completion rates and effectiveness | Medium |
| 21 | Escalated Ticket Post-Mortem Generator | Zendesk webhook | Zendesk, OpenAI, Notion | Generates a post-mortem report for every escalated ticket analyzing what could have been done differently at each stage | Medium |

---

## Getting Started

### Prerequisites

- **n8n instance** (self-hosted or n8n Cloud) running version 1.0 or later
- **Credentials** configured in n8n for each integration you plan to use
- **Helpdesk platform** account (Zendesk, Freshdesk, Intercom, HelpScout, or Gorgias) with API access enabled
- **OpenAI API key** (if using AI-powered workflows)
- **Slack workspace** with a dedicated support automation channel

### Quick Start

1. **Choose a workflow** from the category tables above that addresses your most pressing support challenge.
2. **Import the workflow** JSON file into your n8n instance.
3. **Configure credentials** by connecting the required integrations listed in the workflow's Integrations column.
4. **Set up triggers** -- update cron schedules to match your timezone, configure webhook URLs, or connect platform webhooks as needed.
5. **Test with sample data** before enabling production triggers. Use n8n's manual execution feature to verify each step produces the expected output.
6. **Enable the workflow** once testing is complete.

### Tips

- Start with Ticket Management and Escalation & Routing workflows as they form the foundation for all other categories.
- AI-powered workflows require an OpenAI API key. Start with the lower-cost models (GPT-3.5 Turbo) for classification tasks and upgrade to GPT-4 for complex analysis tasks.
- Set up a dedicated Slack channel (e.g., `#support-automation`) for all automated notifications so they do not clutter primary support channels.
- Many workflows use Airtable as a tracking and analytics layer. Create a dedicated Airtable base for support automation with tables for tickets, feedback, SLAs, and quality scores.
- Test escalation workflows thoroughly before going live to ensure notifications reach the right people without generating alert fatigue.
- Review and customize all thresholds (SLA timers, sentiment scores, workload limits) to match your team's specific operational targets.

### Folder Structure

```
customer-support/
├── README.md                      # This file
├── ticket-management/             # Workflow JSON files for ticket operations
├── ai-powered-support/            # Workflow JSON files for AI automation
├── knowledge-base/                # Workflow JSON files for KB management
├── customer-feedback/             # Workflow JSON files for feedback collection
├── sla-management/                # Workflow JSON files for SLA enforcement
├── multi-channel-support/         # Workflow JSON files for channel unification
├── self-service/                  # Workflow JSON files for self-service automation
├── agent-productivity/            # Workflow JSON files for agent tools
├── support-analytics/             # Workflow JSON files for reporting
├── escalation-routing/            # Workflow JSON files for routing logic
└── quality-assurance/             # Workflow JSON files for QA processes
```

---

## Contributing

To add a new workflow to this collection:

1. Create the workflow in n8n and test it thoroughly.
2. Export the workflow as a JSON file.
3. Place it in the appropriate subcategory folder.
4. Add an entry to the relevant table in this README with all columns filled in.
5. Submit a pull request with a description of what the workflow does and which integrations it requires.

---

## License

These workflows are provided as-is for educational and operational use. Adapt them to your specific business requirements and always test thoroughly before deploying to production environments.
