# Communication & Messaging Automation Workflows

> **300+ n8n workflows** for team messaging, email automation, SMS & voice, video meetings, notifications, multi-channel orchestration, and internal communications across every major messaging platform.

**Top Integrations:** [Slack](https://slack.com) · [Microsoft Teams](https://teams.microsoft.com) · [Discord](https://discord.com) · [Telegram](https://telegram.org) · [WhatsApp Business](https://business.whatsapp.com) · [Twilio](https://twilio.com) · [Vonage](https://vonage.com) · [Gmail](https://gmail.com) · [Outlook](https://outlook.com) · [SendGrid](https://sendgrid.com) · [Mailgun](https://mailgun.com) · [Zoom](https://zoom.us) · [Google Meet](https://meet.google.com) · [Calendly](https://calendly.com) · [Cal.com](https://cal.com) · [Loom](https://loom.com)

---

## Slack Automation (40 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | New employee Slack onboarding | Webhook | BambooHR + Slack | Auto-invite new hires to channels, send welcome DM with resources | Medium |
| 2 | Channel provisioning for projects | Webhook | Jira + Slack | Create Slack channel with naming convention when new project starts | Medium |
| 3 | Daily standup collector | Cron | Slack + Google Sheets | Post standup prompts, collect replies, compile into sheet | Medium |
| 4 | Slack message to ticket | Webhook | Slack + Jira | Convert Slack messages with emoji reaction into Jira tickets | Medium |
| 5 | PTO notification broadcaster | Webhook | BambooHR + Slack | Post team PTO calendar to channel every Monday morning | Low |
| 6 | Customer mention alerter | Webhook | Slack + Salesforce | Alert account owner when customer name mentioned in Slack | Medium |
| 7 | Approval workflow via Slack | Webhook | Slack + Google Sheets | Route approval requests with interactive buttons in DMs | High |
| 8 | Slack channel archiver | Cron | Slack + Custom Logic | Archive channels with no activity in 90 days | Medium |
| 9 | Meeting notes distributor | Webhook | Notion + Slack | Post meeting notes summary to relevant Slack channel | Low |
| 10 | Incident command channel creator | Webhook | PagerDuty + Slack | Auto-create incident channel, invite on-call, pin runbook | High |
| 11 | Slack emoji reaction tracker | Webhook | Slack + Google Sheets | Track emoji reactions on announcements for sentiment analysis | Medium |
| 12 | Deploy notification to Slack | Webhook | GitHub Actions + Slack | Post deployment status with commit details to dev channel | Low |
| 13 | Weekly metrics digest | Cron | Google Sheets + Slack | Post formatted weekly KPIs from spreadsheet to leadership channel | Medium |
| 14 | Slack thread summarizer | Webhook | Slack + OpenAI | Summarize long threads with AI when triggered by emoji reaction | High |
| 15 | Guest access manager | Webhook | Slack + Google Sheets | Manage external guest invitations with expiry tracking | Medium |
| 16 | Slack-to-email bridge | Webhook | Slack + Gmail | Forward Slack messages to email for external stakeholders | Low |
| 17 | Team mood pulse survey | Cron | Slack + Typeform + Sheets | Weekly anonymous mood check via Slack DM, compile results | Medium |
| 18 | Link preview enricher | Webhook | Slack + Clearbit + Custom | Enrich shared links with metadata and previews in thread | Medium |
| 19 | Slack channel analytics | Cron | Slack + BigQuery + Sheets | Track message volume, response times, active users per channel | High |
| 20 | Automated Slack reminders from tasks | Schedule | Asana + Slack | DM team members about upcoming task deadlines | Medium |
| 21 | Cross-channel announcement poster | Webhook | Slack + Custom Logic | Post announcement to multiple channels with tracking | Low |
| 22 | Slack workflow form processor | Webhook | Slack + Google Sheets + Gmail | Process Slack workflow form submissions and route responses | Medium |
| 23 | Knowledge base search bot | Webhook | Slack + Notion + OpenAI | Answer questions from Notion knowledge base via Slack slash command | High |
| 24 | Slack status sync with calendar | Schedule | Google Calendar + Slack | Auto-update Slack status based on calendar events | Medium |
| 25 | New Slack message translator | Webhook | Slack + DeepL | Auto-translate messages in multilingual channels | Medium |
| 26 | On-call rotation announcer | Cron | PagerDuty + Slack | Announce who is on call at start of each rotation | Low |
| 27 | Customer feedback to Slack | Webhook | Typeform + Slack + Salesforce | Route customer feedback to relevant team channel | Medium |
| 28 | Slack file organizer | Cron | Slack + Google Drive | Archive shared files from Slack to organized Drive folders | Medium |
| 29 | Sales deal alert in Slack | Webhook | Salesforce + Slack | Post deal stage changes to sales channel with deal details | Low |
| 30 | Slack user group sync with HRIS | Cron | BambooHR + Slack | Sync Slack user groups with department/team HRIS data | High |
| 31 | PR review request via Slack | Webhook | GitHub + Slack | Notify reviewers in Slack when PR is ready for review | Low |
| 32 | Slack poll creator and tallier | Webhook | Slack + Google Sheets | Create polls with reactions and auto-tally results | Medium |
| 33 | External RSS feed to Slack | Cron | RSS Feed + Slack | Post industry news to relevant channels from RSS feeds | Low |
| 34 | Slack message compliance monitor | Webhook | Slack + Custom Logic + Sheets | Flag messages containing sensitive data patterns | High |
| 35 | Birthday and anniversary bot | Cron | BambooHR + Slack | Post birthday and work anniversary celebrations | Low |
| 36 | Slack-to-CRM activity logger | Webhook | Slack + Salesforce | Log customer-related Slack conversations as CRM activities | High |
| 37 | Team capacity dashboard to Slack | Cron | Jira + Slack + Sheets | Post team capacity utilization summary weekly | High |
| 38 | Slack connect channel provisioner | Webhook | Salesforce + Slack | Auto-create Slack Connect channels for new enterprise clients | High |
| 39 | Slack keyword alert system | Webhook | Slack + Custom Logic + Email | Alert managers when specific keywords appear in channels | Medium |
| 40 | Offboarding Slack cleanup | Webhook | BambooHR + Slack | Deactivate user, reassign channels, export DM history | High |

---

## Microsoft Teams (30 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Teams channel from project creation | Webhook | Azure DevOps + Teams | Auto-create Teams channel when new project starts | Medium |
| 2 | Daily digest to Teams | Cron | SharePoint + Teams | Post daily digest of new SharePoint documents to channel | Low |
| 3 | Teams approval workflow | Webhook | Teams + Power Automate + SharePoint | Route multi-level approvals through Teams adaptive cards | High |
| 4 | Teams meeting auto-scheduler | Webhook | Outlook Calendar + Teams | Schedule recurring Teams meetings based on project milestones | Medium |
| 5 | Help desk ticket from Teams | Webhook | Teams + Jira Service Management | Convert Teams messages into support tickets | Medium |
| 6 | New hire Teams onboarding | Webhook | Azure AD + Teams | Add new employees to Teams, channels, and send welcome card | Medium |
| 7 | Teams bot for FAQ answers | Webhook | Teams + OpenAI + SharePoint | Answer common questions from SharePoint knowledge base | High |
| 8 | Incident notification to Teams | Webhook | Azure Monitor + Teams | Post critical alerts with severity and runbook links | Medium |
| 9 | Teams meeting notes transcriber | Webhook | Teams + Azure Cognitive + OneNote | Transcribe meeting recordings and save to OneNote | High |
| 10 | Project status update card | Cron | Azure DevOps + Teams | Post weekly project status adaptive card to channel | Medium |
| 11 | Teams channel lifecycle manager | Cron | Teams + Azure AD + Custom | Archive inactive channels and notify owners | Medium |
| 12 | Cross-tenant guest inviter | Webhook | Azure AD + Teams + Gmail | Manage guest access invitations across tenants | High |
| 13 | Teams compliance message export | Cron | Teams + Azure Blob + Compliance | Export messages from monitored channels for compliance | High |
| 14 | Shift schedule broadcaster | Cron | Teams Shifts + Teams | Post weekly shift schedules to team channel | Low |
| 15 | Teams meeting attendance tracker | Webhook | Teams + Google Sheets | Log meeting attendance and generate reports | Medium |
| 16 | Form submission to Teams | Webhook | Microsoft Forms + Teams | Post form responses as formatted cards to Teams channel | Low |
| 17 | Sales pipeline update to Teams | Cron | Dynamics 365 + Teams | Post pipeline changes and deal alerts to sales channel | Medium |
| 18 | Teams tag manager | Schedule | Azure AD + Teams | Sync Teams tags with organizational structure | High |
| 19 | Document approval via Teams card | Webhook | SharePoint + Teams | Send document approval request as interactive Teams card | High |
| 20 | Teams to Outlook task converter | Webhook | Teams + Outlook Tasks | Convert flagged Teams messages to Outlook tasks | Medium |
| 21 | IT request through Teams bot | Webhook | Teams + ServiceNow | Submit and track IT requests through conversational bot | High |
| 22 | Teams announcement scheduler | Cron | SharePoint List + Teams | Schedule announcements across multiple channels | Medium |
| 23 | Meeting action items extractor | Webhook | Teams + OpenAI + Planner | Extract action items from meetings and create Planner tasks | High |
| 24 | Teams external sharing monitor | Webhook | Teams + Azure Security + Email | Alert when files shared externally from Teams | High |
| 25 | Office hours booking via Teams | Webhook | Teams + Bookings + Calendar | Book office hours slots through Teams bot | Medium |
| 26 | Teams voice call logger | Webhook | Teams Phone + Dynamics 365 | Log Teams phone calls as CRM activities | Medium |
| 27 | Multilingual Teams message translator | Webhook | Teams + Azure Translator | Auto-translate messages in multilingual Teams channels | Medium |
| 28 | Teams presence-based routing | Schedule | Teams + Custom Logic | Route customer inquiries based on agent Teams presence | High |
| 29 | Offboarding Teams cleanup | Webhook | Azure AD + Teams | Remove departing employee from teams, transfer ownership | High |
| 30 | Teams adaptive card survey | Webhook | Teams + Google Sheets | Deploy surveys as adaptive cards and collect responses | Medium |

---

## Discord (25 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Welcome message for new members | Webhook | Discord + Custom Logic | Send personalized welcome DM with server rules and roles | Low |
| 2 | Role assignment by reaction | Webhook | Discord + Custom Logic | Assign roles when users react to role-selection message | Medium |
| 3 | Moderation word filter | Webhook | Discord + Custom Logic + Sheets | Auto-delete messages containing banned words, log to sheet | Medium |
| 4 | Discord to GitHub issue | Webhook | Discord + GitHub | Create GitHub issues from Discord messages with bot command | Medium |
| 5 | Community event announcer | Cron | Google Calendar + Discord | Post upcoming community events to announcements channel | Low |
| 6 | Server analytics dashboard | Cron | Discord + Google Sheets | Track member growth, message volume, active channels weekly | High |
| 7 | Support ticket from Discord | Webhook | Discord + Zendesk | Create support tickets from Discord thread with context | Medium |
| 8 | Content drop notifier | Webhook | YouTube + Discord | Announce new YouTube videos or blog posts in Discord | Low |
| 9 | Automated FAQ responder | Webhook | Discord + OpenAI + Notion | Answer frequently asked questions using AI and knowledge base | High |
| 10 | Giveaway manager | Webhook | Discord + Custom Logic + Sheets | Run giveaways with entry tracking and random winner selection | Medium |
| 11 | Member milestone celebrator | Webhook | Discord + Custom Logic | Celebrate member join anniversaries and message milestones | Low |
| 12 | Discord server backup | Cron | Discord + Google Drive | Backup channel messages, roles, and settings weekly | High |
| 13 | Twitch stream notifier | Webhook | Twitch + Discord | Alert Discord when partnered streamers go live | Low |
| 14 | Community poll system | Webhook | Discord + Google Sheets | Create polls with numbered reactions and auto-tally | Medium |
| 15 | Anti-spam protection | Webhook | Discord + Custom Logic | Rate-limit messages, detect spam patterns, auto-timeout | High |
| 16 | Product launch countdown | Cron | Discord + Custom Logic | Post countdown updates for upcoming product launches | Low |
| 17 | Discord voice channel logger | Webhook | Discord + Google Sheets | Track voice channel usage and participation | Medium |
| 18 | Bug report collector | Webhook | Discord + GitHub + Sheets | Structured bug report submission through bot prompts | Medium |
| 19 | Community leaderboard | Cron | Discord + Custom Logic + Sheets | Track and display most active community members | High |
| 20 | Auto-thread creator | Webhook | Discord + Custom Logic | Auto-create threads for new messages in support channels | Low |
| 21 | Cross-server announcement bridge | Webhook | Discord + Discord | Mirror announcements across multiple Discord servers | Medium |
| 22 | NFT/token-gated access | Webhook | Discord + Ethereum API | Grant roles based on wallet holdings verification | High |
| 23 | Scheduled message poster | Cron | Google Sheets + Discord | Post scheduled messages from a content calendar sheet | Medium |
| 24 | Feedback collector and router | Webhook | Discord + Notion + Slack | Collect community feedback and route to product team | Medium |
| 25 | Discord audit log monitor | Cron | Discord + Google Sheets + Email | Monitor and report suspicious admin actions | High |

---

## Email Automation (35 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Email auto-responder by category | Webhook | Gmail + OpenAI | Classify inbound emails and send contextual auto-replies | High |
| 2 | Attachment extractor to cloud | Webhook | Gmail + Google Drive + Sheets | Save email attachments to organized Drive folders | Medium |
| 3 | Newsletter digest compiler | Cron | Gmail + OpenAI + Notion | Compile and summarize newsletter subscriptions weekly | High |
| 4 | Email to task converter | Webhook | Gmail + Asana | Create tasks from starred or labeled emails | Medium |
| 5 | Bounce and complaint handler | Webhook | SendGrid + Google Sheets + CRM | Process bounces, update contact records, clean lists | High |
| 6 | Drip campaign engine | Cron | SendGrid + Airtable | Run multi-step email drip campaigns with delay logic | High |
| 7 | Email signature updater | Cron | Gmail API + Google Sheets | Update email signatures across org from template | Medium |
| 8 | Meeting request auto-scheduler | Webhook | Gmail + Calendly + Calendar | Detect meeting requests and send scheduling link | Medium |
| 9 | Invoice email processor | Webhook | Gmail + QuickBooks + Google Drive | Extract invoice data from emails, file and log in accounting | High |
| 10 | Email sentiment monitor | Webhook | Gmail + OpenAI + Slack | Analyze inbound email sentiment and flag urgent issues | High |
| 11 | Shared inbox router | Webhook | Gmail + Custom Logic + Slack | Route shared inbox emails to correct team members | Medium |
| 12 | Follow-up reminder engine | Cron | Gmail + Custom Logic + Slack | Remind if sent email not replied to within threshold | Medium |
| 13 | Email template manager | Webhook | Notion + Gmail | Manage and deploy email templates from Notion library | Medium |
| 14 | Unsubscribe processor | Webhook | SendGrid + Airtable | Process unsubscribe requests across all mailing lists | Medium |
| 15 | Email deliverability monitor | Cron | SendGrid + Google Sheets + Slack | Track open rates, bounce rates, spam complaints daily | High |
| 16 | Transactional email logger | Webhook | SendGrid + BigQuery | Log all transactional emails for audit and analysis | Medium |
| 17 | Calendar invite email parser | Webhook | Gmail + Google Calendar | Parse calendar invites from emails and add to calendar | Medium |
| 18 | Outlook rule sync across devices | Schedule | Outlook + Custom Logic | Ensure consistent email rules across all devices | High |
| 19 | Email-to-CRM contact creator | Webhook | Gmail + Salesforce | Create CRM contact from new unique inbound email sender | Medium |
| 20 | Cold email warm-up rotation | Cron | Gmail + Mailgun + Sheets | Rotate email accounts to maintain sender reputation | High |
| 21 | Email thread consolidator | Webhook | Gmail + OpenAI + Notion | Consolidate long email threads into summary documents | High |
| 22 | Automated email report sender | Cron | Google Sheets + Gmail | Send formatted reports to stakeholders on schedule | Medium |
| 23 | Email compliance scanner | Webhook | Gmail + Custom Logic | Scan outbound emails for compliance keywords and data | High |
| 24 | Multi-account email aggregator | Cron | Gmail + Outlook + Custom | Aggregate emails from multiple accounts into unified view | High |
| 25 | Email marketing A/B tester | Webhook | SendGrid + Google Sheets | Run A/B tests on subject lines, content, send times | High |
| 26 | Customer email pattern analyzer | Cron | Gmail + BigQuery + Sheets | Analyze customer email patterns for insights | High |
| 27 | Delayed email scheduler | Webhook | Gmail + Custom Logic | Queue emails to send at optimal times by timezone | Medium |
| 28 | Email forwarding rule manager | Webhook | Gmail + Google Sheets | Manage conditional email forwarding rules from spreadsheet | Medium |
| 29 | Mailbox health monitor | Cron | Gmail + SendGrid + Slack | Monitor mailbox storage, sending limits, reputation | Medium |
| 30 | Email campaign performance tracker | Cron | Mailgun + Google Sheets + Slack | Track campaign metrics and compare to benchmarks | High |
| 31 | Out-of-office auto-setup | Webhook | BambooHR + Gmail | Auto-configure OOO replies based on approved PTO | Low |
| 32 | Vendor email classifier | Webhook | Gmail + OpenAI + Sheets | Classify vendor emails by category and priority | Medium |
| 33 | Email archive and retention | Cron | Gmail + Google Drive + Custom | Archive old emails based on retention policies | High |
| 34 | Feedback email loop closer | Webhook | Gmail + Salesforce + OpenAI | Detect resolved issues in email threads and update CRM | High |
| 35 | Email onboarding sequence | Webhook | SendGrid + Airtable + Custom | Trigger personalized onboarding email series for new users | Medium |

---

## SMS & Voice (30 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Appointment reminder SMS | Cron | Calendly + Twilio | Send SMS reminder 24h and 1h before appointments | Low |
| 2 | Two-factor auth SMS sender | Webhook | Custom Auth + Twilio | Send OTP codes via SMS for two-factor authentication | Medium |
| 3 | Order status SMS updater | Webhook | Shopify + Twilio | Send SMS updates when order status changes | Medium |
| 4 | Inbound SMS to helpdesk | Webhook | Twilio + Zendesk + Slack | Route inbound SMS to support tickets | Medium |
| 5 | SMS survey sender and collector | Cron | Twilio + Google Sheets | Send SMS surveys and collect keyword responses | Medium |
| 6 | Emergency broadcast SMS | Webhook | Custom + Twilio | Mass SMS notification for emergencies from trigger | High |
| 7 | SMS opt-in/opt-out manager | Webhook | Twilio + Airtable | Manage SMS subscription preferences and compliance | Medium |
| 8 | Voice call IVR menu builder | Webhook | Twilio + Custom Logic | Build interactive voice response menus for inbound calls | High |
| 9 | Call recording transcriber | Webhook | Twilio + OpenAI + Google Drive | Transcribe call recordings and save transcripts | High |
| 10 | Missed call follow-up | Webhook | Twilio + Gmail + Salesforce | Auto-send email when business call goes unanswered | Low |
| 11 | SMS chatbot with AI | Webhook | Twilio + OpenAI + Custom | Conversational AI chatbot via SMS for customer support | High |
| 12 | Vonage voice broadcast | Webhook | Vonage + Google Sheets | Broadcast voice messages to a contact list | Medium |
| 13 | WhatsApp order confirmation | Webhook | Shopify + Twilio WhatsApp | Send order confirmations via WhatsApp | Medium |
| 14 | Call sentiment analyzer | Webhook | Twilio + OpenAI + Sheets | Analyze call recordings for customer sentiment | High |
| 15 | SMS marketing campaign sender | Cron | Airtable + Twilio | Send targeted SMS campaigns with personalization | Medium |
| 16 | Voicemail to email transcription | Webhook | Twilio + OpenAI + Gmail | Transcribe voicemails and email to recipient | Medium |
| 17 | Click-to-call from CRM | Webhook | Salesforce + Twilio | Initiate calls from CRM with one click | Medium |
| 18 | SMS delivery receipt tracker | Webhook | Twilio + Google Sheets | Track SMS delivery status and failure rates | Medium |
| 19 | Voice call queue manager | Webhook | Twilio + Custom Logic + Slack | Manage call queue with hold music and agent routing | High |
| 20 | Appointment booking via SMS | Webhook | Twilio + Calendly | Allow customers to book appointments through SMS conversation | High |
| 21 | Bulk SMS sender with throttling | Manual | Google Sheets + Twilio | Send bulk SMS with rate limiting and retry logic | Medium |
| 22 | Phone number verification | Webhook | Twilio Lookup + Custom | Verify and validate phone numbers before outreach | Low |
| 23 | Conference call setup automation | Webhook | Twilio + Google Calendar | Auto-setup conference calls for scheduled meetings | Medium |
| 24 | SMS payment reminder | Cron | Stripe + Twilio | Send payment due reminders via SMS | Medium |
| 25 | Voice callback scheduler | Webhook | Twilio + Custom Logic + Calendar | Allow customers to request callback at preferred time | Medium |
| 26 | Multi-language SMS router | Webhook | Twilio + DeepL + Custom | Detect language and route SMS to appropriate agent | High |
| 27 | Call disposition logger | Webhook | Twilio + Salesforce + Sheets | Log call outcomes and dispositions to CRM | Medium |
| 28 | SMS contact list cleaner | Cron | Twilio Lookup + Airtable | Validate and clean SMS contact lists periodically | Medium |
| 29 | Interactive voice survey | Webhook | Vonage + Google Sheets | Conduct phone surveys with keypad response collection | High |
| 30 | Escalation call trigger | Webhook | PagerDuty + Twilio | Auto-call on-call engineer for critical incidents | High |

---

## Video & Meetings (25 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Auto-schedule Zoom from form | Webhook | Typeform + Zoom + Gmail | Create Zoom meeting and send invite from form submission | Medium |
| 2 | Meeting recording to Drive | Webhook | Zoom + Google Drive + Slack | Auto-save meeting recordings to organized Drive folders | Medium |
| 3 | Google Meet link generator | Webhook | Google Calendar + Gmail | Auto-create Meet links for calendar events | Low |
| 4 | Zoom webinar registration handler | Webhook | Zoom + Mailchimp + Salesforce | Process webinar registrations across platforms | Medium |
| 5 | Meeting transcript summarizer | Webhook | Zoom + OpenAI + Notion | Transcribe and AI-summarize meeting recordings | High |
| 6 | Zoom attendance reporter | Webhook | Zoom + Google Sheets + Gmail | Track webinar attendance and send report to host | Medium |
| 7 | Loom video to knowledge base | Webhook | Loom + Notion | Auto-add Loom recordings to Notion knowledge base with tags | Medium |
| 8 | Calendar conflict resolver | Schedule | Google Calendar + Zoom + Slack | Detect double-bookings and prompt rescheduling | Medium |
| 9 | Webinar follow-up sequence | Webhook | Zoom + SendGrid + CRM | Trigger different follow-ups for attendees vs no-shows | Medium |
| 10 | Meeting cost calculator | Cron | Google Calendar + BambooHR + Sheets | Calculate meeting costs based on attendee salaries | High |
| 11 | Recurring meeting health checker | Cron | Google Calendar + Slack | Audit recurring meetings and suggest cancellations | Medium |
| 12 | Video interview scheduler | Webhook | Lever + Zoom + Gmail | Schedule video interviews with candidates | Medium |
| 13 | Meeting-free day enforcer | Schedule | Google Calendar + Slack | Protect no-meeting days by declining auto-scheduled meetings | Medium |
| 14 | Zoom room reservation system | Webhook | Zoom Rooms + Google Calendar | Manage physical room bookings linked to Zoom meetings | High |
| 15 | Post-call action item dispatcher | Webhook | Zoom + OpenAI + Asana + Slack | Extract action items from transcripts and assign tasks | High |
| 16 | Cal.com booking processor | Webhook | Cal.com + Salesforce + Slack | Process Cal.com bookings into CRM and notify team | Medium |
| 17 | Webinar replay distributor | Webhook | Zoom + S3 + SendGrid | Host and distribute webinar replays to registrants | Medium |
| 18 | Meeting agenda enforcer | Schedule | Google Calendar + Notion + Slack | Require agenda link before meeting start, remind if missing | Medium |
| 19 | Video testimonial collector | Webhook | Typeform + Loom + Google Drive | Request and collect customer video testimonials | Medium |
| 20 | Zoom breakout room planner | Webhook | Google Sheets + Zoom | Pre-assign breakout rooms based on attendee data | High |
| 21 | Meeting analytics dashboard | Cron | Google Calendar + Zoom + Sheets | Track meeting hours, frequency, and patterns per team | High |
| 22 | Automatic meeting rescheduler | Webhook | Google Calendar + Gmail | Auto-offer reschedule options when conflicts arise | Medium |
| 23 | Training session recorder and tagger | Webhook | Zoom + Google Drive + Notion | Record, tag, and catalog training sessions | Medium |
| 24 | External meeting prep kit | Webhook | Google Calendar + Clearbit + Notion | Generate prep kit for external meetings with attendee research | High |
| 25 | Meeting burnout detector | Cron | Google Calendar + Slack | Alert managers when team members exceed meeting thresholds | Medium |

---

## Telegram & WhatsApp (25 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Telegram bot for order tracking | Webhook | Telegram + Shopify | Allow customers to check order status via Telegram bot | Medium |
| 2 | WhatsApp Business auto-reply | Webhook | WhatsApp Business + OpenAI | AI-powered auto-replies to customer WhatsApp messages | High |
| 3 | Telegram channel content poster | Cron | RSS Feed + Telegram | Auto-post curated content to Telegram channels | Low |
| 4 | WhatsApp appointment booker | Webhook | WhatsApp Business + Calendly | Book appointments through WhatsApp conversation | High |
| 5 | Telegram group admin bot | Webhook | Telegram + Custom Logic | Anti-spam, welcome messages, and group moderation | Medium |
| 6 | WhatsApp catalog sender | Webhook | WhatsApp Business + Shopify | Send product catalogs via WhatsApp to inquiring customers | Medium |
| 7 | Telegram alert system | Webhook | Custom Monitoring + Telegram | Send critical system alerts to Telegram group | Low |
| 8 | WhatsApp customer support router | Webhook | WhatsApp Business + Zendesk | Route WhatsApp messages to support agents by category | High |
| 9 | Telegram poll and quiz bot | Webhook | Telegram + Google Sheets | Create interactive polls and quizzes in Telegram groups | Medium |
| 10 | WhatsApp bulk message sender | Manual | Google Sheets + WhatsApp Business | Send personalized bulk messages with template compliance | Medium |
| 11 | Telegram file sharing bot | Webhook | Telegram + Google Drive | Share and receive files through Telegram bot with Drive storage | Medium |
| 12 | WhatsApp payment reminder | Cron | Stripe + WhatsApp Business | Send payment reminders and collect confirmations | Medium |
| 13 | Telegram news aggregator bot | Cron | News API + OpenAI + Telegram | Send curated and summarized news to subscribers | High |
| 14 | WhatsApp lead qualifier | Webhook | WhatsApp Business + OpenAI + CRM | Qualify leads through WhatsApp conversation and push to CRM | High |
| 15 | Telegram to Slack bridge | Webhook | Telegram + Slack | Mirror messages between Telegram group and Slack channel | Medium |
| 16 | WhatsApp template message manager | Webhook | WhatsApp Business + Airtable | Manage and deploy approved WhatsApp message templates | Medium |
| 17 | Telegram event RSVP bot | Webhook | Telegram + Google Calendar + Sheets | Collect RSVPs and manage event attendance via Telegram | Medium |
| 18 | WhatsApp feedback collector | Webhook | WhatsApp Business + Google Sheets | Collect structured feedback through WhatsApp conversation | Medium |
| 19 | Telegram scheduled message bot | Cron | Google Sheets + Telegram | Schedule messages for future delivery in Telegram | Low |
| 20 | WhatsApp delivery tracking | Webhook | Shipping API + WhatsApp Business | Send real-time delivery updates via WhatsApp | Medium |
| 21 | Telegram user verification bot | Webhook | Telegram + Custom Logic | Verify new group members with CAPTCHA challenge | Medium |
| 22 | WhatsApp interactive menu bot | Webhook | WhatsApp Business + Custom Logic | Build interactive menus with list and button messages | High |
| 23 | Telegram to email forwarder | Webhook | Telegram + Gmail | Forward Telegram messages to email with formatting | Low |
| 24 | WhatsApp broadcast analytics | Cron | WhatsApp Business + Google Sheets | Track broadcast message delivery and read rates | Medium |
| 25 | Telegram community engagement tracker | Cron | Telegram + Sheets + Slack | Track community engagement metrics and top contributors | High |

---

## Internal Communications (30 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Company-wide announcement system | Webhook | Notion + Slack + Teams + Gmail | Distribute announcements across all communication channels | High |
| 2 | Employee directory updater | Cron | BambooHR + Notion + Slack | Keep employee directory synced across platforms | Medium |
| 3 | Town hall Q&A collector | Webhook | Slack + Google Sheets | Collect anonymous questions before town halls | Low |
| 4 | Department newsletter generator | Cron | Notion + OpenAI + Gmail | Auto-compile and send department newsletters monthly | High |
| 5 | Policy update notifier | Webhook | SharePoint + Slack + Gmail | Notify all employees when policies are updated | Medium |
| 6 | Internal event calendar sync | Cron | Google Calendar + Slack + Teams | Keep internal event calendars synced across platforms | Medium |
| 7 | Employee suggestion box | Webhook | Typeform + Notion + Slack | Collect, categorize, and route employee suggestions | Medium |
| 8 | OKR progress broadcaster | Cron | Google Sheets + Slack | Post weekly OKR progress updates to team channels | Medium |
| 9 | Cross-department request router | Webhook | Typeform + Slack + Asana | Route cross-team requests to correct departments | Medium |
| 10 | Internal knowledge base updater | Webhook | Google Docs + Notion + Slack | Sync knowledge base and notify of updates | Medium |
| 11 | All-hands meeting prep automation | Cron | Google Sheets + Notion + Slack | Compile all-hands agenda from submitted topics | Medium |
| 12 | Employee recognition broadcaster | Webhook | Slack + Teams + Gmail | Broadcast peer recognition across channels | Low |
| 13 | Change management communicator | Webhook | Notion + Slack + Gmail + Teams | Orchestrate multi-phase change communications | High |
| 14 | Internal survey distributor | Cron | Typeform + Slack + Gmail | Distribute surveys with reminders and track completion | Medium |
| 15 | Team restructure announcer | Webhook | BambooHR + Slack + Gmail | Communicate org changes to affected teams | High |
| 16 | Project milestone announcer | Webhook | Asana + Slack + Teams | Announce when projects hit key milestones | Low |
| 17 | Executive communication scheduler | Cron | Notion + Gmail + Slack | Schedule executive messages to send at optimal times | Medium |
| 18 | Internal job posting distributor | Webhook | Lever + Slack + Gmail | Post open positions to internal channels | Low |
| 19 | Company metrics dashboard broadcaster | Cron | Google Sheets + Slack + Teams | Distribute daily company health metrics | Medium |
| 20 | Cultural values spotlight | Cron | Notion + Slack | Spotlight employees living company values weekly | Low |
| 21 | Emergency communication chain | Webhook | Custom + Twilio + Slack + Gmail | Multi-channel emergency communication with escalation | High |
| 22 | Inter-team dependency tracker | Cron | Jira + Slack | Alert when blocked dependencies need cross-team attention | Medium |
| 23 | New tool/process announcer | Webhook | Notion + Slack + Gmail + Loom | Announce new tools with training videos and guides | Medium |
| 24 | Feedback loop closer | Webhook | Google Sheets + Slack + Gmail | Close the loop on employee suggestions with responses | Medium |
| 25 | Internal communication analytics | Cron | Slack + Gmail + Sheets | Track communication effectiveness and engagement rates | High |
| 26 | Leadership update compiler | Cron | Notion + OpenAI + Gmail | Compile leadership updates from multiple contributors | High |
| 27 | Cross-timezone meeting scheduler | Webhook | Google Calendar + Slack + World Time API | Find optimal meeting times across global teams | High |
| 28 | Onboarding communication sequence | Webhook | BambooHR + Slack + Gmail | Day-by-day communication sequence for new hires | Medium |
| 29 | IT outage communicator | Webhook | PagerDuty + Slack + Teams + Email | Real-time outage updates across all internal channels | High |
| 30 | Annual review communication manager | Cron | BambooHR + Gmail + Slack | Manage annual review schedule communications | Medium |

---

## Notifications & Alerts (35 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Multi-channel notification router | Webhook | Custom + Slack + Email + SMS | Route notifications to correct channel based on urgency | High |
| 2 | Uptime monitor alerter | Cron | UptimeRobot + Slack + PagerDuty + SMS | Alert on website downtime via preferred channel | Medium |
| 3 | Payment received notification | Webhook | Stripe + Slack + Gmail | Notify team when payments are received | Low |
| 4 | New signup alert | Webhook | Auth0 + Slack + Salesforce | Alert sales team when high-value user signs up | Low |
| 5 | Low inventory alert | Cron | Shopify + Slack + Gmail | Alert when product inventory drops below threshold | Medium |
| 6 | Security incident notifier | Webhook | AWS CloudTrail + Slack + PagerDuty + Email | Immediate notification on security events | High |
| 7 | SLA breach warning | Cron | Zendesk + Slack + SMS | Warn before SLA breaches with escalation ladder | High |
| 8 | Budget threshold alert | Cron | QuickBooks + Slack + Gmail | Alert when department spending approaches budget limit | Medium |
| 9 | Customer churn risk alert | Schedule | Product DB + Slack + Email | Notify CS team when customer shows churn signals | High |
| 10 | Build failure notification | Webhook | GitHub Actions + Slack + Email | Notify developers when CI/CD builds fail | Low |
| 11 | Review/rating alert | Webhook | G2 + App Store + Slack | Alert on new product reviews across platforms | Medium |
| 12 | Contract expiry reminder chain | Cron | Salesforce + Gmail + Slack + SMS | Escalating reminders at 90, 60, 30, 7 days before expiry | Medium |
| 13 | Error rate spike detector | Cron | Datadog + Slack + PagerDuty | Alert when application error rates exceed thresholds | High |
| 14 | Social mention alert | Webhook | Mention + Slack + Gmail | Alert on brand mentions across social media | Medium |
| 15 | New feature request notification | Webhook | Intercom + Slack + Notion | Notify product team of new feature requests | Low |
| 16 | Competitor price change alert | Cron | Custom Scraper + Slack + Gmail | Monitor and alert on competitor pricing changes | High |
| 17 | SSL certificate expiry warning | Cron | Custom + Slack + Email + PagerDuty | Alert 30/14/7/1 days before SSL certificate expiration | Medium |
| 18 | Database backup failure alert | Webhook | AWS RDS + Slack + PagerDuty | Immediate alert when scheduled backups fail | High |
| 19 | Customer milestone notification | Webhook | Product DB + Slack + Gmail | Celebrate customer milestones (100th login, 1 year, etc.) | Low |
| 20 | PR approval needed reminder | Cron | GitHub + Slack | Remind reviewers of pending PR reviews daily | Low |
| 21 | Pipeline stage change alert | Webhook | Salesforce + Slack + Gmail | Alert team on deal progression through pipeline | Low |
| 22 | Server resource alert | Cron | AWS CloudWatch + Slack + PagerDuty | Alert when CPU, memory, or disk exceeds thresholds | High |
| 23 | New competitor content alert | Cron | RSS + OpenAI + Slack | Alert when competitors publish new content | Medium |
| 24 | Employee birthday reminder | Cron | BambooHR + Slack + Gmail | Send birthday reminders to managers day before | Low |
| 25 | Failed payment retry notification | Webhook | Stripe + Twilio + Gmail | Notify customers of failed payments with retry link | Medium |
| 26 | API deprecation notice | Cron | Custom + Slack + Gmail | Alert developers of upcoming API deprecations | Medium |
| 27 | Scheduled maintenance notifier | Webhook | Custom + Slack + Email + Status Page | Coordinate maintenance window communications | Medium |
| 28 | Goal achievement alert | Webhook | Google Sheets + Slack + Gmail | Celebrate when team goals are achieved | Low |
| 29 | Third-party service status monitor | Cron | StatusPage API + Slack | Monitor status pages of critical third-party services | Medium |
| 30 | Data anomaly detector | Cron | BigQuery + Slack + PagerDuty | Alert when data metrics deviate from normal ranges | High |
| 31 | New employee notification to team | Webhook | BambooHR + Slack + Gmail | Notify team about new hire before start date | Low |
| 32 | Expense approval notification | Webhook | Expensify + Slack + Gmail | Notify approvers of pending expense reports | Medium |
| 33 | Compliance deadline reminder | Cron | Google Sheets + Slack + Gmail + SMS | Escalating reminders for compliance deadlines | Medium |
| 34 | Feature flag change notification | Webhook | LaunchDarkly + Slack | Alert when feature flags are toggled in production | Low |
| 35 | Capacity planning threshold alert | Cron | AWS + Google Sheets + Slack | Alert when infrastructure approaches capacity limits | High |

---

## Multi-Channel (25 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Omni-channel customer support router | Webhook | Slack + Email + WhatsApp + Zendesk | Route customer messages from any channel to support queue | High |
| 2 | Cross-platform message sync | Webhook | Slack + Teams + Discord | Mirror messages across Slack, Teams, and Discord channels | High |
| 3 | Unified notification center | Webhook | Custom + Slack + Email + SMS + Push | Route notifications to user's preferred channel | High |
| 4 | Campaign launch broadcaster | Webhook | Notion + Slack + Email + SMS + Discord | Coordinate campaign launch announcements across channels | High |
| 5 | Customer journey communicator | Webhook | Segment + Email + SMS + WhatsApp + Push | Trigger communications at each customer journey stage | High |
| 6 | Incident communication orchestrator | Webhook | PagerDuty + Slack + Email + SMS + Status Page | Coordinate incident comms across all stakeholder channels | High |
| 7 | Multi-channel feedback aggregator | Webhook | Email + Slack + WhatsApp + Telegram + Sheets | Aggregate feedback from all channels into single dashboard | High |
| 8 | Event promotion multi-poster | Webhook | Eventbrite + Slack + Email + Discord + Telegram | Promote events across all community channels | Medium |
| 9 | Customer onboarding multi-touch | Webhook | CRM + Email + SMS + WhatsApp + Slack | Orchestrate onboarding touchpoints across channels | High |
| 10 | Product update broadcaster | Webhook | Notion + Email + Slack + Discord + Telegram | Distribute product updates to all relevant channels | Medium |
| 11 | Support escalation chain | Webhook | Zendesk + Slack + SMS + Phone + Email | Multi-channel escalation when support tickets breach SLA | High |
| 12 | Unified message search | Webhook | Slack + Email + Teams + Custom | Search messages across all platforms from single interface | High |
| 13 | Cross-channel conversation context | Webhook | Intercom + Slack + Email + CRM | Maintain conversation context when customer switches channels | High |
| 14 | Multi-platform status updater | Webhook | Custom + Slack + Teams + Discord + Email | Update user status consistently across all platforms | Medium |
| 15 | Channel preference learner | Webhook | Custom + Analytics + Sheets | Track and learn user channel preferences for routing | High |
| 16 | Coordinated outage notification | Webhook | Custom + Email + SMS + Slack + Teams + Twitter | Notify all stakeholders of outages via their preferred channel | High |
| 17 | Multi-channel drip campaign | Cron | Airtable + Email + SMS + WhatsApp | Run drip campaigns across email, SMS, and WhatsApp | High |
| 18 | Unified contact center | Webhook | Twilio + Slack + Email + CRM | Unified queue for calls, chats, emails, and messages | High |
| 19 | Cross-platform analytics unifier | Cron | Slack + Email + SMS + Sheets | Unify engagement analytics from all communication channels | High |
| 20 | Multi-channel reminder system | Cron | Custom + Slack + Email + SMS + WhatsApp | Send reminders via the channel most likely to be seen | Medium |
| 21 | Community announcement syncer | Webhook | Notion + Slack + Discord + Telegram + Email | Sync community announcements across all platforms | Medium |
| 22 | Multi-channel survey distributor | Webhook | Typeform + Slack + Email + SMS + WhatsApp | Distribute surveys via each user's preferred channel | Medium |
| 23 | Consistent brand message enforcer | Webhook | Notion + Slack + Email + Social | Ensure brand consistency across all channels | Medium |
| 24 | Cross-channel conversation stitcher | Webhook | Custom + CRM + All Channels | Stitch conversations when users move between channels | High |
| 25 | Multi-channel opt-in/opt-out manager | Webhook | Custom + Email + SMS + WhatsApp + Push | Manage communication preferences across all channels | High |

---

## Getting Started

```bash
# Install n8n
npm install n8n -g

# Start n8n
n8n start

# Open http://localhost:5678
# Import any workflow JSON and customize
```

---

*Part of the [n8n Workflows Mega Collection](../README.md) — 5,000+ automation workflows*
