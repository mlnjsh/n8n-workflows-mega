# HR & Recruiting Automation Workflows

A comprehensive collection of **250+ n8n workflow automations** for Human Resources and Recruiting teams. These workflows streamline every stage of the employee lifecycle -- from sourcing and interviewing candidates to onboarding, performance management, payroll, and offboarding.

n8n's open-source workflow automation platform connects your entire HR tech stack, eliminating manual data entry, reducing time-to-hire, and ensuring no candidate or employee falls through the cracks. Each workflow below is production-ready and can be customized to fit your organization's unique processes.

**Key Integrations:** BambooHR, Greenhouse, Lever, Workday, Gusto, ADP, Rippling, Deel, Remote.com, LinkedIn Recruiter, Indeed, Calendly, Slack, Google Workspace, DocuSign, Notion, Asana, HiBob, Lattice, Culture Amp, 15Five, Personio, Factorial, Namely

---

## Table of Contents

1. [Recruiting & Hiring](#recruiting--hiring)
2. [Interview Management](#interview-management)
3. [Onboarding](#onboarding)
4. [Employee Management](#employee-management)
5. [Payroll & Benefits](#payroll--benefits)
6. [Performance & Reviews](#performance--reviews)
7. [Time & Attendance](#time--attendance)
8. [Offboarding](#offboarding)
9. [DEI & Culture](#dei--culture)
10. [Compliance & Legal](#compliance--legal)

---

## Recruiting & Hiring

Automate the full recruiting pipeline from job posting to offer acceptance.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | New Job Posting Multi-Board Publisher | Manual / Webhook | Greenhouse, LinkedIn, Indeed, Slack | Publishes a new job requisition to multiple job boards simultaneously and notifies the hiring channel in Slack | Medium |
| 2 | Inbound Application Intake Pipeline | Webhook | Greenhouse, Google Sheets, Slack | Captures new applications from Greenhouse, logs them in a tracking sheet, and pings the recruiter in Slack | Low |
| 3 | Resume Screening Auto-Scorer | Greenhouse Trigger | Greenhouse, OpenAI, Google Sheets | Scores incoming resumes against job requirements using AI and logs results for recruiter review | High |
| 4 | Duplicate Applicant Detector | Cron (hourly) | Lever, Google Sheets, Slack | Scans for duplicate applicant records in Lever and flags them for recruiter merge or dismissal | Medium |
| 5 | LinkedIn Recruiter Profile Enrichment | Webhook | LinkedIn Recruiter, Lever, Clearbit | Enriches candidate profiles in Lever with LinkedIn data and company information from Clearbit | Medium |
| 6 | Automated Candidate Sourcing Tracker | Cron (daily) | LinkedIn Recruiter, Google Sheets, Slack | Tracks sourced candidates from LinkedIn Recruiter, logs outreach status, and reports daily sourcing metrics | Medium |
| 7 | Referral Program Submission Handler | Google Forms Trigger | Google Forms, BambooHR, Slack, Notion | Processes employee referral submissions, creates candidate records, and tracks referral bonuses in Notion | Medium |
| 8 | Job Description AI Generator | Slack Command | Slack, OpenAI, Google Docs, Notion | Generates inclusive job descriptions from a brief prompt using AI and saves drafts for review | Medium |
| 9 | Candidate Stage Change Notifier | Greenhouse Trigger | Greenhouse, Slack, Google Sheets | Sends real-time Slack notifications when candidates move between pipeline stages in Greenhouse | Low |
| 10 | Offer Letter Generator and Sender | Webhook | BambooHR, DocuSign, Google Docs, Gmail | Generates personalized offer letters from templates, sends via DocuSign, and emails the candidate | High |
| 11 | Indeed Application Auto-Importer | Cron (every 15 min) | Indeed, Greenhouse, Slack | Pulls new applications from Indeed and creates candidate records in Greenhouse automatically | Medium |
| 12 | Candidate Communication Auto-Responder | Greenhouse Trigger | Greenhouse, Gmail, Slack | Sends personalized acknowledgment emails to new applicants and notifies recruiters of high-priority candidates | Low |
| 13 | Hiring Pipeline Weekly Dashboard | Cron (Monday 8am) | Greenhouse, Google Sheets, Slack | Compiles weekly hiring pipeline metrics and posts a summary dashboard to the recruitment Slack channel | Medium |
| 14 | Talent Pool Nurture Campaign | Cron (weekly) | Lever, Mailchimp, Google Sheets | Sends targeted nurture emails to silver-medalist candidates in Lever's talent pool | Medium |
| 15 | Requisition Approval Workflow | Webhook | Notion, Slack, Google Sheets, Gmail | Routes new headcount requisitions through a multi-level approval chain with Slack notifications at each step | High |
| 16 | Campus Recruiting Event Tracker | Google Calendar Trigger | Google Calendar, Notion, Slack, Google Sheets | Tracks upcoming campus recruiting events, assigns team members, and sends prep materials automatically | Medium |
| 17 | Candidate Rejection Email Personalizer | Greenhouse Trigger | Greenhouse, OpenAI, Gmail | Generates personalized rejection emails based on interview feedback using AI and sends them with appropriate timing | Medium |
| 18 | Sourcing Channel ROI Analyzer | Cron (monthly) | Greenhouse, Google Sheets, Google Data Studio | Analyzes which sourcing channels produce the best candidates and generates monthly ROI reports | High |
| 19 | Glassdoor Review Alert and Response | Cron (daily) | Glassdoor API, Slack, Google Sheets | Monitors new Glassdoor reviews, alerts HR team in Slack, and tracks response status | Medium |
| 20 | Candidate NPS Survey Sender | Greenhouse Trigger | Greenhouse, Typeform, Google Sheets, Slack | Sends candidate experience surveys after each hiring process and aggregates scores for reporting | Medium |
| 21 | Background Check Initiator | Webhook | Greenhouse, Checkr, Slack, Gmail | Automatically initiates background checks via Checkr when a candidate reaches the offer stage and tracks completion | Medium |
| 22 | Contractor Position Fast-Track Pipeline | Webhook | Lever, Deel, Slack, Google Docs | Creates a streamlined hiring pipeline for contractor roles with Deel integration for contract generation | Medium |
| 23 | Agency Recruiter Submission Portal | Webhook | Google Forms, Lever, Slack, Google Sheets | Processes external agency candidate submissions, creates Lever records, and tracks agency performance metrics | Medium |
| 24 | Salary Benchmarking Data Collector | Cron (quarterly) | Payscale API, Google Sheets, Notion, Slack | Pulls salary benchmarking data for open roles and updates compensation ranges in the hiring database | High |
| 25 | Candidate Availability Collector | Greenhouse Trigger | Greenhouse, Calendly, Gmail, Slack | Sends candidates a Calendly link to select interview availability and syncs selections back to Greenhouse | Low |
| 26 | Offer Negotiation Tracker | Webhook | Notion, Slack, Google Sheets, Gmail | Tracks offer negotiation status, logs counter-offers, and alerts hiring managers when action is needed | Medium |
| 27 | Hiring Manager Intake Meeting Scheduler | Webhook | Slack, Calendly, Google Calendar, Notion | Automates scheduling of intake meetings between recruiters and hiring managers for new requisitions | Low |
| 28 | Recruitment Marketing Content Publisher | Cron (weekly) | Notion, LinkedIn, Twitter, Buffer | Publishes employer branding content from a Notion content calendar to social media platforms on schedule | Medium |
| 29 | Candidate Feedback Collection from Interviewers | Greenhouse Trigger | Greenhouse, Slack, Google Forms | Sends automated feedback request forms to interviewers after each interview and compiles results in Greenhouse | Medium |
| 30 | ATS Data Cleanup Automation | Cron (monthly) | Lever, Google Sheets, Slack | Identifies stale candidates, incomplete records, and data inconsistencies in Lever and generates a cleanup report | High |
| 31 | Internal Mobility Job Board Sync | BambooHR Trigger | BambooHR, Notion, Slack, Gmail | Publishes internal job openings to a Notion-based internal job board and notifies eligible employees | Medium |
| 32 | Recruiter Workload Balancer | Cron (daily) | Greenhouse, Google Sheets, Slack | Analyzes open requisitions per recruiter and suggests workload rebalancing when thresholds are exceeded | Medium |
| 33 | Video Interview Recording Processor | Webhook | Zoom, Google Drive, Greenhouse, Slack | Downloads video interview recordings, stores them in Google Drive, and links them to candidate profiles | Medium |
| 34 | Offer Acceptance Celebration Notifier | Greenhouse Trigger | Greenhouse, Slack, Gmail | Sends a celebratory Slack message to the hiring team and a welcome email to the candidate upon offer acceptance | Low |
| 35 | Candidate Travel Reimbursement Processor | Google Forms Trigger | Google Forms, Expensify, Gmail, Google Sheets | Processes on-site interview travel reimbursement requests from candidates and tracks payment status | Medium |
| 36 | Job Posting Expiration Monitor | Cron (daily) | Greenhouse, Slack, Google Sheets | Monitors job postings approaching expiration dates and alerts recruiters to renew or close positions | Low |
| 37 | Recruiting Agency Invoice Reconciler | Cron (monthly) | Google Sheets, QuickBooks, Slack, Gmail | Reconciles recruiting agency invoices against placements and flags discrepancies for review | High |
| 38 | Candidate Skill Assessment Sender | Greenhouse Trigger | Greenhouse, Codility, HackerRank, Gmail | Sends role-appropriate skill assessments to candidates when they reach the technical screening stage | Medium |
| 39 | Headcount Planning Tracker | Cron (weekly) | Google Sheets, Notion, Slack, BambooHR | Tracks approved headcount against actual hires and generates weekly progress reports for department heads | Medium |
| 40 | Employee Referral Bonus Payment Trigger | BambooHR Trigger | BambooHR, Gusto, Slack, Google Sheets | Triggers referral bonus payment processing in Gusto when a referred hire passes their probation period | Medium |
| 41 | Passive Candidate Outreach Sequencer | Cron (daily) | Google Sheets, Gmail, LinkedIn Recruiter, Lever | Sends multi-step outreach email sequences to passive candidates with personalized messaging and tracks responses | High |
| 42 | Hiring Committee Decision Tracker | Webhook | Notion, Slack, Google Sheets, Greenhouse | Manages hiring committee voting, collects decisions via Slack, and updates candidate status in Greenhouse | High |
| 43 | Recruitment Budget Tracker | Cron (weekly) | Google Sheets, QuickBooks, Slack, Notion | Tracks recruitment spending against budget across job boards, agencies, and tools, and alerts when nearing limits | Medium |

---

## Interview Management

Coordinate and optimize the entire interview process from scheduling to feedback.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Smart Interview Scheduler | Greenhouse Trigger | Greenhouse, Calendly, Google Calendar, Slack | Automatically finds optimal interview times across multiple interviewers and sends scheduling links to candidates | High |
| 2 | Interview Panel Assignment Engine | Greenhouse Trigger | Greenhouse, BambooHR, Slack, Google Sheets | Assigns interview panelists based on role requirements, interviewer availability, and recent interview load | High |
| 3 | Pre-Interview Briefing Packet Generator | Google Calendar Trigger | Google Calendar, Greenhouse, Google Docs, Gmail | Generates interviewer briefing packets with candidate info, resume, and suggested questions one day before the interview | Medium |
| 4 | Interview Reminder Sender | Cron (every 30 min) | Google Calendar, Slack, Gmail | Sends timely reminders to both interviewers and candidates before scheduled interviews via appropriate channels | Low |
| 5 | Post-Interview Feedback Deadline Enforcer | Greenhouse Trigger | Greenhouse, Slack, Gmail | Sends escalating reminders to interviewers who have not submitted feedback within 24 hours of an interview | Medium |
| 6 | Interview Scorecard Aggregator | Greenhouse Trigger | Greenhouse, Google Sheets, Slack | Aggregates all interview scorecards for a candidate and generates a summary report for the hiring manager | Medium |
| 7 | Interview Room Booking Automation | Greenhouse Trigger | Greenhouse, Google Calendar, Robin, Slack | Books appropriate interview rooms based on panel size and interview type when on-site interviews are scheduled | Medium |
| 8 | Video Interview Link Generator | Google Calendar Trigger | Google Calendar, Zoom, Greenhouse, Gmail | Creates Zoom meeting links for remote interviews, adds them to calendar events, and emails candidates the details | Low |
| 9 | Interviewer Training Tracker | Cron (monthly) | BambooHR, Google Sheets, Slack, Gmail | Tracks which employees have completed interviewer training and sends enrollment reminders to untrained interviewers | Medium |
| 10 | Interview No-Show Handler | Google Calendar Trigger | Google Calendar, Greenhouse, Slack, Gmail | Detects when candidates miss scheduled interviews, notifies recruiters, and sends rescheduling options to the candidate | Medium |
| 11 | Technical Interview Environment Setup | Google Calendar Trigger | Google Calendar, GitHub, CoderPad, Gmail | Prepares coding environments, shares repository access, and sends technical setup instructions before technical interviews | Medium |
| 12 | Interview Debrief Meeting Scheduler | Greenhouse Trigger | Greenhouse, Google Calendar, Slack | Automatically schedules debrief meetings after the final interview round with all panel members | Medium |
| 13 | Candidate Interview Experience Survey | Greenhouse Trigger | Greenhouse, Typeform, Google Sheets, Slack | Sends a brief experience survey to candidates after interviews and compiles feedback for process improvement | Low |
| 14 | Panel Interview Conflict Resolver | Google Calendar Trigger | Google Calendar, Greenhouse, Slack | Detects interviewer calendar conflicts, suggests alternative panelists, and automatically reschedules when approved | High |
| 15 | Interview Feedback Quality Checker | Greenhouse Trigger | Greenhouse, OpenAI, Slack | Analyzes submitted interview feedback for potential bias signals and vague assessments, flagging issues for review | High |
| 16 | Hiring Manager Interview Status Dashboard | Cron (daily) | Greenhouse, Google Sheets, Slack | Generates a daily dashboard for hiring managers showing all candidates in interview stages with pending actions | Medium |
| 17 | Cross-Timezone Interview Coordinator | Webhook | Greenhouse, Google Calendar, Slack, Gmail | Handles interview scheduling across multiple time zones, sending each participant details in their local time | Medium |
| 18 | Interview Load Balancer | Cron (weekly) | Greenhouse, BambooHR, Google Sheets, Slack | Analyzes interview load per team member and redistributes upcoming interviews to prevent interviewer burnout | High |
| 19 | Take-Home Assignment Sender and Tracker | Greenhouse Trigger | Greenhouse, Gmail, Google Drive, Slack | Sends take-home assignments to candidates, tracks submission deadlines, and alerts reviewers when submissions arrive | Medium |
| 20 | Interview Cancellation and Reschedule Handler | Google Calendar Trigger | Google Calendar, Greenhouse, Slack, Gmail | Manages interview cancellations gracefully, notifies all parties, and offers rescheduling options automatically | Medium |
| 21 | Executive Interview Preparation Kit | Greenhouse Trigger | Greenhouse, Google Docs, Slack, LinkedIn Recruiter | Prepares comprehensive briefing documents for executive-level interviews including public profile research | Medium |
| 22 | Interview Accessibility Accommodations Manager | Webhook | Google Forms, Google Calendar, Slack, Gmail | Collects accessibility accommodation requests from candidates and ensures interview logistics are adjusted accordingly | Medium |
| 23 | On-Site Interview Day Coordinator | Cron (daily 7am) | Google Calendar, Slack, Gmail, Google Sheets | Sends day-of logistics to candidates, interviewers, and front desk staff for all on-site interviews that day | Medium |
| 24 | Mock Interview Pairing System | Webhook | Slack, Google Calendar, BambooHR | Pairs employees for practice interview sessions and schedules calendar events to improve interviewing skills | Medium |
| 25 | Interview Process SLA Monitor | Cron (daily) | Greenhouse, Google Sheets, Slack | Monitors time-in-stage for all active candidates and alerts when interview process SLAs are at risk of being breached | Medium |
| 26 | Structured Interview Question Bank Rotator | Greenhouse Trigger | Greenhouse, Notion, Google Sheets | Rotates structured interview questions per role to prevent question leakage while maintaining consistency | Medium |
| 27 | Interview Expense Pre-Approval System | Webhook | Slack, Google Sheets, Gmail, Expensify | Routes interview-related expense pre-approvals through managers and tracks approved amounts | Medium |

---

## Onboarding

Ensure every new hire has a smooth, thorough, and engaging first experience.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | New Hire Welcome Package Initiator | BambooHR Trigger | BambooHR, Slack, Gmail, Notion | Triggers the entire onboarding sequence when a new hire record is created, notifying all stakeholders | Medium |
| 2 | IT Equipment Provisioning Request | BambooHR Trigger | BambooHR, Jira, Slack, Google Sheets | Creates IT tickets for laptop, monitor, and software provisioning based on the new hire's role and department | Medium |
| 3 | Google Workspace Account Creator | BambooHR Trigger | BambooHR, Google Admin, Slack | Provisions Google Workspace accounts, sets up email aliases, and adds new hires to appropriate Google Groups | High |
| 4 | Slack Channel Auto-Inviter | BambooHR Trigger | BambooHR, Slack | Automatically invites new hires to relevant Slack channels based on their department, role, and location | Low |
| 5 | Onboarding Task Checklist Generator | BambooHR Trigger | BambooHR, Asana, Slack | Creates a personalized Asana onboarding task list for each new hire with role-specific and universal tasks | Medium |
| 6 | Manager Onboarding Prep Notifier | BambooHR Trigger | BambooHR, Slack, Gmail, Google Calendar | Sends managers a preparation checklist two weeks before their new hire's start date with key action items | Medium |
| 7 | Buddy System Pairing Automation | BambooHR Trigger | BambooHR, Slack, Google Calendar | Assigns an onboarding buddy from the same department and schedules their first coffee chat meeting | Medium |
| 8 | First Day Schedule Builder | BambooHR Trigger | BambooHR, Google Calendar, Gmail, Slack | Creates a detailed first-day calendar with orientation sessions, team introductions, and setup time | Medium |
| 9 | New Hire Document Collection Portal | BambooHR Trigger | BambooHR, DocuSign, Google Drive, Gmail | Sends all required employment documents via DocuSign and tracks completion status for compliance | High |
| 10 | Benefits Enrollment Reminder Sequence | BambooHR Trigger | BambooHR, Gmail, Slack | Sends a series of benefits enrollment reminders with deadlines, starting on day one through the enrollment window | Medium |
| 11 | Org Chart Auto-Updater | BambooHR Trigger | BambooHR, Notion, Slack | Updates the company org chart in Notion when new hires are added and announces them to the organization | Low |
| 12 | New Hire Introduction Post Generator | BambooHR Trigger | BambooHR, Slack, OpenAI | Generates and posts a fun introduction message for the new hire in the company-wide Slack channel | Low |
| 13 | Training Course Enrollment Automation | BambooHR Trigger | BambooHR, Google Classroom, Slack, Gmail | Enrolls new hires in mandatory and role-specific training courses and tracks completion progress | Medium |
| 14 | Payroll System New Employee Setup | BambooHR Trigger | BambooHR, Gusto, Google Sheets | Creates employee records in Gusto with correct salary, tax withholding, and direct deposit information from BambooHR | High |
| 15 | Office Access Badge Request | BambooHR Trigger | BambooHR, Jira, Slack | Submits building access badge requests for new hires with appropriate security clearance levels | Low |
| 16 | Software License Assignment | BambooHR Trigger | BambooHR, Jira, Google Sheets, Slack | Assigns required software licenses based on role and department and tracks license utilization | Medium |
| 17 | Day-30 Onboarding Check-In Scheduler | Cron (daily) | BambooHR, Google Calendar, Slack | Schedules a 30-day check-in meeting between the new hire, their manager, and HR for onboarding feedback | Low |
| 18 | New Hire Emergency Contact Collector | BambooHR Trigger | BambooHR, Google Forms, Gmail | Sends emergency contact forms to new hires and stores responses securely in BambooHR | Low |
| 19 | Remote Employee Home Office Setup Guide | BambooHR Trigger | BambooHR, Gmail, Notion | Sends remote employees a home office setup guide with equipment stipend details and ergonomic recommendations | Low |
| 20 | Team Lunch Scheduling for New Hires | BambooHR Trigger | BambooHR, Google Calendar, Slack | Schedules a welcome team lunch during the new hire's first week and polls the team for availability | Low |
| 21 | Compliance Training Deadline Tracker | Cron (daily) | BambooHR, Google Classroom, Slack, Gmail | Monitors compliance training completion deadlines for new hires and sends escalating reminders | Medium |
| 22 | New Hire Satisfaction Survey Sender | Cron (daily) | BambooHR, Typeform, Google Sheets, Slack | Sends onboarding satisfaction surveys at day 7, day 30, and day 90 milestones and compiles results | Medium |
| 23 | Department-Specific Onboarding Packet | BambooHR Trigger | BambooHR, Google Drive, Gmail, Notion | Sends customized onboarding materials based on department including team wiki links, processes, and key contacts | Medium |
| 24 | Mentor Assignment for New Graduates | BambooHR Trigger | BambooHR, Slack, Google Calendar | Pairs new graduate hires with senior mentors and establishes a recurring meeting cadence | Medium |
| 25 | Probation Period Milestone Tracker | BambooHR Trigger | BambooHR, Google Calendar, Slack, Gmail | Tracks probation period milestones, schedules review meetings, and alerts managers before deadlines | Medium |
| 26 | New Hire Photo and Bio Collector | BambooHR Trigger | BambooHR, Google Forms, Google Drive, Notion | Collects headshots and short bios from new hires for the company directory and team pages | Low |
| 27 | International New Hire Document Processor | BambooHR Trigger | BambooHR, Deel, DocuSign, Gmail | Handles additional documentation requirements for international hires including work permits and visa tracking | High |
| 28 | Cross-Functional Introduction Scheduler | BambooHR Trigger | BambooHR, Google Calendar, Slack | Schedules brief introduction meetings with key stakeholders from other departments during the first two weeks | Medium |
| 29 | Onboarding Progress Dashboard Updater | Cron (daily) | BambooHR, Asana, Google Sheets, Slack | Aggregates onboarding task completion across all new hires into a centralized HR dashboard | Medium |
| 30 | Company Swag Order Automation | BambooHR Trigger | BambooHR, Shopify, Slack, Google Sheets | Automatically orders welcome swag packages for new hires based on their size preferences and shipping address | Medium |
| 31 | VPN and Security Token Setup | BambooHR Trigger | BambooHR, Jira, Slack, Okta | Requests VPN access and security token provisioning for new hires through IT service management | Medium |
| 32 | New Hire Goal Setting Kickoff | BambooHR Trigger | BambooHR, Lattice, Slack, Google Calendar | Prompts managers to set 30-60-90 day goals with new hires in Lattice and schedules the goal-setting meeting | Medium |
| 33 | Workspace Assignment Coordinator | BambooHR Trigger | BambooHR, Google Sheets, Slack, Gmail | Assigns desk or workspace locations for in-office new hires and sends building navigation information | Low |
| 34 | New Hire Communication Channel Setup | BambooHR Trigger | BambooHR, Slack, Google Groups, Microsoft Teams | Creates a private onboarding channel for each new hire with their manager, buddy, and HR for easy communication | Low |
| 35 | Onboarding Feedback Loop Analyzer | Cron (monthly) | Typeform, Google Sheets, Slack, Notion | Analyzes monthly onboarding survey data to identify trends, bottlenecks, and areas for improvement | High |
| 36 | International Payroll Provider Setup | BambooHR Trigger | BambooHR, Remote.com, Deel, Google Sheets | Routes international new hires to the appropriate payroll provider based on their country of employment | High |
| 37 | New Hire Knowledge Base Access Provisioner | BambooHR Trigger | BambooHR, Notion, Confluence, Slack | Grants new hires access to relevant knowledge base spaces and documentation based on their role | Low |

---

## Employee Management

Manage employee data, organizational changes, and day-to-day HR operations.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Employee Data Change Sync | BambooHR Trigger | BambooHR, Gusto, Google Workspace, Slack | Synchronizes employee data changes across HR, payroll, and IT systems when a record is updated in BambooHR | High |
| 2 | Promotion Processing Workflow | Webhook | BambooHR, Gusto, Slack, Gmail | Processes approved promotions by updating title, compensation, and notifying relevant stakeholders | Medium |
| 3 | Department Transfer Handler | BambooHR Trigger | BambooHR, Slack, Google Groups, Asana | Manages internal department transfers by updating group memberships, Slack channels, and creating transition tasks | Medium |
| 4 | Employee Directory Auto-Updater | Cron (daily) | BambooHR, Notion, Google Sheets | Keeps the company employee directory in sync with BambooHR data including photos, titles, and contact info | Medium |
| 5 | Work Anniversary Celebration Bot | Cron (daily) | BambooHR, Slack, Gmail | Posts work anniversary celebrations in Slack and sends personalized cards to employees on their milestone dates | Low |
| 6 | Birthday Notification and Celebration | Cron (daily) | BambooHR, Slack, Gmail | Sends birthday greetings and notifies team members to celebrate their colleague's birthday | Low |
| 7 | Emergency Contact Update Reminder | Cron (quarterly) | BambooHR, Gmail, Slack | Reminds all employees quarterly to review and update their emergency contact information | Low |
| 8 | Manager Change Notification Chain | BambooHR Trigger | BambooHR, Slack, Gmail, Google Groups | Notifies relevant parties when reporting lines change and updates group memberships accordingly | Medium |
| 9 | Employee Certification Expiration Tracker | Cron (weekly) | BambooHR, Google Sheets, Slack, Gmail | Monitors professional certifications approaching expiration and sends renewal reminders to employees and managers | Medium |
| 10 | Headcount Report Generator | Cron (monthly first Monday) | BambooHR, Google Sheets, Slack | Generates monthly headcount reports broken down by department, location, and employment type | Medium |
| 11 | Remote Work Agreement Manager | Webhook | Google Forms, BambooHR, DocuSign, Google Drive | Processes remote work arrangement requests through approval chains and stores signed agreements | Medium |
| 12 | Employee Handbook Acknowledgment Tracker | Cron (annually) | BambooHR, DocuSign, Gmail, Google Sheets | Distributes updated employee handbooks for acknowledgment and tracks who has signed via DocuSign | Medium |
| 13 | Visa and Work Permit Expiration Alerter | Cron (weekly) | BambooHR, Gmail, Slack, Google Sheets | Monitors visa and work permit expiration dates and sends tiered alerts at 90, 60, and 30 days before expiry | Medium |
| 14 | Title and Compensation Change Logger | BambooHR Trigger | BambooHR, Google Sheets, Slack | Logs all title and compensation changes to an audit trail spreadsheet and notifies finance for budget tracking | Low |
| 15 | Employee Satisfaction Pulse Survey | Cron (bi-weekly) | Typeform, BambooHR, Google Sheets, Slack | Sends short pulse surveys to random employee samples and tracks engagement trends over time | Medium |
| 16 | Team Org Chart Change Detector | Cron (daily) | BambooHR, Notion, Slack | Detects organizational structure changes and updates org charts and team pages in Notion automatically | Medium |
| 17 | PTO Balance Notification System | Cron (monthly) | BambooHR, Slack, Gmail | Sends employees monthly PTO balance summaries and reminds those with high balances to take time off | Low |
| 18 | Employee Relocation Coordinator | Webhook | BambooHR, Asana, Slack, Gmail | Creates a comprehensive relocation task list in Asana when an employee is approved for relocation | Medium |
| 19 | Job Level Framework Mapper | Cron (quarterly) | BambooHR, Google Sheets, Notion | Maps all employees to the company's job level framework and identifies misalignments for HR review | High |
| 20 | Cross-Office Collaboration Facilitator | Cron (monthly) | BambooHR, Slack, Google Calendar | Randomly pairs employees from different offices for virtual coffee chats to build cross-location relationships | Low |
| 21 | Employee Data Integrity Auditor | Cron (weekly) | BambooHR, Google Sheets, Slack | Scans employee records for missing fields, inconsistencies, and data quality issues and generates an audit report | Medium |
| 22 | Skills and Competency Matrix Updater | Cron (quarterly) | BambooHR, Google Sheets, Notion | Collects updated skill profiles from employees and maintains a searchable competency matrix for project staffing | Medium |
| 23 | Internal Job Posting Eligibility Checker | Webhook | BambooHR, Slack, Gmail | Verifies employee eligibility for internal transfers based on tenure and performance before allowing applications | Medium |
| 24 | Employee Recognition Feed Aggregator | Webhook | Slack, BambooHR, Notion, Google Sheets | Collects peer recognition messages from Slack, aggregates them, and posts a weekly highlights digest | Low |
| 25 | Location-Based Policy Distributor | BambooHR Trigger | BambooHR, Gmail, Google Drive | Distributes location-specific HR policies and benefits information when employees change work locations | Medium |
| 26 | Contractor-to-Employee Conversion Workflow | Webhook | Deel, BambooHR, Gusto, DocuSign | Manages the conversion process when a contractor is converted to full-time employee status | High |
| 27 | Employee Personal Information Update Portal | Webhook | Google Forms, BambooHR, Slack | Allows employees to submit address, name, or contact changes via a form and routes updates to BambooHR | Low |
| 28 | Span of Control Analyzer | Cron (quarterly) | BambooHR, Google Sheets, Slack | Analyzes manager-to-direct-report ratios across the organization and flags outliers for leadership review | Medium |
| 29 | Employee Milestone Gift Coordinator | Cron (daily) | BambooHR, Shopify, Slack, Gmail | Orders milestone gifts for employees reaching tenure milestones and coordinates delivery with office managers | Medium |
| 30 | Multi-Entity Employee Sync | Cron (daily) | BambooHR, Workday, Google Sheets, Slack | Synchronizes employee records between BambooHR and Workday for organizations using multiple HR systems | High |
| 31 | Return-to-Office Scheduling Manager | Webhook | Google Forms, Google Calendar, Slack, BambooHR | Manages hybrid work schedules, tracks in-office days, and ensures teams have overlap for collaboration | Medium |

---

## Payroll & Benefits

Automate payroll processing, benefits administration, and compensation workflows.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Payroll Change Deadline Reminder | Cron (bi-monthly) | Slack, Gmail, Google Calendar | Sends reminders to HR and managers about upcoming payroll change deadlines to ensure timely submissions | Low |
| 2 | New Hire Payroll Setup Verification | Cron (daily) | BambooHR, Gusto, Slack | Verifies that all new hires starting within 7 days have complete payroll records in Gusto and flags gaps | Medium |
| 3 | Commission Calculation Automation | Cron (monthly) | Google Sheets, Gusto, Slack, Gmail | Calculates monthly sales commissions based on closed deals, generates reports, and submits to payroll | High |
| 4 | Bonus Payment Processing Pipeline | Webhook | Google Sheets, Gusto, Slack, Gmail | Processes approved bonus payments through multi-level authorization and submits to Gusto for payment | Medium |
| 5 | Pay Stub Distribution Notification | Gusto Trigger | Gusto, Slack, Gmail | Notifies employees when new pay stubs are available and provides quick-access links to the payroll portal | Low |
| 6 | Benefits Open Enrollment Campaign | Cron (annually) | BambooHR, Gmail, Slack, Notion | Manages the annual benefits open enrollment period with scheduled communications, deadlines, and resources | Medium |
| 7 | Health Insurance ID Card Request Processor | Webhook | Google Forms, BambooHR, Gmail, Slack | Processes employee requests for replacement health insurance ID cards and tracks fulfillment | Low |
| 8 | 401k Enrollment Auto-Reminder | BambooHR Trigger | BambooHR, Gmail, Slack | Sends 401k enrollment reminders to eligible employees who have not yet enrolled after the waiting period | Low |
| 9 | Payroll Error Detection and Alert | Cron (per payroll cycle) | Gusto, Google Sheets, Slack | Runs validation checks on payroll data before processing to catch common errors like missing hours or incorrect rates | High |
| 10 | International Payroll Coordinator | Cron (monthly) | Deel, Remote.com, Google Sheets, Slack | Coordinates payroll processing across multiple international payroll providers and consolidates reporting | High |
| 11 | Compensation Benchmarking Report Generator | Cron (quarterly) | BambooHR, Google Sheets, Slack, Notion | Generates quarterly compensation benchmarking reports comparing internal salaries against market data | High |
| 12 | Benefits Utilization Dashboard | Cron (monthly) | BambooHR, Google Sheets, Slack | Tracks benefits utilization rates across health, dental, vision, and supplemental plans for cost analysis | Medium |
| 13 | Stock Option Vesting Notification | Cron (daily) | BambooHR, Gmail, Slack, Google Sheets | Notifies employees when stock option tranches vest and provides information about exercise windows | Medium |
| 14 | Tax Form Distribution Tracker | Cron (annually) | Gusto, Gmail, Slack, Google Sheets | Tracks W-2 and 1099 distribution during tax season and follows up with employees who haven't accessed their forms | Medium |
| 15 | Salary Advance Request Processor | Webhook | Google Forms, Slack, Gusto, Gmail | Processes employee salary advance requests through approval workflows and coordinates with payroll for payment | Medium |
| 16 | Dependent Verification Audit | Cron (annually) | BambooHR, Gmail, DocuSign, Google Sheets | Initiates annual dependent eligibility verification audits to ensure benefits compliance and cost control | Medium |
| 17 | Payroll Tax Filing Reminder System | Cron (calendar-based) | Google Calendar, Slack, Gmail, Google Sheets | Sends reminders for upcoming payroll tax filing deadlines by jurisdiction and tracks completion status | Medium |
| 18 | Employee Stipend Tracking System | Cron (monthly) | BambooHR, Google Sheets, Gusto, Slack | Tracks monthly stipends for remote work, wellness, education, and other employee perks against budgets | Medium |
| 19 | HSA and FSA Contribution Monitor | Cron (monthly) | Gusto, Google Sheets, Gmail, Slack | Monitors HSA and FSA contribution levels and alerts employees approaching annual limits | Low |
| 20 | Contractor Payment Processing Pipeline | Cron (bi-monthly) | Deel, Google Sheets, QuickBooks, Slack | Processes contractor invoices through approval and payment via Deel and reconciles with accounting records | High |
| 21 | Workers Compensation Claim Initiator | Webhook | Google Forms, BambooHR, Slack, Gmail | Captures workers compensation claim reports and routes them to the appropriate insurance carrier with proper documentation | Medium |
| 22 | Pay Equity Analysis Reporter | Cron (semi-annually) | BambooHR, Google Sheets, Slack, Notion | Runs pay equity analyses across demographic groups and generates confidential reports for leadership review | High |
| 23 | Retroactive Pay Adjustment Calculator | Webhook | Google Sheets, Gusto, Slack, Gmail | Calculates retroactive pay adjustments for salary changes with effective dates in the past and submits corrections | High |
| 24 | Global Benefits Comparison Guide Generator | Cron (annually) | BambooHR, Notion, Gmail, Google Sheets | Creates country-specific benefits comparison guides for employees across different international offices | Medium |
| 25 | Tuition Reimbursement Processor | Webhook | Google Forms, BambooHR, Gusto, Google Drive | Processes employee tuition reimbursement requests, verifies eligibility, and submits approved amounts to payroll | Medium |
| 26 | COBRA Notification Automation | BambooHR Trigger | BambooHR, Gmail, DocuSign, Google Sheets | Automatically sends COBRA continuation coverage notifications to departing employees within required timeframes | Medium |

---

## Performance & Reviews

Streamline performance management, goal setting, and continuous feedback processes.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Performance Review Cycle Launcher | Cron (quarterly/annually) | Lattice, BambooHR, Slack, Gmail | Initiates the performance review cycle, assigns reviewers, and sends instructions to all participants | High |
| 2 | Self-Assessment Completion Tracker | Cron (daily during review period) | Lattice, Slack, Gmail | Tracks self-assessment completion rates and sends escalating reminders to employees who are behind schedule | Medium |
| 3 | 360 Feedback Peer Nomination Collector | Webhook | Lattice, Slack, Google Forms | Collects peer reviewer nominations from employees and their managers and configures review assignments in Lattice | Medium |
| 4 | Goal Progress Update Reminder | Cron (bi-weekly) | Lattice, Slack, Gmail | Sends bi-weekly reminders to employees to update progress on their quarterly and annual goals in Lattice | Low |
| 5 | Performance Improvement Plan Creator | Webhook | Notion, BambooHR, DocuSign, Gmail | Generates PIP documentation from templates, routes for approval, and tracks milestone deadlines | High |
| 6 | Manager Review Calibration Scheduler | Cron (during review period) | Google Calendar, BambooHR, Slack | Schedules calibration sessions for managers within each department to ensure fair and consistent ratings | Medium |
| 7 | Review Completion Dashboard | Cron (daily during review period) | Lattice, Google Sheets, Slack | Generates a real-time completion dashboard during review cycles showing progress by department and manager | Medium |
| 8 | Continuous Feedback Nudge System | Cron (weekly) | Lattice, Slack | Sends weekly nudges encouraging managers to provide ongoing feedback to their direct reports between review cycles | Low |
| 9 | Performance Rating Distribution Analyzer | Cron (post-review cycle) | Lattice, Google Sheets, Slack | Analyzes the distribution of performance ratings across departments and flags potential calibration issues | High |
| 10 | OKR Tracking Dashboard Sync | Cron (weekly) | Lattice, Notion, Google Sheets, Slack | Syncs OKR progress from Lattice to a centralized Notion dashboard and highlights at-risk objectives | Medium |
| 11 | Performance Review Meeting Scheduler | Lattice Trigger | Lattice, Google Calendar, Slack | Automatically schedules one-on-one performance review delivery meetings between managers and direct reports | Low |
| 12 | Post-Review Compensation Recommendation Generator | Lattice Trigger | Lattice, BambooHR, Google Sheets, Slack | Generates compensation adjustment recommendations based on performance ratings and current salary positioning | High |
| 13 | New Manager Performance Training Trigger | BambooHR Trigger | BambooHR, Google Classroom, Slack, Gmail | Enrolls newly promoted managers in performance management training courses and assigns mentors | Medium |
| 14 | Quarterly Business Review Prep Automation | Cron (quarterly) | Lattice, Google Sheets, Google Slides, Slack | Compiles team performance data into presentation-ready slides for quarterly business reviews | High |
| 15 | Employee Development Plan Creator | Webhook | Lattice, Notion, Slack, Gmail | Creates personalized development plans based on performance review feedback and career aspirations | Medium |
| 16 | Skip-Level Meeting Scheduler | Cron (quarterly) | BambooHR, Google Calendar, Slack | Schedules quarterly skip-level meetings between senior leaders and individual contributors across departments | Low |
| 17 | Recognition and Feedback Aggregator for Reviews | Cron (before review cycle) | Slack, Lattice, Google Sheets | Collects all peer recognition and feedback given throughout the quarter to pre-populate review context | Medium |
| 18 | Performance Review Bias Detection Alert | Lattice Trigger | Lattice, Google Sheets, Slack | Analyzes submitted reviews for potential language bias patterns and alerts HR for review before finalization | High |
| 19 | Goal Alignment Cascade Checker | Cron (quarterly) | Lattice, Google Sheets, Slack | Verifies that individual goals align with team and company objectives and identifies misalignment gaps | Medium |
| 20 | Promotion Readiness Scorecard Generator | Cron (semi-annually) | Lattice, BambooHR, Google Sheets, Notion | Generates promotion readiness scorecards based on performance history, skill growth, and tenure milestones | High |
| 21 | One-on-One Meeting Notes Sync | Webhook | Lattice, Notion, Google Docs | Syncs one-on-one meeting notes between Lattice and the team's preferred documentation tool for continuity | Low |
| 22 | Probation Review Auto-Scheduler | Cron (daily) | BambooHR, Google Calendar, Slack, Gmail | Schedules probation period review meetings at the appropriate milestone dates for all new hires | Low |
| 23 | Team Health Assessment Survey | Cron (quarterly) | Typeform, Google Sheets, Slack, Notion | Distributes quarterly team health assessments and generates anonymized reports for each manager | Medium |
| 24 | Performance Data Export for Compensation Planning | Cron (annually) | Lattice, BambooHR, Google Sheets | Exports performance data for the compensation planning cycle, merging with salary and market data for analysis | High |
| 25 | Underperformance Early Warning System | Cron (monthly) | Lattice, BambooHR, Slack | Identifies employees showing signs of declining performance through missed goals and feedback patterns and alerts HR | High |
| 26 | Peer Feedback Request Automation | Webhook | Slack, Lattice, Gmail | Allows employees to request ad-hoc peer feedback through Slack, creating structured requests in Lattice | Low |

---

## Time & Attendance

Track time, manage leave, and ensure accurate attendance records.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | PTO Request Approval Router | BambooHR Trigger | BambooHR, Slack, Google Calendar | Routes PTO requests to the appropriate manager via Slack and automatically blocks calendars upon approval | Medium |
| 2 | Team Availability Dashboard | Cron (daily 7am) | BambooHR, Google Calendar, Slack | Posts a daily team availability summary showing who is out, in meetings, or working remotely | Low |
| 3 | Excessive Absence Alert System | Cron (weekly) | BambooHR, Google Sheets, Slack | Monitors attendance patterns and alerts managers when employees exceed absence thresholds requiring attention | Medium |
| 4 | Holiday Calendar Sync Across Systems | Cron (annually) | BambooHR, Google Calendar, Slack | Synchronizes company holidays and office closures across all calendar and HR systems by location | Medium |
| 5 | Timesheet Submission Reminder | Cron (weekly Friday 2pm) | BambooHR, Slack, Gmail | Sends reminders to employees who have not submitted their weekly timesheets before the deadline | Low |
| 6 | Overtime Threshold Alert | Cron (daily) | BambooHR, Slack, Gmail | Alerts managers when hourly employees approach or exceed overtime thresholds for proactive scheduling adjustment | Medium |
| 7 | Leave Balance Year-End Report | Cron (annually December) | BambooHR, Google Sheets, Gmail, Slack | Generates year-end leave balance reports for all employees and notifies those at risk of losing accrued time | Medium |
| 8 | Sick Leave Pattern Analyzer | Cron (monthly) | BambooHR, Google Sheets, Slack | Analyzes sick leave patterns across the organization to identify potential wellness concerns or policy issues | Medium |
| 9 | Parental Leave Tracker and Checklist | BambooHR Trigger | BambooHR, Asana, Slack, Gmail | Creates a comprehensive parental leave management checklist covering pre-leave, during-leave, and return-to-work tasks | Medium |
| 10 | Jury Duty and Civic Leave Processor | Webhook | Google Forms, BambooHR, Slack, Gmail | Processes civic duty leave requests, tracks documentation, and ensures proper pay continuation | Low |
| 11 | Bereavement Leave Auto-Processor | BambooHR Trigger | BambooHR, Slack, Gmail | Processes bereavement leave requests with sensitivity, adjusts workloads, and sends appropriate communications | Low |
| 12 | Work Schedule Change Request Handler | Webhook | Google Forms, BambooHR, Slack, Google Calendar | Handles requests for schedule changes including compressed work weeks, flexible hours, and shift swaps | Medium |
| 13 | Attendance Report Generator for Payroll | Cron (bi-monthly) | BambooHR, Gusto, Google Sheets | Compiles attendance data including PTO, sick leave, and unpaid absences for payroll processing accuracy | Medium |
| 14 | Multi-Location Time Zone Scheduler | Cron (daily) | BambooHR, Google Calendar, Slack | Identifies overlapping working hours across global teams and suggests optimal meeting times | Medium |
| 15 | Sabbatical Eligibility and Planning Automation | Cron (quarterly) | BambooHR, Gmail, Slack, Notion | Identifies employees eligible for sabbatical leave and initiates the planning and approval workflow | Medium |
| 16 | Comp Time Accrual Tracker | BambooHR Trigger | BambooHR, Google Sheets, Slack | Tracks compensatory time accrual for exempt employees who work during holidays or company events | Medium |
| 17 | Team Coverage Planner | BambooHR Trigger | BambooHR, Google Sheets, Slack | Automatically checks team coverage when PTO is requested and alerts managers if minimum staffing would be violated | Medium |
| 18 | FMLA Leave Administration Workflow | Webhook | BambooHR, DocuSign, Gmail, Google Sheets | Manages FMLA leave requests from initial certification through intermittent leave tracking and return to work | High |
| 19 | Remote Work Hours Logger | Webhook | Slack, BambooHR, Google Sheets | Allows remote employees to log their working hours via Slack commands with automatic BambooHR synchronization | Medium |
| 20 | Annual Leave Carry-Over Calculator | Cron (annually December) | BambooHR, Google Sheets, Gmail | Calculates leave carry-over amounts based on company policy, caps balances, and notifies employees of adjustments | Medium |
| 21 | Shift Swap Marketplace Manager | Webhook | Slack, BambooHR, Google Sheets | Manages a Slack-based shift swap marketplace where hourly employees can post and claim available shifts | Medium |

---

## Offboarding

Ensure thorough and respectful offboarding with nothing left behind.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Employee Offboarding Master Workflow | BambooHR Trigger | BambooHR, Asana, Slack, Gmail | Initiates the complete offboarding process by creating task lists, notifying stakeholders, and setting timelines | High |
| 2 | IT Access Revocation Coordinator | BambooHR Trigger | BambooHR, Okta, Google Admin, Jira, Slack | Schedules and executes the revocation of all system access, email, and application accounts on the departure date | High |
| 3 | Exit Interview Scheduler | BambooHR Trigger | BambooHR, Google Calendar, Gmail, Slack | Schedules exit interviews with HR during the employee's final two weeks and sends preparation materials | Low |
| 4 | Equipment Return Tracker | BambooHR Trigger | BambooHR, Jira, Google Sheets, Slack | Creates equipment return checklists, generates shipping labels for remote employees, and tracks receipt of items | Medium |
| 5 | Knowledge Transfer Plan Generator | BambooHR Trigger | BambooHR, Asana, Notion, Slack | Creates a knowledge transfer plan template and assigns documentation tasks to the departing employee and their manager | Medium |
| 6 | Final Paycheck and Benefits Notification | BambooHR Trigger | BambooHR, Gusto, Gmail | Sends departing employees details about their final paycheck, PTO payout, and benefits continuation options | Medium |
| 7 | Forwarding Email Setup and Delegation | BambooHR Trigger | BambooHR, Google Admin, Slack | Configures email forwarding, out-of-office messages, and account delegation for the departing employee's email | Medium |
| 8 | Client and Vendor Relationship Transition | BambooHR Trigger | BambooHR, Slack, Gmail, Google Sheets | Identifies external relationships owned by the departing employee and coordinates handoff communications | Medium |
| 9 | Exit Survey Distribution and Analysis | BambooHR Trigger | BambooHR, Typeform, Google Sheets, Slack | Sends anonymous exit surveys, collects responses, and adds data to the ongoing attrition analysis dataset | Medium |
| 10 | Alumni Network Invitation Sender | BambooHR Trigger | BambooHR, Gmail, LinkedIn | Sends departing employees an invitation to join the company alumni network and LinkedIn group after their last day | Low |
| 11 | Departure Announcement Coordinator | BambooHR Trigger | BambooHR, Slack, Gmail | Coordinates internal departure announcements with appropriate timing and tone set by the departing employee and their manager | Low |
| 12 | Unused PTO Payout Calculator | BambooHR Trigger | BambooHR, Gusto, Google Sheets | Calculates accrued but unused PTO based on company policy and jurisdiction requirements for final pay processing | Medium |
| 13 | Benefits Termination and COBRA Initiator | BambooHR Trigger | BambooHR, Gmail, Google Sheets | Processes benefits termination, initiates COBRA notifications, and provides continuation coverage documentation | Medium |
| 14 | Confidential Document and NDA Reminder | BambooHR Trigger | BambooHR, Gmail, DocuSign | Reminds departing employees of their confidentiality obligations and outstanding NDA commitments | Low |
| 15 | Team Workload Redistribution Planner | BambooHR Trigger | BambooHR, Asana, Slack, Google Sheets | Analyzes the departing employee's active projects and responsibilities and helps managers plan workload redistribution | Medium |
| 16 | Offboarding Compliance Checklist Verifier | BambooHR Trigger | BambooHR, Google Sheets, Slack | Verifies that all offboarding compliance steps are completed before the employee's last day and escalates gaps | Medium |
| 17 | Reference Request Policy Notifier | BambooHR Trigger | BambooHR, Gmail, Notion | Informs relevant managers about the company's reference policy for the departing employee and logs authorized references | Low |
| 18 | Payroll System Termination Processor | BambooHR Trigger | BambooHR, Gusto, ADP, Google Sheets | Processes employee termination in payroll systems, ensures final payment calculations, and generates tax documentation | High |
| 19 | Security Badge and Physical Access Revocation | BambooHR Trigger | BambooHR, Jira, Slack | Submits requests to revoke building access, parking passes, and security clearances effective on the departure date | Low |
| 20 | Post-Departure System Audit | Cron (daily) | BambooHR, Okta, Google Admin, Slack | Runs daily checks to verify that all system access has been properly revoked for recently departed employees | High |
| 21 | Involuntary Termination Documentation Workflow | Webhook | BambooHR, DocuSign, Google Drive, Slack | Manages the sensitive documentation process for involuntary terminations including legal review and signoff | High |

---

## DEI & Culture

Foster an inclusive workplace and track diversity, equity, and inclusion initiatives.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | DEI Dashboard Data Aggregator | Cron (monthly) | BambooHR, Google Sheets, Notion | Compiles monthly diversity metrics from HR data across hiring, promotions, attrition, and representation by level | High |
| 2 | Inclusive Language Checker for Job Posts | Webhook | Greenhouse, OpenAI, Slack | Scans new job postings for non-inclusive language and suggests alternatives before publication | Medium |
| 3 | Employee Resource Group Event Coordinator | Google Calendar Trigger | Google Calendar, Slack, Gmail, Notion | Manages ERG event logistics including announcements, RSVPs, calendar holds, and post-event feedback collection | Medium |
| 4 | Belonging Survey Distribution System | Cron (quarterly) | Typeform, BambooHR, Google Sheets, Slack | Distributes quarterly belonging and inclusion surveys with demographic slicing while maintaining anonymity | Medium |
| 5 | Diverse Hiring Pipeline Monitor | Cron (weekly) | Greenhouse, Google Sheets, Slack | Tracks diversity representation at each hiring pipeline stage and alerts when representation drops below targets | High |
| 6 | Cultural Celebration Calendar Manager | Cron (weekly) | Google Calendar, Slack, Notion | Highlights upcoming cultural and heritage celebrations, sends awareness messages, and suggests team activities | Low |
| 7 | Pay Equity Audit Trigger and Tracker | Cron (semi-annually) | BambooHR, Google Sheets, Slack, Notion | Initiates semi-annual pay equity audits comparing compensation across demographic groups and tracks remediation | High |
| 8 | Mentorship Program Matching Engine | Cron (quarterly) | Google Forms, BambooHR, Slack, Google Calendar | Matches mentors and mentees based on goals, backgrounds, and expertise and establishes recurring meeting schedules | Medium |
| 9 | Anonymous DEI Feedback Channel | Webhook | Google Forms, Google Sheets, Slack | Provides an anonymous channel for employees to submit DEI concerns and suggestions with HR follow-up tracking | Medium |
| 10 | Diversity Training Completion Tracker | Cron (monthly) | Google Classroom, BambooHR, Slack, Gmail | Monitors completion rates for mandatory diversity and inclusion training and sends reminders to non-completers | Medium |
| 11 | Inclusive Meeting Practices Reminder | Google Calendar Trigger | Google Calendar, Slack | Sends facilitators inclusive meeting practice tips before large meetings including accessibility considerations | Low |
| 12 | ERG Budget and Spending Tracker | Cron (monthly) | Google Sheets, QuickBooks, Slack, Notion | Tracks Employee Resource Group budgets, spending, and event ROI metrics for annual planning | Medium |
| 13 | Diversity Recruiting Source Analyzer | Cron (quarterly) | Greenhouse, Google Sheets, Slack | Analyzes which recruiting sources produce the most diverse candidate pipelines for strategic investment decisions | High |
| 14 | Accessibility Accommodation Request Processor | Webhook | Google Forms, BambooHR, Jira, Slack | Processes workplace accessibility accommodation requests, routes to facilities or IT, and tracks fulfillment timelines | Medium |
| 15 | Inclusive Benefits Feedback Collector | Cron (annually) | Typeform, Google Sheets, Slack, Notion | Collects employee feedback on benefits inclusivity covering areas like family planning, mental health, and cultural needs | Medium |
| 16 | DEI Goal Progress Reporter | Cron (quarterly) | Google Sheets, Notion, Slack | Generates quarterly progress reports against organizational DEI goals with trend visualizations and action items | High |

---

## Compliance & Legal

Stay ahead of HR compliance requirements, legal deadlines, and regulatory obligations.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Employment Law Change Monitor | Cron (weekly) | Web Scraping, Google Sheets, Slack, Gmail | Monitors employment law changes across operating jurisdictions and alerts HR leadership of relevant updates | High |
| 2 | I-9 Verification Deadline Tracker | BambooHR Trigger | BambooHR, Google Sheets, Slack, Gmail | Tracks I-9 verification deadlines for new hires ensuring completion within the legally required 3-day window | Medium |
| 3 | EEO-1 Report Data Compiler | Cron (annually) | BambooHR, Google Sheets, Slack | Compiles employee demographic data for annual EEO-1 reporting requirements with validation checks | High |
| 4 | Workplace Poster Compliance Checker | Cron (quarterly) | Google Sheets, Slack, Gmail | Verifies that required workplace posters are current across all office locations and orders replacements as needed | Low |
| 5 | Employee Complaint Intake and Routing | Webhook | Google Forms, Notion, Slack, Gmail | Captures employee complaints or grievances, assigns case numbers, and routes to the appropriate HR investigator | Medium |
| 6 | OSHA Incident Report Automation | Webhook | Google Forms, BambooHR, Google Sheets, Slack | Captures workplace incident reports, determines OSHA recordability, and files necessary documentation | Medium |
| 7 | Mandatory Training Compliance Monitor | Cron (monthly) | Google Classroom, BambooHR, Slack, Gmail | Tracks completion rates for legally mandated training programs and generates compliance risk reports by deadline | Medium |
| 8 | Document Retention Policy Enforcer | Cron (monthly) | Google Drive, BambooHR, Slack, Google Sheets | Identifies HR documents approaching or past retention deadlines and initiates appropriate archival or destruction | High |
| 9 | Harassment Training Annual Enrollment | Cron (annually) | BambooHR, Google Classroom, Gmail, Slack | Enrolls all employees in required annual harassment prevention training and tracks completion by jurisdiction | Medium |
| 10 | Labor Law Poster Update Notifier | Cron (monthly) | Web Scraping, Slack, Gmail, Google Sheets | Monitors for updated mandatory labor law postings and notifies office managers when new posters are required | Medium |
| 11 | Audit Trail Logger for HR Actions | BambooHR Trigger | BambooHR, Google Sheets, Google Cloud Storage | Maintains a tamper-evident audit log of all significant HR actions for regulatory compliance and legal discovery | High |
| 12 | Privacy Impact Assessment Trigger | Webhook | Notion, Slack, Gmail, Google Sheets | Initiates privacy impact assessments when new employee data processing activities are introduced | Medium |
| 13 | Non-Compete Agreement Tracker | Cron (quarterly) | BambooHR, Google Sheets, Slack | Tracks employees with non-compete agreements, monitors enforceability based on changing state laws, and alerts legal | Medium |
| 14 | Wage and Hour Compliance Auditor | Cron (monthly) | BambooHR, Gusto, Google Sheets, Slack | Audits timekeeping records for wage and hour compliance including meal breaks, overtime calculations, and minimum wage | High |
| 15 | ADA Interactive Process Tracker | Webhook | Google Forms, BambooHR, Notion, Slack | Manages the ADA interactive process from accommodation request through implementation and follow-up documentation | High |
| 16 | Contractor Misclassification Risk Scanner | Cron (quarterly) | Deel, BambooHR, Google Sheets, Slack | Analyzes contractor relationships against classification criteria and flags those at risk of misclassification | High |

---

## Summary

| Category | Workflow Count |
|----------|---------------|
| Recruiting & Hiring | 43 |
| Interview Management | 27 |
| Onboarding | 37 |
| Employee Management | 31 |
| Payroll & Benefits | 26 |
| Performance & Reviews | 26 |
| Time & Attendance | 21 |
| Offboarding | 21 |
| DEI & Culture | 16 |
| Compliance & Legal | 16 |
| **Total** | **264** |

---

## Getting Started

1. **Install n8n** -- Self-host or use n8n Cloud at [n8n.io](https://n8n.io)
2. **Connect your tools** -- Set up credentials for your HR tech stack in n8n
3. **Import workflows** -- Each workflow JSON file can be imported directly into n8n
4. **Customize triggers** -- Adjust cron schedules, webhook URLs, and channel names for your organization
5. **Test thoroughly** -- Run each workflow in test mode before enabling production triggers

## Contributing

Found a workflow that could be improved or have a new HR automation idea? Open an issue or submit a pull request. Please include a description of the use case, required integrations, and expected behavior.

## License

MIT License -- See the repository root for details.
