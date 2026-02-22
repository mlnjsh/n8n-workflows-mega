# Healthcare & Wellness Automation Workflows

> **200+ ready-to-import n8n workflows** for healthcare providers, wellness platforms, clinics, telehealth services, and medical practices. Automate appointment scheduling, patient communication, EHR integration, billing, compliance, and more.

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange)](https://n8n.io)
[![Workflows](https://img.shields.io/badge/Workflows-200%2B-blue)](.)
[![License](https://img.shields.io/badge/License-MIT-green)](../LICENSE)

---

## Overview

This collection provides production-ready n8n workflows designed specifically for the healthcare and wellness industry. Each workflow addresses a real operational need -- from scheduling patient appointments and sending HIPAA-compliant communications to integrating with EHR systems, managing telehealth sessions, processing insurance claims, and running wellness programs.

All workflows are built with healthcare compliance in mind and can be customized to fit your organization's specific requirements.

### Key Integrations

| Integration | Use Case |
|---|---|
| **Epic FHIR** | EHR data exchange, patient records, clinical data |
| **Calendly** | Appointment scheduling, provider availability |
| **Twilio** | SMS reminders, voice calls, two-factor auth |
| **Zoom** | Telehealth video consultations |
| **Gmail** | Patient emails, referral communications |
| **Google Sheets** | Data tracking, reporting, simple databases |
| **Airtable** | Patient management, workflow tracking |
| **Slack** | Internal staff communication, alerts |
| **SendGrid** | Bulk patient emails, newsletters, campaigns |
| **OpenAI** | AI triage, symptom analysis, document summarization |
| **Stripe** | Payment processing, copay collection |

---

## Workflow Categories

### 1. Appointment Scheduling (30+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | New Patient Appointment Booking | Calendly Event Created | Calendly, Google Sheets, Gmail | Captures new patient appointment from Calendly, logs to Google Sheets, and sends confirmation email with intake forms | Medium |
| 2 | Appointment Reminder - 24 Hours | Cron (Daily) | Airtable, Twilio | Queries upcoming appointments and sends SMS reminders 24 hours before scheduled time | Low |
| 3 | Appointment Reminder - 1 Hour | Cron (Hourly) | Airtable, Twilio | Sends final SMS reminder one hour before appointment with check-in instructions | Low |
| 4 | Appointment Cancellation Handler | Webhook | Calendly, Airtable, Gmail, Twilio | Processes cancellation requests, updates records, notifies staff, and offers rescheduling link | Medium |
| 5 | Appointment Rescheduling Flow | Webhook | Calendly, Airtable, Gmail | Handles reschedule requests, finds next available slot, updates all records, and confirms with patient | Medium |
| 6 | No-Show Detection & Follow-Up | Cron (Daily) | Airtable, Twilio, Gmail | Identifies patients who missed appointments, sends follow-up message, and flags for staff review | Medium |
| 7 | Waitlist Management | Webhook | Airtable, Twilio, Calendly | When a cancellation occurs, automatically notifies next patient on waitlist and offers the open slot | High |
| 8 | Provider Schedule Sync | Cron (Every 15 min) | Google Calendar, Calendly, Airtable | Syncs provider availability across Google Calendar and Calendly, preventing double-bookings | Medium |
| 9 | Multi-Provider Appointment Router | Webhook | Calendly, Airtable, Gmail | Routes appointment requests to the appropriate provider based on specialty, availability, and patient preference | High |
| 10 | Recurring Appointment Setup | Webhook | Calendly, Airtable, Gmail | Creates a series of recurring appointments for ongoing treatment plans and sends full schedule to patient | Medium |
| 11 | New Patient Pre-Appointment Intake | Calendly Event Created | Calendly, Gmail, Google Forms | Sends intake questionnaire to new patients immediately after booking their first appointment | Low |
| 12 | Appointment Type Router | Webhook | Calendly, Airtable | Routes appointments to correct department based on visit type (general, specialist, lab, imaging) | Medium |
| 13 | Emergency Slot Opener | Webhook | Calendly, Airtable, Slack | Opens emergency appointment slots when urgent requests come in and notifies available providers | High |
| 14 | Insurance Verification Pre-Appointment | Calendly Event Created | Calendly, Airtable, Gmail | Triggers insurance verification workflow before appointment and alerts staff if issues found | High |
| 15 | Telehealth vs In-Person Router | Webhook | Calendly, Zoom, Gmail | Determines if appointment should be telehealth or in-person based on visit type and patient preference | Medium |
| 16 | Appointment Confirmation Collector | Webhook | Twilio, Airtable | Sends confirmation request via SMS and processes patient reply to confirm or request changes | Medium |
| 17 | Provider Availability Dashboard Update | Cron (Every 30 min) | Calendly, Google Sheets | Updates a real-time dashboard showing provider availability across all departments | Low |
| 18 | Appointment Prep Checklist Generator | Cron (Daily) | Airtable, Gmail | Generates and sends preparation checklists to patients based on their upcoming appointment type | Medium |
| 19 | Walk-In Queue Manager | Webhook | Airtable, Twilio, Slack | Manages walk-in patient queue, estimates wait times, and sends position updates via SMS | High |
| 20 | Follow-Up Appointment Auto-Scheduler | Webhook | Airtable, Calendly, Gmail | After a visit is completed, automatically suggests and books follow-up appointments per provider notes | High |
| 21 | Group Session Booking Manager | Webhook | Calendly, Airtable, Gmail | Manages bookings for group therapy or wellness sessions with capacity limits and waitlists | Medium |
| 22 | Appointment Analytics Report | Cron (Weekly) | Airtable, Google Sheets, Gmail | Generates weekly report on appointment metrics: bookings, cancellations, no-shows, utilization rates | Medium |
| 23 | Multi-Location Appointment Router | Webhook | Calendly, Airtable, Gmail | Routes patients to the nearest clinic location based on their address and provider availability | High |
| 24 | Interpreter Service Scheduler | Calendly Event Created | Calendly, Airtable, Gmail | Detects language preference from patient record and schedules interpreter for appointment | Medium |
| 25 | Pediatric Appointment Parent Notifier | Calendly Event Created | Calendly, Airtable, Twilio, Gmail | Sends appointment details to both parent/guardian and minor patient (if age-appropriate) | Medium |
| 26 | Appointment Buffer Time Manager | Cron (Hourly) | Calendly, Airtable | Ensures proper buffer time between appointments based on procedure type and provider preferences | Medium |
| 27 | Seasonal Appointment Campaign | Cron (Monthly) | Airtable, SendGrid, Calendly | Sends seasonal health check reminders (flu shots, annual physicals) with direct booking links | Low |
| 28 | Post-Surgery Follow-Up Scheduler | Webhook | Airtable, Calendly, Gmail | Creates a structured follow-up schedule after surgical procedures (1-week, 2-week, 6-week visits) | High |
| 29 | Provider On-Call Schedule Rotator | Cron (Weekly) | Airtable, Google Calendar, Slack | Automatically rotates on-call schedules among providers and updates all calendars and notifications | Medium |
| 30 | Appointment Slot Optimization | Cron (Daily) | Airtable, Calendly | Analyzes booking patterns and suggests optimal appointment slot distribution to minimize gaps | High |
| 31 | Patient Transport Coordination | Calendly Event Created | Calendly, Airtable, Twilio | For mobility-limited patients, coordinates transport service scheduling aligned with appointment times | High |

### 2. Patient Communication (25+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 32 | Welcome Email for New Patients | Webhook | Gmail, Airtable | Sends branded welcome email with practice info, policies, portal login, and first visit instructions | Low |
| 33 | Post-Visit Thank You & Survey | Webhook | Gmail, Google Forms, Airtable | Sends thank-you email after appointment with satisfaction survey link and care instructions | Low |
| 34 | Birthday Greeting Sender | Cron (Daily) | Airtable, SendGrid | Checks patient birthdays daily and sends personalized birthday greetings with wellness tips | Low |
| 35 | Prescription Refill Reminder | Cron (Daily) | Airtable, Twilio | Reminds patients when prescriptions are due for refill based on fill date and supply duration | Medium |
| 36 | Lab Results Available Notification | Webhook | Airtable, Twilio, Gmail | Notifies patients when their lab results are ready for review in the patient portal | Low |
| 37 | Treatment Plan Follow-Up Series | Webhook | Airtable, SendGrid | Sends a drip email series with educational content specific to the patient's treatment plan | High |
| 38 | Missed Medication Reminder | Cron (Multiple Daily) | Airtable, Twilio | Sends medication reminders at scheduled times and follows up if no confirmation received | Medium |
| 39 | Patient Portal Onboarding | Webhook | Gmail, Airtable | Guides new patients through portal registration with step-by-step email instructions | Low |
| 40 | Emergency Weather Closure Notice | Manual Trigger | Airtable, Twilio, SendGrid | Bulk notifies all patients with upcoming appointments about office closures due to weather | Medium |
| 41 | Referral Thank-You to Referring Patient | Webhook | Airtable, Gmail | Sends thank-you note to patients who referred others to the practice | Low |
| 42 | Annual Wellness Visit Reminder | Cron (Monthly) | Airtable, SendGrid, Calendly | Identifies patients due for annual wellness visits and sends reminder with booking link | Medium |
| 43 | Vaccine Schedule Reminder | Cron (Weekly) | Airtable, Twilio, Gmail | Tracks vaccination schedules and sends reminders for upcoming and overdue immunizations | Medium |
| 44 | Post-Procedure Care Instructions | Webhook | Airtable, Gmail | Sends detailed post-procedure care instructions immediately after a procedure is logged | Low |
| 45 | Patient Satisfaction Alert | Webhook | Google Forms, Slack, Airtable | Routes negative satisfaction survey responses to management for immediate follow-up | Medium |
| 46 | Health Education Newsletter | Cron (Monthly) | Airtable, SendGrid | Sends monthly health newsletter segmented by patient demographics and health conditions | Medium |
| 47 | Appointment Document Reminder | Cron (Daily) | Airtable, Twilio | Reminds patients to bring required documents (ID, insurance card, referral) before appointment | Low |
| 48 | Chronic Condition Check-In | Cron (Weekly) | Airtable, Twilio | Sends weekly check-in messages to chronic disease patients asking about symptom status | Medium |
| 49 | Payment Due Reminder | Cron (Weekly) | Airtable, Twilio, Gmail | Sends gentle payment reminders for outstanding balances with online payment link | Low |
| 50 | Multi-Language Communication Router | Webhook | Airtable, OpenAI, Twilio, Gmail | Detects patient language preference and routes communication through appropriate translated template | High |
| 51 | Care Team Introduction Email | Webhook | Airtable, Gmail | Introduces new patients to their care team with photos, bios, and direct contact information | Low |
| 52 | Insurance Change Notification | Webhook | Airtable, Gmail | Alerts patients when insurance plan changes may affect their coverage or require action | Medium |
| 53 | Secure Message Forwarding | Webhook | Airtable, Gmail, Slack | Routes patient portal secure messages to appropriate provider and tracks response time | Medium |
| 54 | Family Member Update Notifications | Webhook | Airtable, Twilio | With patient consent, sends health updates to designated family members after procedures | Medium |
| 55 | Preventive Screening Reminder | Cron (Monthly) | Airtable, SendGrid | Identifies patients due for age/gender-appropriate screenings and sends educational reminders | Medium |
| 56 | Post-Discharge Follow-Up Call | Webhook | Airtable, Twilio | Initiates automated post-discharge check-in call within 48 hours of hospital discharge | High |

### 3. EHR Integration (25+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 57 | Epic FHIR Patient Data Sync | Cron (Every 15 min) | Epic FHIR, Airtable | Syncs patient demographics from Epic FHIR to Airtable for operational workflows | High |
| 58 | New Patient Registration to EHR | Webhook | Google Forms, Epic FHIR, Airtable | Pushes new patient registration form data to Epic FHIR and creates local tracking record | High |
| 59 | Appointment Status EHR Update | Webhook | Calendly, Epic FHIR | Updates appointment status in Epic when checked in, completed, or cancelled via external tools | High |
| 60 | Lab Order to External Lab | Webhook | Epic FHIR, Webhook (Lab API), Airtable | Routes lab orders from EHR to external laboratory systems and tracks order status | High |
| 61 | Clinical Note Summary Generator | Webhook | Epic FHIR, OpenAI, Airtable | Extracts clinical notes from EHR and generates AI-powered visit summaries for patient portal | High |
| 62 | Allergy Alert Cross-System Sync | Cron (Hourly) | Epic FHIR, Airtable, Slack | Syncs allergy information across systems and alerts staff to new allergy entries | High |
| 63 | Medication List Reconciliation | Cron (Daily) | Epic FHIR, Airtable | Compares medication lists across systems and flags discrepancies for pharmacist review | High |
| 64 | Referral Order Processor | Webhook | Epic FHIR, Gmail, Airtable | Processes referral orders from EHR, sends referral packets to specialists, and tracks status | High |
| 65 | Vital Signs Abnormality Alert | Webhook | Epic FHIR, Slack, Twilio | Monitors incoming vital signs data and immediately alerts care team for abnormal values | High |
| 66 | Patient Discharge Summary Generator | Webhook | Epic FHIR, OpenAI, Gmail | Generates patient-friendly discharge summaries from clinical discharge notes using AI | High |
| 67 | Insurance Eligibility Check | Webhook | Epic FHIR, Webhook (Payer API), Airtable | Verifies patient insurance eligibility through payer APIs and updates EHR records | High |
| 68 | EHR Data Quality Monitor | Cron (Daily) | Epic FHIR, Google Sheets, Slack | Scans patient records for incomplete or inconsistent data and generates quality reports | High |
| 69 | Clinical Document Import | Webhook | Gmail, Epic FHIR, Airtable | Processes incoming clinical documents (faxes, scanned records) and routes to correct EHR chart | High |
| 70 | Problem List Update Tracker | Cron (Hourly) | Epic FHIR, Airtable, Slack | Tracks changes to patient problem lists and notifies relevant care team members | Medium |
| 71 | Immunization Record Sync | Cron (Daily) | Epic FHIR, Webhook (State Registry), Airtable | Syncs immunization records between EHR and state immunization registry | High |
| 72 | Patient Demographics Change Detector | Cron (Hourly) | Epic FHIR, Airtable, Gmail | Detects changes in patient demographics and triggers verification workflows | Medium |
| 73 | Care Plan Generator | Webhook | Epic FHIR, OpenAI, Airtable | Uses AI to draft care plans based on diagnosis codes and clinical guidelines | High |
| 74 | EHR Downtime Fallback Logger | Webhook | Google Forms, Google Sheets, Slack | Provides a fallback data entry system during EHR downtime with automatic sync on recovery | Medium |
| 75 | Patient Merge Duplicate Detector | Cron (Daily) | Epic FHIR, Airtable, Slack | Identifies potential duplicate patient records and flags for manual review and merging | High |
| 76 | Clinical Order Status Tracker | Cron (Every 30 min) | Epic FHIR, Airtable, Slack | Monitors pending clinical orders and alerts providers to overdue or stalled orders | Medium |
| 77 | Patient Consent Form Tracker | Webhook | Epic FHIR, Airtable, Gmail | Tracks consent form status across encounters and sends reminders for missing consents | Medium |
| 78 | EHR Audit Log Analyzer | Cron (Daily) | Epic FHIR, Google Sheets, Slack | Analyzes EHR access logs for unusual patterns and generates security reports | High |
| 79 | Growth Chart Data Aggregator | Webhook | Epic FHIR, Google Sheets | Extracts pediatric growth data from EHR and compiles longitudinal growth charts | Medium |
| 80 | Multi-System Patient Record Linker | Webhook | Epic FHIR, Airtable, Webhook | Links patient records across multiple healthcare systems using MPI matching algorithms | High |
| 81 | EHR Template Auto-Populator | Webhook | Epic FHIR, OpenAI | Pre-populates clinical note templates with relevant patient history and recent data | High |

### 4. Telehealth (20+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 82 | Telehealth Session Setup | Calendly Event Created | Calendly, Zoom, Gmail, Airtable | Creates Zoom meeting for telehealth appointment, sends link to patient and provider | Medium |
| 83 | Pre-Telehealth Tech Check Reminder | Cron (Daily) | Airtable, Twilio | Sends tech check instructions 2 hours before telehealth session (camera, mic, internet) | Low |
| 84 | Telehealth Waiting Room Manager | Webhook | Zoom, Slack, Airtable | Monitors Zoom waiting room and alerts provider when patient joins, tracks wait times | Medium |
| 85 | Post-Telehealth Visit Summary | Webhook | Zoom, OpenAI, Gmail, Airtable | Generates and sends visit summary after telehealth session ends, including follow-up actions | High |
| 86 | Telehealth No-Show Handler | Cron (Every 15 min) | Zoom, Airtable, Twilio | Detects when patients don't join telehealth sessions and sends join-now reminders | Medium |
| 87 | Telehealth Consent Collector | Webhook | Gmail, Google Forms, Airtable | Sends telehealth consent form before first virtual visit and tracks completion | Low |
| 88 | Screen Share Document Prep | Cron (Daily) | Airtable, Google Drive | Prepares patient documents and images for screen sharing during upcoming telehealth visits | Medium |
| 89 | Telehealth Prescription Follow-Up | Webhook | Airtable, Gmail, Twilio | Sends e-prescription details to patient after telehealth visit with pharmacy instructions | Medium |
| 90 | Virtual Group Therapy Session Manager | Webhook | Zoom, Airtable, Gmail | Sets up group therapy Zoom sessions with proper breakout rooms and sends invitations | High |
| 91 | Telehealth Recording Consent & Storage | Webhook | Zoom, Google Drive, Airtable | Manages recording consent, stores session recordings securely, and logs access | High |
| 92 | Telehealth Bandwidth Monitor | Webhook | Zoom, Slack | Monitors telehealth session quality metrics and alerts IT if connectivity issues detected | Medium |
| 93 | Virtual Urgent Care Triage | Webhook | Google Forms, OpenAI, Zoom, Twilio | AI-powered initial triage for virtual urgent care, routes to appropriate provider | High |
| 94 | Telehealth Equipment Request | Webhook | Google Forms, Airtable, Gmail | Processes patient requests for telehealth equipment (tablets, hotspots) for underserved patients | Medium |
| 95 | Cross-State Telehealth License Checker | Webhook | Airtable, Gmail | Verifies provider licensure for cross-state telehealth visits before appointment booking | Medium |
| 96 | Telehealth Visit Conversion Tracker | Cron (Weekly) | Airtable, Google Sheets | Tracks conversion rates from telehealth to in-person visits and generates reports | Low |
| 97 | Remote Patient Monitoring Check-In | Cron (Daily) | Webhook (RPM Device), Airtable, Twilio | Collects daily readings from remote monitoring devices and alerts providers to concerning trends | High |
| 98 | Telehealth Interpreter Connector | Webhook | Airtable, Zoom, Twilio | Adds language interpreter to telehealth sessions when patient language preference is detected | High |
| 99 | Pediatric Telehealth Parent Prep | Calendly Event Created | Calendly, Gmail, Airtable | Sends parents preparation guide for child's telehealth visit including environment setup tips | Low |
| 100 | Telehealth Satisfaction Survey | Webhook | Gmail, Google Forms, Airtable | Sends post-telehealth-specific survey focusing on tech quality, convenience, and care quality | Low |
| 101 | Telehealth Session Analytics | Cron (Monthly) | Zoom, Google Sheets, Gmail | Compiles monthly telehealth analytics: usage, duration, satisfaction, technical issues | Medium |
| 102 | Virtual Physical Therapy Guide | Webhook | Airtable, Gmail, Google Drive | Sends exercise videos and PT guides to patients before virtual physical therapy sessions | Medium |

### 5. Billing & Insurance (25+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 103 | Copay Collection at Check-In | Webhook | Stripe, Airtable, Gmail | Processes copay payment at check-in, sends receipt, and updates patient account | Medium |
| 104 | Insurance Claim Submission | Webhook | Airtable, Webhook (Clearinghouse), Gmail | Compiles claim data and submits to insurance clearinghouse for processing | High |
| 105 | Claim Denial Alert & Resubmission | Webhook | Webhook (Clearinghouse), Airtable, Slack | Detects claim denials, alerts billing team, and prepares resubmission with corrected codes | High |
| 106 | Patient Statement Generator | Cron (Monthly) | Airtable, Gmail, Stripe | Generates and sends monthly patient statements with balance details and payment link | Medium |
| 107 | Payment Plan Setup | Webhook | Stripe, Airtable, Gmail | Creates recurring payment plans for patients with large balances and sends confirmation | Medium |
| 108 | Superbill Auto-Generator | Webhook | Airtable, Google Sheets | Auto-generates superbills from encounter data with correct CPT and ICD-10 codes | High |
| 109 | EOB Discrepancy Detector | Webhook | Webhook (Payer), Airtable, Slack | Compares Explanation of Benefits with expected payment and flags discrepancies | High |
| 110 | Prior Authorization Request | Webhook | Airtable, Gmail, Webhook (Payer) | Submits prior authorization requests to payers and tracks approval status | High |
| 111 | Patient Financial Assistance Screener | Webhook | Google Forms, Airtable, Gmail | Screens patients for financial assistance eligibility and routes to appropriate programs | Medium |
| 112 | Overdue Balance Escalation | Cron (Weekly) | Airtable, Twilio, Gmail | Escalates overdue balances through a multi-step collection sequence (email, SMS, letter) | Medium |
| 113 | Insurance Verification Batch Processor | Cron (Daily) | Airtable, Webhook (Payer), Slack | Batch-verifies insurance eligibility for all patients with appointments in next 3 days | High |
| 114 | Charge Capture Audit | Cron (Daily) | Airtable, Google Sheets, Slack | Audits encounter records for missing charges and alerts providers to complete documentation | Medium |
| 115 | Credit Card on File Expiry Alert | Cron (Monthly) | Stripe, Airtable, Gmail | Notifies patients when their card on file is expiring and provides secure update link | Low |
| 116 | Refund Processor | Webhook | Stripe, Airtable, Gmail | Processes approved refunds, updates account, and sends confirmation to patient | Medium |
| 117 | Revenue Cycle Dashboard | Cron (Daily) | Airtable, Google Sheets | Updates revenue cycle KPIs: days in AR, collection rate, denial rate, clean claim rate | Medium |
| 118 | Sliding Scale Fee Calculator | Webhook | Google Forms, Airtable, Gmail | Calculates sliding scale fees based on income verification and family size | Medium |
| 119 | Insurance Plan Change Processor | Webhook | Airtable, Gmail, Slack | Processes mid-year insurance plan changes and updates all related records and future claims | High |
| 120 | Billing Code Suggestion Engine | Webhook | OpenAI, Airtable | Uses AI to suggest appropriate billing codes based on clinical documentation | High |
| 121 | Patient Cost Estimator | Webhook | Airtable, Webhook (Payer), Gmail | Generates pre-visit cost estimates based on insurance benefits and planned procedures | High |
| 122 | Bad Debt Write-Off Processor | Cron (Quarterly) | Airtable, Google Sheets, Slack | Identifies accounts meeting bad debt criteria and prepares write-off recommendations | Medium |
| 123 | Multi-Payer Reimbursement Tracker | Cron (Weekly) | Webhook (Clearinghouse), Google Sheets | Tracks reimbursement rates across different payers and identifies underpayment trends | High |
| 124 | Worker's Compensation Claim Router | Webhook | Airtable, Gmail, Webhook | Routes worker's comp claims to appropriate adjuster and tracks through resolution | High |
| 125 | Charity Care Application Processor | Webhook | Google Forms, Airtable, Gmail | Processes charity care applications, verifies eligibility, and notifies patients of decisions | Medium |
| 126 | Payment Posting Reconciliation | Cron (Daily) | Stripe, Airtable, Google Sheets | Reconciles daily payments posted against bank deposits and flags discrepancies | High |
| 127 | Annual Deductible Tracker | Cron (Weekly) | Webhook (Payer), Airtable, Gmail | Tracks patient deductible status and notifies them when deductible is met | Medium |

### 6. Lab & Results (15+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 128 | Lab Order Submission | Webhook | Airtable, Webhook (Lab API), Gmail | Submits lab orders electronically to external labs and sends prep instructions to patient | High |
| 129 | Lab Result Intake & Routing | Webhook | Webhook (Lab API), Airtable, Slack | Receives incoming lab results, logs them, and routes to ordering provider for review | High |
| 130 | Critical Lab Value Alert | Webhook | Webhook (Lab API), Twilio, Slack | Immediately alerts provider and on-call team when critical/panic lab values are received | High |
| 131 | Patient Lab Results Notification | Webhook | Airtable, Gmail, Twilio | Notifies patient that results are available once provider has reviewed and released them | Medium |
| 132 | Lab Results Trend Analyzer | Webhook | Airtable, Google Sheets, OpenAI | Analyzes longitudinal lab results to identify trends and generates summary for provider | High |
| 133 | Lab Order Tracking Dashboard | Cron (Hourly) | Airtable, Google Sheets | Updates real-time dashboard showing all pending lab orders and their current status | Medium |
| 134 | Specimen Collection Reminder | Cron (Daily) | Airtable, Twilio | Reminds patients about upcoming fasting lab requirements and specimen collection instructions | Low |
| 135 | Abnormal Result Follow-Up Tracker | Webhook | Airtable, Slack, Gmail | Tracks follow-up actions for abnormal results and escalates if no action taken within timeframe | High |
| 136 | Lab Results to Patient Summary | Webhook | Airtable, OpenAI, Gmail | Translates lab results into patient-friendly language with normal range explanations | High |
| 137 | Duplicate Lab Order Detector | Webhook | Airtable, Slack | Detects duplicate lab orders placed within configurable timeframe and alerts ordering provider | Medium |
| 138 | Lab Quality Control Reporter | Cron (Weekly) | Airtable, Google Sheets, Gmail | Generates weekly quality control reports on lab turnaround times and error rates | Medium |
| 139 | Pre-Op Lab Order Bundle | Webhook | Airtable, Webhook (Lab API), Gmail | Creates and submits pre-operative lab order bundles based on procedure type | High |
| 140 | Genetic Test Results Handler | Webhook | Webhook (Lab API), Airtable, Gmail | Processes genetic test results with special handling for sensitive findings and counselor referral | High |
| 141 | Lab Result PDF Archiver | Webhook | Webhook (Lab API), Google Drive, Airtable | Archives incoming lab result PDFs to organized Google Drive folders by patient and date | Medium |
| 142 | Point-of-Care Test Logger | Webhook | Google Forms, Airtable | Logs point-of-care test results (rapid strep, glucose, pregnancy) from bedside testing | Low |
| 143 | Lab Vendor Performance Tracker | Cron (Monthly) | Airtable, Google Sheets, Gmail | Tracks and compares lab vendor performance metrics: turnaround time, accuracy, cost | Medium |

### 7. Staff Management (20+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 144 | Staff Schedule Publisher | Cron (Weekly) | Airtable, Gmail, Google Calendar | Publishes weekly staff schedules to individual calendars and sends summary email | Medium |
| 145 | Shift Swap Request Handler | Webhook | Slack, Airtable, Gmail | Processes shift swap requests between staff members with manager approval workflow | Medium |
| 146 | Time-Off Request Processor | Webhook | Google Forms, Airtable, Slack, Gmail | Routes PTO requests through approval chain and updates schedule upon approval | Medium |
| 147 | New Employee Onboarding | Webhook | Airtable, Gmail, Google Drive, Slack | Creates onboarding checklist, sends welcome materials, and sets up accounts for new hires | High |
| 148 | Credential Expiry Tracker | Cron (Weekly) | Airtable, Gmail, Slack | Monitors staff licenses, certifications, and credentials; alerts before expiration dates | Medium |
| 149 | Staff Training Assignment | Webhook | Airtable, Gmail | Assigns required training modules to staff based on role and compliance requirements | Medium |
| 150 | Training Completion Tracker | Webhook | Airtable, Google Sheets, Slack | Tracks training completion status and escalates overdue training to managers | Medium |
| 151 | Overtime Alert Monitor | Cron (Daily) | Airtable, Slack | Monitors staff hours and alerts management when employees approach overtime thresholds | Medium |
| 152 | Staff Meeting Agenda Builder | Cron (Weekly) | Airtable, Google Docs, Gmail | Compiles agenda items from staff submissions and distributes meeting agenda automatically | Low |
| 153 | Performance Review Scheduler | Cron (Monthly) | Airtable, Calendly, Gmail | Schedules annual and mid-year performance reviews based on hire dates | Medium |
| 154 | Employee Satisfaction Pulse Survey | Cron (Monthly) | Google Forms, Airtable, Slack | Distributes anonymous pulse surveys and aggregates results for leadership review | Low |
| 155 | Incident Report Filing System | Webhook | Google Forms, Airtable, Slack, Gmail | Processes workplace incident reports, routes to appropriate department, and tracks resolution | Medium |
| 156 | Staff Communication Broadcaster | Webhook | Slack, Gmail, Twilio | Broadcasts urgent staff communications across all channels (email, Slack, SMS) simultaneously | Medium |
| 157 | Continuing Education Credit Tracker | Webhook | Airtable, Gmail | Tracks CE credits for all clinical staff and sends reminders for upcoming requirements | Medium |
| 158 | Staffing Ratio Calculator | Cron (Every 4 hours) | Airtable, Slack | Calculates patient-to-staff ratios per department and alerts if below required minimums | High |
| 159 | Employee Directory Updater | Webhook | Airtable, Google Sheets | Maintains an up-to-date staff directory with contact info, roles, and department assignments | Low |
| 160 | Peer Recognition System | Webhook | Slack, Airtable, Gmail | Processes peer recognition submissions and shares kudos across the organization weekly | Low |
| 161 | Staff Flu Vaccination Tracker | Cron (Annually) | Airtable, Gmail, Google Forms | Tracks annual flu vaccination compliance among staff and sends reminders to unvaccinated | Medium |
| 162 | Exit Interview Scheduler | Webhook | Airtable, Calendly, Gmail | Schedules exit interviews for departing employees and compiles feedback reports | Low |
| 163 | Emergency Staff Callout System | Manual Trigger | Airtable, Twilio, Slack | Mass-contacts off-duty staff during emergencies to request additional coverage | High |

### 8. Compliance & HIPAA (20+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 164 | HIPAA Training Assignment & Tracking | Cron (Annually) | Airtable, Gmail, Google Forms | Assigns annual HIPAA training to all staff and tracks completion with escalation | Medium |
| 165 | Privacy Incident Report Handler | Webhook | Google Forms, Airtable, Slack, Gmail | Processes potential HIPAA breach reports, routes to privacy officer, and tracks investigation | High |
| 166 | Business Associate Agreement Tracker | Cron (Monthly) | Airtable, Gmail | Monitors BAA expiration dates and sends renewal reminders to compliance team | Medium |
| 167 | Access Audit Log Reviewer | Cron (Daily) | Google Sheets, Airtable, Slack | Reviews system access logs for unauthorized access attempts and flags suspicious activity | High |
| 168 | Patient Authorization Form Manager | Webhook | Google Forms, Airtable, Gmail | Processes patient authorization forms for information release and tracks validity periods | Medium |
| 169 | Compliance Policy Update Distributor | Webhook | Google Drive, Gmail, Airtable | Distributes updated compliance policies to staff and tracks acknowledgment signatures | Medium |
| 170 | PHI Disposal Tracker | Webhook | Google Forms, Airtable | Logs secure disposal of physical and electronic PHI with verification and audit trail | Medium |
| 171 | Risk Assessment Scheduler | Cron (Quarterly) | Airtable, Gmail, Slack | Schedules quarterly security risk assessments and distributes assessment forms to department heads | Medium |
| 172 | Compliance Training Due Date Alert | Cron (Weekly) | Airtable, Gmail, Slack | Sends tiered alerts for upcoming and overdue compliance training requirements | Low |
| 173 | Patient Complaint HIPAA Router | Webhook | Google Forms, Airtable, Slack | Routes HIPAA-related patient complaints to privacy officer with proper documentation | Medium |
| 174 | Minimum Necessary Access Reviewer | Cron (Quarterly) | Airtable, Google Sheets, Slack | Reviews user access levels against role requirements and flags excessive access privileges | High |
| 175 | Breach Notification Timeline Manager | Webhook | Airtable, Gmail, Slack | Manages breach notification timelines ensuring compliance with 60-day notification requirement | High |
| 176 | Compliance Dashboard Updater | Cron (Daily) | Airtable, Google Sheets | Updates compliance dashboard with training status, incident counts, and audit findings | Medium |
| 177 | Document Retention Policy Enforcer | Cron (Monthly) | Airtable, Google Drive, Slack | Identifies records past retention period and initiates secure destruction workflow | High |
| 178 | Third-Party Vendor Security Reviewer | Webhook | Google Forms, Airtable, Gmail | Processes vendor security questionnaires and evaluates compliance with security requirements | High |
| 179 | HIPAA Amendment Request Handler | Webhook | Google Forms, Airtable, Gmail | Processes patient requests to amend their health records per HIPAA right of amendment | Medium |
| 180 | Accounting of Disclosures Logger | Webhook | Airtable, Google Sheets | Logs all PHI disclosures to maintain accounting of disclosures as required by HIPAA | Medium |
| 181 | Compliance Incident Trend Reporter | Cron (Monthly) | Airtable, Google Sheets, Gmail | Analyzes compliance incidents for trends and generates monthly report for leadership | Medium |
| 182 | Sanctions Screening Automation | Cron (Monthly) | Airtable, Webhook (OIG/SAM), Slack | Screens staff and vendors against OIG exclusion list and SAM database monthly | High |
| 183 | Patient Rights Request Fulfillment | Webhook | Google Forms, Airtable, Gmail | Processes patient rights requests (access, amendment, restriction) within required timelines | Medium |

### 9. Wellness Programs (20+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 184 | Wellness Program Enrollment | Webhook | Google Forms, Airtable, Gmail | Enrolls patients in wellness programs and sends welcome kit with program details | Low |
| 185 | Daily Wellness Challenge Sender | Cron (Daily) | Airtable, Twilio, Gmail | Sends daily wellness challenges to enrolled participants (hydration, steps, mindfulness) | Low |
| 186 | Weekly Wellness Progress Report | Cron (Weekly) | Airtable, Gmail, Google Sheets | Compiles and sends weekly progress reports to wellness program participants | Medium |
| 187 | Fitness Goal Tracker | Webhook | Airtable, Google Sheets, Gmail | Tracks patient fitness goals and milestones, sending congratulations at achievement points | Medium |
| 188 | Nutrition Plan Distributor | Webhook | Airtable, Gmail, Google Drive | Sends personalized nutrition plans and meal prep guides based on health conditions | Medium |
| 189 | Mental Health Check-In Bot | Cron (Weekly) | Airtable, Twilio | Sends weekly mental health check-in via SMS with PHQ-2 screening questions | Medium |
| 190 | Smoking Cessation Program Tracker | Webhook | Airtable, Twilio, Gmail | Guides patients through structured smoking cessation program with milestone tracking | High |
| 191 | Weight Management Dashboard | Cron (Weekly) | Airtable, Google Sheets | Updates patient weight management dashboard with weekly weigh-in data and trend analysis | Medium |
| 192 | Group Fitness Class Scheduler | Webhook | Calendly, Airtable, Gmail | Manages group fitness class bookings with capacity management and waitlist functionality | Medium |
| 193 | Wellness Incentive Points Tracker | Webhook | Airtable, Gmail | Tracks wellness incentive points for program activities and notifies patients of rewards | Medium |
| 194 | Sleep Health Assessment Series | Webhook | Google Forms, Airtable, Gmail | Delivers multi-week sleep health assessment and sends personalized improvement recommendations | Medium |
| 195 | Corporate Wellness Program Manager | Cron (Weekly) | Airtable, SendGrid, Google Sheets | Manages employer-sponsored wellness programs with aggregate reporting and individual tracking | High |
| 196 | Stress Management Course Drip | Webhook | Airtable, SendGrid | Delivers 8-week stress management course via email drip with exercises and resources | Medium |
| 197 | Wellness Event Registration | Webhook | Google Forms, Airtable, Gmail, Calendly | Manages registration for wellness events (health fairs, seminars, workshops) with reminders | Medium |
| 198 | Health Risk Assessment Processor | Webhook | Google Forms, OpenAI, Airtable, Gmail | Processes health risk assessments, generates AI-powered personalized health recommendations | High |
| 199 | Chronic Disease Prevention Program | Webhook | Airtable, SendGrid, Google Sheets | Enrolls at-risk patients in prevention programs with education series and screening reminders | High |
| 200 | Wellness Newsletter Segmenter | Cron (Monthly) | Airtable, SendGrid | Segments wellness newsletter content by patient interests, conditions, and program enrollment | Medium |
| 201 | Hydration Challenge Tracker | Webhook | Airtable, Twilio | Runs team hydration challenges with daily logging via SMS and leaderboard updates | Low |
| 202 | Mindfulness Meditation Series | Webhook | Airtable, SendGrid, Google Drive | Delivers guided meditation audio links over a 30-day program with progress tracking | Medium |
| 203 | Annual Wellness Fair Coordinator | Cron (Annually) | Airtable, Gmail, Calendly, Google Sheets | Coordinates annual wellness fair logistics: vendor management, scheduling, staff assignments | High |
| 204 | Patient Wellness Score Calculator | Cron (Monthly) | Airtable, Google Sheets, Gmail | Calculates composite wellness scores from multiple inputs and tracks improvement over time | High |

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

- **Airtable**: Create base tables matching the expected schema before importing workflows. Each workflow's JSON file includes comments describing the expected table structure.
- **Epic FHIR**: Requires SMART on FHIR app registration. Contact your EHR administrator for sandbox and production credentials.
- **Twilio**: Configure a dedicated phone number for patient communications. Set up separate numbers for appointments vs. billing.
- **Stripe**: Use test mode keys during development. Switch to live keys only after thorough testing.
- **HIPAA Compliance**: Ensure your n8n instance is deployed in a HIPAA-compliant environment with proper BAAs in place for all third-party services.

---

## Disclaimer

These workflows are provided as templates and starting points. They must be reviewed, tested, and customized to meet your organization's specific compliance, regulatory, and operational requirements. Always consult with healthcare compliance professionals before deploying workflows that handle Protected Health Information (PHI).

---

<p align="center">
  <sub>Part of the <a href="../README.md">n8n Workflows Mega Collection</a></sub><br>
  <sub>Built with n8n — the workflow automation platform for technical teams</sub>
</p>
