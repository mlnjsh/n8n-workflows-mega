# Sales & CRM Automation Workflows

> **300+ n8n workflows** for lead management, pipeline tracking, deal closing, outreach sequences, revenue operations, and sales analytics across every major CRM platform.

**Top Integrations:** [Salesforce](https://salesforce.com) · [HubSpot CRM](https://hubspot.com) · [Pipedrive](https://pipedrive.com) · [Close](https://close.com) · [Zoho CRM](https://zoho.com/crm) · [Freshsales](https://freshworks.com/crm) · [Copper](https://copper.com) · [Apollo.io](https://apollo.io) · [Outreach](https://outreach.io) · [SalesLoft](https://salesloft.com) · [Gong](https://gong.io) · [ZoomInfo](https://zoominfo.com) · [Clearbit](https://clearbit.com) · [Calendly](https://calendly.com) · [DocuSign](https://docusign.com) · [PandaDoc](https://pandadoc.com) · [Stripe](https://stripe.com)

---

## Lead Management (40 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Inbound lead capture to CRM | Webhook | Typeform + Salesforce | Auto-create contact and deal from form submission | Low |
| 2 | Lead enrichment on creation | Webhook | Pipedrive + Clearbit | Enrich new leads with company data, revenue, employee count | Medium |
| 3 | Lead scoring model | Schedule | HubSpot + Google Sheets | Score leads based on engagement, firmographics, behavior | High |
| 4 | Duplicate lead detection | Schedule | Salesforce + Custom Logic | Find and merge duplicate contacts weekly | High |
| 5 | Lead assignment by territory | Webhook | Salesforce + Custom Logic | Route leads to sales reps by geography/industry | Medium |
| 6 | Round-robin lead distribution | Webhook | HubSpot + Slack | Distribute leads evenly across team members | Medium |
| 7 | Lead source attribution | Webhook | GA4 + Salesforce + UTM Parser | Track which channels generate best leads | High |
| 8 | Website visitor to lead | Webhook | Clearbit Reveal + Salesforce | Identify anonymous visitors and create leads | High |
| 9 | LinkedIn lead import | Schedule | LinkedIn + Pipedrive | Import LinkedIn connections as leads | Medium |
| 10 | Trade show lead processor | Webhook | Google Sheets + Salesforce + Gmail | Import scanned badges, create contacts, send follow-up | Medium |
| 11 | Chatbot lead to CRM | Webhook | Intercom + HubSpot | Create lead when chatbot qualifies visitor | Low |
| 12 | Email subscription to lead | Webhook | Mailchimp + Salesforce | Convert email subscribers to sales leads | Low |
| 13 | Product signup to lead | Webhook | Auth0 + Pipedrive + Slack | Create CRM lead from product trial signup | Medium |
| 14 | Lead response time tracker | Webhook | Salesforce + Slack | Alert if lead not contacted within SLA | Medium |
| 15 | Cold lead reactivation | Cron | Pipedrive + Gmail | Re-engage leads with no activity in 90 days | Medium |
| 16 | Lead qualification bot | Webhook | OpenAI + Salesforce | AI qualifies leads based on conversation data | High |
| 17 | Webinar attendee to lead | Webhook | Zoom + HubSpot | Create leads from webinar registrants/attendees | Low |
| 18 | Inbound call to lead | Webhook | Twilio + Salesforce | Log inbound calls as new leads | Medium |
| 19 | Partner referral lead tracker | Webhook | Typeform + Pipedrive + Slack | Track partner-referred leads with attribution | Medium |
| 20 | Content download lead capture | Webhook | WordPress + HubSpot | Create lead when gated content is downloaded | Low |
| 21 | Free trial lead nurture trigger | Webhook | Product DB + ActiveCampaign | Start nurture when trial user meets criteria | Medium |
| 22 | Lead data cleanup automation | Cron | Salesforce + NeverBounce | Validate emails, standardize phone numbers weekly | High |
| 23 | Multi-touch lead scoring | Schedule | HubSpot + Mixpanel + Sheets | Score based on email opens, site visits, content views | High |
| 24 | Lead lifecycle stage updater | Schedule | HubSpot + Custom Logic | Auto-move leads through lifecycle stages | Medium |
| 25 | ICP match detector | Webhook | Clearbit + Salesforce + Slack | Alert when lead matches ideal customer profile | High |
| 26 | Lead to opportunity converter | Webhook | Salesforce + Slack | Auto-convert qualified leads to opportunities | Medium |
| 27 | Event registration lead | Webhook | Eventbrite + Salesforce | Create leads from event registrations | Low |
| 28 | Podcast listener lead capture | Webhook | Typeform + Pipedrive | Capture leads from podcast CTAs | Low |
| 29 | G2/Capterra review lead | Webhook | G2 API + Salesforce + Slack | Alert sales when prospect views product on G2 | Medium |
| 30 | Lead warm-up sequence | Webhook | Pipedrive + Lemlist | Auto-start email warm-up for new leads | Medium |
| 31 | ABM target account identifier | Schedule | ZoomInfo + Salesforce | Identify target accounts matching ABM criteria | High |
| 32 | Intent data lead scorer | Schedule | Bombora + Salesforce + Slack | Score leads based on buying intent signals | High |
| 33 | Lead SLA violation alert | Schedule | Salesforce + Slack + PagerDuty | Escalate if leads uncontacted beyond SLA | Medium |
| 34 | Competitive deal tracker | Webhook | Salesforce + Slack | Flag leads mentioning competitors | Medium |
| 35 | Lead-to-account matching | Schedule | Salesforce + Custom Logic | Match leads to existing accounts automatically | High |
| 36 | PQL (Product Qualified Lead) detector | Schedule | Product DB + Salesforce + Slack | Identify users showing buying behavior in product | High |
| 37 | Lead feedback loop | Webhook | Salesforce + Slack | Sales reps rate lead quality, feed back to marketing | Medium |
| 38 | Social selling lead capture | Schedule | LinkedIn + Pipedrive | Track social engagement and create leads | Medium |
| 39 | Lead aging report | Cron | Salesforce + Sheets + Slack | Weekly report on stale leads by owner | Medium |
| 40 | Anonymous to known lead converter | Webhook | Segment + Clearbit + CRM | De-anonymize website visitors into CRM leads | High |

---

## Pipeline Management (35 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Deal stage change notification | Webhook | Salesforce + Slack | Notify team when deals move stages | Low |
| 2 | Pipeline velocity calculator | Cron | Salesforce + Sheets | Calculate avg time in each stage weekly | High |
| 3 | Stale deal alert | Schedule | Pipedrive + Slack | Flag deals stuck in stage too long | Medium |
| 4 | Pipeline health dashboard | Cron | HubSpot + Sheets + Slack | Weekly pipeline coverage and health metrics | High |
| 5 | Deal risk predictor | Schedule | Salesforce + OpenAI | AI predicts deals at risk of slipping | High |
| 6 | Weighted pipeline report | Cron | Salesforce + Sheets | Calculate weighted pipeline by probability | Medium |
| 7 | Stage gate enforcement | Webhook | Salesforce + Custom Logic | Require fields before advancing deal stage | Medium |
| 8 | Deal close date prediction | Schedule | Salesforce + ML Model | Predict likely close dates from historical data | High |
| 9 | Pipeline trend analysis | Cron | Salesforce + BigQuery + Sheets | Month-over-month pipeline growth trends | High |
| 10 | Multi-pipeline router | Webhook | Pipedrive + Custom Logic | Route deals to correct pipeline by product/region | Medium |
| 11 | Deal amount change tracker | Webhook | Salesforce + Slack | Alert when deal value changes significantly | Low |
| 12 | Pipeline cleanup automation | Cron | Salesforce + Gmail | Close deals with no activity in 120 days | Medium |
| 13 | Win rate calculator by rep | Cron | Salesforce + Sheets + Slack | Weekly win rates per sales rep | Medium |
| 14 | Deal progression reminder | Schedule | Pipedrive + Slack | Remind reps of deals needing attention | Medium |
| 15 | Pipeline snapshot archiver | Cron | Salesforce + BigQuery | Archive daily pipeline snapshot for trends | High |
| 16 | Deal champion tracker | Webhook | Salesforce + LinkedIn | Track deal champion job changes | High |
| 17 | Multi-product pipeline splitter | Webhook | Salesforce + Custom Logic | Split deals with multiple products into sub-deals | Medium |
| 18 | Pipeline bottleneck detector | Cron | HubSpot + Sheets + Slack | Identify stages with abnormal deal accumulation | High |
| 19 | Deal engagement score | Schedule | HubSpot + Gmail + Calendar | Score deals by email/meeting activity frequency | High |
| 20 | Forecast accuracy tracker | Cron | Salesforce + Sheets | Compare forecasts vs actual close rates | High |
| 21 | Deal competitor intelligence | Webhook | Salesforce + Google Alerts + Slack | Track competitor mentions related to deals | Medium |
| 22 | Pipeline rebalancing alert | Schedule | Salesforce + Slack | Alert managers when rep pipelines are imbalanced | Medium |
| 23 | Stage skip detector | Webhook | Salesforce + Slack | Alert when deals skip pipeline stages | Low |
| 24 | End-of-quarter pipeline push | Schedule | Salesforce + Slack | Identify deals that can close this quarter | Medium |
| 25 | Deal dependency mapper | Schedule | Salesforce + Sheets | Map deal dependencies and linked opportunities | High |
| 26 | Pipeline conversion funnel | Cron | Salesforce + Sheets | Stage-to-stage conversion rate analysis | High |
| 27 | Lost deal autopsy | Webhook | Salesforce + Typeform + Sheets | Survey and categorize lost deal reasons | Medium |
| 28 | Partnership deal tracker | Webhook | Salesforce + Slack | Track deals involving partner channels | Medium |
| 29 | Deal aging heatmap data | Cron | Salesforce + Sheets | Generate data for deal aging visualization | High |
| 30 | Pipeline creation rate monitor | Cron | Salesforce + Slack | Track daily/weekly new pipeline creation | Medium |
| 31 | Renewal pipeline builder | Cron | Salesforce + Custom Logic | Auto-create renewal opportunities from contracts | Medium |
| 32 | Cross-sell opportunity detector | Schedule | Salesforce + Product DB | Identify cross-sell potential in existing accounts | High |
| 33 | Deal qualification checklist | Webhook | Salesforce + Slack | Ensure MEDDIC/BANT criteria met before advancing | Medium |
| 34 | Pipeline review prep packet | Cron | Salesforce + Google Docs + Gmail | Generate pipeline review docs for 1-on-1s | High |
| 35 | Deal handoff automation | Webhook | Salesforce + Slack + Asana | Smooth handoff when deals change owners | Medium |

---

## Deal Tracking & Closing (30 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Deal won celebration | Webhook | Salesforce + Slack + Confetti API | Announce closed-won deals to the team | Low |
| 2 | Contract signature tracker | Webhook | DocuSign + Salesforce + Slack | Track contract status and update CRM | Medium |
| 3 | Proposal view notification | Webhook | PandaDoc + Salesforce + Slack | Alert when prospect views proposal | Low |
| 4 | Deal negotiation logger | Webhook | Salesforce + Notion | Log all negotiation notes and counter-offers | Medium |
| 5 | Close date approaching reminder | Cron | Pipedrive + Slack | Alert reps of deals closing in 7/3/1 days | Low |
| 6 | Win/loss analysis report | Cron | Salesforce + OpenAI + Sheets | AI-powered analysis of win/loss patterns | High |
| 7 | Deal desk approval workflow | Webhook | Salesforce + Slack + Gmail | Route non-standard deals for approval | High |
| 8 | Multi-stakeholder deal tracker | Webhook | Salesforce + LinkedIn + Sheets | Track all stakeholders and their engagement | High |
| 9 | Proposal expiry reminder | Cron | PandaDoc + Gmail + Salesforce | Remind prospects of expiring proposals | Medium |
| 10 | Deal room creator | Webhook | Salesforce + Notion + Gmail | Create shared deal room for prospect collaboration | High |
| 11 | Revenue impact calculator | Webhook | Salesforce + Sheets | Calculate revenue impact of deal for exec review | Medium |
| 12 | Procurement process tracker | Webhook | Salesforce + Asana | Track vendor procurement steps for enterprise deals | High |
| 13 | Legal review request | Webhook | Salesforce + Slack + Legal Team | Auto-request legal review for deals above threshold | Medium |
| 14 | Champion engagement monitor | Schedule | HubSpot + Gmail + Calendar | Track champion activity and flag disengagement | High |
| 15 | Competitive displacement tracker | Webhook | Salesforce + Sheets | Track deals won from specific competitors | Medium |
| 16 | Deal close probability updater | Schedule | Salesforce + ML Model | Auto-update close probability based on activity | High |
| 17 | Executive sponsor assignment | Webhook | Salesforce + Slack | Assign exec sponsor for deals above threshold | Medium |
| 18 | Proof of concept tracker | Webhook | Salesforce + Asana + Slack | Track POC milestones and outcomes | Medium |
| 19 | Reference request matcher | Webhook | Salesforce + Sheets | Match reference requests to happy customers | Medium |
| 20 | Deal document organizer | Webhook | Salesforce + Google Drive | Auto-organize deal docs in structured folders | Medium |
| 21 | Security questionnaire router | Webhook | Salesforce + Notion + Slack | Route security questionnaires to right team | Medium |
| 22 | Contract redline tracker | Webhook | DocuSign + Salesforce + Slack | Track contract changes and redlines | High |
| 23 | Deal close plan generator | Webhook | Salesforce + OpenAI + Notion | AI-generate close plan based on deal context | High |
| 24 | Pricing approval workflow | Webhook | Salesforce + Slack | Multi-level pricing approval chain | High |
| 25 | Post-close handoff to CS | Webhook | Salesforce + Slack + Asana | Automated handoff package for customer success | Medium |
| 26 | Upsell flag at renewal | Cron | Salesforce + Product DB + Slack | Flag accounts with expansion potential at renewal | High |
| 27 | Trial conversion tracker | Schedule | Product DB + Salesforce + Slack | Track trial usage and predict conversion | High |
| 28 | Deal retro facilitator | Webhook | Salesforce + Google Forms + Sheets | Auto-trigger deal retrospective after close | Medium |
| 29 | Multi-year deal calculator | Webhook | Salesforce + Sheets | Calculate multi-year deal value and discounts | Medium |
| 30 | Close plan milestone checker | Schedule | Salesforce + Slack | Check if close plan milestones are on track | Medium |

---

## Sales Outreach (40 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Cold email sequence launcher | Webhook | Salesforce + Lemlist | Auto-start cold email sequence for new leads | Medium |
| 2 | LinkedIn connection request | Webhook | Pipedrive + LinkedIn | Send connection request when lead enters pipeline | Medium |
| 3 | Personalized first touch email | Webhook | Clearbit + OpenAI + Gmail | AI-write personalized outreach based on prospect data | High |
| 4 | Multi-channel sequence (email+LinkedIn+call) | Webhook | Apollo.io + CRM + Calendar | Orchestrate multi-channel outreach cadence | High |
| 5 | Follow-up after no response | Schedule | Gmail + Salesforce | Auto-send follow-up if no reply in 3 days | Low |
| 6 | Break-up email sender | Schedule | Salesforce + Gmail | Send final "break-up" email after sequence ends | Low |
| 7 | Meeting request after engagement | Webhook | HubSpot + Calendly + Gmail | Auto-send meeting link when lead engages | Medium |
| 8 | Referral introduction request | Webhook | Salesforce + Gmail + LinkedIn | Ask existing customers for introductions | Medium |
| 9 | Industry news trigger outreach | Schedule | Google News + Salesforce + Gmail | Send relevant industry news to prospects | High |
| 10 | Trigger event outreach (funding, hire) | Schedule | Crunchbase + Salesforce + Gmail | Reach out when prospect company gets funding | High |
| 11 | Video message outreach | Manual | Loom + Gmail + Salesforce | Send personalized video messages to top prospects | Medium |
| 12 | Case study match and send | Webhook | Salesforce + S3 + Gmail | Send relevant case study matching prospect's industry | Medium |
| 13 | Warm intro requestor | Webhook | LinkedIn + Salesforce + Slack | Identify mutual connections and request intros | High |
| 14 | AI cold call script generator | Manual | Salesforce + OpenAI + Notion | Generate personalized call scripts from CRM data | High |
| 15 | Outreach A/B testing | Schedule | Lemlist + Sheets | Track and compare outreach template performance | Medium |
| 16 | Re-engagement after lost deal | Cron | Salesforce + Gmail | Re-engage lost deals after 6 months | Medium |
| 17 | Voicemail drop scheduler | Schedule | Salesforce + Twilio | Leave automated voicemails in sequence | Medium |
| 18 | Social engagement before outreach | Schedule | LinkedIn + Twitter + CRM | Engage with prospect content before cold outreach | Medium |
| 19 | Gift sending for top prospects | Webhook | Salesforce + Sendoso + Slack | Send gifts to high-value prospects | Medium |
| 20 | Event-based outreach trigger | Webhook | Eventbrite + Salesforce + Gmail | Reach out to event attendees post-event | Medium |
| 21 | Outreach reply detector | Webhook | Gmail + Salesforce + Slack | Detect and categorize outreach replies | Medium |
| 22 | Sequence pause on OOO | Webhook | Gmail + Lemlist | Pause sequence when OOO reply detected | Medium |
| 23 | Champion job change outreach | Schedule | LinkedIn + Salesforce + Gmail | Reach out when champion moves to new company | High |
| 24 | Tech stack-based outreach | Schedule | BuiltWith + Salesforce + Gmail | Reach out based on prospect's tech stack | High |
| 25 | Content-based outreach | Webhook | Website Activity + CRM + Gmail | Outreach based on content consumption patterns | High |
| 26 | Competitor customer outreach | Schedule | G2 + Salesforce + Gmail | Target competitor customers for switch campaigns | High |
| 27 | Holiday outreach scheduler | Cron | Salesforce + Gmail | Send holiday greetings to active prospects | Low |
| 28 | Meeting no-show follow-up | Webhook | Calendly + Gmail + Salesforce | Auto-follow up after meeting no-show | Low |
| 29 | Outreach cadence optimizer | Cron | Lemlist + Sheets + OpenAI | Analyze and optimize outreach timing | High |
| 30 | Product update outreach | Webhook | Product + Salesforce + Gmail | Notify relevant prospects about new features | Medium |
| 31 | Pain point matcher | Webhook | Salesforce + OpenAI + Gmail | Match prospect pain points to solution messaging | High |
| 32 | Mutual connection finder | Webhook | LinkedIn + Salesforce | Find team members connected to prospect | Medium |
| 33 | Account-based email campaign | Manual | ZoomInfo + Salesforce + Lemlist | Launch ABM email campaign to target accounts | High |
| 34 | Pre-call research brief | Schedule | Calendly + Clearbit + OpenAI + Notion | Generate research brief before scheduled call | High |
| 35 | Outreach compliance checker | Webhook | Gmail + Custom Logic | Check outreach compliance (CAN-SPAM, GDPR) | Medium |
| 36 | Sequence performance report | Cron | Lemlist + Sheets + Slack | Weekly report on outreach sequence metrics | Medium |
| 37 | Reply sentiment analyzer | Webhook | Gmail + OpenAI + Salesforce | Categorize replies as positive/negative/neutral | High |
| 38 | Follow-up task creator | Webhook | Gmail + Salesforce + Calendar | Create follow-up tasks based on email interactions | Medium |
| 39 | Batch outreach sender | Manual | Salesforce + Gmail + Sheets | Send personalized emails to a curated list | Medium |
| 40 | Outreach template library manager | Webhook | Notion + Gmail + Salesforce | Manage and deploy email templates from Notion | Medium |

---

## Meeting & Demo Management (25 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Demo request to calendar | Webhook | Typeform + Calendly + HubSpot | Auto-book demo from request form | Low |
| 2 | Meeting prep brief | Schedule | Calendly + Clearbit + OpenAI + Notion | Generate prospect research brief before meeting | High |
| 3 | Post-meeting follow-up email | Webhook | Calendar + OpenAI + Gmail | AI-write follow-up summarizing discussion | High |
| 4 | Meeting recording processor | Webhook | Gong + Salesforce + Notion | Process call recording into notes and action items | High |
| 5 | Demo environment provisioner | Webhook | Calendly + Cloud API + Slack | Spin up demo environment before scheduled demo | High |
| 6 | No-show rescheduler | Webhook | Calendly + Gmail + Salesforce | Auto-send rescheduling link after no-show | Low |
| 7 | Meeting notes to CRM | Webhook | Notion + Salesforce | Sync meeting notes to CRM deal record | Medium |
| 8 | Pre-meeting reminder to prospect | Cron | Calendly + Twilio + Gmail | Send reminder 1 hour before meeting | Low |
| 9 | Demo feedback collector | Webhook | Calendar + Typeform + Sheets | Send feedback form after demo | Medium |
| 10 | Meeting sentiment analyzer | Webhook | Gong + OpenAI + Salesforce | Analyze meeting sentiment and update deal risk | High |
| 11 | Calendar availability sync | Schedule | Google Calendar + Calendly | Keep availability up to date across platforms | Low |
| 12 | Executive briefing generator | Webhook | Salesforce + OpenAI + Google Docs | Generate exec briefing for enterprise meetings | High |
| 13 | Multi-attendee meeting scheduler | Webhook | Calendly + Salesforce + Gmail | Schedule with multiple stakeholders | Medium |
| 14 | Demo script customizer | Webhook | Salesforce + OpenAI + Notion | Customize demo script based on prospect's needs | High |
| 15 | Meeting action item tracker | Webhook | Gong + Asana + Slack | Extract and track action items from meetings | High |
| 16 | Competitive demo strategy | Webhook | Salesforce + Notion | Suggest demo strategy based on competitor involved | Medium |
| 17 | Meeting ROI calculator | Cron | Calendar + Salesforce + Sheets | Calculate ROI of meetings (time vs deal value) | High |
| 18 | Demo library organizer | Schedule | Loom + Notion + S3 | Organize and tag demo recordings | Medium |
| 19 | Pre-demo questionnaire sender | Webhook | Calendly + Typeform + Salesforce | Send questionnaire to customize demo | Medium |
| 20 | Meeting cadence optimizer | Cron | Calendar + Salesforce + Sheets | Analyze optimal meeting frequency per deal stage | High |
| 21 | Discovery call framework | Webhook | Gong + OpenAI + Notion | Ensure discovery questions are covered in calls | High |
| 22 | Post-demo next steps automation | Webhook | Calendar + Salesforce + Gmail | Auto-send next steps based on demo outcome | Medium |
| 23 | Meeting type classifier | Webhook | Calendar + Salesforce | Classify meetings (discovery, demo, negotiation) | Medium |
| 24 | Back-to-back meeting alerter | Schedule | Calendar + Slack | Alert when reps have back-to-back meetings | Low |
| 25 | Meeting stakeholder mapper | Webhook | Calendar + LinkedIn + Salesforce | Map meeting attendees to org chart | High |

---

## Proposals & Contracts (25 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Auto-generate proposal from deal | Webhook | Salesforce + PandaDoc | Generate proposal from CRM deal data | High |
| 2 | Proposal view tracking | Webhook | PandaDoc + Salesforce + Slack | Track when and how long proposal is viewed | Low |
| 3 | E-signature status tracker | Webhook | DocuSign + Salesforce + Slack | Track contract signing progress | Medium |
| 4 | Proposal approval chain | Webhook | PandaDoc + Slack + Gmail | Multi-level approval for proposals | High |
| 5 | Contract auto-generation | Webhook | Salesforce + Google Docs + DocuSign | Generate contracts from templates with deal data | High |
| 6 | Quote calculator | Webhook | Salesforce + Sheets + PandaDoc | Calculate pricing with discounts and generate quote | High |
| 7 | Contract renewal reminder | Cron | Salesforce + Gmail + Slack | Alert 90/60/30 days before contract expiry | Medium |
| 8 | Signed contract processor | Webhook | DocuSign + Salesforce + Google Drive + Slack | Process signed contracts and update all systems | Medium |
| 9 | Proposal template selector | Webhook | Salesforce + PandaDoc | Select best template based on deal type/size | Medium |
| 10 | Non-standard terms flagging | Webhook | DocuSign + Slack + Legal | Flag contracts with non-standard terms for legal | High |
| 11 | Proposal follow-up sequence | Schedule | PandaDoc + Gmail + Salesforce | Follow up when proposal not viewed in 48 hours | Medium |
| 12 | CPQ (Configure, Price, Quote) workflow | Webhook | Salesforce + Custom + PandaDoc | Complex multi-product pricing and quoting | High |
| 13 | Contract amendment tracker | Webhook | DocuSign + Salesforce + Notion | Track all contract amendments and versions | Medium |
| 14 | Proposal competitive comparisons | Webhook | Salesforce + OpenAI + PandaDoc | Include competitive comparison in proposals | High |
| 15 | Revenue recognition on sign | Webhook | DocuSign + QuickBooks + Salesforce | Trigger revenue recognition when contract signed | High |
| 16 | SOW generator | Webhook | Salesforce + Google Docs | Generate Statement of Work from deal requirements | High |
| 17 | NDA workflow | Webhook | Salesforce + DocuSign + Slack | Manage NDA signing process for new prospects | Medium |
| 18 | Proposal analytics report | Cron | PandaDoc + Sheets + Slack | Weekly report on proposal metrics (sent, viewed, signed) | Medium |
| 19 | Multi-currency proposal | Webhook | Exchange API + PandaDoc + Salesforce | Generate proposals in prospect's currency | Medium |
| 20 | Proposal ROI calculator | Webhook | Salesforce + Custom + PandaDoc | Include custom ROI calculations in proposals | High |
| 21 | Contract negotiation logger | Webhook | DocuSign + Salesforce + Notion | Log all negotiation changes and approvals | Medium |
| 22 | Bulk contract renewal | Cron | Salesforce + DocuSign + Gmail | Process batch contract renewals | High |
| 23 | Proposal win/loss tracker | Webhook | PandaDoc + Salesforce + Sheets | Track which proposal elements win/lose deals | Medium |
| 24 | Legal clause library | Webhook | Notion + DocuSign | Maintain library of approved legal clauses | Medium |
| 25 | Post-signature onboarding trigger | Webhook | DocuSign + Salesforce + Asana + Slack | Trigger full onboarding workflow on signature | Medium |

---

## Revenue Operations (30 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | New customer to billing | Webhook | Salesforce + Stripe + QuickBooks | Create billing account when deal closes | Medium |
| 2 | MRR tracker | Cron | Stripe + Sheets + Slack | Track monthly recurring revenue daily | Medium |
| 3 | Churn prediction model | Schedule | Product DB + Salesforce + Slack | Predict churn risk from usage patterns | High |
| 4 | Expansion revenue tracker | Schedule | Stripe + Salesforce + Sheets | Track upsell and cross-sell revenue | High |
| 5 | Revenue attribution model | Cron | GA4 + Salesforce + BigQuery | Multi-touch revenue attribution | High |
| 6 | Commission calculator | Cron | Salesforce + Sheets + Slack | Calculate and report sales commissions | High |
| 7 | Quota attainment tracker | Cron | Salesforce + Sheets + Slack | Track quota attainment by rep in real-time | Medium |
| 8 | ARR/MRR change logger | Webhook | Stripe + Salesforce + Sheets | Log every ARR change with reason codes | Medium |
| 9 | Customer health score | Schedule | Product DB + Salesforce + Zendesk | Composite health score from usage, support, NPS | High |
| 10 | Revenue forecast model | Cron | Salesforce + BigQuery + Sheets | AI-powered revenue forecasting | High |
| 11 | Billing sync (CRM to accounting) | Schedule | Salesforce + QuickBooks + Stripe | Keep CRM and accounting in sync | High |
| 12 | Net revenue retention calculator | Cron | Stripe + Sheets + Slack | Calculate NRR monthly | High |
| 13 | Sales capacity planner | Cron | Salesforce + BambooHR + Sheets | Model sales capacity vs hiring plan | High |
| 14 | Discount analysis report | Cron | Salesforce + Sheets + Slack | Analyze discounting patterns by rep and segment | High |
| 15 | Lead-to-revenue cycle time | Cron | Salesforce + Sheets | Calculate average lead-to-close time by segment | High |
| 16 | Revenue leakage detector | Schedule | Salesforce + Stripe + Slack | Detect gaps between booked and billed revenue | High |
| 17 | Customer segmentation engine | Cron | Salesforce + Product DB + Sheets | Segment customers by value, usage, potential | High |
| 18 | Sales efficiency metrics | Cron | Salesforce + Sheets + Slack | Track CAC, LTV, payback period, magic number | High |
| 19 | Pricing optimization data | Cron | Stripe + Salesforce + Sheets | Analyze price sensitivity and win rates by tier | High |
| 20 | Cohort revenue analysis | Cron | Stripe + BigQuery + Sheets | Revenue cohort analysis by signup date | High |
| 21 | Territory revenue planner | Cron | Salesforce + Sheets | Revenue planning by territory and segment | High |
| 22 | Bookings vs billing reconciler | Cron | Salesforce + QuickBooks + Slack | Reconcile CRM bookings with actual billing | High |
| 23 | Revenue recognition scheduler | Schedule | Stripe + QuickBooks | Schedule revenue recognition per ASC 606 | High |
| 24 | Partner revenue tracker | Cron | Salesforce + Partner Portal + Sheets | Track partner-sourced and partner-influenced revenue | High |
| 25 | Quarterly business review prep | Cron | Salesforce + Sheets + Google Docs | Auto-generate QBR data packets | High |
| 26 | Win rate by deal size analyzer | Cron | Salesforce + Sheets | Analyze win rates segmented by deal size | Medium |
| 27 | Sales cycle length trend | Cron | Salesforce + Sheets + Slack | Track sales cycle length trends over time | Medium |
| 28 | Competitive win rate tracker | Cron | Salesforce + Sheets | Win rates when specific competitors are involved | Medium |
| 29 | Revenue per employee | Cron | Salesforce + BambooHR + Sheets | Track revenue per employee trend | Medium |
| 30 | Board metrics dashboard | Cron | Salesforce + Stripe + Sheets | Generate board-ready SaaS metrics | High |

---

## Sales Analytics (30 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Daily sales dashboard | Cron | Salesforce + Sheets + Slack | Morning sales dashboard with key metrics | Medium |
| 2 | Rep activity tracker | Cron | Salesforce + Gmail + Calendar + Sheets | Track calls, emails, meetings per rep | High |
| 3 | Conversion rate by source | Cron | Salesforce + GA4 + Sheets | Conversion rates from lead to close by source | High |
| 4 | Sales leaderboard | Cron | Salesforce + Slack | Weekly sales leaderboard with rankings | Medium |
| 5 | Pipeline coverage report | Cron | Salesforce + Sheets + Slack | Pipeline to quota coverage ratio by rep | Medium |
| 6 | Activity-to-outcome correlation | Cron | Salesforce + BigQuery + Sheets | Correlate activities with win rates | High |
| 7 | Email engagement analytics | Cron | Gmail + Salesforce + Sheets | Open rates, reply rates, best performing templates | High |
| 8 | Demo-to-close conversion | Cron | Calendly + Salesforce + Sheets | Track demo-to-close rate by rep and product | Medium |
| 9 | Quarterly performance review data | Cron | Salesforce + BambooHR + Sheets | Generate performance review data for reps | High |
| 10 | Time-to-first-response analysis | Cron | Salesforce + Sheets | Analyze first response time impact on close rates | High |
| 11 | Deal velocity by segment | Cron | Salesforce + Sheets | Analyze deal velocity by company size, industry | High |
| 12 | Talk-to-listen ratio analyzer | Cron | Gong + Sheets + Slack | Analyze rep talk-to-listen ratios in calls | High |
| 13 | Feature request from sales | Schedule | Salesforce + Notion + Slack | Aggregate feature requests from deal notes | Medium |
| 14 | Objection tracking report | Cron | Gong + OpenAI + Sheets | Categorize and report common sales objections | High |
| 15 | Team meeting agenda generator | Cron | Salesforce + Notion + Slack | Auto-generate team meeting agenda from data | Medium |
| 16 | Coaching opportunity identifier | Cron | Gong + Salesforce + Slack | Identify coaching opportunities from call data | High |
| 17 | Best practices detector | Cron | Gong + OpenAI + Notion | Identify what top reps do differently | High |
| 18 | Monthly sales report | Cron | Salesforce + Sheets + Gmail | Comprehensive monthly sales report | High |
| 19 | Customer acquisition cost | Cron | Salesforce + Marketing + Sheets | Calculate CAC by channel and campaign | High |
| 20 | Sales content effectiveness | Cron | PandaDoc + Salesforce + Sheets | Track which content pieces impact deal outcomes | High |
| 21 | Ramp time analysis | Cron | Salesforce + BambooHR + Sheets | Analyze new rep ramp time to productivity | High |
| 22 | Regional performance comparison | Cron | Salesforce + Sheets + Slack | Compare sales performance across regions | Medium |
| 23 | Product mix analysis | Cron | Salesforce + Sheets | Analyze product mix in won deals | Medium |
| 24 | Seasonality pattern detector | Cron | Salesforce + BigQuery + Sheets | Identify seasonal patterns in sales data | High |
| 25 | Sales forecast vs actual | Cron | Salesforce + Sheets + Slack | Compare forecast accuracy by rep | Medium |
| 26 | Discovery question effectiveness | Cron | Gong + OpenAI + Sheets | Analyze which discovery questions lead to wins | High |
| 27 | Multi-thread deal analysis | Cron | Salesforce + Gmail + Sheets | Analyze single vs multi-threaded deal success rates | High |
| 28 | Average deal size trend | Cron | Salesforce + Sheets + Slack | Track average deal size trends over time | Medium |
| 29 | Lead response time impact | Cron | Salesforce + Sheets | Analyze how response time affects conversion | High |
| 30 | Manager dashboard | Cron | Salesforce + Sheets + Slack | Executive summary dashboard for sales managers | High |

---

## Account Management (25 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | New customer onboarding kick-off | Webhook | Salesforce + Asana + Slack + Gmail | Trigger onboarding project when deal closes | Medium |
| 2 | QBR preparation automation | Cron | Salesforce + Product DB + Google Docs | Auto-prep quarterly business review materials | High |
| 3 | Account health score calculator | Schedule | Salesforce + Product DB + Zendesk | Calculate composite health score weekly | High |
| 4 | Expansion opportunity detector | Schedule | Product DB + Salesforce + Slack | Detect accounts ready for expansion | High |
| 5 | Executive business review scheduler | Cron | Salesforce + Calendly + Gmail | Auto-schedule EBRs for strategic accounts | Medium |
| 6 | Product adoption tracker | Schedule | Product DB + Salesforce + Slack | Track feature adoption by account | High |
| 7 | Key contact change monitor | Schedule | LinkedIn + Salesforce + Slack | Alert when key stakeholders change roles | High |
| 8 | Account risk alert | Schedule | Salesforce + Product DB + Zendesk + Slack | Alert when account health drops below threshold | High |
| 9 | Customer milestone celebrator | Schedule | Product DB + Salesforce + Gmail | Celebrate usage milestones (1000th user, etc.) | Low |
| 10 | NPS survey automation | Cron | Salesforce + Typeform + Sheets + Slack | Send NPS survey and track results by account | Medium |
| 11 | Renewal preparation workflow | Cron | Salesforce + Gmail + Slack | Start renewal prep 120 days before contract end | Medium |
| 12 | Account plan generator | Cron | Salesforce + OpenAI + Google Docs | AI-generate account plans for strategic accounts | High |
| 13 | Support ticket trend by account | Cron | Zendesk + Salesforce + Sheets | Track support volume trends per account | Medium |
| 14 | Advocacy program tracker | Schedule | Salesforce + G2 + Sheets | Track customer advocacy activities | Medium |
| 15 | Contract utilization monitor | Schedule | Product DB + Salesforce + Slack | Alert when usage nears contract limits | Medium |
| 16 | White space analysis | Cron | Salesforce + Product Catalog + Sheets | Identify products not yet sold to accounts | High |
| 17 | Account team alignment | Webhook | Salesforce + Slack | Ensure right team members aligned to accounts | Medium |
| 18 | Customer feedback aggregator | Schedule | Zendesk + NPS + G2 + Sheets | Aggregate all feedback channels for accounts | High |
| 19 | Multi-product usage dashboard | Schedule | Product DB + Sheets | Track usage across all products per account | High |
| 20 | Account segmentation updater | Cron | Salesforce + Revenue Data + Custom | Re-segment accounts quarterly by value | High |
| 21 | Partner co-sell coordinator | Webhook | Salesforce + Partner Portal + Slack | Coordinate co-selling with partners on accounts | High |
| 22 | Customer reference tracker | Schedule | Salesforce + Sheets | Track which customers are willing to be references | Medium |
| 23 | Upsell proposal generator | Webhook | Salesforce + Usage Data + PandaDoc | Generate upsell proposals based on usage patterns | High |
| 24 | Account transition manager | Webhook | Salesforce + Slack + Asana | Manage smooth transitions when AM changes | Medium |
| 25 | Annual account review | Cron | Salesforce + Product DB + Google Docs + Gmail | Generate and send annual account review | High |

---

## Territory & Quota Management (25 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Territory assignment automation | Webhook | Salesforce + Custom Logic | Auto-assign territories based on rules | High |
| 2 | Quota setting calculator | Cron | Salesforce + BambooHR + Sheets | Calculate quotas based on territory potential | High |
| 3 | Territory coverage map | Cron | Salesforce + Sheets | Generate territory coverage analysis | High |
| 4 | Quota pacing dashboard | Cron | Salesforce + Sheets + Slack | Daily quota pacing updates for all reps | Medium |
| 5 | Territory rebalancing trigger | Cron | Salesforce + Sheets + Slack | Alert when territories become imbalanced | High |
| 6 | Named account list manager | Schedule | Salesforce + Sheets | Maintain and update named account lists | Medium |
| 7 | Quota retirement tracker | Cron | Salesforce + Stripe + Sheets | Track actual revenue against quota | Medium |
| 8 | Territory overlap detector | Schedule | Salesforce + Custom Logic + Slack | Detect when multiple reps work same account | Medium |
| 9 | Market potential analyzer | Cron | ZoomInfo + Salesforce + Sheets | Analyze addressable market per territory | High |
| 10 | SPF (Sales Performance Factor) | Cron | Salesforce + Sheets | Calculate sales productivity factors | High |
| 11 | New territory onboarding | Webhook | Salesforce + Notion + Slack | Onboard rep to new territory with resources | Medium |
| 12 | Quota adjustment request | Webhook | Salesforce + Slack + Sheets | Process quota adjustment requests | Medium |
| 13 | Territory performance benchmark | Cron | Salesforce + Sheets | Benchmark territory performance against peers | High |
| 14 | Account migration between territories | Webhook | Salesforce + Slack | Manage account transfers between reps | Medium |
| 15 | Seasonal quota adjuster | Cron | Salesforce + Historical Data + Sheets | Adjust quotas for seasonal patterns | High |
| 16 | Territory planning data pack | Cron | Salesforce + ZoomInfo + Sheets + Gmail | Generate territory planning data packages | High |
| 17 | Quota gap closer campaign | Schedule | Salesforce + Slack | Identify and execute gap-closing strategies | High |
| 18 | Headcount impact modeler | Webhook | BambooHR + Salesforce + Sheets | Model quota impact of hiring/attrition | High |
| 19 | Territory carving proposal | Cron | Salesforce + ZoomInfo + Sheets | Generate territory carving proposals from data | High |
| 20 | Competitive landscape by territory | Cron | Salesforce + Sheets | Map competitive presence by territory | Medium |
| 21 | Whitespace opportunity by territory | Cron | Salesforce + ZoomInfo + Sheets | Identify untapped potential per territory | High |
| 22 | Quota letter generator | Webhook | Salesforce + Google Docs + DocuSign | Generate and send quota letters to reps | Medium |
| 23 | Territory activity minimums | Cron | Salesforce + Slack | Alert when reps below activity minimums | Medium |
| 24 | Annual territory review | Cron | Salesforce + BigQuery + Sheets + Google Docs | Comprehensive annual territory analysis | High |
| 25 | Territory alignment to strategy | Cron | Salesforce + Sheets + Notion | Align territories to company strategic priorities | High |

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

*Maintained by [Milan Amrut Joshi](https://github.com/mlnjsh)*
