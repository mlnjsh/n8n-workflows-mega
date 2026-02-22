# Marketing & Email Automation Workflows

A comprehensive collection of **300+ n8n workflows** for marketing automation, email campaigns, lead generation, analytics, advertising, and more. These workflows integrate with the most popular marketing tools and platforms to automate repetitive tasks, improve campaign performance, and scale your marketing operations.

> **Note:** Each workflow is designed to be imported directly into your n8n instance. Adjust credentials, webhook URLs, and environment-specific variables before activating in production.

---

## Table of Contents

1. [Email Campaigns](#email-campaigns)
2. [Lead Generation](#lead-generation)
3. [Lead Nurturing](#lead-nurturing)
4. [Campaign Analytics](#campaign-analytics)
5. [SEO & Content Marketing](#seo--content-marketing)
6. [Advertising](#advertising)
7. [Event Marketing](#event-marketing)
8. [Referral & Affiliate](#referral--affiliate)
9. [Personalization](#personalization)
10. [Marketing Operations](#marketing-operations)

---

## Email Campaigns

Workflows for building, sending, managing, and optimizing email campaigns across multiple email service providers.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Welcome Email Series Launcher | Webhook (new subscriber) | Mailchimp, Gmail | Sends a 5-part welcome email series when a new subscriber joins a Mailchimp list, spacing emails over 7 days | Medium |
| 2 | Abandoned Cart Email Sequence | Webhook (cart event) | Klaviyo, Shopify, SendGrid | Triggers a 3-email abandoned cart recovery sequence with dynamic product images and discount codes | High |
| 3 | Weekly Newsletter Builder | Cron (every Monday 8am) | HubSpot, RSS Feed, Mailchimp | Aggregates top blog posts from RSS feeds, formats into a newsletter template, and sends via Mailchimp | Medium |
| 4 | Birthday Email Automation | Cron (daily 6am) | ActiveCampaign, Google Sheets | Checks a contact database for upcoming birthdays and sends personalized birthday discount emails | Low |
| 5 | Re-engagement Campaign Trigger | Cron (weekly) | Brevo, PostgreSQL | Identifies subscribers inactive for 90+ days and enrolls them in a re-engagement drip campaign | Medium |
| 6 | A/B Test Email Dispatcher | Webhook (campaign launch) | SendGrid, Google Sheets | Splits an email list into segments, sends two subject line variants, and tracks open rates for winner selection | High |
| 7 | Transactional Email Logger | Webhook (email event) | Mailgun, Airtable | Captures all transactional email events (delivered, opened, clicked, bounced) and logs them to Airtable | Low |
| 8 | Drip Campaign Enrollment | Webhook (form submission) | ConvertKit, Typeform | Enrolls new Typeform respondents into a ConvertKit drip sequence based on their survey answers | Medium |
| 9 | Email List Cleanup Automation | Cron (monthly) | Mailchimp, NeverBounce | Validates all email addresses in a Mailchimp list using NeverBounce and removes invalid entries | Medium |
| 10 | Dynamic Content Email Sender | Webhook (product update) | Klaviyo, WooCommerce | Generates personalized product recommendation emails based on customer purchase history | High |
| 11 | Cart Recovery SMS + Email Combo | Webhook (cart abandoned) | Drip, Twilio, Shopify | Sends an email after 1 hour and an SMS after 4 hours when a cart is abandoned | Medium |
| 12 | Seasonal Campaign Scheduler | Cron (configurable) | HubSpot, Google Calendar | Reads holiday and seasonal dates from Google Calendar and schedules corresponding email campaigns in HubSpot | Medium |
| 13 | Post-Purchase Review Request | Webhook (order fulfilled) | SendGrid, Shopify, Trustpilot | Sends a review request email 7 days after order delivery with direct links to Trustpilot | Low |
| 14 | Email Preference Center Sync | Webhook (preference update) | ActiveCampaign, MySQL | Syncs subscriber email preferences from a custom preference center form to ActiveCampaign tags | Medium |
| 15 | Winback Campaign for Churned Users | Cron (daily) | Brevo, Stripe | Identifies churned Stripe subscribers and enrolls them in a targeted winback email campaign | Medium |
| 16 | Newsletter Subscriber Deduplication | Cron (weekly) | Mailchimp, Google Sheets | Scans Mailchimp lists for duplicate email addresses and merges or removes them, logging actions | Low |
| 17 | Bulk Email Template Generator | Webhook (template request) | OpenAI, SendGrid | Uses OpenAI to generate email copy variations from a brief and creates SendGrid templates | High |
| 18 | Email Deliverability Monitor | Cron (hourly) | Mailgun, Slack | Monitors Mailgun bounce and spam complaint rates; alerts Slack if thresholds are exceeded | Low |
| 19 | Product Launch Email Blast | Webhook (product published) | Klaviyo, Shopify | Automatically sends a product launch announcement to segmented lists when a new product goes live | Medium |
| 20 | Confirmation Email Resender | Cron (every 30 min) | ConvertKit, PostgreSQL | Checks for unconfirmed subscribers and resends confirmation emails up to 3 times over 48 hours | Low |
| 21 | Cross-Sell Email After Purchase | Webhook (order complete) | ActiveCampaign, WooCommerce | Sends cross-sell product recommendations based on the items in a completed order | Medium |
| 22 | Digest Email from Multiple Sources | Cron (daily 7am) | Gmail, RSS Feed, Pocket | Compiles saved Pocket articles and RSS feed items into a daily digest email | Medium |
| 23 | Feedback Survey Email Sender | Webhook (ticket closed) | SendGrid, Zendesk | Sends a CSAT survey email 24 hours after a support ticket is marked resolved | Low |
| 24 | Unsubscribe Webhook Handler | Webhook (unsubscribe event) | Mailchimp, Salesforce | Updates Salesforce contact records when a subscriber unsubscribes from any Mailchimp list | Low |
| 25 | Email Campaign Performance Report | Cron (daily 9am) | HubSpot, Google Sheets | Pulls daily email campaign metrics from HubSpot and appends them to a Google Sheets dashboard | Medium |
| 26 | Flash Sale Countdown Email | Webhook (sale created) | Brevo, Shopify | Sends a series of countdown emails (24h, 6h, 1h remaining) for flash sales | Medium |
| 27 | Email Segmentation by Engagement | Cron (weekly) | Mailchimp, Google Sheets | Re-segments Mailchimp subscribers into engagement tiers (active, warm, cold) based on open/click data | Medium |
| 28 | Referral Invite Email Sender | Webhook (referral created) | SendGrid, ReferralCandy | Sends a branded referral invitation email when a customer generates a referral link | Low |
| 29 | Multi-Language Email Router | Webhook (new subscriber) | ActiveCampaign, Google Translate | Detects subscriber language preference and routes them to the appropriate language-specific drip campaign | High |
| 30 | Email Send Time Optimizer | Cron (daily) | Klaviyo, PostgreSQL | Analyzes historical open rate data per subscriber and schedules email sends at optimal individual times | High |
| 31 | Suppression List Manager | Cron (daily) | Mailgun, Google Sheets | Syncs suppression lists across email providers and maintains a centralized Google Sheets record | Medium |
| 32 | Email Template Version Control | Webhook (template updated) | SendGrid, GitHub | Commits email template changes to a GitHub repository for version tracking and rollback capability | Medium |
| 33 | Triggered Email from CRM Stage | Webhook (deal stage change) | HubSpot, Mailchimp | Sends targeted emails when a CRM deal moves to specific pipeline stages | Medium |
| 34 | Dynamic Coupon Code Email | Webhook (signup event) | ConvertKit, Shopify | Generates unique Shopify discount codes and includes them in welcome emails via ConvertKit | Medium |
| 35 | Email Campaign Approval Workflow | Webhook (draft created) | Gmail, Slack, Google Docs | Routes email campaign drafts through a Slack-based approval process before sending | Medium |
| 36 | Onboarding Email Series Tracker | Webhook (email event) | Drip, Airtable | Tracks which onboarding emails each user has opened and completed, updating Airtable progress records | Medium |
| 37 | Re-Permission Campaign for GDPR | Cron (one-time) | ActiveCampaign, Typeform | Sends re-permission requests to contacts and updates consent status based on Typeform responses | Medium |
| 38 | VIP Customer Exclusive Email | Cron (weekly) | Klaviyo, Shopify | Identifies VIP customers based on lifetime spend and sends exclusive early-access product emails | Medium |
| 39 | Email Bounce Handler | Webhook (bounce event) | Mailgun, HubSpot | Processes hard and soft bounces from Mailgun and updates contact status in HubSpot accordingly | Low |
| 40 | Webinar Follow-Up Email Series | Webhook (webinar ended) | SendGrid, Zoom | Sends a 3-part follow-up email series to webinar attendees with recording link and resources | Medium |
| 41 | NPS Survey Email Automation | Cron (quarterly) | Brevo, Typeform, Airtable | Sends NPS survey emails quarterly, collects responses via Typeform, and stores scores in Airtable | Medium |
| 42 | Email Content Personalization Engine | Webhook (email send) | Klaviyo, PostgreSQL, OpenAI | Dynamically personalizes email body content using AI based on subscriber behavior and preferences | High |
| 43 | Subscription Renewal Reminder | Cron (daily) | SendGrid, Stripe | Sends renewal reminder emails 30, 7, and 1 days before subscription expiration | Low |
| 44 | Email Forwarding to CRM Notes | Webhook (email received) | Gmail, Salesforce | Automatically logs relevant inbound emails as notes on the corresponding Salesforce contact record | Medium |
| 45 | Campaign Calendar to Email Schedule | Cron (daily) | Google Calendar, Mailchimp | Reads scheduled campaigns from Google Calendar and creates draft campaigns in Mailchimp on the scheduled dates | Medium |
| 46 | Email Error Alert System | Webhook (send failure) | SendGrid, Slack, PagerDuty | Monitors for email send failures and escalates to PagerDuty if failure rate exceeds threshold | Medium |
| 47 | Customer Milestone Email | Webhook (milestone reached) | ActiveCampaign, Stripe | Sends congratulatory emails when customers hit usage or spending milestones | Low |
| 48 | Automated Email Warmup Sequence | Cron (daily) | Mailgun, Google Sheets | Gradually increases email send volume for new sending domains following a warmup schedule | Medium |
| 49 | Email Attachment Follow-Up | Webhook (email opened) | Gmail, HubSpot | Tracks when a recipient opens an email with an attachment and creates a follow-up task in HubSpot | Low |
| 50 | Sunset Policy Enforcer | Cron (monthly) | Mailchimp, Google Sheets | Automatically unsubscribes contacts who haven't engaged in 12+ months and exports them to a Google Sheet | Low |
| 51 | Double Opt-In Confirmation Flow | Webhook (signup) | ConvertKit, Webhook | Implements a custom double opt-in flow with branded confirmation page redirect after email verification | Medium |
| 52 | Email Campaign Cloner | Webhook (manual trigger) | HubSpot, Slack | Clones a high-performing email campaign with updated date parameters and notifies the team via Slack | Low |

---

## Lead Generation

Workflows for capturing, qualifying, enriching, and routing leads from multiple channels.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Website Form to CRM Lead | Webhook (form submission) | Typeform, HubSpot | Captures Typeform submissions, enriches with Clearbit data, and creates a HubSpot contact with lead score | Medium |
| 2 | LinkedIn Lead Scraper to CRM | Cron (daily) | Apollo.io, Salesforce | Pulls new leads matching ICP criteria from Apollo.io and creates Salesforce lead records | Medium |
| 3 | Chatbot Lead Capture | Webhook (chat completed) | Intercom, Pipedrive, Slack | Captures qualified leads from Intercom chatbot conversations and creates Pipedrive deals with Slack notification | Medium |
| 4 | Landing Page Lead Router | Webhook (page submission) | Unbounce, ActiveCampaign, Slack | Routes landing page leads to different ActiveCampaign lists based on UTM parameters and notifies sales via Slack | Medium |
| 5 | Trade Show Badge Scanner Import | Webhook (scan event) | Google Sheets, HubSpot, SendGrid | Imports scanned badge data from trade shows, creates HubSpot contacts, and sends immediate follow-up emails | Medium |
| 6 | Content Download Lead Magnet | Webhook (download request) | WordPress, ConvertKit, Google Drive | Gates content downloads behind email capture, delivers files via email, and adds contacts to nurture sequences | Medium |
| 7 | Social Media Lead Capture | Webhook (DM received) | Facebook Pages, HubSpot | Monitors Facebook page messages for purchase intent keywords and creates HubSpot leads from qualifying conversations | Medium |
| 8 | Webinar Registration to Lead | Webhook (registration) | Zoom, Salesforce, Mailchimp | Creates Salesforce leads from Zoom webinar registrations and adds them to a pre-webinar Mailchimp drip | Medium |
| 9 | Free Trial Signup Processor | Webhook (signup) | Stripe, HubSpot, Slack | Processes free trial signups, creates HubSpot contacts with trial metadata, and notifies sales team in Slack | Medium |
| 10 | Quiz Funnel Lead Generator | Webhook (quiz completed) | Typeform, ActiveCampaign, Airtable | Captures quiz results, segments leads by outcome, and enrolls in tailored ActiveCampaign sequences | High |
| 11 | Email Finder and Enrichment | Cron (hourly) | Apollo.io, Clearbit, Google Sheets | Finds email addresses for a list of target companies and enriches contact data with firmographic details | Medium |
| 12 | Review Site Lead Monitor | Cron (every 6 hours) | G2, Salesforce, Slack | Monitors G2 review site for companies researching your category and creates Salesforce leads | Medium |
| 13 | Inbound Call Lead Creator | Webhook (call completed) | Twilio, HubSpot | Logs inbound phone calls as HubSpot leads with call recording links and transcription summaries | Medium |
| 14 | Exit Intent Popup Lead Capture | Webhook (popup submission) | OptinMonster, Mailchimp | Processes exit intent popup submissions and adds contacts to a Mailchimp re-engagement list | Low |
| 15 | Product Hunt Launch Lead Collector | Webhook (upvote/comment) | Product Hunt API, Airtable, SendGrid | Collects leads from Product Hunt launch day interactions and sends personalized follow-up emails | High |
| 16 | Job Board Lead Identifier | Cron (daily) | LinkedIn, Apollo.io, HubSpot | Identifies companies hiring for roles that signal buying intent and creates targeted lead records | High |
| 17 | Podcast Guest Lead Generator | Cron (weekly) | RSS Feed, Apollo.io, Pipedrive | Identifies podcast guests in your industry from RSS feeds, enriches their data, and adds to Pipedrive | Medium |
| 18 | Competitor Follower Lead Finder | Cron (weekly) | Twitter API, Apollo.io, Google Sheets | Finds people following competitors on Twitter, enriches their professional data, and adds to outreach lists | High |
| 19 | Survey Response Lead Qualifier | Webhook (survey complete) | SurveyMonkey, Salesforce, Slack | Qualifies survey respondents based on answers, creates Salesforce leads, and alerts sales for hot leads | Medium |
| 20 | GitHub Star Lead Enricher | Cron (daily) | GitHub API, Clearbit, HubSpot | Identifies new GitHub stargazers on your repo, enriches with company data, and creates HubSpot contacts | Medium |
| 21 | Conference Attendee Lead Import | Webhook (file upload) | Google Sheets, Salesforce, SendGrid | Imports conference attendee lists, deduplicates against existing CRM records, and sends personalized outreach | Medium |
| 22 | Live Chat to Lead Pipeline | Webhook (chat ended) | Crisp, Pipedrive | Converts live chat conversations into Pipedrive leads with chat transcript attached as notes | Low |
| 23 | Blog Comment Lead Identifier | Cron (daily) | WordPress, Clearbit, HubSpot | Identifies blog commenters with business email domains, enriches data, and creates HubSpot leads | Medium |
| 24 | Referral Lead Processor | Webhook (referral submitted) | Typeform, Salesforce, SendGrid | Processes customer referral submissions, creates Salesforce leads with referrer attribution, and sends thank-you emails | Medium |
| 25 | Intent Data Lead Creator | Cron (daily) | Bombora, Salesforce, Slack | Pulls high-intent account signals from Bombora, creates or updates Salesforce leads, and alerts account owners | High |
| 26 | Free Tool Usage Lead Capture | Webhook (tool used) | Custom API, HubSpot, Drip | Captures leads from free tool usage (calculators, audits), creates HubSpot contacts, and starts Drip nurture | Medium |
| 27 | Multi-Step Form Lead Builder | Webhook (step completed) | Typeform, Airtable, ActiveCampaign | Saves partial multi-step form data to Airtable and enrolls complete submissions in ActiveCampaign | Medium |
| 28 | Community Forum Lead Finder | Cron (daily) | Discourse, Clearbit, Pipedrive | Identifies new community forum members with ICP-matching company profiles and adds them to Pipedrive | Medium |
| 29 | Video Viewer Lead Tracker | Webhook (video milestone) | Wistia, HubSpot | Tracks video engagement milestones and creates or updates HubSpot leads with viewing behavior data | Medium |
| 30 | Partnership Inquiry Lead Router | Webhook (form submission) | Typeform, Salesforce, Slack | Routes partnership inquiries to appropriate teams based on company size and partnership type | Low |
| 31 | Waitlist to Launch Lead Converter | Webhook (launch event) | Airtable, SendGrid, Stripe | Converts waitlist signups to active leads on product launch day with exclusive early-access offers | Medium |
| 32 | API Documentation Lead Tracker | Webhook (API key created) | Custom API, HubSpot, Slack | Tracks developer signups for API access, creates HubSpot leads, and notifies DevRel team | Low |
| 33 | eBook Download Lead Scorer | Webhook (download) | WordPress, HubSpot, Slack | Scores leads based on which eBooks they download and alerts sales when high-value content is accessed | Medium |
| 34 | Demo Request Form Processor | Webhook (form submission) | Calendly, Salesforce, Slack | Processes demo request forms, checks for existing CRM records, creates leads, and sends Calendly scheduling links | Medium |
| 35 | Pricing Page Visitor Lead Alert | Webhook (page visit) | Segment, Clearbit, Slack | Identifies known contacts visiting the pricing page, enriches with Clearbit data, and sends real-time Slack alerts | High |
| 36 | Newsletter to Lead Converter | Webhook (email click) | Mailchimp, HubSpot | Promotes newsletter subscribers to leads in HubSpot when they click specific high-intent links | Low |
| 37 | Lead Magnet A/B Test Router | Webhook (download request) | Unbounce, ConvertKit, Google Sheets | A/B tests different lead magnets, routes downloads accordingly, and tracks conversion rates in Google Sheets | Medium |
| 38 | Social Proof Lead Amplifier | Webhook (review posted) | Trustpilot, Facebook Ads, Mailchimp | Uses new positive reviews to create social proof ad audiences and email campaigns targeting similar prospects | High |
| 39 | Slack Community Lead Identifier | Cron (daily) | Slack, Clearbit, HubSpot | Monitors public Slack community channels for ICP-matching members and enriches their profiles for sales outreach | Medium |
| 40 | Outbound Lead List Builder | Cron (weekly) | Apollo.io, Google Sheets, Lemlist | Builds targeted outbound lead lists from Apollo.io based on ICP filters and imports them into Lemlist campaigns | Medium |
| 41 | Lead Deduplication Engine | Cron (daily) | Salesforce, Google Sheets | Scans Salesforce for duplicate lead records, merges data, and logs all deduplication actions | Medium |
| 42 | Event RSVP Lead Creator | Webhook (RSVP received) | Eventbrite, HubSpot, Mailchimp | Creates HubSpot leads from Eventbrite RSVPs and enrolls them in a pre-event email sequence | Low |

---

## Lead Nurturing

Workflows for guiding leads through the funnel with automated, personalized engagement sequences.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Multi-Touch Nurture Sequence | Webhook (lead created) | HubSpot, SendGrid, LinkedIn | Orchestrates a 10-touch nurture sequence spanning email, LinkedIn, and retargeting over 30 days | High |
| 2 | Behavior-Based Drip Adjuster | Webhook (email interaction) | ActiveCampaign, Segment | Adjusts drip campaign pacing and content based on recipient engagement behavior signals | High |
| 3 | Lead Score-Triggered Escalation | Webhook (score threshold) | HubSpot, Slack, Calendly | Automatically escalates leads to sales and sends Calendly links when lead score exceeds threshold | Medium |
| 4 | Content Recommendation Engine | Cron (weekly) | HubSpot, WordPress, SendGrid | Analyzes lead interests and sends personalized content recommendation emails from the blog library | High |
| 5 | Trial-to-Paid Conversion Nurture | Webhook (trial started) | Stripe, Drip, Intercom | Sends targeted nurture emails during free trial period based on feature adoption milestones | High |
| 6 | Cold Lead Reactivation Campaign | Cron (monthly) | Salesforce, Mailchimp | Identifies leads that went cold after initial interest and re-engages them with updated value propositions | Medium |
| 7 | Industry-Specific Nurture Router | Webhook (lead tagged) | HubSpot, ActiveCampaign | Routes leads to industry-specific nurture tracks with tailored case studies and messaging | Medium |
| 8 | Decision Maker Nurture Path | Webhook (contact role identified) | Salesforce, SendGrid | Creates a separate nurture path for C-level contacts with executive-focused content and messaging | Medium |
| 9 | Product Feature Drip Educator | Webhook (signup event) | ConvertKit, Custom API | Sends a feature education drip series that adapts based on which features the user has already explored | High |
| 10 | Webinar Attendee Nurture Fork | Webhook (webinar ended) | Zoom, HubSpot, SendGrid | Forks nurture paths for webinar attendees vs. no-shows with different content and CTAs | Medium |
| 11 | Case Study Delivery Sequence | Webhook (interest signal) | HubSpot, Google Drive, SendGrid | Delivers relevant case studies over time based on lead industry, company size, and engagement level | Medium |
| 12 | MQL to SQL Handoff Nurture | Webhook (MQL status) | Salesforce, Slack, SendGrid | Provides warm handoff nurture when marketing qualified leads transition to sales qualified status | Medium |
| 13 | Competitor Comparison Nurture | Webhook (competitor page visit) | Segment, ActiveCampaign | Triggers a targeted nurture sequence when a lead visits competitor comparison pages on the website | Medium |
| 14 | ROI Calculator Follow-Up | Webhook (calculator used) | Custom API, HubSpot, SendGrid | Sends personalized follow-up emails with saved ROI calculation results and next-step CTAs | Medium |
| 15 | Multi-Channel Touch Sequencer | Webhook (lead enrolled) | HubSpot, LinkedIn, Lemlist, Twilio | Orchestrates outreach across email, LinkedIn, SMS, and direct mail in a coordinated sequence | High |
| 16 | Objection Handling Email Series | Webhook (objection tagged) | Salesforce, SendGrid | Triggers targeted objection-handling content emails when sales logs specific objection types in the CRM | Medium |
| 17 | Seasonal Re-Engagement Pulse | Cron (quarterly) | Mailchimp, Airtable | Sends quarterly check-in emails to dormant leads with seasonal offers and updated company news | Low |
| 18 | Account-Based Nurture Coordinator | Webhook (account targeted) | Salesforce, Demandbase, SendGrid | Coordinates nurture touches across multiple contacts within a target account using ABM strategies | High |
| 19 | Lead Warm-Up Before Sales Call | Webhook (meeting booked) | Calendly, HubSpot, SendGrid | Sends a preparatory email series between meeting booking and the actual sales call date | Medium |
| 20 | Video Engagement Nurture Branch | Webhook (video watched) | Wistia, ActiveCampaign | Branches nurture paths based on video completion rates, sending deeper content to highly engaged leads | Medium |
| 21 | Free Resource Follow-Up Sequence | Webhook (resource downloaded) | WordPress, Drip | Sends a 5-email follow-up sequence after a lead downloads a free resource, gradually introducing paid solutions | Medium |
| 22 | Social Engagement Nurture Trigger | Webhook (social interaction) | LinkedIn, HubSpot, SendGrid | Triggers personalized email nurture when a lead engages with company social media content | Medium |
| 23 | Pain Point Discovery Nurture | Webhook (survey response) | Typeform, ActiveCampaign | Routes leads into pain-point-specific nurture tracks based on their survey or quiz responses | Medium |
| 24 | Competitive Switch Nurture | Webhook (competitor signal) | Clearbit, HubSpot, SendGrid | Identifies leads currently using competitor products and sends migration-focused nurture content | High |
| 25 | Champion Nurture for Multi-Stakeholder | Webhook (champion identified) | Salesforce, SendGrid | Provides internal champions with shareable content and ROI data to help them sell internally | Medium |
| 26 | Pricing Inquiry Follow-Up | Webhook (pricing page visit) | Segment, HubSpot, Slack | Triggers an immediate follow-up sequence when a nurtured lead visits the pricing page multiple times | Medium |
| 27 | Post-Demo Nurture Sequence | Webhook (demo completed) | Calendly, Salesforce, SendGrid | Sends a tailored 5-email post-demo nurture series with recap, resources, and next-step CTAs | Medium |
| 28 | Event-Triggered Micro-Nurture | Webhook (micro event) | Segment, ActiveCampaign | Sends short 2-3 email micro-nurture sequences triggered by specific in-app or website micro-events | Medium |
| 29 | Lead Re-Scoring and Path Update | Cron (weekly) | HubSpot, PostgreSQL | Re-calculates lead scores weekly and automatically moves leads to appropriate nurture tracks | High |
| 30 | Long-Cycle Enterprise Nurture | Cron (bi-weekly) | Salesforce, SendGrid, LinkedIn | Manages 6-12 month enterprise nurture cycles with bi-weekly executive-level thought leadership content | High |
| 31 | Cross-Product Nurture Expander | Webhook (product interest) | HubSpot, SendGrid | When a lead shows interest in one product, introduces complementary products through a gentle nurture series | Medium |
| 32 | Nurture Fatigue Detector | Cron (weekly) | ActiveCampaign, Slack | Identifies leads showing email fatigue signals (declining engagement) and reduces send frequency or pauses nurture | Medium |
| 33 | Testimonial-Powered Nurture | Webhook (nurture stage change) | HubSpot, SendGrid, Airtable | Inserts relevant customer testimonials into nurture emails based on the lead's industry and stage | Medium |
| 34 | Partner Co-Marketing Nurture | Webhook (co-registration) | Salesforce, SendGrid, Google Sheets | Co-nurtures leads with partner companies, alternating between your content and partner content | Medium |
| 35 | Lifecycle Stage Transition Nurture | Webhook (stage change) | HubSpot, SendGrid | Automatically adjusts nurture messaging and cadence as leads transition through lifecycle stages | Medium |
| 36 | Educational Webinar Funnel Nurture | Webhook (webinar registered) | Zoom, ConvertKit, YouTube | Nurtures webinar registrants with pre-event content, live reminders, and post-event replay sequences | Medium |
| 37 | Lead Nurture Pause and Resume | Webhook (manual trigger) | ActiveCampaign, Slack | Allows sales reps to pause nurture for specific leads during active conversations and resume afterward | Low |
| 38 | Feedback Loop Nurture Optimizer | Cron (monthly) | HubSpot, Google Sheets | Analyzes nurture sequence performance monthly and suggests content swaps for underperforming emails | High |
| 39 | AI-Powered Nurture Content Generator | Webhook (nurture stage) | OpenAI, ActiveCampaign | Uses AI to generate personalized nurture email content based on the lead's profile and engagement history | High |
| 40 | Renewal Nurture for Existing Customers | Cron (daily) | Stripe, HubSpot, SendGrid | Nurtures existing customers approaching renewal with value recaps and upgrade incentives 60 days before expiry | Medium |
| 41 | Lead Nurture Analytics Dashboard Updater | Cron (daily) | ActiveCampaign, Google Sheets | Pulls nurture sequence metrics daily and updates a Google Sheets analytics dashboard for marketing review | Medium |

---

## Campaign Analytics

Workflows for tracking, reporting, and optimizing marketing campaign performance across channels.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Daily Campaign Performance Digest | Cron (daily 8am) | Google Analytics, Slack | Pulls key campaign metrics from Google Analytics and posts a formatted daily performance summary to Slack | Medium |
| 2 | Multi-Channel Attribution Reporter | Cron (weekly) | Google Analytics, Facebook Ads, Google Ads, Google Sheets | Aggregates attribution data across all advertising channels and compiles a unified weekly report | High |
| 3 | Email Campaign ROI Calculator | Cron (after each send) | Mailchimp, Stripe, Google Sheets | Calculates ROI for each email campaign by connecting send data with revenue attribution from Stripe | High |
| 4 | Landing Page Conversion Tracker | Cron (daily) | Google Analytics, Unbounce, Google Sheets | Tracks landing page conversion rates across all active pages and identifies top and bottom performers | Medium |
| 5 | UTM Parameter Performance Analyzer | Cron (weekly) | Google Analytics, Google Sheets | Breaks down campaign performance by UTM parameters to identify which sources and mediums convert best | Medium |
| 6 | Funnel Drop-Off Alert System | Cron (hourly) | Mixpanel, Slack | Monitors conversion funnel stages and sends Slack alerts when drop-off rates exceed historical averages | Medium |
| 7 | A/B Test Results Analyzer | Webhook (test completed) | Google Analytics, Slack, Google Sheets | Automatically analyzes A/B test results for statistical significance and reports winners to the team | High |
| 8 | Social Media Campaign Tracker | Cron (daily) | Facebook Ads, LinkedIn Ads, Google Sheets | Consolidates social media campaign metrics into a single Google Sheets dashboard with daily trends | Medium |
| 9 | Cost Per Lead Tracker | Cron (daily) | Google Ads, Facebook Ads, HubSpot, Google Sheets | Calculates cost per lead across all paid channels by connecting ad spend with CRM lead data | High |
| 10 | Cohort Analysis Report Builder | Cron (monthly) | Mixpanel, Google Sheets | Generates monthly cohort analysis reports showing user retention and engagement patterns over time | High |
| 11 | Content Performance Scorecard | Cron (weekly) | Google Analytics, WordPress, Google Sheets | Scores all blog posts and content pieces on traffic, engagement, and conversion metrics | Medium |
| 12 | Email Deliverability Dashboard | Cron (daily) | SendGrid, Mailgun, Google Sheets | Aggregates email deliverability metrics across providers into a unified health dashboard | Medium |
| 13 | Campaign Budget Burn Rate Monitor | Cron (daily) | Google Ads, Facebook Ads, Slack | Tracks daily ad spend against monthly budgets and alerts when spend pace exceeds or falls behind targets | Medium |
| 14 | Customer Acquisition Cost Tracker | Cron (monthly) | Stripe, Google Ads, Facebook Ads, Google Sheets | Calculates blended and channel-specific CAC by dividing total marketing spend by new customers acquired | High |
| 15 | Real-Time Dashboard Updater | Cron (every 15 min) | Google Analytics, Segment, PostgreSQL | Updates a real-time marketing metrics database for live dashboard consumption | High |
| 16 | Segment Event Validator | Cron (hourly) | Segment, Slack | Validates that all expected Segment tracking events are firing correctly and alerts on missing events | Medium |
| 17 | Marketing Qualified Lead Rate Tracker | Cron (daily) | HubSpot, Google Sheets | Tracks the rate at which leads convert to MQL status across different sources and campaigns | Medium |
| 18 | Channel Mix Optimizer Report | Cron (monthly) | Google Ads, Facebook Ads, LinkedIn Ads, Google Sheets | Analyzes performance across all paid channels and recommends budget reallocation for optimal results | High |
| 19 | Website Session Quality Scorer | Cron (daily) | Google Analytics, PostgreSQL | Scores website sessions based on engagement signals (pages viewed, time on site, key page visits) | Medium |
| 20 | Campaign Anomaly Detector | Cron (hourly) | Google Analytics, Slack | Detects unusual spikes or drops in campaign metrics and sends immediate Slack notifications | High |
| 21 | Email List Growth Rate Tracker | Cron (weekly) | Mailchimp, ActiveCampaign, Google Sheets | Tracks subscriber list growth and churn rates across all email platforms week over week | Low |
| 22 | Social Engagement Rate Calculator | Cron (daily) | Facebook Pages, LinkedIn, Twitter API, Google Sheets | Calculates engagement rates for all social posts and identifies top-performing content themes | Medium |
| 23 | Revenue Attribution by First Touch | Cron (weekly) | HubSpot, Stripe, Google Sheets | Attributes revenue to the first marketing touch point for each converted customer | High |
| 24 | Lead Velocity Rate Dashboard | Cron (daily) | Salesforce, Google Sheets | Calculates and tracks lead velocity rate (month-over-month qualified lead growth) for forecasting | Medium |
| 25 | Webinar Analytics Compiler | Webhook (webinar ended) | Zoom, Google Sheets, HubSpot | Compiles webinar attendance, engagement, and conversion metrics into a structured analytics report | Medium |
| 26 | Multi-Touch Attribution Model | Cron (weekly) | Segment, Salesforce, Google Sheets | Implements linear, time-decay, and position-based attribution models for all closed-won deals | High |
| 27 | Marketing Spend vs. Pipeline Reporter | Cron (monthly) | Google Ads, Facebook Ads, Salesforce, Google Sheets | Correlates marketing spend with pipeline generation to measure marketing efficiency | High |
| 28 | Organic Traffic Trend Analyzer | Cron (weekly) | Google Search Console, Google Sheets | Tracks organic search traffic trends, keyword rankings, and click-through rate changes week over week | Medium |
| 29 | Customer Journey Analytics Logger | Webhook (journey event) | Segment, Amplitude, PostgreSQL | Logs every customer journey touch point for comprehensive path-to-purchase analytics | High |
| 30 | Campaign Tagging Audit Tool | Cron (weekly) | Google Analytics, Google Ads, Slack | Audits UTM tagging consistency across all active campaigns and reports tagging errors | Medium |
| 31 | Competitive Benchmark Tracker | Cron (monthly) | SimilarWeb API, Google Sheets | Pulls estimated competitor website traffic and engagement metrics for monthly competitive benchmarking | Medium |

---

## SEO & Content Marketing

Workflows for SEO monitoring, content creation, distribution, and performance optimization.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Keyword Rank Tracker | Cron (daily) | Google Search Console, Google Sheets | Tracks daily keyword ranking positions for target keywords and logs changes to a Google Sheets dashboard | Medium |
| 2 | New Content Auto-Distributor | Webhook (post published) | WordPress, Buffer, Mailchimp, LinkedIn | Automatically distributes new blog posts across social media channels and email subscribers | Medium |
| 3 | Broken Link Detector | Cron (weekly) | Custom API, WordPress, Slack | Crawls the website for broken internal and external links and reports findings to Slack for fixes | Medium |
| 4 | SEO Content Brief Generator | Webhook (keyword approved) | Google Sheets, OpenAI, Google Docs | Generates comprehensive SEO content briefs using AI based on target keyword research data | High |
| 5 | Backlink Monitor | Cron (daily) | Ahrefs API, Google Sheets, Slack | Monitors new and lost backlinks daily, logs changes, and alerts on high-value link acquisitions or losses | Medium |
| 6 | Content Refresh Identifier | Cron (monthly) | Google Analytics, Google Search Console, Google Sheets | Identifies blog posts with declining traffic that are candidates for content refreshes and updates | Medium |
| 7 | Blog Post SEO Audit | Webhook (post updated) | WordPress, Google Sheets | Runs an automated SEO audit on each blog post checking title tags, meta descriptions, headings, and image alt text | Medium |
| 8 | Content Calendar Auto-Populator | Cron (monthly) | Google Sheets, Airtable, Slack | Generates a monthly content calendar based on keyword research data and seasonal trends | Medium |
| 9 | Internal Link Suggestion Engine | Webhook (post published) | WordPress, PostgreSQL | Analyzes new blog posts and suggests relevant internal linking opportunities from existing content | High |
| 10 | Content Repurposing Pipeline | Webhook (post published) | WordPress, OpenAI, Buffer, LinkedIn | Automatically repurposes blog posts into social media posts, email snippets, and LinkedIn articles | High |
| 11 | Google Search Console Alert | Cron (daily) | Google Search Console, Slack | Monitors for significant ranking changes, crawl errors, and manual actions, alerting via Slack | Medium |
| 12 | Competitor Content Monitor | Cron (weekly) | RSS Feed, Airtable, Slack | Tracks competitor blog publications and content strategies, logging new posts and notifying the content team | Low |
| 13 | Schema Markup Validator | Cron (weekly) | Custom API, Google Sheets, Slack | Validates structured data markup across all site pages and reports errors for correction | Medium |
| 14 | SEO Traffic Forecast Generator | Cron (monthly) | Google Analytics, Google Sheets | Uses historical traffic data to generate monthly organic traffic forecasts with trend analysis | High |
| 15 | Content Performance Auto-Tagger | Cron (weekly) | Google Analytics, WordPress | Automatically tags blog posts by performance tier (high, medium, low) based on traffic and engagement metrics | Medium |
| 16 | Guest Post Outreach Automator | Cron (weekly) | Airtable, Gmail, Google Sheets | Manages guest post outreach campaigns with automated follow-ups and response tracking | Medium |
| 17 | Image SEO Optimizer | Webhook (media uploaded) | WordPress, TinyPNG API | Automatically compresses uploaded images, generates alt text suggestions, and renames files for SEO | Medium |
| 18 | Sitemap Change Monitor | Cron (daily) | Custom API, Slack | Monitors sitemap.xml for changes (new pages, removed pages) and notifies the SEO team | Low |
| 19 | Keyword Gap Analyzer | Cron (monthly) | Ahrefs API, Google Sheets | Identifies keyword opportunities where competitors rank but your site does not | High |
| 20 | Content Syndication Manager | Webhook (post published) | WordPress, Medium, Dev.to, LinkedIn | Syndicates blog content to Medium, Dev.to, and LinkedIn with proper canonical tags and formatting | Medium |
| 21 | Page Speed Monitor and Alert | Cron (weekly) | Google PageSpeed API, Slack, Google Sheets | Runs PageSpeed Insights on key pages weekly and alerts when performance scores drop below thresholds | Medium |
| 22 | Topical Cluster Mapper | Cron (monthly) | WordPress, Google Sheets | Maps existing content into topical clusters and identifies pillar page and cluster content gaps | High |
| 23 | SEO Reporting Dashboard Builder | Cron (weekly) | Google Search Console, Google Analytics, Google Sheets | Compiles a comprehensive weekly SEO report with rankings, traffic, conversions, and technical health | High |
| 24 | Content Expiry and Archive Manager | Cron (monthly) | WordPress, Google Analytics | Identifies outdated or low-performing content for archiving, redirection, or deletion | Medium |
| 25 | AI Blog Post Draft Generator | Webhook (brief approved) | Google Docs, OpenAI, WordPress | Generates first-draft blog posts from approved content briefs and creates WordPress drafts for review | High |
| 26 | Local SEO Citation Checker | Cron (monthly) | Google Sheets, Custom API | Audits local business citations across directories for NAP consistency and identifies missing listings | Medium |
| 27 | Core Web Vitals Tracker | Cron (weekly) | Google PageSpeed API, Google Sheets | Tracks Core Web Vitals metrics (LCP, FID, CLS) across all key pages and trends performance over time | Medium |
| 28 | SERP Feature Opportunity Finder | Cron (weekly) | Google Search Console, Google Sheets | Identifies queries where the site appears on page 1 but does not yet capture featured snippets or other SERP features | Medium |
| 29 | Content Localization Workflow | Webhook (translation request) | WordPress, DeepL, Google Sheets | Automates content translation and localization for multi-language blog posts | High |
| 30 | Canonical Tag Auditor | Cron (monthly) | Custom API, Google Sheets, Slack | Crawls the site for canonical tag issues including missing, self-referencing, and conflicting canonicals | Medium |
| 31 | Trending Topic Content Alert | Cron (daily) | Google Trends, Slack | Monitors Google Trends for rising topics in your industry and suggests timely content opportunities | Low |

---

## Advertising

Workflows for managing, optimizing, and reporting on paid advertising campaigns across multiple platforms.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Google Ads Budget Pacer | Cron (every 4 hours) | Google Ads, Slack | Monitors daily Google Ads spend pacing against budget targets and alerts when overspending or underspending | Medium |
| 2 | Facebook Ads Automated Rules | Cron (hourly) | Facebook Ads, Slack | Pauses Facebook ad sets with high CPA or low ROAS and notifies the team of all automated actions | Medium |
| 3 | Cross-Platform Ad Spend Dashboard | Cron (daily) | Google Ads, Facebook Ads, LinkedIn Ads, Google Sheets | Consolidates daily ad spend across all platforms into a single Google Sheets dashboard | Medium |
| 4 | Negative Keyword Auto-Adder | Cron (daily) | Google Ads, Google Sheets | Reviews search term reports for irrelevant queries and automatically adds them as negative keywords | Medium |
| 5 | Ad Creative Performance Rotator | Cron (weekly) | Facebook Ads, Slack | Identifies underperforming ad creatives and suggests pausing them in favor of top performers | Medium |
| 6 | Retargeting Audience Syncer | Cron (daily) | Segment, Facebook Ads, Google Ads | Syncs customer segments from Segment to Facebook and Google Ads custom audiences for retargeting | Medium |
| 7 | LinkedIn Ads Lead Form Processor | Webhook (form submission) | LinkedIn Ads, HubSpot, Slack | Processes LinkedIn lead gen form submissions, creates HubSpot contacts, and sends Slack notifications | Low |
| 8 | Google Ads Conversion Lag Reporter | Cron (weekly) | Google Ads, Google Sheets | Analyzes conversion lag data to recommend optimal attribution windows for bidding strategies | High |
| 9 | Ad Account Health Checker | Cron (daily) | Google Ads, Facebook Ads, Slack | Runs daily health checks on ad accounts (billing status, disapproved ads, policy violations) and alerts on issues | Medium |
| 10 | Lookalike Audience Builder | Cron (monthly) | Stripe, Facebook Ads, Google Ads | Creates lookalike/similar audiences from top customer segments based on LTV data from Stripe | High |
| 11 | Seasonal Bid Adjuster | Cron (configurable) | Google Ads, Google Sheets | Applies bid adjustments for seasonal events and holidays based on a pre-configured calendar | Medium |
| 12 | Ad Copy A/B Test Manager | Cron (weekly) | Google Ads, Google Sheets, Slack | Manages ad copy experiments, tracks variant performance, and recommends winners based on statistical analysis | High |
| 13 | Campaign Launch Checklist Automation | Webhook (campaign draft) | Google Ads, Slack, Airtable | Runs a pre-launch checklist for new campaigns (tracking, targeting, budgets, creatives) before activation | Medium |
| 14 | Facebook CAPI Event Syncer | Webhook (server event) | Segment, Facebook Conversions API | Sends server-side conversion events to Facebook CAPI for improved attribution and optimization | High |
| 15 | Google Ads Quality Score Monitor | Cron (weekly) | Google Ads, Google Sheets, Slack | Tracks quality score changes across all keywords and alerts when scores drop below acceptable levels | Medium |
| 16 | Dynamic Search Ad Feed Updater | Cron (daily) | Shopify, Google Ads | Updates dynamic search ad feeds with current product data including pricing and availability | Medium |
| 17 | Ad Placement Exclusion Manager | Cron (weekly) | Google Ads, Google Sheets | Reviews display network placements and automatically excludes low-quality or brand-unsafe sites | Medium |
| 18 | Multi-Touch Ad Attribution Builder | Cron (weekly) | Google Ads, Facebook Ads, Salesforce, Google Sheets | Builds multi-touch attribution models connecting ad clicks to CRM pipeline and revenue data | High |
| 19 | Remarketing List Segmenter | Cron (daily) | Google Analytics, Google Ads | Creates granular remarketing lists based on website behavior segments (page views, time on site, cart value) | Medium |
| 20 | Ad Spend Anomaly Detector | Cron (every 2 hours) | Google Ads, Facebook Ads, Slack, PagerDuty | Detects unusual spikes in ad spend that could indicate billing issues or bot traffic, with escalation alerts | High |
| 21 | Competitor Ad Monitor | Cron (weekly) | Google Ads, Google Sheets | Monitors auction insights and impression share data to track competitive advertising pressure | Medium |
| 22 | Automated Campaign Scaling Rules | Cron (daily) | Facebook Ads, Google Sheets | Applies automated scaling rules (increase budget by X% when ROAS exceeds target for 3 consecutive days) | High |
| 23 | YouTube Ads Performance Tracker | Cron (daily) | Google Ads, Google Sheets | Tracks YouTube video ad campaign metrics including view rate, CPV, and audience retention data | Medium |
| 24 | LinkedIn Ads ABM Campaign Manager | Cron (weekly) | LinkedIn Ads, Salesforce, Google Sheets | Manages account-based marketing campaigns on LinkedIn, syncing target account lists from Salesforce | High |
| 25 | TikTok Ads Campaign Reporter | Cron (daily) | TikTok Ads API, Google Sheets | Pulls daily TikTok advertising performance data and compiles it into a Google Sheets dashboard | Medium |
| 26 | Ad Landing Page A/B Test Linker | Webhook (test created) | Google Ads, Unbounce | Automatically links Google Ads campaigns to Unbounce landing page test variants for proper tracking | Medium |
| 27 | Shopping Feed Optimizer | Cron (daily) | Shopify, Google Merchant Center | Optimizes product feed titles, descriptions, and categories for Google Shopping campaigns | High |
| 28 | Dayparting Performance Analyzer | Cron (weekly) | Google Ads, Google Sheets | Analyzes campaign performance by hour and day of week, recommending optimal bid schedules | High |
| 29 | Facebook Ads Custom Audience Refresher | Cron (weekly) | HubSpot, Facebook Ads | Refreshes Facebook custom audiences with updated CRM segments to keep targeting current | Medium |
| 30 | Google Ads Script Deployer | Webhook (script approved) | GitHub, Google Ads, Slack | Deploys and manages Google Ads scripts from a GitHub repository with version control and Slack notifications | High |
| 31 | Cross-Channel Frequency Cap Monitor | Cron (weekly) | Google Ads, Facebook Ads, LinkedIn Ads, Google Sheets | Monitors ad frequency across all platforms to prevent audience fatigue and ad blindness | High |
| 32 | Ad Account Billing Alert | Cron (daily) | Google Ads, Facebook Ads, Slack | Monitors billing status and payment method health across all ad accounts, alerting before payment failures | Low |
| 33 | Programmatic Display Campaign Reporter | Cron (daily) | DV360 API, Google Sheets | Pulls programmatic display campaign data and generates daily performance reports | Medium |
| 34 | Pinterest Ads Catalog Syncer | Cron (daily) | Shopify, Pinterest API | Syncs product catalog data to Pinterest for shopping ads with inventory and pricing updates | Medium |
| 35 | Ad Creative Asset Organizer | Webhook (asset uploaded) | Google Drive, Airtable, Slack | Catalogs new ad creative assets, tags them by format and campaign, and notifies the design team | Low |
| 36 | Smart Bidding Performance Auditor | Cron (weekly) | Google Ads, Google Sheets | Audits smart bidding strategy performance and flags campaigns where manual bidding might outperform | High |
| 37 | Conversion Value Rule Updater | Cron (daily) | Salesforce, Google Ads | Updates Google Ads conversion value rules based on real-time CRM data about deal values and close rates | High |
| 38 | Audience Overlap Analyzer | Cron (monthly) | Facebook Ads, Google Sheets | Analyzes audience overlap between Facebook ad sets to optimize targeting and reduce internal competition | High |
| 39 | Twitter Ads Campaign Manager | Cron (daily) | Twitter Ads API, Google Sheets | Manages Twitter advertising campaigns with daily performance tracking and automated rule application | Medium |
| 40 | Ad Budget Rollover Calculator | Cron (monthly) | Google Ads, Facebook Ads, Google Sheets | Calculates unused budget from the previous month and recommends rollover allocation for the new month | Medium |
| 41 | Microsoft Ads Sync from Google | Cron (weekly) | Google Ads, Microsoft Ads | Syncs campaign structures, keywords, and bid adjustments from Google Ads to Microsoft Advertising | High |

---

## Event Marketing

Workflows for managing virtual and in-person events, conferences, and webinars.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Event Registration to CRM | Webhook (registration) | Eventbrite, Salesforce, Slack | Creates Salesforce leads from Eventbrite registrations, assigns to reps, and sends Slack notifications | Medium |
| 2 | Webinar Reminder Sequence | Cron (scheduled) | Zoom, SendGrid | Sends automated webinar reminders at 1 week, 1 day, 1 hour, and 10 minutes before the event starts | Low |
| 3 | Post-Event Survey Sender | Webhook (event ended) | Zoom, Typeform, SendGrid | Sends post-event survey emails to all attendees within 2 hours of event completion | Low |
| 4 | Event Attendee Badge Generator | Webhook (registration confirmed) | Eventbrite, Google Slides, Gmail | Generates personalized event badges from templates and emails them to confirmed registrants | Medium |
| 5 | Virtual Event Breakout Room Assigner | Webhook (event starting) | Zoom, Google Sheets | Assigns registered attendees to breakout rooms based on their registration preferences | Medium |
| 6 | Speaker Coordination Workflow | Cron (event countdown) | Google Calendar, Gmail, Slack | Manages speaker communication timeline with automated reminders for slides, bio, and tech check | Medium |
| 7 | Event Social Media Countdown | Cron (daily) | Google Calendar, Buffer, Canva | Posts daily countdown social media content leading up to major events with auto-generated graphics | Medium |
| 8 | Webinar Recording Auto-Publisher | Webhook (recording ready) | Zoom, YouTube, WordPress, Mailchimp | Uploads webinar recordings to YouTube, creates blog posts, and emails attendees with replay links | High |
| 9 | Hybrid Event Check-In System | Webhook (check-in scan) | Custom API, Airtable, Slack | Manages real-time check-ins for hybrid events, tracking both virtual and in-person attendance | Medium |
| 10 | Event Sponsorship Tracker | Webhook (sponsor update) | Airtable, Gmail, Google Sheets | Tracks sponsorship commitments, sends automated updates to sponsors, and manages deliverable timelines | Medium |
| 11 | Conference Session Feedback Collector | Webhook (session ended) | Custom API, Typeform, Airtable | Sends session-specific feedback surveys immediately after each conference session ends | Low |
| 12 | Event Waitlist Manager | Webhook (ticket released) | Eventbrite, SendGrid | Automatically promotes waitlisted registrants when tickets become available and sends confirmation emails | Low |
| 13 | Multi-Event Calendar Syncer | Cron (daily) | Eventbrite, Google Calendar, Airtable | Syncs all upcoming events across Eventbrite and Google Calendar into a centralized Airtable calendar | Low |
| 14 | VIP Event Invitation Manager | Webhook (VIP list updated) | Airtable, SendGrid, Calendly | Manages exclusive VIP event invitations with RSVP tracking and calendar scheduling links | Medium |
| 15 | Event Merchandise Order Processor | Webhook (order placed) | Shopify, Google Sheets, SendGrid | Processes event merchandise pre-orders, tracks inventory, and sends order confirmation emails | Medium |
| 16 | Post-Event Lead Scoring | Webhook (event ended) | Zoom, HubSpot | Scores event leads based on attendance duration, Q&A participation, and poll engagement | High |
| 17 | Recurring Meetup Scheduler | Cron (monthly) | Meetup API, Slack, Mailchimp | Automatically creates monthly meetup events, posts to community Slack, and sends email invitations | Medium |
| 18 | Event Content Repurposer | Webhook (recording processed) | Zoom, OpenAI, WordPress, LinkedIn | Extracts key insights from event recordings using AI and creates blog posts and social media content | High |
| 19 | Event Budget Tracker | Webhook (expense submitted) | Google Sheets, Slack | Tracks event expenses against budgets in real-time and alerts when spending approaches limits | Low |
| 20 | Workshop Materials Distributor | Webhook (workshop started) | Google Drive, SendGrid | Automatically distributes workshop materials (slides, worksheets, links) to registered participants | Low |
| 21 | Event Partner Co-Promotion Automator | Webhook (partner confirmed) | Airtable, Gmail, Buffer | Coordinates co-promotional activities with event partners including social media cross-posting | Medium |
| 22 | Multi-Track Conference Navigator | Webhook (registration complete) | Eventbrite, SendGrid | Generates personalized conference track recommendations based on registration interests and sends agenda emails | Medium |
| 23 | Event Networking Match Maker | Webhook (event day) | Airtable, SendGrid | Matches event attendees with similar interests and sends introduction emails to facilitate networking | High |
| 24 | Live Event Q&A Aggregator | Webhook (question submitted) | Slido, Google Sheets, Slack | Aggregates live Q&A questions, deduplicates, and surfaces top-voted questions to moderators via Slack | Medium |
| 25 | Post-Event Sales Handoff | Webhook (event ended) | Zoom, Salesforce, Slack | Identifies hot leads from event engagement data and creates prioritized follow-up tasks for sales reps | Medium |
| 26 | Event Cancellation Handler | Webhook (event cancelled) | Eventbrite, SendGrid, Stripe | Manages event cancellation communications, processes refunds, and offers rescheduling options | Medium |

---

## Referral & Affiliate

Workflows for managing referral programs, affiliate partnerships, and reward distribution.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Referral Link Generator | Webhook (referral request) | Custom API, SendGrid | Generates unique referral tracking links and sends them to customers via personalized emails | Low |
| 2 | Referral Conversion Tracker | Webhook (purchase completed) | Stripe, Airtable, SendGrid | Tracks when referred prospects make purchases, attributes the conversion, and notifies the referrer | Medium |
| 3 | Affiliate Commission Calculator | Cron (monthly) | Stripe, Google Sheets, SendGrid | Calculates monthly affiliate commissions based on referred sales and sends payment summaries | Medium |
| 4 | Referral Reward Auto-Distributor | Webhook (referral qualified) | Stripe, SendGrid, Shopify | Automatically distributes referral rewards (credits, discount codes, or cash) when referral criteria are met | Medium |
| 5 | Affiliate Signup Approval Workflow | Webhook (application submitted) | Typeform, Airtable, SendGrid, Slack | Routes affiliate applications through an approval workflow with team review and automated notification | Medium |
| 6 | Referral Leaderboard Updater | Cron (daily) | Airtable, Slack | Maintains a referral leaderboard, updates rankings daily, and posts top referrers to a Slack channel | Low |
| 7 | Affiliate Content Compliance Checker | Cron (weekly) | Custom API, Airtable, Gmail | Monitors affiliate promotional content for compliance with brand guidelines and flags violations | High |
| 8 | Double-Sided Referral Reward Issuer | Webhook (referral completed) | Stripe, SendGrid | Issues rewards to both the referrer and the referred customer when a qualifying action is completed | Medium |
| 9 | Affiliate Performance Dashboard Builder | Cron (weekly) | Google Sheets, Airtable | Compiles affiliate performance metrics into a detailed dashboard with trends, top performers, and revenue data | Medium |
| 10 | Referral Campaign Launcher | Webhook (campaign created) | Airtable, SendGrid, Mailchimp | Launches time-limited referral campaigns with enhanced rewards, sending announcements to all eligible customers | Medium |
| 11 | Affiliate Link Expiry Manager | Cron (daily) | Airtable, SendGrid | Monitors affiliate link expiration dates and sends renewal reminders or deactivates expired links | Low |
| 12 | Referral Fraud Detector | Cron (daily) | PostgreSQL, Slack | Analyzes referral patterns for suspicious activity (self-referrals, duplicate IPs, rapid signups) and flags potential fraud | High |
| 13 | Affiliate Onboarding Drip | Webhook (affiliate approved) | ActiveCampaign, Google Drive | Enrolls new affiliates in an onboarding email sequence with training materials, guidelines, and resources | Medium |
| 14 | Partner Revenue Share Calculator | Cron (monthly) | Stripe, Google Sheets, SendGrid | Calculates tiered revenue share amounts for strategic partners and generates monthly statements | High |
| 15 | Referral Milestone Congratulator | Webhook (milestone reached) | Airtable, SendGrid | Sends congratulatory messages and bonus rewards when referrers hit milestone thresholds (10, 25, 50 referrals) | Low |
| 16 | Affiliate Payout Batch Processor | Cron (monthly) | Stripe, PayPal, Google Sheets | Processes monthly affiliate payouts in batch via Stripe or PayPal and generates payment receipts | High |
| 17 | Referral Program Analytics Reporter | Cron (weekly) | PostgreSQL, Google Sheets, Slack | Generates weekly referral program analytics including conversion rates, reward costs, and revenue generated | Medium |
| 18 | Affiliate Tier Promoter | Cron (monthly) | Airtable, SendGrid | Automatically promotes affiliates to higher commission tiers when they meet performance criteria | Medium |
| 19 | Customer Advocacy Identifier | Cron (weekly) | HubSpot, NPS data, Airtable | Identifies high-NPS customers and frequent referrers as potential brand advocates for advanced programs | Medium |
| 20 | Referral UTM Attribution Linker | Webhook (referral visit) | Google Analytics, Airtable | Tracks referral traffic attribution through UTM parameters and links visits to specific referrer accounts | Medium |
| 21 | Affiliate Creative Asset Distributor | Webhook (asset published) | Google Drive, SendGrid, Airtable | Distributes new marketing creative assets to affiliates with usage guidelines and tracking parameters | Low |

---

## Personalization

Workflows for delivering personalized content, offers, and experiences based on user behavior and data.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Dynamic Website Content Personalizer | Webhook (page visit) | Segment, Clearbit, Custom API | Personalizes website content blocks in real-time based on visitor company data and browsing behavior | High |
| 2 | Product Recommendation Email | Cron (weekly) | Shopify, Klaviyo | Generates personalized product recommendation emails based on individual purchase and browsing history | High |
| 3 | Personalized Landing Page Router | Webhook (ad click) | Google Ads, Unbounce | Routes ad clickers to personalized landing page variants based on their ad group, keyword, and audience segment | Medium |
| 4 | Behavioral Email Content Swapper | Webhook (email send) | Segment, ActiveCampaign | Dynamically swaps email content blocks based on the recipient's recent website behavior and preferences | High |
| 5 | Geo-Targeted Content Selector | Webhook (page visit) | MaxMind GeoIP, Custom API | Selects and displays location-specific content, offers, and CTAs based on the visitor's geographic location | Medium |
| 6 | AI-Powered Subject Line Personalizer | Webhook (campaign scheduled) | OpenAI, Mailchimp | Uses AI to generate personalized email subject lines for each subscriber segment based on engagement data | High |
| 7 | Customer Lifecycle Stage Personalizer | Webhook (stage change) | HubSpot, Custom API | Adjusts website messaging, email content, and offer types based on the customer's lifecycle stage | High |
| 8 | Browsing History Product Recommender | Webhook (session ended) | Segment, Shopify, SendGrid | Sends abandoned browse emails with personalized product recommendations based on viewed items | Medium |
| 9 | Industry-Specific Content Personalizer | Webhook (company identified) | Clearbit, WordPress, Custom API | Displays industry-specific case studies, testimonials, and messaging when a visitor's company is identified | High |
| 10 | Personalized Discount Offer Engine | Webhook (cart value threshold) | Shopify, Klaviyo | Generates personalized discount offers based on cart value, customer loyalty tier, and purchase history | Medium |
| 11 | Adaptive Onboarding Flow Builder | Webhook (signup event) | Segment, Custom API, SendGrid | Creates personalized onboarding experiences based on user role, company size, and stated goals | High |
| 12 | Weather-Based Campaign Trigger | Cron (daily) | OpenWeatherMap, Mailchimp | Triggers weather-appropriate marketing campaigns based on conditions in the subscriber's location | Medium |
| 13 | Personalized Video Message Generator | Webhook (high-value lead) | Synthesia, HubSpot, SendGrid | Generates personalized AI video messages for high-value leads with their name and company details | High |
| 14 | Smart Pop-Up Content Selector | Webhook (page behavior) | Segment, Custom API | Selects the most relevant pop-up content (offer, content upgrade, exit intent) based on visitor behavior signals | Medium |
| 15 | Email Send Time Personalization | Cron (daily) | ActiveCampaign, PostgreSQL | Analyzes individual subscriber engagement patterns and schedules emails at each person's optimal open time | High |
| 16 | Personalized Social Proof Selector | Webhook (page visit) | Clearbit, Custom API, Airtable | Displays industry-matched customer logos, testimonials, and case studies based on the visitor's company profile | High |
| 17 | Dynamic Pricing Display | Webhook (page visit) | Segment, Custom API, Stripe | Shows personalized pricing or packaging emphasis based on the visitor's company size and detected use case | High |
| 18 | Personalized Blog Content Recommender | Webhook (post read) | WordPress, Segment, Custom API | Recommends related blog posts based on the reader's content consumption history and interests | Medium |
| 19 | Customer Anniversary Personalization | Cron (daily) | Stripe, SendGrid, Shopify | Sends personalized anniversary offers based on how long someone has been a customer with loyalty-tier-specific rewards | Medium |
| 20 | Account-Based Personalization Engine | Webhook (account visit) | Demandbase, Custom API | Delivers highly personalized website experiences for target ABM accounts with account-specific messaging | High |
| 21 | Personalized Re-Engagement Offer | Cron (weekly) | Stripe, Segment, SendGrid | Creates personalized win-back offers for churned customers based on their usage patterns and reason for leaving | High |
| 22 | Multi-Variant Experience Optimizer | Webhook (experiment trigger) | Segment, Custom API, Google Sheets | Runs personalization experiments with multiple variants and auto-promotes winners based on conversion data | High |
| 23 | Contextual CTA Personalizer | Webhook (page visit) | Segment, Custom API | Personalizes calls-to-action across the website based on the visitor's funnel stage and engagement level | Medium |
| 24 | Loyalty Tier-Based Experience Customizer | Webhook (loyalty change) | Shopify, Klaviyo | Customizes the entire shopping experience (emails, offers, site content) based on customer loyalty tier | High |
| 25 | Predictive Content Personalizer | Cron (daily) | Amplitude, OpenAI, Custom API | Uses predictive analytics and AI to anticipate what content each user wants to see next and pre-personalizes experiences | High |
| 26 | Personalized Notification Dispatcher | Webhook (user event) | Segment, OneSignal, Custom API | Sends personalized push notifications based on user preferences, behavior patterns, and optimal timing | Medium |

---

## Marketing Operations

Workflows for managing marketing tools, data hygiene, reporting infrastructure, and operational efficiency.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | CRM-Email Platform Sync | Cron (every 15 min) | Salesforce, Mailchimp | Bi-directional sync of contact data between Salesforce and Mailchimp to keep lists current | Medium |
| 2 | Marketing Data Warehouse Loader | Cron (daily) | Google Ads, Facebook Ads, HubSpot, PostgreSQL | Extracts marketing data from all platforms and loads it into a centralized data warehouse | High |
| 3 | Lead Routing Rules Engine | Webhook (lead created) | HubSpot, Slack | Routes new leads to the correct sales rep based on territory, company size, and industry rules | Medium |
| 4 | Marketing Tech Stack Health Monitor | Cron (hourly) | Multiple APIs, Slack, PagerDuty | Pings all marketing tools and integrations for uptime and escalates outages to PagerDuty | Medium |
| 5 | UTM Builder and Validator | Webhook (UTM request) | Google Sheets, Slack | Generates standardized UTM parameters from campaign briefs and validates format consistency | Low |
| 6 | Marketing Calendar Aggregator | Cron (daily) | Airtable, Google Calendar, Slack | Aggregates all marketing activities into a unified calendar view from multiple planning tools | Low |
| 7 | Contact Data Enrichment Pipeline | Cron (hourly) | HubSpot, Clearbit, ZoomInfo | Automatically enriches new CRM contacts with firmographic and demographic data from enrichment providers | Medium |
| 8 | Duplicate Contact Merger | Cron (weekly) | HubSpot, Google Sheets | Identifies and merges duplicate contacts in the CRM based on email, name, and company matching | Medium |
| 9 | Marketing Asset Library Organizer | Webhook (asset uploaded) | Google Drive, Airtable | Automatically categorizes and tags marketing assets uploaded to Google Drive and updates the asset library | Low |
| 10 | Form Submission Router | Webhook (any form) | Typeform, HubSpot, Salesforce, Slack | Central routing hub that processes all form submissions and directs them to the appropriate system and team | Medium |
| 11 | Marketing Experiment Tracker | Webhook (experiment updated) | Airtable, Slack | Tracks all marketing experiments (A/B tests, new channels, campaigns) with hypothesis, results, and learnings | Low |
| 12 | Email List Hygiene Scheduler | Cron (monthly) | Mailchimp, NeverBounce, Google Sheets | Runs monthly email list hygiene with bounce verification, engagement scoring, and inactive removal | Medium |
| 13 | Marketing Budget Tracker | Cron (weekly) | Google Sheets, Google Ads, Facebook Ads, Slack | Tracks weekly marketing spend across all channels against quarterly budget allocations | Medium |
| 14 | Consent and Preference Manager | Webhook (preference change) | Custom API, HubSpot, ActiveCampaign | Syncs subscriber consent preferences across all marketing platforms for GDPR and CCPA compliance | High |
| 15 | Marketing Changelog Publisher | Webhook (change logged) | Slack, Notion | Publishes a marketing operations changelog documenting tool configurations, list changes, and process updates | Low |
| 16 | Tag and Property Standardizer | Cron (weekly) | HubSpot, Google Sheets | Audits CRM tags and custom properties for naming consistency and consolidates duplicates | Medium |
| 17 | Marketing SLA Monitor | Cron (hourly) | HubSpot, Slack | Monitors lead follow-up SLAs between marketing and sales, alerting when leads remain untouched beyond SLA limits | Medium |
| 18 | Campaign Naming Convention Enforcer | Webhook (campaign created) | Google Ads, Facebook Ads, Slack | Validates that new ad campaigns follow the standard naming convention and alerts on violations | Low |
| 19 | Cross-Platform Audience Sync | Cron (daily) | HubSpot, Facebook Ads, Google Ads, LinkedIn Ads | Syncs marketing audience segments across all advertising platforms to maintain targeting consistency | High |
| 20 | Marketing Tool Access Provisioner | Webhook (employee onboarded) | BambooHR, HubSpot, Mailchimp, Slack | Provisions marketing tool access for new marketing team members based on role-based templates | Medium |
| 21 | Data Privacy Request Handler | Webhook (privacy request) | Custom API, HubSpot, Mailchimp, ActiveCampaign | Processes data deletion and export requests across all marketing platforms for privacy compliance | High |
| 22 | Marketing Report Distributor | Cron (weekly) | Google Sheets, Gmail, Slack | Generates and distributes weekly marketing reports to stakeholders via email and Slack with role-based filtering | Medium |
| 23 | Lead Source Attribution Fixer | Cron (daily) | HubSpot, Google Analytics | Identifies leads with missing or incorrect source attribution and backfills from Google Analytics session data | Medium |
| 24 | Marketing Ops Incident Responder | Webhook (error detected) | Multiple APIs, Slack, PagerDuty | Detects marketing automation failures (broken workflows, sync errors) and initiates incident response | High |
| 25 | Lifecycle Stage Automation Rules | Webhook (contact activity) | HubSpot, Slack | Automatically advances contacts through lifecycle stages based on configurable engagement criteria | Medium |
| 26 | Marketing Vendor Invoice Processor | Webhook (invoice received) | Gmail, Google Sheets, Slack | Extracts marketing vendor invoice details from emails and logs them to a tracking sheet for budget reconciliation | Medium |
| 27 | Custom Field Mapping Manager | Webhook (integration added) | HubSpot, Salesforce, Google Sheets | Manages field mapping documentation between marketing tools and ensures data flows correctly across integrations | Medium |
| 28 | Marketing Automation Error Logger | Webhook (workflow error) | HubSpot, Airtable, Slack | Captures and logs all marketing automation workflow errors with context for debugging and resolution | Low |
| 29 | Unsubscribe Compliance Auditor | Cron (monthly) | Mailchimp, ActiveCampaign, Brevo, Google Sheets | Audits all email platforms to ensure unsubscribe requests are properly honored across all lists and systems | Medium |
| 30 | Marketing Metric Definitions Tracker | Webhook (definition updated) | Notion, Slack | Maintains a centralized marketing metrics dictionary with calculation methods, data sources, and ownership | Low |
| 31 | Email Sending Reputation Monitor | Cron (daily) | SendGrid, Mailgun, Google Sheets, Slack | Monitors email sending reputation scores across all sending domains and IPs with alerts on degradation | Medium |
| 32 | Marketing Workflow Dependency Mapper | Cron (monthly) | HubSpot, Airtable | Maps all marketing automation workflow dependencies to prevent cascade failures when making changes | High |

---

## Setup Instructions

### Prerequisites

1. **n8n instance** - Self-hosted or n8n Cloud account
2. **Node.js 18+** - Required for self-hosted n8n
3. **Credentials** - API keys and OAuth tokens for each integration used

### Importing Workflows

1. Download the desired workflow JSON file from this repository
2. Open your n8n instance
3. Navigate to **Workflows** > **Import from File**
4. Select the JSON file and click **Import**
5. Configure credentials for each node (see below)

### Configuring Credentials

Each workflow requires credentials for the integrations it uses. To set up credentials:

1. Go to **Settings** > **Credentials** in your n8n instance
2. Click **Add Credential** and select the service type
3. Follow the authentication flow (API key, OAuth2, etc.)
4. Name the credential descriptively (e.g., `Production Mailchimp`, `Staging HubSpot`)
5. Return to the imported workflow and assign the correct credential to each node

### Environment Variables

Some workflows use environment variables for configuration. Set these in your n8n instance:

```bash
# Example environment variables
N8N_ENCRYPTION_KEY=your-encryption-key
WEBHOOK_BASE_URL=https://your-n8n-instance.com
DEFAULT_TIMEZONE=America/New_York
```

### Testing Workflows

1. Always test workflows in a staging environment first
2. Use n8n's **Manual Execution** mode to step through each node
3. Verify webhook URLs are correctly configured and reachable
4. Check that all API rate limits are respected in cron-triggered workflows

### Common Troubleshooting

| Issue | Solution |
|-------|----------|
| Webhook not triggering | Verify the webhook URL is publicly accessible and the external service is configured to send to it |
| Authentication errors | Re-authenticate credentials in n8n Settings; check that API keys have not expired |
| Rate limit errors | Add delay nodes between API calls or reduce cron frequency |
| Missing data in output | Check that input data format matches node expectations; use the n8n debugger |
| Workflow timeout | Break long workflows into sub-workflows; increase execution timeout in n8n settings |

---

## Contributing

To add a new workflow to this collection:

1. Create the workflow in n8n and test it thoroughly
2. Export the workflow as JSON
3. Place the JSON file in the appropriate category folder
4. Update this README with the workflow details in the correct table
5. Submit a pull request with a description of what the workflow does

---

## License

This collection is provided under the MIT License. Individual integrations and services referenced in these workflows are subject to their own terms of service and licensing agreements.
