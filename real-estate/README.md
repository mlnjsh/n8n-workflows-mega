# Real Estate Automation Workflows

> **150+ ready-to-import n8n workflows** for real estate agents, brokerages, property managers, and real estate teams. Automate listing management, lead capture, client communication, document handling, property analytics, marketing campaigns, and transaction coordination.

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange)](https://n8n.io)
[![Workflows](https://img.shields.io/badge/Workflows-150%2B-blue)](.)
[![License](https://img.shields.io/badge/License-MIT-green)](../LICENSE)

---

## Overview

This collection provides production-ready n8n workflows built for the real estate industry. Whether you are an individual agent managing listings and leads, a brokerage coordinating multiple agents, or a property manager overseeing rentals and maintenance, these workflows cover the full spectrum of real estate operations.

Each workflow is designed to save hours of manual work, reduce missed opportunities, and provide a seamless experience for buyers, sellers, tenants, and team members alike.

### Key Integrations

| Integration | Use Case |
|---|---|
| **Zillow API** | Listing data, property valuations, market trends |
| **MLS APIs** | Listing syndication, property search, market data |
| **DocuSign** | Electronic signatures for contracts and agreements |
| **Calendly** | Showing scheduling, open house registration |
| **Mailchimp** | Email marketing campaigns, drip sequences |
| **Google Sheets** | Transaction tracking, reporting, CRM lite |
| **Airtable** | Lead management, listing database, pipeline tracking |
| **Slack** | Team communication, deal alerts, task assignments |
| **Gmail** | Client emails, automated follow-ups, notifications |
| **Twilio** | SMS lead follow-up, showing reminders, alerts |
| **Stripe** | Rent collection, deposit processing, fee payments |

---

## Workflow Categories

### 1. Listing Management (25+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | New Listing Data Entry Automation | Webhook | Google Forms, Airtable, Google Sheets | Captures new listing details from intake form and populates all tracking databases simultaneously | Medium |
| 2 | MLS Listing Syndication | Webhook | Airtable, Webhook (MLS API), Gmail | Pushes new listing data to MLS feed and confirms successful syndication to listing agent | High |
| 3 | Listing Photo Organizer | Webhook | Google Drive, Airtable | Processes uploaded listing photos, renames them by room type, and links to listing record | Medium |
| 4 | Price Change Alert Broadcaster | Webhook | Airtable, Mailchimp, Twilio, Slack | When a listing price is updated, notifies all interested buyers, agents, and updates marketing materials | Medium |
| 5 | Listing Expiration Warning | Cron (Daily) | Airtable, Gmail, Slack | Alerts agents 30, 14, and 7 days before listing agreements expire to initiate renewal conversations | Low |
| 6 | Comparable Market Analysis Generator | Webhook | Zillow API, Google Sheets, Gmail | Pulls comparable sales data from Zillow, compiles CMA report, and emails to agent for client presentation | High |
| 7 | Virtual Tour Link Distributor | Webhook | Airtable, Mailchimp, Gmail | Distributes virtual tour links to interested buyers and syndicates to listing portals | Low |
| 8 | Listing Status Change Tracker | Webhook | Airtable, Slack, Gmail | Tracks listing status changes (active, pending, sold, withdrawn) and notifies all stakeholders | Medium |
| 9 | Open House Event Creator | Webhook | Airtable, Calendly, Mailchimp, Gmail | Creates open house events, sets up registration page, and sends invitations to prospect list | Medium |
| 10 | Listing Performance Dashboard | Cron (Weekly) | Airtable, Google Sheets | Compiles weekly listing performance metrics: views, inquiries, showings, days on market | Medium |
| 11 | Zillow Zestimate Monitor | Cron (Daily) | Zillow API, Airtable, Slack | Monitors Zestimate changes for active listings and alerts agent to significant valuation shifts | Medium |
| 12 | Coming Soon Listing Campaign | Webhook | Airtable, Mailchimp, Gmail, Twilio | Launches pre-market "coming soon" campaign with teaser content to buyer database | Medium |
| 13 | Just Listed Announcement | Webhook | Airtable, Mailchimp, Gmail, Twilio | Triggers multi-channel just-listed announcement when a new listing goes active on MLS | Medium |
| 14 | Listing Description Generator | Webhook | Airtable, OpenAI, Gmail | Uses AI to generate compelling listing descriptions from property features and agent notes | Medium |
| 15 | Broker Price Opinion Builder | Webhook | Zillow API, Airtable, Google Docs | Compiles BPO reports using market data, comparable sales, and property condition assessments | High |
| 16 | Pocket Listing Manager | Webhook | Airtable, Gmail, Slack | Manages off-market pocket listings with controlled distribution to qualified buyer agents | Medium |
| 17 | Listing Feedback Collector | Webhook | Gmail, Google Forms, Airtable | Sends showing feedback requests to buyer agents and compiles responses for seller updates | Low |
| 18 | Seller Weekly Update Report | Cron (Weekly) | Airtable, Google Sheets, Gmail | Generates and sends weekly activity reports to sellers covering showings, feedback, and market updates | Medium |
| 19 | Listing Photo Compliance Checker | Webhook | Airtable, OpenAI, Slack | Uses AI to review listing photos for MLS compliance issues (watermarks, branding, quality) | High |
| 20 | Expired Listing Prospecting | Cron (Daily) | Webhook (MLS API), Airtable, Gmail | Identifies newly expired listings from MLS data and creates targeted outreach campaigns | Medium |
| 21 | Multi-Platform Listing Updater | Webhook | Airtable, Webhook (Zillow), Webhook (Realtor.com) | Syncs listing updates across multiple platforms when changes are made in the master database | High |
| 22 | Listing Presentation Builder | Webhook | Airtable, Google Slides, Gmail | Auto-generates listing presentation decks from property data and market analytics | High |
| 23 | Seasonal Listing Price Adjuster | Cron (Monthly) | Zillow API, Airtable, Gmail | Analyzes seasonal market trends and recommends price adjustments for stale listings | High |
| 24 | Just Sold Celebration Mailer | Webhook | Airtable, Mailchimp, Gmail | Sends just-sold postcards and email announcements to farming area and sphere of influence | Low |
| 25 | Listing Inventory Alert | Cron (Weekly) | Airtable, Slack, Gmail | Alerts team when listing inventory drops below targets by price range or neighborhood | Low |
| 26 | Property Feature Highlight Scheduler | Webhook | Airtable, Mailchimp | Creates and schedules social-media-ready property feature highlights for active listings | Medium |

### 2. Lead Management (25+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 27 | Website Lead Capture | Webhook | Airtable, Gmail, Twilio | Captures leads from website contact forms, creates records, and sends instant follow-up via email and SMS | Medium |
| 28 | Zillow Lead Auto-Responder | Webhook | Zillow API, Airtable, Gmail, Twilio | Instantly responds to Zillow inquiries with property details and agent introduction within 60 seconds | Medium |
| 29 | Lead Score Calculator | Webhook | Airtable, Google Sheets | Scores incoming leads based on budget, timeline, pre-approval status, and engagement level | Medium |
| 30 | Hot Lead Alert System | Webhook | Airtable, Slack, Twilio | Instantly notifies assigned agent via Slack and SMS when a high-score lead enters the pipeline | Medium |
| 31 | Lead Round Robin Assigner | Webhook | Airtable, Slack, Gmail | Distributes new leads evenly among team agents using round-robin with specialty matching | Medium |
| 32 | New Lead Drip Campaign Starter | Webhook | Airtable, Mailchimp | Enrolls new leads in appropriate drip email campaign based on buyer/seller type and timeline | Medium |
| 33 | Lead Follow-Up Reminder | Cron (Daily) | Airtable, Slack, Gmail | Reminds agents of leads requiring follow-up based on last contact date and lead status | Low |
| 34 | Open House Lead Processor | Webhook | Google Forms, Airtable, Gmail, Mailchimp | Processes open house sign-in forms, creates lead records, and starts follow-up sequence | Medium |
| 35 | Social Media Lead Capture | Webhook | Airtable, Gmail, Twilio | Captures leads from social media ad forms (Facebook, Instagram) and initiates contact sequence | Medium |
| 36 | Lead Nurture Escalation | Cron (Weekly) | Airtable, Gmail, Slack | Identifies stale leads and escalates nurture cadence or reassigns to different agent | Medium |
| 37 | Referral Lead Tracker | Webhook | Airtable, Gmail | Tracks referral source for each lead and sends thank-you to referring party upon conversion | Low |
| 38 | Pre-Approval Status Checker | Webhook | Airtable, Gmail, Twilio | Sends pre-approval reminders to buyer leads and updates records when documentation is received | Low |
| 39 | Lead Activity Logger | Webhook | Airtable | Logs all lead interactions (calls, emails, showings, texts) to maintain complete activity history | Low |
| 40 | Buyer Preference Matcher | Webhook | Airtable, Zillow API, Gmail | Matches buyer lead preferences against new listings and sends personalized property alerts | High |
| 41 | Seller Lead Valuation Offer | Webhook | Zillow API, Airtable, Gmail | Sends automated home valuation estimate to seller leads as initial conversation starter | Medium |
| 42 | Lead Source ROI Calculator | Cron (Monthly) | Airtable, Google Sheets | Calculates cost-per-lead and ROI by lead source (Zillow, social, referral, website) monthly | Medium |
| 43 | Cold Lead Re-Engagement | Cron (Quarterly) | Airtable, Mailchimp, Gmail | Re-engages cold leads with market update emails and "still looking?" check-ins | Low |
| 44 | FSBO Lead Prospector | Cron (Daily) | Webhook (MLS API), Airtable, Gmail | Identifies For-Sale-By-Owner listings and creates targeted outreach campaigns | Medium |
| 45 | Investor Lead Pipeline | Webhook | Airtable, Google Sheets, Gmail | Manages investor-specific lead pipeline with ROI projections and property analysis | High |
| 46 | Relocation Lead Handler | Webhook | Airtable, Gmail, Calendly | Processes relocation leads with area information packages and virtual tour scheduling | Medium |
| 47 | Lead Conversion Celebration | Webhook | Airtable, Slack, Gmail | Celebrates lead conversions with team notifications and triggers client onboarding workflow | Low |
| 48 | Duplicate Lead Merger | Cron (Daily) | Airtable, Slack | Identifies duplicate lead entries across sources and merges records preserving all interaction history | Medium |
| 49 | Lead Engagement Scorer | Cron (Daily) | Airtable | Updates lead engagement scores based on email opens, website visits, and response rates | Medium |
| 50 | New Construction Lead Router | Webhook | Airtable, Gmail, Calendly | Routes leads interested in new construction to builder-specialist agents with project details | Medium |
| 51 | Expired Lead Reactivation Campaign | Cron (Monthly) | Airtable, Mailchimp | Identifies leads who previously went cold and launches targeted reactivation campaigns | Medium |

### 3. Client Communication (20+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 52 | Buyer Welcome Package | Webhook | Airtable, Gmail, Google Drive | Sends comprehensive buyer welcome package with market guide, process overview, and agent contact card | Low |
| 53 | Seller Welcome Package | Webhook | Airtable, Gmail, Google Drive | Sends seller welcome package with listing timeline, staging tips, and preparation checklist | Low |
| 54 | Weekly Market Update Newsletter | Cron (Weekly) | Zillow API, Mailchimp, Google Sheets | Compiles weekly market stats by neighborhood and sends personalized newsletter to client database | Medium |
| 55 | Showing Confirmation Sender | Webhook | Airtable, Twilio, Gmail | Sends showing confirmation with property details, directions, and agent meeting point information | Low |
| 56 | Post-Showing Follow-Up | Webhook | Airtable, Gmail | Sends personalized follow-up email after each showing with property highlights and next steps | Low |
| 57 | Transaction Milestone Updates | Webhook | Airtable, Gmail, Twilio | Sends clients real-time updates at each transaction milestone (offer, inspection, appraisal, closing) | Medium |
| 58 | Anniversary & Birthday Greetings | Cron (Daily) | Airtable, Gmail | Sends personalized greetings on client birthdays and home purchase anniversaries | Low |
| 59 | Neighborhood Alert System | Cron (Daily) | Zillow API, Airtable, Gmail | Sends alerts when new listings or sales occur in client's neighborhood of interest | Medium |
| 60 | Mortgage Rate Change Alert | Cron (Daily) | Webhook (Rate API), Airtable, Gmail | Monitors mortgage rate changes and notifies active buyer clients of significant rate movements | Medium |
| 61 | Client Review Request | Webhook | Airtable, Gmail | Sends review request to clients 30 days after closing with links to Google, Zillow, and Yelp | Low |
| 62 | Home Maintenance Reminder Series | Cron (Quarterly) | Airtable, Gmail | Sends seasonal home maintenance checklists to past buyer clients as ongoing value-add | Low |
| 63 | Closing Day Countdown | Webhook | Airtable, Twilio, Gmail | Sends daily countdown messages to buyers during the final week before closing with task reminders | Medium |
| 64 | Property Tax Assessment Alert | Cron (Annually) | Airtable, Gmail | Alerts past clients when property tax assessments are released with appeal deadline information | Low |
| 65 | Agent Availability Auto-Responder | Webhook | Gmail, Twilio, Airtable | Auto-responds to client inquiries during off-hours with estimated response time and emergency contact | Low |
| 66 | Multi-Offer Situation Update | Webhook | Airtable, Gmail, Twilio | Sends real-time updates to buyer clients during competitive multi-offer situations | Medium |
| 67 | Home Value Update Mailer | Cron (Quarterly) | Zillow API, Airtable, Gmail | Sends quarterly home value updates to past clients to maintain relationship and generate referrals | Medium |
| 68 | Relocation Resource Guide | Webhook | Airtable, Gmail, Google Drive | Sends curated relocation guides with school info, neighborhood profiles, and local services | Low |
| 69 | Client Referral Thank-You | Webhook | Airtable, Gmail | Sends immediate thank-you with small gift card when clients provide referrals | Low |
| 70 | Closing Gift Coordinator | Webhook | Airtable, Gmail, Slack | Triggers closing gift ordering and delivery coordination based on closing date and client preferences | Medium |
| 71 | Post-Closing Document Package | Webhook | Airtable, Gmail, Google Drive | Compiles and sends organized digital copy of all closing documents to client after settlement | Medium |

### 4. Document Management (20+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 72 | Purchase Agreement Generator | Webhook | Airtable, Google Docs, DocuSign | Auto-populates purchase agreement template with deal details and sends for electronic signature | High |
| 73 | Listing Agreement E-Sign | Webhook | Airtable, DocuSign, Gmail | Generates listing agreement from seller data and sends via DocuSign with tracking | High |
| 74 | DocuSign Completion Tracker | Webhook | DocuSign, Airtable, Slack | Monitors DocuSign envelope status and alerts agents when documents are viewed, signed, or stalled | Medium |
| 75 | Disclosure Package Assembler | Webhook | Airtable, Google Drive, Gmail | Compiles required seller disclosures into a single package and distributes to interested parties | Medium |
| 76 | Counteroffer Document Handler | Webhook | DocuSign, Airtable, Gmail | Processes counteroffers by generating updated documents, tracking versions, and routing for signatures | High |
| 77 | Inspection Report Router | Webhook | Gmail, Google Drive, Airtable | Receives inspection reports via email, stores in organized folders, and notifies relevant parties | Medium |
| 78 | Addendum Generator | Webhook | Airtable, Google Docs, DocuSign | Creates contract addendums from form input and routes through signature workflow | Medium |
| 79 | Title Document Tracker | Webhook | Airtable, Gmail, Slack | Tracks title search documents, commitment letters, and exception clearance through closing | Medium |
| 80 | HOA Document Request Automation | Webhook | Airtable, Gmail | Automates HOA document requests including CC&Rs, financials, and meeting minutes for buyers | Medium |
| 81 | Earnest Money Receipt Tracker | Webhook | Airtable, Gmail, Google Sheets | Tracks earnest money deposits from receipt through disbursement with full audit trail | Medium |
| 82 | Document Expiration Alert | Cron (Daily) | Airtable, Gmail, Slack | Monitors document expiration dates (pre-approval letters, inspections, rate locks) and sends alerts | Low |
| 83 | Lease Agreement Generator | Webhook | Airtable, Google Docs, DocuSign | Auto-populates lease agreement templates for rental properties and sends for tenant signatures | High |
| 84 | Transaction File Completeness Checker | Cron (Daily) | Airtable, Slack, Gmail | Audits transaction files for missing required documents and notifies agents of gaps | Medium |
| 85 | Property Condition Report Builder | Webhook | Google Forms, Airtable, Google Docs | Compiles property condition reports from inspection data into formatted client-ready documents | Medium |
| 86 | Commission Agreement Processor | Webhook | Airtable, DocuSign, Google Sheets | Generates and routes commission agreements including splits, bonuses, and referral fees | High |
| 87 | Appraisal Order Tracker | Webhook | Airtable, Gmail, Slack | Tracks appraisal orders from request through delivery with milestone notifications | Medium |
| 88 | Power of Attorney Document Handler | Webhook | Airtable, DocuSign, Gmail | Manages POA documentation for remote closings with proper notarization tracking | High |
| 89 | Document Archive & Retention | Webhook | Google Drive, Airtable | Archives completed transaction documents per retention policy with organized folder structure | Medium |
| 90 | Buyer Agency Agreement Manager | Webhook | Airtable, DocuSign, Gmail | Creates, sends, and tracks buyer agency agreements with automatic renewal reminders | Medium |
| 91 | Comparative Document Version Tracker | Webhook | Google Drive, Airtable, Slack | Tracks document versions throughout negotiations and flags conflicting terms between versions | High |

### 5. Property Analytics (15+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 92 | Neighborhood Market Report | Cron (Monthly) | Zillow API, Google Sheets, Gmail | Generates monthly market reports by neighborhood with price trends, inventory, and days on market | High |
| 93 | Investment Property ROI Calculator | Webhook | Zillow API, Google Sheets, Gmail | Calculates projected ROI, cap rate, and cash-on-cash return for investment property opportunities | High |
| 94 | Price Per Square Foot Analyzer | Webhook | Zillow API, Airtable, Google Sheets | Analyzes price-per-square-foot trends by neighborhood and property type for pricing strategy | Medium |
| 95 | Market Absorption Rate Calculator | Cron (Monthly) | Webhook (MLS API), Google Sheets | Calculates market absorption rates to determine buyer vs. seller market conditions by area | Medium |
| 96 | Rental Yield Estimator | Webhook | Zillow API, Airtable, Google Sheets | Estimates rental yield for properties based on purchase price, market rents, and operating expenses | Medium |
| 97 | School District Impact Analyzer | Webhook | Webhook (School API), Google Sheets | Analyzes correlation between school ratings and property values in specified areas | High |
| 98 | Foreclosure & Distressed Property Monitor | Cron (Weekly) | Webhook (Public Records), Airtable, Gmail | Monitors public records for new foreclosure filings and alerts investor clients | High |
| 99 | Property Tax Rate Comparator | Webhook | Webhook (Tax API), Google Sheets | Compares property tax rates across jurisdictions for client relocation decisions | Medium |
| 100 | Seasonal Market Trend Analyzer | Cron (Quarterly) | Zillow API, Google Sheets, Gmail | Analyzes seasonal trends in local real estate market and generates strategy recommendations | High |
| 101 | Competitive Agent Activity Tracker | Cron (Weekly) | Webhook (MLS API), Google Sheets, Slack | Tracks listing and sales activity of competing agents in farming areas for market intelligence | Medium |
| 102 | Flip Profit Estimator | Webhook | Zillow API, Google Sheets | Estimates potential profit for fix-and-flip properties factoring in renovation costs and ARV | High |
| 103 | Rent vs. Buy Calculator | Webhook | Zillow API, Webhook (Rate API), Gmail | Generates rent-vs-buy analysis for prospective buyers based on local market conditions | Medium |
| 104 | Multi-Family Property Analyzer | Webhook | Airtable, Google Sheets | Analyzes multi-family investment opportunities with unit-by-unit revenue projections | High |
| 105 | New Development Impact Tracker | Cron (Monthly) | Webhook (Permit API), Airtable, Gmail | Monitors building permits and new developments that may impact property values in target areas | High |
| 106 | Historical Price Trend Visualizer | Webhook | Zillow API, Google Sheets | Generates historical price trend charts for specific properties or neighborhoods over 5-10 years | Medium |

### 6. Marketing (20+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 107 | Just Listed Social Media Campaign | Webhook | Airtable, Mailchimp, Gmail | Launches multi-channel just-listed marketing campaign with templated social posts and emails | Medium |
| 108 | Open House Marketing Blitz | Webhook | Airtable, Mailchimp, Gmail, Twilio | Executes pre-open-house marketing campaign across email, SMS, and social media channels | Medium |
| 109 | Farming Area Postcard Campaign | Cron (Monthly) | Airtable, Mailchimp | Creates and schedules monthly farming area marketing mailings with market stats and listings | Medium |
| 110 | Listing Video Marketing | Webhook | Airtable, Gmail | Coordinates listing video production workflow from scheduling through distribution | Medium |
| 111 | Client Testimonial Collector | Webhook | Gmail, Google Forms, Airtable | Requests testimonials from past clients and formats them for website and marketing use | Low |
| 112 | Holiday Marketing Campaign | Cron (Monthly) | Airtable, Mailchimp, Gmail | Schedules and sends holiday-themed marketing emails and greetings to entire database | Low |
| 113 | Market Stats Infographic Generator | Cron (Monthly) | Google Sheets, Gmail | Creates shareable market statistics infographics from monthly data for social media posting | High |
| 114 | Buyer Seminar Promotion | Webhook | Calendly, Mailchimp, Gmail, Twilio | Promotes first-time buyer seminars through multi-channel campaign with registration tracking | Medium |
| 115 | Sphere of Influence Drip Campaign | Webhook | Airtable, Mailchimp | Manages long-term drip campaigns for sphere of influence contacts with varied content types | Medium |
| 116 | Agent Branding Consistency Checker | Cron (Monthly) | Airtable, Slack | Audits marketing materials for brand consistency (logos, colors, contact info) across platforms | Medium |
| 117 | Listing Flyer Auto-Generator | Webhook | Airtable, Google Slides, Gmail | Auto-generates property flyers from listing data using branded templates | Medium |
| 118 | Community Event Sponsor Tracker | Webhook | Airtable, Gmail | Manages community event sponsorship activities as marketing and networking opportunities | Low |
| 119 | Real Estate Blog Post Promoter | Webhook | Gmail, Mailchimp, Airtable | Distributes new blog posts to email list and tracks engagement metrics | Low |
| 120 | Expired Listing Direct Mail | Cron (Weekly) | Webhook (MLS API), Airtable, Gmail | Targets owners of expired listings with direct mail campaigns offering marketing plan analysis | Medium |
| 121 | Virtual Staging Request Manager | Webhook | Airtable, Gmail, Slack | Coordinates virtual staging requests with vendors and tracks delivery and approval | Medium |
| 122 | Annual Market Review Mailer | Cron (Annually) | Zillow API, Google Sheets, Mailchimp | Compiles annual market review for farming areas and distributes to entire contact database | High |
| 123 | New Agent Announcement Campaign | Webhook | Airtable, Mailchimp, Gmail | Launches introduction campaign when new agents join the team or brokerage | Low |
| 124 | Luxury Property Marketing Suite | Webhook | Airtable, Mailchimp, Gmail | Triggers premium marketing package for luxury listings including targeted digital campaigns | High |
| 125 | Neighborhood Guide Creator | Webhook | Airtable, Google Docs, Gmail | Generates neighborhood guide content from local data for website and client distribution | Medium |
| 126 | Social Proof Aggregator | Cron (Weekly) | Webhook (Google Reviews), Airtable | Aggregates reviews from multiple platforms and compiles social proof for marketing materials | Medium |

### 7. Transaction Management (15+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 127 | New Transaction Setup | Webhook | Airtable, Google Drive, Slack | Creates complete transaction file structure with all tracking records and folder organization | Medium |
| 128 | Offer Submission Tracker | Webhook | Airtable, Gmail, Slack | Logs submitted offers, tracks response deadlines, and notifies agents of status changes | Medium |
| 129 | Inspection Contingency Timer | Webhook | Airtable, Slack, Gmail | Monitors inspection contingency deadlines and sends countdown alerts to prevent missed dates | Medium |
| 130 | Closing Checklist Automation | Webhook | Airtable, Gmail, Slack | Generates and tracks closing checklists with automatic task assignments and deadline monitoring | High |
| 131 | Commission Calculator & Tracker | Webhook | Airtable, Google Sheets | Calculates commission amounts including splits, referral fees, and brokerage fees upon closing | Medium |
| 132 | Title Company Coordination | Webhook | Airtable, Gmail | Automates communication with title company for document requests, scheduling, and status updates | Medium |
| 133 | Mortgage Process Tracker | Webhook | Airtable, Gmail, Slack | Tracks mortgage application milestones (application, underwriting, conditional approval, clear to close) | Medium |
| 134 | Appraisal Gap Negotiation Alert | Webhook | Airtable, Gmail, Slack | Alerts agents immediately when appraisal comes in below contract price to initiate negotiation | Medium |
| 135 | Utility Transfer Reminder | Webhook | Airtable, Gmail | Sends buyers utility transfer instructions and checklists as closing date approaches | Low |
| 136 | Transaction Timeline Visualizer | Webhook | Airtable, Google Sheets | Generates visual timeline of transaction milestones for client communication and tracking | Medium |
| 137 | Earnest Money Deadline Monitor | Cron (Daily) | Airtable, Slack, Gmail | Monitors earnest money deposit deadlines and escalates alerts if deposit is not confirmed | Medium |
| 138 | Post-Closing Task Manager | Webhook | Airtable, Gmail | Triggers post-closing tasks including key handoff, MLS updates, sign removal, and file archiving | Medium |
| 139 | Multiple Offer Management Dashboard | Webhook | Airtable, Google Sheets, Slack | Manages multiple offers on a listing with comparison matrix and notification to seller | High |
| 140 | Contract Amendment Tracker | Webhook | Airtable, DocuSign, Gmail | Tracks all contract amendments with version history and ensures all parties have current copies | Medium |
| 141 | Closing Cost Estimator | Webhook | Airtable, Google Sheets, Gmail | Generates preliminary closing cost estimates for buyers and sellers based on transaction details | Medium |

### 8. Tenant & Property Management (15+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 142 | Rent Collection Automation | Cron (Monthly) | Stripe, Airtable, Gmail, Twilio | Processes monthly rent payments, sends receipts, and follows up on late payments automatically | High |
| 143 | Maintenance Request Handler | Webhook | Google Forms, Airtable, Slack, Gmail | Processes tenant maintenance requests, assigns to vendors, and tracks through completion | Medium |
| 144 | Lease Renewal Reminder | Cron (Monthly) | Airtable, Gmail | Sends lease renewal reminders 90, 60, and 30 days before expiration with renewal terms | Low |
| 145 | Tenant Screening Workflow | Webhook | Airtable, Gmail, Webhook (Screening API) | Initiates tenant background and credit checks and routes results to property manager | High |
| 146 | Move-In Checklist Coordinator | Webhook | Airtable, Gmail, Google Drive | Sends move-in checklist, condition report forms, and welcome information to new tenants | Medium |
| 147 | Move-Out Inspection Scheduler | Webhook | Airtable, Calendly, Gmail | Schedules move-out inspections and sends security deposit timeline information to departing tenants | Medium |
| 148 | Vacancy Listing Autopublisher | Webhook | Airtable, Gmail, Mailchimp | Automatically lists vacant units across rental platforms when a unit becomes available | Medium |
| 149 | Property Expense Tracker | Webhook | Airtable, Google Sheets | Logs property expenses by category and generates monthly owner expense reports | Medium |
| 150 | Late Rent Escalation Sequence | Cron (Daily) | Airtable, Twilio, Gmail | Manages escalating late rent notices from friendly reminder to formal notice on a timed sequence | Medium |
| 151 | Vendor Invoice Processor | Webhook | Gmail, Airtable, Google Sheets | Processes vendor invoices for maintenance work, matches to work orders, and queues for payment | Medium |
| 152 | Property Inspection Scheduler | Cron (Quarterly) | Airtable, Calendly, Gmail | Schedules quarterly property inspections with tenant notification and inspector assignment | Medium |
| 153 | Tenant Communication Broadcaster | Webhook | Airtable, Gmail, Twilio | Sends building-wide announcements (maintenance schedules, policy updates, emergencies) to all tenants | Medium |
| 154 | Security Deposit Return Calculator | Webhook | Airtable, Google Sheets, Gmail | Calculates security deposit returns with itemized deductions and sends within required timeframe | Medium |
| 155 | Rental Property Performance Report | Cron (Monthly) | Airtable, Google Sheets, Gmail | Generates monthly performance reports for property owners showing income, expenses, and occupancy | Medium |
| 156 | Emergency Maintenance Dispatcher | Webhook | Airtable, Twilio, Slack | Routes emergency maintenance requests to on-call vendors with immediate notification to management | High |

---

## Getting Started

### Prerequisites

- A running [n8n instance](https://n8n.io) (self-hosted or cloud)
- API credentials for the integrations you plan to use
- Basic understanding of n8n workflow concepts

### Import a Workflow

1. Download the desired `.json` workflow file from this repository.
2. Open your n8n instance.
3. Go to **Workflows** > **Import from File**.
4. Select the downloaded JSON file.
5. Configure the credentials for each node (API keys, OAuth tokens, etc.).
6. Activate the workflow.

### Configuration Tips

- **Zillow API**: Register for a Zillow API key through the Zillow Bridge API. Rate limits apply -- implement delays for batch operations.
- **MLS APIs**: Access varies by MLS board. Contact your local MLS for API access and RETS/Web API credentials.
- **DocuSign**: Use the DocuSign developer sandbox for testing. Production requires a DocuSign account with API access enabled.
- **Airtable**: Pre-build your base structure before importing workflows. Templates for common base structures are included in the `/templates` folder.
- **Stripe**: For rent collection workflows, set up Stripe Connect if processing payments on behalf of property owners.

---

## Disclaimer

These workflows are provided as templates and starting points. They must be reviewed, tested, and customized to meet your specific business requirements, local real estate regulations, and fair housing compliance obligations. Always consult with a licensed real estate attorney regarding contracts and legal documents.

---

<p align="center">
  <sub>Part of the <a href="../README.md">n8n Workflows Mega Collection</a></sub><br>
  <sub>Built with n8n — the workflow automation platform for technical teams</sub>
</p>
