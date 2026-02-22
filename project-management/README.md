# Project Management Automation Workflows

A comprehensive collection of **250+ n8n workflow automations** for project management. These workflows integrate with leading PM tools to automate task creation, sprint management, time tracking, resource allocation, status reporting, and cross-team collaboration.

> **Complexity Levels:** Beginner | Intermediate | Advanced | Expert

---

## Table of Contents

1. [Task Automation](#task-automation)
2. [Sprint & Agile](#sprint--agile)
3. [Time Tracking](#time-tracking)
4. [Resource Management](#resource-management)
5. [Status Reporting](#status-reporting)
6. [Documentation](#documentation)
7. [Cross-Team Collaboration](#cross-team-collaboration)
8. [Risk & Issue Management](#risk--issue-management)
9. [Portfolio Management](#portfolio-management)
10. [Meeting Management](#meeting-management)

---

## Task Automation

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Auto-Create Task from Email | Incoming email | Gmail, Asana | Parses inbound emails and creates Asana tasks with subject as title and body as description | Beginner |
| 2 | Slack Message to Jira Ticket | Slack emoji reaction | Slack, Jira | Creates a Jira issue when a specific emoji reaction is added to a Slack message | Beginner |
| 3 | GitHub Issue to Trello Card | GitHub webhook | GitHub, Trello | Syncs new GitHub issues as Trello cards in the appropriate board and list | Beginner |
| 4 | Recurring Task Generator | Cron schedule | Todoist, Slack | Creates recurring tasks in Todoist on a configurable schedule and notifies via Slack | Beginner |
| 5 | Task Priority Auto-Escalation | Cron (hourly) | Jira, Slack | Escalates priority of Jira tasks that have been unassigned for more than 48 hours | Intermediate |
| 6 | Multi-Tool Task Sync | Webhook | Asana, Trello, Jira | Bi-directional sync of tasks between Asana, Trello, and Jira in real time | Advanced |
| 7 | Smart Task Assignment | New task created | ClickUp, Slack | Auto-assigns tasks to team members based on workload and skill tags in ClickUp | Intermediate |
| 8 | Overdue Task Reminder | Cron (daily 9 AM) | Monday.com, Slack | Sends daily Slack reminders for overdue tasks on Monday.com boards | Beginner |
| 9 | Task Dependency Chain Creator | Webhook | Asana, Asana | Automatically creates dependent subtasks when a parent task is created in Asana | Intermediate |
| 10 | Notion Database to Linear Issue | Notion update | Notion, Linear | Converts Notion database entries marked as "Ready for Dev" into Linear issues | Intermediate |
| 11 | Voice Note to Task | Webhook | Google Speech-to-Text, Todoist | Transcribes voice memos and creates structured tasks in Todoist | Advanced |
| 12 | Task Blocker Detection | Cron (every 4 hours) | Jira, Slack, Teams | Identifies blocked tasks in Jira and alerts relevant stakeholders on Slack and Teams | Intermediate |
| 13 | Auto-Close Stale Tasks | Cron (weekly) | Asana, Gmail | Closes tasks inactive for 30+ days and notifies assignees via email | Beginner |
| 14 | Bulk Task Import from CSV | Webhook (file upload) | Google Sheets, ClickUp | Imports tasks from a CSV/Google Sheet into ClickUp with full field mapping | Intermediate |
| 15 | Task SLA Monitor | Cron (every 30 min) | Jira, PagerDuty, Slack | Monitors Jira task SLA compliance and triggers PagerDuty alerts on breaches | Advanced |
| 16 | Cross-Project Task Cloner | Webhook | Monday.com, Monday.com | Clones task templates across Monday.com projects with custom field mapping | Intermediate |
| 17 | AI Task Description Enhancer | Task created | Jira, OpenAI, Jira | Uses AI to enhance task descriptions with acceptance criteria and technical details | Advanced |
| 18 | Subtask Auto-Generator | Task created | Asana, OpenAI, Asana | Generates subtask breakdowns for new Asana tasks using AI analysis of the description | Advanced |
| 19 | Task Completion Celebration | Task completed | ClickUp, Slack | Posts celebratory messages in Slack when milestone tasks are completed in ClickUp | Beginner |
| 20 | Form Submission to Task | Google Forms | Google Forms, Trello, Slack | Converts form responses into Trello cards and notifies the team on Slack | Beginner |
| 21 | Task Reassignment on OOO | Calendar event | Google Calendar, Jira, Slack | Reassigns Jira tasks when a team member sets an out-of-office calendar event | Intermediate |
| 22 | Duplicate Task Detector | Task created | Asana, Asana, Slack | Detects potential duplicate tasks in Asana using title similarity and alerts creators | Intermediate |
| 23 | Task Label Auto-Tagger | Task created | Linear, OpenAI, Linear | Automatically tags Linear issues with labels based on AI analysis of the description | Intermediate |
| 24 | Client Request to Task Pipeline | Email received | Gmail, ClickUp, Slack | Routes client email requests into ClickUp tasks with priority classification | Intermediate |
| 25 | Task Aging Report | Cron (weekly Monday) | Jira, Google Sheets, Slack | Generates a weekly report of task aging metrics and shares via Slack | Intermediate |
| 26 | Kanban WIP Limit Enforcer | Task moved | Trello, Slack | Alerts when Trello column WIP limits are exceeded and blocks further card moves | Intermediate |
| 27 | Task Template Instantiator | Slash command | Slack, Asana | Creates pre-defined task templates in Asana triggered by Slack slash commands | Beginner |
| 28 | Batch Task Status Updater | Google Sheets update | Google Sheets, Monday.com | Bulk updates Monday.com task statuses from a Google Sheets tracking matrix | Intermediate |
| 29 | Task Handoff Automation | Status change | Jira, Jira, Slack | Automates task handoff between teams when Jira status transitions occur | Intermediate |
| 30 | Smart Task Scheduling | Task created | ClickUp, Google Calendar | Auto-schedules tasks in Google Calendar based on estimated effort and deadlines | Advanced |
| 31 | Customer Feedback to Task | Webhook | Typeform, Notion, Slack | Routes customer feedback from Typeform into prioritized Notion task databases | Intermediate |
| 32 | Sprint Spillover Handler | Sprint end event | Jira, Jira, Slack | Automatically moves incomplete sprint tasks to the next sprint and notifies the team | Intermediate |
| 33 | Task Workload Balancer | Cron (daily) | Asana, Asana, Slack | Redistributes tasks among team members to balance workloads evenly | Advanced |
| 34 | External Dependency Tracker | Cron (every 6 hours) | Jira, Slack, Email | Monitors tasks with external dependencies and sends reminders to external contacts | Intermediate |
| 35 | Task Approval Workflow | Status change | Monday.com, Slack, Monday.com | Routes tasks through a multi-stage approval process with Slack notifications | Advanced |
| 36 | PR Merge to Task Completion | GitHub webhook | GitHub, Jira, Slack | Automatically marks Jira tasks as done when linked pull requests are merged | Intermediate |
| 37 | Task Cost Estimator | Task created | ClickUp, Google Sheets | Calculates estimated task costs based on assignee rates and effort hours | Intermediate |

---

## Sprint & Agile

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 38 | Sprint Auto-Creation | Cron (bi-weekly) | Jira, Jira, Slack | Creates new sprints in Jira on a bi-weekly cadence with standard naming conventions | Beginner |
| 39 | Sprint Planning Board Setup | Webhook | Monday.com, Monday.com, Slack | Prepares Monday.com boards for sprint planning with templates and backlog items | Intermediate |
| 40 | Backlog Grooming Reminder | Cron (weekly Thursday) | Jira, Slack | Sends backlog grooming reminders with unestimated story counts to the team | Beginner |
| 41 | Sprint Velocity Calculator | Sprint completed | Jira, Google Sheets, Slack | Calculates sprint velocity metrics and updates the tracking spreadsheet | Intermediate |
| 42 | Burndown Chart Generator | Cron (daily) | Jira, Google Sheets, Slack | Generates daily burndown chart data from Jira and posts snapshots to Slack | Intermediate |
| 43 | Story Point Auto-Estimator | Issue created | Jira, OpenAI, Jira | Uses AI to suggest story point estimates based on issue description complexity | Advanced |
| 44 | Sprint Retrospective Collector | Sprint completed | Jira, Google Forms, Slack | Creates retrospective feedback forms and distributes to sprint team members | Intermediate |
| 45 | Definition of Done Checker | Status change | Jira, Jira, Slack | Validates that tasks meet the Definition of Done before allowing sprint completion | Intermediate |
| 46 | Sprint Goal Tracker | Cron (daily) | ClickUp, Slack | Monitors sprint goal progress and sends daily standup summaries to Slack | Beginner |
| 47 | Agile Metrics Dashboard Updater | Cron (daily) | Jira, Google Sheets, Google Data Studio | Updates agile metrics dashboards with lead time, cycle time, and throughput data | Advanced |
| 48 | Epic Progress Aggregator | Cron (every 4 hours) | Jira, Jira, Slack | Aggregates child issue progress to update epic completion percentages | Intermediate |
| 49 | Sprint Capacity Planner | Sprint start | Jira, Google Calendar, Google Sheets | Calculates sprint capacity based on team availability and calendar events | Advanced |
| 50 | Kanban Flow Metrics | Cron (daily) | Trello, Google Sheets | Tracks cumulative flow diagrams and cycle time metrics from Trello boards | Intermediate |
| 51 | Release Planning Automation | Webhook | Jira, Confluence, Slack | Generates release notes from completed sprint items and publishes to Confluence | Advanced |
| 52 | Scrum Board Cleanup | Sprint completed | Jira, Jira | Archives completed sprint boards and resets columns for the next iteration | Beginner |
| 53 | Daily Standup Bot | Cron (daily 9:30 AM) | Slack, Jira, Slack | Collects async standup updates via Slack and summarizes with Jira ticket links | Intermediate |
| 54 | Sprint Health Score | Cron (daily) | Jira, Google Sheets, Slack | Computes sprint health score based on scope changes, blockers, and velocity | Advanced |
| 55 | User Story Splitter | Webhook | Jira, OpenAI, Jira | AI-powered splitting of large user stories into smaller, estimable pieces | Advanced |
| 56 | Sprint Commitment Report | Sprint start | Jira, Google Sheets, Email | Generates sprint commitment reports with story details and sends to stakeholders | Intermediate |
| 57 | Impediment Escalation | Webhook | Jira, Slack, PagerDuty | Auto-escalates sprint impediments that remain unresolved for more than 24 hours | Intermediate |
| 58 | Cross-Team Sprint Sync | Cron (daily) | Jira, Jira, Slack | Synchronizes dependent items across multiple team sprints and flags conflicts | Advanced |
| 59 | Sprint Review Deck Generator | Sprint completed | Jira, Google Slides, Slack | Auto-generates sprint review presentation slides from completed sprint items | Advanced |
| 60 | Acceptance Criteria Validator | Status change | Jira, Jira, Slack | Ensures all acceptance criteria are checked off before tasks move to done | Intermediate |
| 61 | Agile Coach Bot | Cron (weekly) | Jira, Slack, OpenAI | Provides weekly AI-generated agile coaching tips based on team metrics patterns | Advanced |
| 62 | Feature Flag Sprint Tracker | Webhook | LaunchDarkly, Jira, Slack | Tracks feature flags tied to sprint items and alerts on stale flags post-release | Intermediate |
| 63 | Sprint Scope Change Logger | Issue updated | Jira, Google Sheets, Slack | Logs every scope change mid-sprint with justification and impact analysis | Intermediate |
| 64 | Refinement Session Prep | Cron (weekly Tuesday) | Jira, Confluence, Slack | Prepares refinement session agendas from highest-priority unrefined backlog items | Intermediate |
| 65 | Story Mapping Sync | Notion update | Notion, Jira | Syncs user story maps from Notion boards into Jira epics and stories | Intermediate |
| 66 | Sprint Demo Scheduler | Sprint nearing end | Jira, Google Calendar, Slack | Auto-schedules sprint demo meetings and invites stakeholders 2 days before sprint end | Intermediate |
| 67 | Velocity Trend Alerter | Sprint completed | Jira, Google Sheets, Slack | Alerts managers when sprint velocity drops below the rolling 3-sprint average | Intermediate |

---

## Time Tracking

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 68 | Auto-Start Timer on Task Assignment | Task assigned | Jira, Toggl | Automatically starts a Toggl timer when a Jira task is assigned to you | Beginner |
| 69 | Missing Timesheet Reminder | Cron (Friday 4 PM) | Harvest, Slack | Sends Slack reminders to team members who haven't logged hours this week | Beginner |
| 70 | Time Entry to Invoice Line | Time entry created | Toggl, QuickBooks, Slack | Converts completed Toggl time entries into QuickBooks invoice line items | Intermediate |
| 71 | Daily Time Summary | Cron (daily 6 PM) | Clockify, Slack | Posts personal daily time tracking summaries to each team member via Slack DM | Beginner |
| 72 | Overtime Alert System | Time entry created | Harvest, Slack, Email | Alerts managers when team members exceed weekly hour thresholds | Intermediate |
| 73 | Project Budget Time Monitor | Cron (daily) | Toggl, Google Sheets, Slack | Tracks time spent vs. budget per project and warns when 80% of budget is consumed | Intermediate |
| 74 | Timesheet Approval Workflow | Timesheet submitted | Harvest, Slack, Harvest | Routes timesheets through manager approval with Slack notification buttons | Intermediate |
| 75 | Calendar to Time Entry Sync | Calendar event ended | Google Calendar, Clockify | Creates Clockify time entries from completed Google Calendar meeting events | Beginner |
| 76 | Billable vs Non-Billable Report | Cron (weekly) | Toggl, Google Sheets, Slack | Generates weekly billable vs. non-billable hour breakdowns per team member | Intermediate |
| 77 | Time Estimate vs Actual Tracker | Task completed | Jira, Harvest, Google Sheets | Compares estimated vs actual hours when tasks are completed and logs variances | Intermediate |
| 78 | Multi-Client Time Splitter | Cron (daily) | Clockify, Google Sheets | Splits shared meeting times across multiple client projects proportionally | Advanced |
| 79 | Idle Time Detector | Cron (every 2 hours) | Toggl, Slack | Detects running timers with no activity for 2+ hours and prompts to stop or continue | Beginner |
| 80 | Monthly Utilization Report | Cron (monthly 1st) | Harvest, Google Sheets, Email | Calculates monthly team utilization rates and emails executive summary reports | Intermediate |
| 81 | Time Tracking Leaderboard | Cron (weekly Friday) | Clockify, Slack | Posts a fun weekly leaderboard of most productive team members to Slack | Beginner |
| 82 | Automatic Break Reminder | Cron (every 90 min) | Toggl, Slack | Sends break reminders when continuous work sessions exceed 90 minutes | Beginner |
| 83 | Client Reporting Time Export | Cron (monthly) | Harvest, Google Sheets, Gmail | Exports monthly client-specific time reports and emails formatted summaries | Intermediate |
| 84 | Cross-Platform Time Consolidator | Cron (daily) | Toggl, Clockify, Harvest, Google Sheets | Consolidates time entries from multiple tracking tools into a unified Google Sheet | Advanced |
| 85 | Meeting Cost Calculator | Calendar event ended | Google Calendar, Google Sheets, Slack | Calculates the cost of each meeting based on attendee hourly rates and posts to Slack | Intermediate |
| 86 | Sprint Time Allocation Report | Sprint completed | Jira, Toggl, Google Sheets | Breaks down time allocation per sprint category: dev, QA, meetings, planning | Intermediate |
| 87 | Task Timer Auto-Stop on Status Change | Status change | Jira, Toggl | Stops active Toggl timers when Jira tasks move to a non-active status | Beginner |

---

## Resource Management

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 88 | Team Availability Dashboard | Cron (daily 8 AM) | Google Calendar, Google Sheets, Slack | Generates a daily team availability overview combining calendar and PTO data | Intermediate |
| 89 | Resource Conflict Detector | Task assigned | Jira, Google Calendar, Slack | Detects scheduling conflicts when team members are double-booked on tasks | Intermediate |
| 90 | New Hire Onboarding Task Creator | Webhook | BambooHR, Asana, Slack | Creates onboarding task lists in Asana when new employees are added to BambooHR | Intermediate |
| 91 | Skill Matrix Auto-Updater | Task completed | Jira, Google Sheets | Updates team skill matrices based on completed task categories and technologies | Intermediate |
| 92 | Capacity Forecasting | Cron (weekly) | Google Calendar, Jira, Google Sheets | Forecasts team capacity 4 weeks ahead using calendar events and planned PTO | Advanced |
| 93 | PTO Impact Analyzer | Calendar event created | Google Calendar, Jira, Slack | Analyzes impact of PTO requests on active sprint commitments and project deadlines | Advanced |
| 94 | Contractor Timesheet Processor | Cron (bi-weekly) | Harvest, Google Sheets, Gmail | Processes contractor timesheets and generates payment approval summaries | Intermediate |
| 95 | Team Workload Heatmap | Cron (daily) | Asana, Google Sheets | Generates a workload heatmap showing over/under-allocated team members | Intermediate |
| 96 | Resource Request Workflow | Slack command | Slack, Google Sheets, Email | Allows managers to request additional resources through a structured Slack workflow | Intermediate |
| 97 | Bench Time Tracker | Cron (daily) | Jira, Google Calendar, Google Sheets | Tracks team members without active project assignments and reports bench time | Intermediate |
| 98 | Cross-Project Resource Sharing | Webhook | Monday.com, Monday.com, Slack | Manages shared resources across projects with conflict detection and notifications | Advanced |
| 99 | Skill Gap Identifier | Cron (quarterly) | Jira, Google Sheets, Slack | Identifies team skill gaps based on upcoming project requirements vs. current skills | Advanced |
| 100 | Holiday Calendar Sync | Cron (yearly) | Google Calendar, Slack, Notion | Syncs public holiday calendars across team locations and updates resource planning | Beginner |
| 101 | Resource Utilization Optimizer | Cron (weekly) | Harvest, Jira, Google Sheets | Recommends resource reallocation based on utilization rates and project priority | Expert |
| 102 | Team Growth Planner | Cron (monthly) | Google Sheets, Jira, Email | Projects staffing needs based on backlog growth trends and velocity data | Advanced |
| 103 | Freelancer Availability Tracker | Cron (weekly) | Notion, Slack | Tracks freelancer availability windows and matches them to upcoming project needs | Intermediate |
| 104 | Department Budget Tracker | Cron (monthly) | Google Sheets, Harvest, Slack | Monitors department resource budgets against actual spending and flags overruns | Intermediate |
| 105 | On-Call Rotation Manager | Cron (weekly) | Google Sheets, PagerDuty, Slack | Rotates on-call schedules, updates PagerDuty, and notifies team via Slack | Intermediate |
| 106 | Offboarding Task Automation | Webhook | BambooHR, Jira, Slack, Google Workspace | Creates offboarding checklists and revokes access when employees leave | Advanced |
| 107 | Role-Based Task Router | Task created | ClickUp, ClickUp, Slack | Routes new tasks to appropriate team members based on role tags and availability | Intermediate |
| 108 | External Vendor Resource Tracker | Cron (weekly) | Google Sheets, Slack, Email | Tracks vendor resource allocations and sends weekly status updates to vendors | Intermediate |
| 109 | Team Mood Pulse | Cron (bi-weekly Friday) | Slack, Google Sheets | Collects anonymous team mood surveys via Slack and tracks trends over time | Beginner |
| 110 | Resource Allocation Matrix | Cron (weekly) | Jira, Google Sheets, Slack | Generates a resource allocation matrix showing percentage commitment per project | Intermediate |
| 111 | Skills-Based Auto-Assignment | Task created | Linear, Google Sheets, Linear | Assigns new issues to team members based on a skills database and current load | Advanced |
| 112 | Training Request Workflow | Slack command | Slack, Google Sheets, Email | Processes team training requests with budget checks and manager approvals | Intermediate |

---

## Status Reporting

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 113 | Daily Project Status Digest | Cron (daily 5 PM) | Jira, Slack | Compiles daily project status from Jira metrics and posts a formatted Slack summary | Intermediate |
| 114 | Weekly Stakeholder Report | Cron (weekly Friday) | Jira, Google Slides, Gmail | Generates weekly status slides with charts and emails them to stakeholders | Advanced |
| 115 | Automated RAG Status (Red/Amber/Green) | Cron (daily) | Jira, Google Sheets, Slack | Calculates project RAG status based on budget, timeline, and scope metrics | Advanced |
| 116 | Sprint Progress Broadcaster | Cron (daily 10 AM) | Jira, Slack, Teams | Broadcasts sprint progress percentages to both Slack and Microsoft Teams channels | Beginner |
| 117 | Milestone Achievement Notifier | Task completed | Asana, Slack, Email | Announces project milestone completions to stakeholders via Slack and email | Beginner |
| 118 | Blocked Items Dashboard | Cron (every 4 hours) | Jira, Google Sheets, Slack | Maintains a live dashboard of all blocked items with blocker age and owner | Intermediate |
| 119 | Executive Summary Generator | Cron (weekly) | Jira, OpenAI, Google Docs, Email | Uses AI to generate executive project summaries from raw Jira data | Expert |
| 120 | Client-Facing Status Page | Cron (daily) | ClickUp, Notion | Updates a client-facing Notion status page with sanitized project progress data | Intermediate |
| 121 | Cross-Project Status Aggregator | Cron (daily) | Monday.com, Google Sheets, Slack | Aggregates status across all active projects into a single portfolio-level view | Advanced |
| 122 | Change Log Generator | Status change | Jira, Confluence | Auto-generates changelog entries in Confluence when Jira issues are resolved | Intermediate |
| 123 | KPI Tracker Automation | Cron (daily) | Google Sheets, Jira, Slack | Tracks and updates project KPIs (velocity, defect rate, etc.) in a central sheet | Intermediate |
| 124 | Team Standup Summarizer | Slack messages | Slack, OpenAI, Slack | Summarizes async standup messages using AI and posts a digest to a summary channel | Advanced |
| 125 | Budget Burn Rate Report | Cron (weekly) | Harvest, Google Sheets, Slack | Calculates project budget burn rate and forecasts remaining runway | Intermediate |
| 126 | Dependency Status Tracker | Cron (daily) | Jira, Google Sheets, Slack | Tracks cross-team dependencies with status updates and at-risk item highlighting | Intermediate |
| 127 | Quarterly Business Review Prep | Cron (quarterly) | Jira, Google Sheets, Google Slides | Auto-generates QBR presentation data including velocity trends and delivery metrics | Expert |
| 128 | Release Readiness Dashboard | Cron (daily) | Jira, GitHub, Google Sheets | Monitors release readiness: open bugs, test coverage, code review status | Advanced |
| 129 | Custom Report Builder | Webhook | Jira, Google Sheets, Gmail | Generates custom project reports based on configurable parameters and email recipients | Intermediate |
| 130 | Team Performance Metrics | Cron (monthly) | Jira, Harvest, Google Sheets | Calculates team performance metrics: throughput, quality, and predictability | Advanced |
| 131 | Status Update Reminder | Cron (weekly Wednesday) | Slack, Google Sheets | Reminds project leads to submit weekly status updates and tracks submission rates | Beginner |
| 132 | Incident Impact Reporter | Webhook | PagerDuty, Jira, Slack, Google Sheets | Generates incident impact reports linking PagerDuty incidents to affected project items | Advanced |
| 133 | Progress Photo Logger | Webhook | Slack, Google Drive, Notion | Logs progress photos and screenshots shared in Slack to a structured Notion timeline | Beginner |
| 134 | Automated Project Newsletter | Cron (bi-weekly) | Jira, Notion, SendGrid | Compiles project highlights into a newsletter and distributes to subscriber list | Advanced |
| 135 | Sprint Report Card | Sprint completed | Jira, Google Sheets, Slack | Generates a sprint report card with grades for commitment accuracy and quality | Intermediate |
| 136 | Risk Register Status Update | Cron (weekly) | Google Sheets, Slack, Email | Sends weekly risk register updates with new risks highlighted and mitigation status | Intermediate |
| 137 | Live Project Timeline | Cron (daily) | Asana, Google Sheets | Maintains an auto-updating project timeline based on actual task completion data | Intermediate |

---

## Documentation

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 138 | Meeting Notes to Confluence | Meeting ended | Zoom, OpenAI, Confluence | Transcribes Zoom meetings and auto-creates structured Confluence meeting notes | Advanced |
| 139 | Decision Log Automation | Slack message tagged | Slack, Notion | Captures tagged Slack messages as decisions in a structured Notion decision log | Beginner |
| 140 | API Documentation Sync | GitHub push | GitHub, Confluence | Auto-updates Confluence API docs when OpenAPI spec files change in GitHub | Intermediate |
| 141 | Sprint Retrospective Archiver | Sprint completed | Google Forms, Confluence, Slack | Archives sprint retro feedback into Confluence and identifies recurring themes | Intermediate |
| 142 | Project Wiki Auto-Creator | Project created | Jira, Confluence | Creates standardized project wiki pages in Confluence when new Jira projects are created | Intermediate |
| 143 | Knowledge Base Article Generator | Task completed | Jira, OpenAI, Confluence | Generates knowledge base drafts from resolved support tickets using AI | Advanced |
| 144 | Process Documentation Reviewer | Cron (monthly) | Confluence, Slack | Flags stale documentation pages that haven't been updated in 90+ days | Beginner |
| 145 | README Auto-Generator | GitHub push | GitHub, OpenAI, GitHub | Generates project README files from code structure analysis using AI | Advanced |
| 146 | Release Notes Publisher | Tag created | GitHub, Confluence, Slack | Compiles release notes from merged PRs and publishes to Confluence and Slack | Intermediate |
| 147 | Architecture Decision Record Creator | Slack command | Slack, Notion | Creates Architecture Decision Records from Slack commands with structured templates | Intermediate |
| 148 | Runbook Auto-Updater | Webhook | PagerDuty, Confluence | Updates runbook documentation based on incident resolution patterns | Advanced |
| 149 | Onboarding Doc Generator | New employee webhook | BambooHR, Google Docs, Slack | Creates personalized onboarding documentation packages for new hires | Intermediate |
| 150 | Code Comment to Docs | GitHub push | GitHub, Confluence | Extracts inline code documentation and syncs to Confluence technical docs | Advanced |
| 151 | Glossary Term Tracker | Slack message | Slack, Notion | Tracks and defines project terminology when team members flag new terms in Slack | Beginner |
| 152 | Project Charter Template | Webhook | Google Forms, Google Docs, Slack | Creates project charter documents from intake form submissions | Intermediate |
| 153 | Changelog Auto-Publisher | GitHub release | GitHub, Notion, Slack | Publishes changelogs to Notion and announces updates in Slack channels | Beginner |
| 154 | Documentation Coverage Report | Cron (monthly) | GitHub, Confluence, Slack | Reports on documentation coverage gaps across projects and codebases | Advanced |
| 155 | Video Tutorial Cataloger | Google Drive upload | Google Drive, Notion, Slack | Catalogs new tutorial videos with metadata in a Notion library and alerts the team | Beginner |
| 156 | SOP Version Controller | Document updated | Google Docs, Notion, Slack | Tracks SOP version changes and notifies affected team members of updates | Intermediate |
| 157 | Lessons Learned Collector | Project completed | Jira, Google Forms, Confluence | Collects lessons learned at project close and archives them in searchable Confluence | Intermediate |
| 158 | Technical Spec Auto-Formatter | Google Docs created | Google Docs, OpenAI, Google Docs | Auto-formats and structures technical specification documents using AI | Intermediate |
| 159 | FAQ Builder from Support Tickets | Cron (weekly) | Jira, OpenAI, Confluence | Identifies common questions from support tickets and builds FAQ documentation | Advanced |
| 160 | Diagram Auto-Linker | Confluence page updated | Confluence, Confluence | Auto-links related diagrams and documents when Confluence pages reference components | Intermediate |
| 161 | Documentation Review Workflow | Cron (quarterly) | Confluence, Slack, Google Sheets | Routes documentation pages for quarterly review and tracks review completion | Intermediate |
| 162 | Project Closure Document Pack | Project status change | Jira, Google Docs, Confluence, Email | Generates complete project closure documentation packages automatically | Advanced |

---

## Cross-Team Collaboration

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 163 | Cross-Team Handoff Tracker | Status change | Jira, Jira, Slack | Tracks handoffs between teams with notifications and acknowledgment requirements | Intermediate |
| 164 | Shared Backlog Prioritizer | Cron (weekly) | Jira, Slack | Facilitates cross-team backlog prioritization with voting via Slack reactions | Intermediate |
| 165 | Inter-Team Dependency Map | Cron (daily) | Jira, Google Sheets, Slack | Maintains a live dependency map between teams with risk indicators | Advanced |
| 166 | Escalation Chain Workflow | Webhook | Slack, PagerDuty, Jira, Email | Routes escalations through a configurable chain of team leads and directors | Advanced |
| 167 | Cross-Functional Standup Sync | Cron (daily) | Slack, Slack | Syncs standup summaries between cross-functional team channels on Slack | Beginner |
| 168 | Shared Resource Booking | Slack command | Slack, Google Calendar, Notion | Books shared team resources (rooms, equipment, specialists) via Slack commands | Intermediate |
| 169 | Team Channel Auto-Creator | Project created | Jira, Slack, Google Drive | Creates Slack channels, Google Drive folders, and Confluence spaces for new projects | Intermediate |
| 170 | Feedback Request Router | Webhook | Slack, Asana, Email | Routes feedback requests to appropriate team reviewers based on topic and expertise | Intermediate |
| 171 | Design-Dev Handoff Automation | Status change | Figma, Jira, Slack | Automates design-to-development handoffs with Figma link sharing and task creation | Intermediate |
| 172 | QA-Dev Ping Pong Tracker | Status change | Jira, Slack | Tracks issue bounce-backs between QA and development with cycle count metrics | Intermediate |
| 173 | Multi-Team Sprint Review | Sprint completed | Jira, Google Slides, Slack | Compiles sprint review highlights from multiple teams into a unified presentation | Advanced |
| 174 | Cross-Team Request Form | Google Forms | Google Forms, Jira, Slack | Standardized cross-team work request form that creates Jira tickets in the right project | Intermediate |
| 175 | Collaboration Score Calculator | Cron (monthly) | Jira, Slack, Google Sheets | Measures cross-team collaboration metrics: shared tasks, response times, throughput | Advanced |
| 176 | External Partner Portal Sync | Cron (daily) | Notion, Email | Syncs project updates to an external partner-facing Notion portal | Intermediate |
| 177 | Team Agreement Tracker | Webhook | Slack, Notion | Tracks team working agreements and alerts when they are due for review | Beginner |
| 178 | Joint Planning Session Prep | Cron (quarterly) | Jira, Google Slides, Slack | Prepares cross-team quarterly planning materials with dependency analysis | Advanced |
| 179 | Shared Definition of Done Enforcer | Status change | Jira, Jira, Slack | Enforces shared DoD standards across collaborating teams before marking items done | Intermediate |
| 180 | Communication Bridge Bot | Message posted | Slack, Teams | Bridges messages between Slack and Microsoft Teams channels for cross-org collaboration | Intermediate |
| 181 | Conflicting Priority Resolver | Cron (daily) | Jira, Slack | Detects priority conflicts between teams sharing resources and alerts leadership | Advanced |
| 182 | Knowledge Sharing Digest | Cron (weekly) | Confluence, Slack | Curates and shares the most relevant knowledge articles across team channels | Beginner |
| 183 | Multi-Team Capacity View | Cron (weekly) | Jira, Google Calendar, Google Sheets | Creates a combined capacity view across all collaborating teams for the upcoming sprint | Advanced |
| 184 | Stakeholder Communication Hub | Various | Slack, Email, Notion | Routes project communications to appropriate stakeholders based on topic and urgency | Intermediate |
| 185 | Cross-Team Blocker Resolution SLA | Status change | Jira, Slack, PagerDuty | Enforces SLAs on cross-team blocker resolution with escalation pathways | Advanced |
| 186 | Team Sync Meeting Optimizer | Cron (weekly) | Google Calendar, Slack | Analyzes meeting patterns and suggests optimal sync meeting times across teams | Intermediate |
| 187 | Shared Goal Progress Tracker | Cron (weekly) | Jira, Notion, Slack | Tracks progress toward shared OKRs across multiple teams with weekly summaries | Intermediate |

---

## Risk & Issue Management

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 188 | Risk Register Auto-Population | Task created | Jira, Google Sheets, Slack | Automatically adds items flagged as risks to the project risk register | Intermediate |
| 189 | Risk Score Calculator | Cron (daily) | Google Sheets, Google Sheets, Slack | Recalculates risk scores (probability x impact) and re-ranks the register daily | Intermediate |
| 190 | Issue Escalation Timer | Cron (every 2 hours) | Jira, Slack, Email | Escalates issues that remain unresolved beyond configured time thresholds | Intermediate |
| 191 | Risk Mitigation Reminder | Cron (weekly) | Google Sheets, Slack | Sends reminders to risk owners for pending mitigation actions | Beginner |
| 192 | Incident Post-Mortem Creator | Incident resolved | PagerDuty, Google Docs, Slack | Creates structured post-mortem documents when production incidents are resolved | Intermediate |
| 193 | Risk Trend Analyzer | Cron (monthly) | Google Sheets, Google Sheets, Slack | Analyzes risk trends over time and alerts on increasing risk categories | Advanced |
| 194 | Automated Impact Assessment | Issue created | Jira, OpenAI, Jira | Uses AI to assess the potential impact of newly logged issues on project timelines | Advanced |
| 195 | Compliance Risk Monitor | Cron (weekly) | Jira, Google Sheets, Email | Monitors compliance-related risks and generates audit-ready reports | Advanced |
| 196 | Risk Heat Map Generator | Cron (bi-weekly) | Google Sheets, Google Slides, Slack | Generates visual risk heat maps for inclusion in stakeholder reports | Intermediate |
| 197 | Near-Miss Logger | Slack message tagged | Slack, Notion | Logs near-miss events tagged in Slack to a Notion database for trend analysis | Beginner |
| 198 | Vendor Risk Tracker | Cron (monthly) | Google Sheets, Email, Slack | Tracks risks associated with third-party vendors and sends monthly risk summaries | Intermediate |
| 199 | Issue Root Cause Analyzer | Issue resolved | Jira, Google Sheets | Categorizes resolved issues by root cause and tracks patterns over time | Intermediate |
| 200 | Risk Response Plan Activator | Risk score change | Google Sheets, Asana, Slack | Activates pre-defined risk response plans when risk scores exceed thresholds | Advanced |
| 201 | Security Risk Scanner | Cron (weekly) | GitHub, Jira, Slack | Scans for dependency vulnerabilities and creates security risk items in Jira | Advanced |
| 202 | Risk Appetite Threshold Monitor | Cron (daily) | Google Sheets, Slack, Email | Alerts leadership when overall project risk exceeds organizational risk appetite thresholds | Advanced |
| 203 | Assumption Log Validator | Cron (monthly) | Notion, Slack | Reviews and validates project assumptions monthly, flagging expired or disproven entries | Intermediate |
| 204 | Change Request Risk Assessment | Webhook | Google Forms, OpenAI, Jira, Slack | Assesses risk of change requests using AI and routes through approval workflows | Expert |
| 205 | Contingency Budget Tracker | Cron (weekly) | Google Sheets, Slack | Monitors contingency budget allocation and usage against identified risk responses | Intermediate |
| 206 | Early Warning Indicator System | Cron (daily) | Jira, Harvest, Google Sheets, Slack | Monitors leading indicators (velocity drops, budget overruns) and triggers early warnings | Expert |
| 207 | Issue Resolution SLA Tracker | Cron (every 4 hours) | Jira, Google Sheets, Slack | Tracks issue resolution times against SLA targets and reports compliance rates | Intermediate |

---

## Portfolio Management

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 208 | Portfolio Health Dashboard | Cron (daily) | Jira, Google Sheets, Slack | Aggregates health metrics across all portfolio projects into a single dashboard | Advanced |
| 209 | Project Intake Workflow | Google Forms submission | Google Forms, Jira, Slack, Email | Routes new project proposals through intake, scoring, and approval process | Advanced |
| 210 | Strategic Alignment Scorer | Cron (quarterly) | Google Sheets, Jira, Google Slides | Scores each project against strategic objectives and produces alignment reports | Expert |
| 211 | Portfolio Resource Allocation | Cron (weekly) | Jira, Harvest, Google Sheets | Optimizes resource allocation across portfolio projects based on priority and capacity | Expert |
| 212 | Project Prioritization Matrix | Cron (monthly) | Google Sheets, Slack | Calculates and publishes a priority-ranked project matrix using weighted scoring | Advanced |
| 213 | Investment vs Return Tracker | Cron (monthly) | Harvest, Google Sheets, Google Slides | Tracks project investment (hours, cost) against delivered value metrics | Advanced |
| 214 | Portfolio Budget Consolidator | Cron (monthly) | Google Sheets, Google Sheets, Email | Consolidates budgets across all portfolio projects with variance analysis | Intermediate |
| 215 | Project Stage Gate Enforcer | Status change | Jira, Google Sheets, Slack, Email | Enforces stage gate criteria before projects can advance to the next phase | Advanced |
| 216 | Demand vs Capacity Planner | Cron (monthly) | Google Sheets, Jira, Google Slides | Visualizes demand pipeline against available capacity across the portfolio | Expert |
| 217 | Portfolio Risk Aggregator | Cron (weekly) | Google Sheets, Google Sheets, Slack | Aggregates project-level risks into a portfolio-level risk view with interdependencies | Advanced |
| 218 | Project Closure Checker | Cron (weekly) | Jira, Google Sheets, Slack | Identifies projects that meet closure criteria and initiates close-out workflows | Intermediate |
| 219 | Benefits Realization Tracker | Cron (quarterly) | Google Sheets, Google Slides, Email | Tracks whether completed projects have delivered their expected business benefits | Advanced |
| 220 | What-If Scenario Modeler | Webhook | Google Sheets, Google Sheets | Models portfolio scenarios: "What if we delay Project X by 2 months?" impact analysis | Expert |
| 221 | Portfolio Dependency Graph | Cron (weekly) | Jira, Google Sheets | Maps cross-project dependencies and identifies critical path items at portfolio level | Advanced |
| 222 | Annual Planning Data Collector | Cron (annual) | Jira, Harvest, Google Sheets, Email | Collects project proposals, resource requests, and budget estimates for annual planning | Advanced |
| 223 | Project Sunset Recommender | Cron (quarterly) | Jira, Harvest, Google Sheets, Slack | Identifies underperforming projects and recommends sunset or pivot using trend data | Expert |
| 224 | Governance Meeting Prep | Cron (monthly) | Jira, Google Sheets, Google Slides | Prepares portfolio governance meeting materials with executive-level summaries | Advanced |
| 225 | Innovation Pipeline Tracker | Cron (monthly) | Notion, Google Sheets, Slack | Tracks innovation and proof-of-concept projects from ideation to graduation | Intermediate |
| 226 | Cross-Portfolio Synergy Finder | Cron (quarterly) | Jira, OpenAI, Slack | Uses AI to identify potential synergies between projects across the portfolio | Expert |
| 227 | PMO Compliance Auditor | Cron (monthly) | Jira, Confluence, Google Sheets, Email | Audits projects for PMO process compliance and generates audit reports | Advanced |

---

## Meeting Management

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 228 | Pre-Meeting Agenda Distributor | Calendar event (30 min before) | Google Calendar, Notion, Slack | Distributes meeting agendas from Notion 30 minutes before the scheduled time | Beginner |
| 229 | Meeting Notes Template Creator | Calendar event (15 min before) | Google Calendar, Google Docs, Slack | Creates meeting notes documents from templates and shares links before meetings | Beginner |
| 230 | Post-Meeting Action Item Creator | Webhook | Google Docs, Asana, Slack | Parses meeting notes for action items and creates tasks in Asana with due dates | Intermediate |
| 231 | Meeting Recording Transcriber | Recording available | Zoom, OpenAI, Confluence | Transcribes meeting recordings and publishes searchable notes to Confluence | Advanced |
| 232 | No-Agenda Meeting Blocker | Calendar event created | Google Calendar, Slack | Sends reminders to add agendas for meetings scheduled without them | Beginner |
| 233 | Recurring Meeting Effectiveness Tracker | Cron (monthly) | Google Calendar, Google Sheets, Slack | Analyzes recurring meeting patterns and suggests cancellations for low-value meetings | Intermediate |
| 234 | Meeting Room Optimizer | Calendar event created | Google Calendar, Slack | Suggests optimal meeting rooms based on attendee locations and room availability | Intermediate |
| 235 | Standup Meeting Facilitator | Cron (daily 9:15 AM) | Slack, Jira | Posts structured standup prompts in Slack with each member's active Jira tickets | Beginner |
| 236 | One-on-One Meeting Prep | Calendar event (1 day before) | Google Calendar, Jira, Notion | Prepares one-on-one meeting agendas with team member's recent activities and goals | Intermediate |
| 237 | Meeting Cost Tracker | Calendar event ended | Google Calendar, Google Sheets | Calculates and logs the cost of every meeting based on attendee count and duration | Beginner |
| 238 | External Meeting Scheduler | Webhook | Calendly, Google Calendar, Slack, Email | Manages external meeting scheduling with client timezone handling and confirmations | Intermediate |
| 239 | Meeting Decision Logger | Slack reaction | Slack, Notion | Logs decisions made during meetings when flagged with a specific Slack emoji | Beginner |
| 240 | Sprint Ceremony Calendar | Sprint start | Jira, Google Calendar, Slack | Auto-schedules all sprint ceremonies (planning, standup, review, retro) at sprint start | Intermediate |
| 241 | Meeting Overlap Detector | Calendar event created | Google Calendar, Slack | Detects and alerts on scheduling conflicts across team members' calendars | Beginner |
| 242 | Async Meeting Converter | Cron (weekly) | Google Calendar, Slack, Loom | Suggests converting status update meetings to async Loom video updates | Intermediate |
| 243 | Meeting Action Item Follow-Up | Cron (daily) | Asana, Slack | Sends daily follow-up reminders for overdue meeting action items | Beginner |
| 244 | Interview Scheduling Pipeline | Webhook | Google Forms, Google Calendar, Gmail, Slack | Coordinates multi-round interview scheduling with candidate and panel availability | Advanced |
| 245 | Town Hall Q&A Collector | Scheduled event | Slack, Google Sheets | Collects anonymous questions before town halls and organizes by topic for presenters | Beginner |
| 246 | Meeting Summary Broadcaster | Meeting ended | Zoom, OpenAI, Slack, Email | AI-summarizes completed meetings and distributes summaries to attendees and absentees | Advanced |
| 247 | Calendar Audit Report | Cron (monthly) | Google Calendar, Google Sheets, Slack | Audits monthly meeting load per person and identifies meeting-heavy individuals | Intermediate |
| 248 | Client Meeting Follow-Up | Calendar event ended | Google Calendar, Gmail, Asana | Sends client meeting follow-up emails and creates action items in Asana automatically | Intermediate |
| 249 | Team Sync Cadence Manager | Cron (quarterly) | Google Calendar, Slack | Reviews team sync meeting frequencies and recommends adjustments based on team needs | Intermediate |
| 250 | Meeting Parking Lot Tracker | Slack reaction | Slack, Notion | Captures off-topic items raised in meetings into a parking lot board in Notion | Beginner |
| 251 | Workshop Facilitation Kit | Calendar event (1 day before) | Google Calendar, Miro, Slack | Prepares workshop materials: Miro boards, agendas, pre-read links one day before | Intermediate |
| 252 | Retrospective Action Tracker | Retro completed | Google Forms, Jira, Slack | Creates Jira improvement tasks from retrospective action items and tracks completion | Intermediate |
| 253 | Meeting Frequency Optimizer | Cron (quarterly) | Google Calendar, OpenAI, Slack | Uses AI to analyze meeting patterns and recommend optimal meeting frequencies | Advanced |

---

## Usage

1. Browse the workflow tables above to find automations relevant to your needs.
2. Import the corresponding `.json` workflow file from this directory into your n8n instance.
3. Configure credentials for the required integrations listed in each workflow.
4. Customize triggers, filters, and parameters to match your team's processes.
5. Test workflows in a staging environment before enabling in production.

## Contributing

To contribute new workflows:
- Follow the naming convention: `PM-XXX_Workflow_Name.json`
- Include a description comment node in the workflow
- Test with at least two of the listed integration platforms
- Submit a pull request with the workflow file and an update to this README table

## License

MIT License - See the repository root for full license text.
