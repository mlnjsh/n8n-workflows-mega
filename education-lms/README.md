# Education & LMS Automation Workflows

> A comprehensive collection of **200+ n8n workflow automations** for education platforms, learning management systems, online course delivery, student engagement, and academic administration.

## Overview

These workflows automate every aspect of education technology — from student enrollment and course management to grading, communication, analytics, certification, and administration. Each workflow is designed for real-world education and LMS use cases, integrating with platforms like Canvas, Moodle, Google Classroom, Teachable, Thinkific, Kajabi, and more.

## Integrations

| Platform | Use Case |
|----------|----------|
| Canvas | LMS course management, grading, assignments |
| Moodle | Open-source LMS integration, quizzes, forums |
| Google Classroom | K-12 and higher ed course management |
| Teachable | Online course creation and sales |
| Thinkific | Course hosting and student management |
| Kajabi | All-in-one course and marketing platform |
| Slack | Team and student communication |
| Discord | Community and study group management |
| Gmail | Email notifications and communication |
| Zoom | Virtual classroom and office hours |
| Google Sheets | Data tracking, reporting, rosters |
| Notion | Knowledge base, curriculum planning |
| Stripe | Payment processing for courses |
| OpenAI | AI-powered content, grading assistance, tutoring |

---

## Workflows

### Student Management

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | New Student Registration Sync | Webhook | Teachable, Google Sheets, Gmail | When a new student registers on Teachable, add their info to a Google Sheet roster and send a welcome email via Gmail | Medium |
| 2 | Student Profile Update Propagation | Webhook | Canvas, Google Sheets, Slack | Detect student profile changes in Canvas and sync updates to tracking sheets and notify advisors on Slack | Medium |
| 3 | Inactive Student Alert System | Cron (Daily) | Moodle, Gmail, Slack | Scan Moodle for students who have not logged in for 7+ days and send engagement reminder emails and alert instructors | High |
| 4 | Student Enrollment Verification | Webhook | Google Classroom, Google Sheets, Gmail | Verify new enrollments against an approved student list in Sheets and send confirmation or rejection emails | Medium |
| 5 | Bulk Student Import Pipeline | Manual | CSV Upload, Canvas, Gmail | Import a CSV of student records into Canvas, create accounts, and send onboarding emails with login credentials | High |
| 6 | Student Attendance Tracker | Webhook | Zoom, Google Sheets, Slack | Log Zoom meeting attendance automatically to Google Sheets and flag students with low attendance to instructors on Slack | Medium |
| 7 | Student Progress Dashboard Update | Cron (Hourly) | Canvas, Google Sheets | Pull student progress data from Canvas API every hour and update a centralized progress dashboard in Sheets | Medium |
| 8 | At-Risk Student Identification | Cron (Weekly) | Moodle, OpenAI, Gmail, Slack | Analyze grades and engagement in Moodle, use OpenAI to identify at-risk students, and notify counselors via email and Slack | High |
| 9 | Student Group Assignment Automation | Manual | Google Classroom, Google Sheets | Automatically assign students to project groups based on preferences and skill levels stored in Sheets and update Google Classroom | Medium |
| 10 | Transfer Student Record Migration | Webhook | Canvas, Google Sheets, Gmail | When a transfer student record is received, map previous coursework to current curriculum and notify the registrar | High |
| 11 | Student Emergency Contact Sync | Cron (Daily) | Google Forms, Google Sheets, Airtable | Sync emergency contact submissions from Google Forms to both Sheets and Airtable for quick access by staff | Low |
| 12 | Graduation Eligibility Check | Cron (Monthly) | Canvas, Google Sheets, Gmail | Review student transcripts in Canvas against graduation requirements and email eligible students with next steps | High |
| 13 | Student Feedback Collection Pipeline | Cron (End of Semester) | Google Forms, Google Sheets, Slack | Send course evaluation forms, collect responses, aggregate results in Sheets, and post summaries to instructor Slack channels | Medium |
| 14 | Duplicate Student Record Detection | Cron (Weekly) | Google Sheets, Gmail | Scan the student database for duplicate entries based on name, email, and ID, then alert the registrar via email | Medium |
| 15 | Student Mentor Matching System | Manual | Google Sheets, Gmail, Slack | Match new students with mentors based on major, interests, and availability in Sheets, then notify both parties | Medium |
| 16 | Student Accommodation Request Handler | Webhook | Google Forms, Notion, Gmail | Process accommodation requests submitted via Google Forms, log them in Notion, and notify the disability services office | Medium |
| 17 | International Student Visa Tracker | Cron (Weekly) | Google Sheets, Gmail | Monitor visa expiration dates for international students and send renewal reminders 90, 60, and 30 days before expiry | Low |
| 18 | Student ID Card Request Processor | Webhook | Google Forms, Google Sheets, Gmail | Handle student ID card requests, verify enrollment status, add to printing queue in Sheets, and send confirmation emails | Low |
| 19 | Student Club Membership Manager | Webhook | Google Forms, Google Sheets, Discord | Process club membership applications, update roster sheets, and add new members to the appropriate Discord server roles | Medium |
| 20 | Student Housing Assignment System | Manual | Google Sheets, Gmail | Assign students to dormitory rooms based on preferences and compatibility scores, then send room assignment notifications | Medium |
| 21 | Student Financial Aid Status Tracker | Cron (Daily) | Google Sheets, Gmail, Slack | Monitor financial aid application statuses and send updates to students when their status changes, notify financial aid office of pending reviews | Medium |
| 22 | Student Work-Study Job Board Sync | Cron (Daily) | Notion, Google Sheets, Gmail | Sync available work-study positions from Notion to a student-facing Google Sheet and email eligible students about new openings | Low |
| 23 | Student Parking Permit Manager | Webhook | Google Forms, Google Sheets, Gmail | Process parking permit applications, verify eligibility, assign parking zones, and send digital permit confirmations | Low |
| 24 | Alumni Network Transition Pipeline | Cron (Monthly) | Canvas, Google Sheets, Gmail, Slack | Transition graduated students to the alumni database, update mailing lists, and send alumni welcome packages | Medium |
| 25 | Student Disciplinary Record Logger | Webhook | Google Forms, Notion, Gmail | Log disciplinary incidents in Notion from staff submissions, notify relevant deans, and track resolution timelines | Medium |
| 26 | Student Tutoring Session Scheduler | Webhook | Calendly, Google Sheets, Gmail | When students book tutoring via Calendly, log the session in Sheets, confirm with both student and tutor via email | Medium |
| 27 | Student Health Record Compliance Check | Cron (Semester Start) | Google Sheets, Gmail | Verify all enrolled students have submitted required immunization and health records, email non-compliant students | Low |
| 28 | Student Learning Disability Assessment Tracker | Webhook | Google Forms, Notion, Gmail, Slack | Track assessment referrals from teachers, manage scheduling in Notion, notify parents and specialists | Medium |
| 29 | Student Meal Plan Enrollment Sync | Webhook | Google Forms, Google Sheets, Stripe | Process meal plan selections, charge via Stripe, update enrollment records, and send confirmation | Medium |
| 30 | Student Technology Equipment Checkout | Webhook | Google Forms, Google Sheets, Gmail | Manage laptop and equipment checkouts for students, track due dates, and send return reminders | Low |
| 31 | Student Behavioral Incident Reporter | Webhook | Google Forms, Google Sheets, Gmail, Slack | Teachers submit behavioral reports via Forms, data is logged in Sheets, parents are emailed, and admin is alerted on Slack | Medium |
| 32 | Student Scholarship Application Tracker | Webhook | Google Forms, Notion, Gmail | Track scholarship applications through review stages in Notion, notify applicants of decisions via email | Medium |

### Course Management

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 33 | New Course Creation Pipeline | Webhook | Notion, Canvas, Gmail | When a new course is approved in Notion, automatically create it in Canvas with default settings and notify the assigned instructor | High |
| 34 | Course Content Sync Across Platforms | Cron (Daily) | Canvas, Moodle, Google Drive | Sync course materials between Canvas and Moodle, pulling source files from a shared Google Drive folder | High |
| 35 | Course Schedule Generator | Manual | Google Sheets, Canvas, Gmail | Read a master schedule from Sheets, create course sections in Canvas with proper dates and times, and email instructors their schedules | Medium |
| 36 | Course Prerequisite Enforcement | Webhook | Canvas, Google Sheets, Gmail | When a student attempts enrollment, check prerequisites in Sheets and either approve or send a prerequisite-not-met notification | Medium |
| 37 | Course Material Version Control | Webhook | Google Drive, Canvas, Slack | When a course document is updated in Google Drive, push the new version to Canvas and notify the teaching team on Slack | Medium |
| 38 | Course Waitlist Manager | Webhook | Canvas, Google Sheets, Gmail | Manage course waitlists automatically — when a seat opens, enroll the next waitlisted student and send notification emails | Medium |
| 39 | Cross-Listed Course Synchronizer | Cron (Hourly) | Canvas, Google Sheets | Keep cross-listed course sections synchronized in Canvas, ensuring announcements, assignments, and grades mirror across sections | High |
| 40 | Course Archival System | Cron (End of Semester) | Canvas, Google Drive, Google Sheets | Archive completed courses from Canvas to Google Drive, update the course catalog in Sheets, and mark courses as inactive | Medium |
| 41 | Textbook and Resource List Generator | Webhook | Notion, Google Sheets, Gmail | When an instructor finalizes their reading list in Notion, format it in Sheets and email students the required materials list | Low |
| 42 | Course Feedback-to-Improvement Pipeline | Cron (End of Semester) | Google Forms, OpenAI, Notion, Slack | Collect end-of-semester feedback, use OpenAI to analyze sentiment and extract themes, save insights to Notion, and alert department heads | High |
| 43 | Substitute Instructor Assignment | Webhook | Google Forms, Google Sheets, Gmail, Slack | When an instructor reports absence via a form, find available substitutes from the Sheets roster and notify them via email and Slack | Medium |
| 44 | Course Capacity Monitoring | Cron (Hourly) | Canvas, Google Sheets, Slack | Monitor enrollment numbers against capacity limits and send Slack alerts when courses reach 90% and 100% capacity | Low |
| 45 | Syllabus Distribution Automation | Webhook | Google Drive, Canvas, Gmail | When a syllabus PDF is uploaded to a designated Google Drive folder, attach it to the correct Canvas course and email all enrolled students | Medium |
| 46 | Course Module Release Scheduler | Cron (Weekly) | Canvas, Slack | Automatically publish course modules in Canvas on predetermined dates and notify students via Slack that new content is available | Medium |
| 47 | Learning Objective Alignment Checker | Manual | Google Sheets, OpenAI, Notion | Analyze course content against stated learning objectives using OpenAI, identify gaps, and generate a report in Notion | High |
| 48 | Course Clone and Customization | Manual | Canvas, Google Sheets | Clone a template course in Canvas for a new semester, update dates, and customize sections based on instructor preferences from Sheets | Medium |
| 49 | Interdepartmental Course Proposal Router | Webhook | Google Forms, Notion, Gmail, Slack | Route new course proposals through approval chains in Notion, notifying each approver in sequence via email and Slack | Medium |
| 50 | Open Educational Resource Aggregator | Cron (Weekly) | HTTP Request, Notion, Slack | Search for new OER materials relevant to department courses, catalog them in Notion, and share highlights with faculty on Slack | Medium |
| 51 | Course LTI Tool Integration Manager | Webhook | Canvas, Google Sheets, Slack | When a new external tool is approved, configure LTI integration across all relevant Canvas courses and notify instructors | High |
| 52 | Micro-Course Auto-Builder | Webhook | Notion, Teachable, Gmail | Convert structured Notion pages into Teachable micro-courses with sections, lessons, and quizzes, then email the author a preview link | High |
| 53 | Course Review Cycle Scheduler | Cron (Annually) | Google Sheets, Gmail, Notion | Trigger annual course review cycles, assign reviewers from the faculty roster, and track progress in Notion | Medium |
| 54 | Student Course Swap Processor | Webhook | Google Forms, Canvas, Gmail | Process course swap requests submitted by students, verify both courses have availability, execute the swap in Canvas, and confirm | Medium |
| 55 | Course Quality Score Calculator | Cron (End of Semester) | Google Sheets, Canvas, Notion | Calculate quality scores based on student outcomes, engagement metrics, and feedback, then store results in Notion for accreditation | High |
| 56 | Adaptive Learning Path Generator | Webhook | Canvas, OpenAI, Google Sheets | When a student completes an assessment, use OpenAI to suggest a personalized learning path and update their Canvas dashboard | High |
| 57 | Course Announcement Broadcaster | Webhook | Canvas, Slack, Gmail, Discord | Broadcast course announcements from Canvas simultaneously to Slack channels, email lists, and Discord servers | Medium |

### Grading & Assessment

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 58 | Automated Quiz Grading Pipeline | Webhook | Google Forms, Google Sheets, Canvas, Gmail | Auto-grade Google Forms quizzes, push scores to Canvas gradebook, update Sheets tracker, and email students their results | Medium |
| 59 | AI-Assisted Essay Grading | Webhook | Canvas, OpenAI, Google Sheets, Gmail | When essays are submitted in Canvas, use OpenAI to generate initial feedback and suggested scores, then queue for instructor review | High |
| 60 | Late Submission Penalty Calculator | Webhook | Canvas, Google Sheets, Gmail | Detect late submissions in Canvas, calculate grade penalties based on policy rules in Sheets, and apply adjusted scores | Medium |
| 61 | Plagiarism Detection Alert | Webhook | Canvas, HTTP Request, Gmail, Slack | When an assignment is submitted, check similarity scores, and if above threshold, alert the instructor via email and Slack | High |
| 62 | Rubric-Based Grading Assistant | Webhook | Canvas, OpenAI, Google Sheets | Pull submission and rubric from Canvas, use OpenAI to evaluate against rubric criteria, and populate a scoring sheet for review | High |
| 63 | Grade Distribution Report Generator | Cron (Weekly) | Canvas, Google Sheets, Gmail | Generate weekly grade distribution reports from Canvas data, create charts in Sheets, and email department heads | Medium |
| 64 | Midterm Grade Warning System | Cron (Midterm) | Canvas, Gmail, Slack | Identify students with midterm grades below C, send warning emails to students and advisors, and alert success coaches on Slack | Medium |
| 65 | Assignment Deadline Reminder System | Cron (Daily) | Canvas, Gmail, Slack | Send automated reminders 3 days, 1 day, and 3 hours before assignment deadlines via email and Slack | Low |
| 66 | Peer Review Assignment Distributor | Manual | Canvas, Google Sheets, Gmail | Randomly assign peer reviewers for assignments in Canvas, update a tracking sheet, and email students their peer review assignments | Medium |
| 67 | Grade Appeal Processing Pipeline | Webhook | Google Forms, Notion, Gmail, Slack | Process grade appeal submissions through a multi-stage review in Notion, notifying relevant parties at each stage | Medium |
| 68 | Automated Code Assignment Grader | Webhook | Canvas, HTTP Request, Gmail | When code assignments are submitted, run them against test cases via an API, score automatically, and push results to Canvas | High |
| 69 | Assessment Item Analysis Engine | Cron (After Each Exam) | Canvas, Google Sheets, OpenAI | Perform item analysis on exam questions — calculate difficulty, discrimination indices, and flag problematic questions using OpenAI | High |
| 70 | Extra Credit Opportunity Notifier | Webhook | Notion, Canvas, Gmail | When instructors post extra credit opportunities in Notion, create corresponding Canvas assignments and email eligible students | Low |
| 71 | Group Project Contribution Tracker | Cron (Weekly) | Google Sheets, Canvas, Slack | Collect peer contribution ratings for group projects, calculate individual contribution scores, and flag unequal contributions | Medium |
| 72 | Grade Submission Compliance Monitor | Cron (Grade Deadline) | Canvas, Google Sheets, Gmail | Check which instructors have not submitted final grades by the deadline and send escalating reminders | Low |
| 73 | Formative Assessment Quick Poll | Webhook | Slack, Google Sheets, Canvas | Instructors post quick poll questions to Slack, collect student responses, tally results in Sheets, and log participation in Canvas | Medium |
| 74 | Competency-Based Assessment Tracker | Webhook | Canvas, Google Sheets, Notion | Track student mastery across competencies rather than letter grades, updating progress maps in Notion | High |
| 75 | Standardized Test Score Importer | Webhook | HTTP Request, Google Sheets, Canvas, Gmail | Import standardized test scores from external APIs, match to student records in Sheets, update Canvas, and notify advisors | Medium |
| 76 | Exam Proctoring Session Logger | Webhook | Zoom, Google Sheets, Gmail | Log proctored exam sessions from Zoom recordings, note any flagged incidents in Sheets, and email reports to instructors | Medium |
| 77 | Regrade Request Automation | Webhook | Google Forms, Canvas, Gmail, Slack | Students submit regrade requests via Forms, instructors are notified on Slack, and outcomes are applied in Canvas and emailed to students | Medium |
| 78 | GPA Calculator and Transcript Builder | Cron (End of Semester) | Canvas, Google Sheets, Gmail | Calculate semester and cumulative GPAs from Canvas grades, generate unofficial transcripts in Sheets, and email to students | Medium |
| 79 | Assignment Similarity Cross-Check | Webhook | Canvas, OpenAI, Gmail | Compare new submissions against other students' work in the same class using OpenAI to detect potential collaboration violations | High |
| 80 | Grading Workload Distributor | Manual | Google Sheets, Canvas, Gmail | Evenly distribute grading workload among teaching assistants based on submission counts and send assignment notifications | Low |
| 81 | Assessment Calendar Synchronizer | Cron (Weekly) | Canvas, Google Calendar, Gmail | Sync all assignment and exam dates from Canvas to shared Google Calendars and notify students of any schedule changes | Medium |
| 82 | Learning Outcome Mastery Reporter | Cron (Monthly) | Canvas, Google Sheets, Notion | Map grades to specific learning outcomes, calculate mastery percentages, and generate reports in Notion for accreditation | High |

### Communication

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 83 | Welcome Email Drip Sequence | Webhook | Teachable, Gmail, Mailchimp | When a student enrolls, trigger a 5-email welcome sequence with course orientation, resource guides, and community invitations | Medium |
| 84 | Parent-Teacher Communication Bridge | Webhook | Google Forms, Gmail, Google Sheets | Facilitate parent-teacher message exchanges through a structured form, log all communications in Sheets, and send formatted emails | Medium |
| 85 | Snow Day and Closure Notification System | Manual | Gmail, Slack, Discord, Twilio | Broadcast school closure announcements simultaneously across email, Slack, Discord, and SMS via Twilio | Medium |
| 86 | Weekly Class Newsletter Generator | Cron (Weekly) | Canvas, OpenAI, Gmail | Pull the week's activities from Canvas, use OpenAI to generate a newsletter summary, and email it to all students and parents | Medium |
| 87 | Office Hours Booking and Reminder | Webhook | Calendly, Gmail, Google Sheets, Slack | Students book office hours via Calendly, receive confirmation emails, get reminders 1 hour before, and no-shows are logged | Medium |
| 88 | Student-Instructor Message Escalation | Webhook | Canvas, Gmail, Slack | Monitor Canvas inbox for urgent student messages, escalate unresponded messages after 24 hours to department chairs via Slack | Medium |
| 89 | Automated FAQ Responder for Students | Webhook | Gmail, OpenAI, Google Sheets | Intercept common student email questions, use OpenAI with a course FAQ knowledge base to draft and send automated responses | High |
| 90 | Event RSVP and Attendance Tracking | Webhook | Google Forms, Google Sheets, Gmail | Manage event RSVPs via Forms, send confirmation and reminder emails, and track actual attendance post-event | Low |
| 91 | Multilingual Communication Pipeline | Webhook | Gmail, OpenAI, Google Sheets | Detect the preferred language of recipients from Sheets and use OpenAI to translate communications before sending | High |
| 92 | Student Success Coach Check-In Scheduler | Cron (Bi-weekly) | Google Sheets, Calendly, Gmail | Schedule bi-weekly check-in meetings between at-risk students and success coaches using Calendly and send calendar invites | Medium |
| 93 | Campus Safety Alert Broadcaster | Webhook | Twilio, Gmail, Slack, Discord | Instantly broadcast safety alerts across all communication channels when a security incident is reported | Medium |
| 94 | Course Discussion Forum Moderator | Cron (Hourly) | Moodle, OpenAI, Slack | Monitor Moodle forum posts for inappropriate content using OpenAI, flag violations, and notify moderators on Slack | High |
| 95 | Study Group Formation Announcer | Manual | Google Sheets, Discord, Gmail | Match students into study groups based on schedule availability and subject, create Discord channels, and email group details | Medium |
| 96 | Instructor Availability Calendar Publisher | Cron (Weekly) | Google Calendar, Canvas, Gmail | Publish instructor availability from Google Calendar to Canvas course pages and email students the updated schedule | Low |
| 97 | Anonymous Feedback Channel | Webhook | Google Forms, Slack, Notion | Collect anonymous student feedback, post it to a private Slack channel for review, and log trends in Notion | Low |
| 98 | Academic Advisor Appointment System | Webhook | Calendly, Google Sheets, Gmail, Slack | Manage advising appointments with automatic scheduling, preparation notes from student records, and follow-up emails | Medium |
| 99 | Push Notification for App-Based LMS | Webhook | Canvas, HTTP Request, Google Sheets | Send push notifications to mobile LMS app users when new content, grades, or announcements are posted in Canvas | Medium |
| 100 | Commencement Ceremony Communication Suite | Cron (Graduation Season) | Google Sheets, Gmail, Twilio | Send graduated students ceremony details, ticket info, and logistics via email and SMS in a multi-touch sequence | Medium |
| 101 | Virtual Classroom Link Distributor | Cron (Before Class) | Google Calendar, Zoom, Gmail, Slack | 15 minutes before each virtual class, send Zoom links to students via email and post them in the class Slack channel | Low |
| 102 | Instructor Feedback Response Tracker | Cron (Daily) | Canvas, Google Sheets, Slack | Track whether instructors have responded to student submissions within the expected timeframe and send reminders if overdue | Medium |
| 103 | Student Birthday Greeting Sender | Cron (Daily) | Google Sheets, Gmail | Check student birthdays from the roster sheet and send personalized birthday greeting emails | Low |
| 104 | Cross-Course Announcement Manager | Webhook | Canvas, Google Sheets | Post announcements across multiple Canvas courses simultaneously based on a distribution list in Sheets | Low |
| 105 | Emergency Contact Notification Chain | Webhook | Google Sheets, Twilio, Gmail | When an emergency involves a student, automatically contact emergency contacts via SMS and email in priority order | Medium |
| 106 | Department Meeting Minutes Distributor | Webhook | Google Docs, Gmail, Slack, Notion | When meeting minutes are finalized in Google Docs, distribute to attendees via email, post to Slack, and archive in Notion | Low |
| 107 | Student Sentiment Analysis Dashboard | Cron (Weekly) | Google Forms, OpenAI, Google Sheets, Slack | Analyze weekly student check-in responses using OpenAI for sentiment, update a dashboard in Sheets, and alert staff to concerning trends | High |

### Enrollment

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 108 | Self-Service Course Enrollment Pipeline | Webhook | Teachable, Stripe, Google Sheets, Gmail | Process student enrollment payments via Stripe, grant Teachable access, log in Sheets, and send onboarding email | Medium |
| 109 | Enrollment Period Open/Close Automation | Cron (Scheduled) | Canvas, Gmail, Slack | Automatically open and close enrollment periods in Canvas on scheduled dates, notifying all stakeholders | Low |
| 110 | Conditional Enrollment Approver | Webhook | Google Forms, Google Sheets, Canvas, Gmail | Review enrollment requests against prerequisite and capacity conditions, auto-approve or route to manual review | Medium |
| 111 | Drop/Withdrawal Processor | Webhook | Google Forms, Canvas, Google Sheets, Gmail | Process course drop and withdrawal requests, update Canvas enrollment, adjust rosters, and send confirmation with refund info | Medium |
| 112 | Enrollment Funnel Analytics Tracker | Cron (Daily) | Teachable, Google Sheets, Slack | Track daily enrollment funnel metrics — visitors, sign-ups, payment starts, completions — and post summaries to Slack | Medium |
| 113 | Scholarship-Based Auto-Enrollment | Webhook | Google Sheets, Canvas, Gmail | When a scholarship is awarded in Sheets, auto-enroll the student in required courses on Canvas and send notification | Medium |
| 114 | Course Bundle Enrollment Manager | Webhook | Teachable, Stripe, Gmail | Handle enrollment for course bundles — grant access to all courses in the bundle, send a single confirmation with all course details | Medium |
| 115 | Enrollment Cap Adjustment Request | Webhook | Google Forms, Notion, Gmail, Slack | Process instructor requests to increase course enrollment caps through an approval workflow in Notion | Low |
| 116 | Re-Enrollment Campaign for Dropped Students | Cron (Monthly) | Google Sheets, Gmail, Teachable | Identify students who dropped out in the last month and send a re-enrollment campaign with incentive offers | Medium |
| 117 | Cohort-Based Enrollment Grouper | Webhook | Teachable, Google Sheets, Slack | Assign new enrollees to cohort groups based on enrollment date, update cohort rosters, and notify cohort leads | Medium |
| 118 | Dual Enrollment Verification System | Webhook | Google Sheets, Gmail, HTTP Request | Verify dual enrollment eligibility for high school students taking college courses by cross-referencing records | Medium |
| 119 | Enrollment Data Quality Auditor | Cron (Weekly) | Canvas, Google Sheets, Gmail | Audit enrollment data for inconsistencies — missing email addresses, duplicate enrollments, or mismatched sections — and report findings | Medium |
| 120 | Continuing Education Unit Enrollment | Webhook | Google Forms, Teachable, Stripe, Gmail | Process CEU enrollment requests with payment, grant course access, and send confirmation with CEU tracking information | Medium |
| 121 | Rolling Admission Enrollment Pipeline | Webhook | Google Forms, Notion, Gmail, Google Sheets | Process rolling admissions with automated document review stages in Notion and status update emails | High |
| 122 | Corporate Training Bulk Enrollment | Webhook | HTTP Request, Teachable, Google Sheets, Gmail | Handle bulk enrollment requests from corporate partners via API, create accounts, and send welcome emails to all enrollees | High |
| 123 | Enrollment Confirmation and Checklist Sender | Webhook | Canvas, Gmail, Notion | Send newly enrolled students a personalized checklist of pre-course tasks based on their program and course load | Low |
| 124 | International Student Enrollment Processor | Webhook | Google Forms, Google Sheets, Gmail | Process international student applications with additional I-20 and visa document requirements tracking | Medium |
| 125 | Course Prerequisite Override Request Handler | Webhook | Google Forms, Canvas, Gmail, Slack | Allow students to request prerequisite overrides, route to instructor approval, and process enrollment if approved | Medium |
| 126 | Enrollment Snapshot and Historical Tracker | Cron (Daily) | Canvas, Google Sheets | Take daily enrollment snapshots across all courses and store historical data for trend analysis and planning | Low |
| 127 | Financial Hold Enrollment Blocker | Webhook | Google Sheets, Canvas, Gmail | Check for financial holds before allowing enrollment and send students instructions for resolving their hold | Medium |
| 128 | Enrollment Diversity Report Generator | Cron (Monthly) | Google Sheets, Notion | Generate monthly enrollment diversity reports from demographic data and store in Notion for institutional review | Medium |

### Learning Analytics

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 129 | Student Engagement Score Calculator | Cron (Daily) | Canvas, Google Sheets | Calculate daily engagement scores based on login frequency, content views, discussion posts, and assignment submissions | High |
| 130 | Learning Path Completion Funnel Analysis | Cron (Weekly) | Teachable, Google Sheets, Slack | Analyze where students drop off in learning paths, generate funnel visualizations in Sheets, and share insights on Slack | Medium |
| 131 | Content Effectiveness Analysis | Cron (Monthly) | Canvas, Google Sheets, OpenAI | Correlate content interaction data with assessment outcomes to identify the most and least effective course materials using AI analysis | High |
| 132 | Real-Time Quiz Performance Monitor | Webhook | Google Forms, Google Sheets, Slack | As quiz responses come in, update live performance dashboards and alert instructors if average scores drop below thresholds | Medium |
| 133 | Predictive Student Success Model | Cron (Weekly) | Canvas, Google Sheets, OpenAI, Gmail | Use historical and current engagement data with OpenAI to predict student success probability and flag at-risk students | High |
| 134 | Time-on-Task Analytics Reporter | Cron (Weekly) | Canvas, Google Sheets | Track time students spend on each type of activity in Canvas and generate weekly time-on-task reports | Medium |
| 135 | Discussion Forum Engagement Analyzer | Cron (Weekly) | Moodle, Google Sheets, OpenAI | Analyze discussion forum participation depth, quality, and frequency using OpenAI and generate per-student engagement reports | High |
| 136 | Course Completion Rate Tracker | Cron (Daily) | Teachable, Google Sheets, Slack | Monitor daily course completion rates across all courses and alert course creators when completion drops below targets | Low |
| 137 | Assessment Difficulty Calibration Report | Cron (After Each Assessment) | Canvas, Google Sheets | Analyze score distributions, standard deviations, and completion times to assess whether difficulty levels are appropriate | Medium |
| 138 | Student Learning Style Inference Engine | Cron (Monthly) | Canvas, OpenAI, Google Sheets, Gmail | Analyze interaction patterns to infer learning preferences, suggest personalized study strategies, and email recommendations | High |
| 139 | Instructor Teaching Effectiveness Dashboard | Cron (Monthly) | Canvas, Google Sheets, Notion | Aggregate student outcomes, engagement metrics, and feedback scores to create instructor effectiveness profiles in Notion | High |
| 140 | Comparative Cohort Performance Analysis | Cron (End of Semester) | Google Sheets, Canvas, Notion | Compare learning outcomes across different cohorts, sections, or semesters and generate longitudinal trend reports | Medium |
| 141 | Video Content Watch-Through Rate Analyzer | Cron (Weekly) | Teachable, Google Sheets, Slack | Track which videos students complete vs. abandon, identify optimal video lengths, and report findings to content creators | Medium |
| 142 | Learning Outcome Achievement Heat Map | Cron (Monthly) | Canvas, Google Sheets | Create heat maps showing which learning outcomes are being achieved across courses and which need intervention | Medium |
| 143 | Resource Usage Correlation Engine | Cron (Monthly) | Canvas, Google Sheets, OpenAI | Analyze which optional resources students access and correlate usage with grade outcomes to identify high-value materials | High |
| 144 | Student Retention Risk Scoring | Cron (Weekly) | Google Sheets, Canvas, OpenAI, Slack | Score each student's retention risk based on engagement, grades, and demographic factors, alerting retention teams for high-risk students | High |
| 145 | Academic Integrity Analytics Monitor | Cron (Weekly) | Canvas, Google Sheets, Slack | Track patterns in submission timing, grade anomalies, and similarity scores to identify potential integrity concerns | High |
| 146 | Peer Learning Network Mapper | Cron (Monthly) | Canvas, Google Sheets, Notion | Map student interaction networks from discussion forums and group work to identify isolated students and strong collaborators | High |
| 147 | Skill Gap Analysis for Workforce Alignment | Cron (Semester End) | Canvas, Google Sheets, OpenAI, Notion | Compare student competencies against industry skill requirements using OpenAI and generate institutional gap analysis reports | High |
| 148 | Content Access Pattern Analyzer | Cron (Weekly) | Canvas, Google Sheets | Track when students access content relative to deadlines and identify procrastination patterns vs. consistent study habits | Medium |

### Content Delivery

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 149 | Scheduled Content Release Manager | Cron (Daily) | Canvas, Notion, Slack | Release course modules on scheduled dates defined in Notion, update Canvas availability, and notify students on Slack | Medium |
| 150 | Video Lecture Auto-Publisher | Webhook | Google Drive, Canvas, Gmail | When a lecture video is uploaded to Google Drive, automatically embed it in the correct Canvas module and email students | Medium |
| 151 | AI-Generated Study Guide Creator | Webhook | Canvas, OpenAI, Google Drive, Gmail | After a module is completed, use OpenAI to generate a study guide summary, save to Google Drive, and distribute to students | High |
| 152 | Lecture Notes Transcription Pipeline | Webhook | Zoom, OpenAI, Canvas, Google Drive | Transcribe Zoom lecture recordings using OpenAI, format as structured notes, upload to Google Drive, and post in Canvas | High |
| 153 | Interactive Resource Recommender | Webhook | Canvas, OpenAI, Gmail | Based on a student's current progress and weak areas, recommend specific resources from the course library via email | High |
| 154 | Content Accessibility Compliance Checker | Cron (Weekly) | Canvas, HTTP Request, Google Sheets, Gmail | Scan uploaded content for accessibility issues — missing alt text, color contrast, video captions — and report to instructors | High |
| 155 | Microlearning Daily Tip Sender | Cron (Daily) | Notion, Gmail, Slack | Pull a daily microlearning tip from a Notion database and distribute via email and Slack at a scheduled time | Low |
| 156 | Podcast and Audio Lesson Distributor | Webhook | Google Drive, HTTP Request, Gmail | When audio lessons are uploaded to Google Drive, distribute download links via email and post to course platforms | Low |
| 157 | Course Reading List Link Validator | Cron (Monthly) | Google Sheets, HTTP Request, Gmail | Check all URLs in course reading lists for broken links and notify instructors of any that need updating | Medium |
| 158 | Supplementary Material Recommender Engine | Webhook | Canvas, OpenAI, Gmail | When students score below 70% on an assessment, use OpenAI to recommend specific supplementary materials and email them | High |
| 159 | Lecture Slide Auto-Converter | Webhook | Google Drive, HTTP Request, Canvas | Convert uploaded PowerPoint slides to PDF format and post them to the appropriate Canvas module | Medium |
| 160 | Flashcard Generator from Course Content | Webhook | Canvas, OpenAI, Google Sheets, Gmail | Extract key concepts from Canvas modules using OpenAI, generate flashcard sets in Sheets, and email download links to students | High |
| 161 | Content Expiration and Update Reminder | Cron (Monthly) | Notion, Gmail, Slack | Track content age in Notion and send reminders to course owners when materials are due for review or have become outdated | Low |
| 162 | Curated External Resource Aggregator | Cron (Weekly) | HTTP Request, OpenAI, Notion, Slack | Search for new relevant articles and videos, use OpenAI to evaluate relevance, catalog in Notion, and share highlights on Slack | High |
| 163 | Student-Created Content Showcase Pipeline | Webhook | Google Forms, Canvas, Gmail | Students submit exemplary work via Forms, instructors approve in a queue, and approved content is showcased in Canvas and emailed | Medium |
| 164 | Adaptive Content Difficulty Adjuster | Webhook | Canvas, OpenAI, Google Sheets | Based on quiz performance, dynamically adjust the difficulty of subsequent practice problems using OpenAI and update Canvas | High |
| 165 | Lab Manual and Handout Versioning System | Webhook | Google Drive, Canvas, Gmail | Manage versioned lab manuals in Google Drive, push updates to Canvas, and notify students of revised materials | Medium |
| 166 | Course Content Translation Pipeline | Webhook | Canvas, OpenAI, Google Drive | Translate course content into specified languages using OpenAI, store translations in Google Drive, and post to Canvas | High |
| 167 | Interactive Simulation Deployment Manager | Webhook | Google Drive, Canvas, Slack | Deploy interactive learning simulations to Canvas when uploaded to Google Drive and notify the teaching team | Medium |
| 168 | Pre-Class Preparation Material Sender | Cron (Day Before Class) | Google Calendar, Canvas, Gmail | One day before each class, send students the preparation materials and pre-reading assignments via email | Low |

### Certification

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 169 | Certificate Generation on Course Completion | Webhook | Teachable, Google Slides, Gmail, Google Drive | When a student completes a course in Teachable, generate a personalized certificate from a Slides template, save to Drive, and email | High |
| 170 | Digital Badge Issuance System | Webhook | Canvas, HTTP Request, Gmail | Issue digital badges via Open Badges API when students achieve specific competency milestones in Canvas | High |
| 171 | Certification Exam Eligibility Checker | Webhook | Google Sheets, Gmail | When a student requests to take a certification exam, verify all prerequisite modules are completed before granting access | Medium |
| 172 | Bulk Certificate Generation Pipeline | Manual | Google Sheets, Google Slides, Gmail, Google Drive | Generate certificates for an entire graduating class from a Sheets roster, save all to Drive, and email individually | High |
| 173 | Certification Renewal Reminder System | Cron (Monthly) | Google Sheets, Gmail | Track certification expiration dates and send renewal reminders at 90, 60, and 30 days before expiry | Low |
| 174 | Continuing Education Credit Tracker | Webhook | Google Forms, Google Sheets, Gmail | Log continuing education activities, calculate accumulated credits, and send status updates when milestones are reached | Medium |
| 175 | Certificate Verification Portal Backend | Webhook | HTTP Request, Google Sheets | Provide a webhook API for verifying certificate authenticity by checking certificate IDs against the issuance database | Medium |
| 176 | Multi-Level Certification Path Manager | Webhook | Teachable, Google Sheets, Gmail | Track student progress through tiered certification levels and auto-unlock the next level upon completion of prerequisites | High |
| 177 | Professional Development Certificate Generator | Webhook | Google Forms, Google Slides, Gmail | Generate PD certificates for workshop attendees based on attendance records submitted via Forms | Medium |
| 178 | Certification Exam Score Processor | Webhook | Google Forms, Google Sheets, Gmail, Canvas | Process certification exam results, determine pass/fail, update records, notify students, and trigger certificate generation for passers | Medium |
| 179 | Accreditation Evidence Collector | Cron (Quarterly) | Canvas, Google Drive, Notion | Automatically collect and organize evidence for accreditation reviews — syllabi, assessments, student work samples — in Notion | High |
| 180 | Micro-Credential Stacking Tracker | Webhook | Google Sheets, Gmail, Notion | Track student micro-credential accumulation and notify them when they qualify for a stacked full credential | Medium |
| 181 | Industry Certification Alignment Mapper | Manual | Google Sheets, OpenAI, Notion | Map course content to industry certification exam objectives using OpenAI and generate alignment reports in Notion | High |
| 182 | Certificate Design Template Manager | Webhook | Google Drive, Google Slides, Slack | Manage certificate template versions in Google Drive, notify designers of update requests, and track approval status | Low |
| 183 | Certification Portfolio Builder | Webhook | Canvas, Google Drive, Gmail | Compile student work samples, grades, and certifications into a portfolio document in Google Drive and email the student | Medium |

### Administrative

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 184 | Faculty Workload Balancer | Cron (Semester Start) | Google Sheets, Gmail, Slack | Analyze teaching loads, research commitments, and committee assignments to flag overloaded faculty and suggest redistribution | Medium |
| 185 | Room and Resource Booking System | Webhook | Google Forms, Google Calendar, Gmail | Process room booking requests, check availability in Google Calendar, confirm or suggest alternatives, and send confirmation | Medium |
| 186 | Budget Expense Tracking for Departments | Webhook | Google Forms, Google Sheets, Gmail | Log department expenses submitted via Forms, update running budget totals in Sheets, and alert when thresholds are reached | Medium |
| 187 | Academic Calendar Event Syncer | Cron (Weekly) | Google Sheets, Google Calendar, Gmail, Slack | Sync academic calendar events from a master Sheets schedule to shared Google Calendars and notify the community | Low |
| 188 | Institutional Report Generator | Cron (Monthly) | Google Sheets, Canvas, OpenAI, Notion | Generate monthly institutional reports covering enrollment, retention, completion, and satisfaction metrics with AI-written summaries | High |
| 189 | IT Support Ticket Router for EdTech | Webhook | Google Forms, Notion, Slack, Gmail | Route EdTech support tickets based on category — LMS issues, video conferencing, account access — to the right team | Medium |
| 190 | Textbook Adoption Tracking System | Webhook | Google Forms, Google Sheets, Gmail | Track textbook adoption decisions by course, monitor costs, and compile semester textbook reports for the bookstore | Low |
| 191 | Facility Maintenance Request Pipeline | Webhook | Google Forms, Notion, Gmail, Slack | Process classroom maintenance requests through triage in Notion, notify maintenance staff on Slack, and update requesters | Medium |
| 192 | New Instructor Onboarding Workflow | Webhook | Google Sheets, Canvas, Gmail, Notion, Slack | Onboard new instructors with account creation, LMS training resources, mentor assignment, and a checklist in Notion | High |
| 193 | Student Employment Timesheet Processor | Cron (Bi-weekly) | Google Sheets, Gmail | Process student worker timesheets, calculate hours and pay, flag overtime, and send summaries to payroll and supervisors | Medium |
| 194 | Inventory Management for Lab Equipment | Webhook | Google Forms, Google Sheets, Gmail | Track lab equipment checkout and return, send overdue reminders, and maintain inventory counts in Sheets | Low |
| 195 | Policy Change Communication Pipeline | Webhook | Notion, Gmail, Slack, Discord | When a policy is updated in Notion, format and distribute the change summary to all affected stakeholders across channels | Medium |
| 196 | Grant Application Deadline Tracker | Cron (Weekly) | Google Sheets, Gmail, Slack | Monitor upcoming grant deadlines from a master sheet and send reminders to eligible faculty with application links | Low |
| 197 | Substitute Teacher Availability Pool Manager | Webhook | Google Forms, Google Sheets, Gmail | Maintain a pool of available substitute teachers, match them to absence requests, and send assignment confirmations | Medium |
| 198 | Campus Event Planning Coordinator | Webhook | Google Forms, Notion, Google Calendar, Gmail | Manage event proposals through approval stages in Notion, add approved events to campus calendar, and promote via email | Medium |
| 199 | Institutional Survey Distribution Engine | Cron (Scheduled) | Google Sheets, Google Forms, Gmail | Distribute targeted surveys to specific populations at scheduled intervals and aggregate responses for institutional research | Medium |
| 200 | Data Privacy Compliance Audit Trail | Cron (Monthly) | Google Sheets, Notion, Gmail | Audit all systems accessing student data, verify compliance with FERPA and GDPR, and generate monthly compliance reports | High |
| 201 | Academic Program Review Pipeline | Cron (Annually) | Canvas, Google Sheets, Notion, Gmail | Compile data for annual program reviews including enrollment trends, outcomes, faculty metrics, and generate review documents | High |
| 202 | Emergency Drill Coordination System | Manual | Gmail, Twilio, Slack, Google Sheets | Coordinate emergency drill scheduling, send notifications to all building occupants, and log participation and response times | Medium |
| 203 | Class Scheduling Conflict Detector | Cron (Before Registration) | Google Sheets, Canvas, Gmail | Scan the master schedule for room, instructor, and time conflicts, generating a conflict report and emailing the registrar | Medium |

---

## How to Use

1. **Browse** the table to find workflows matching your needs.
2. **Import** the corresponding `.json` workflow file into your n8n instance.
3. **Configure** credentials for each integration (API keys, OAuth tokens).
4. **Customize** triggers, filters, and notification preferences to your institution.
5. **Test** with sample data before deploying to production.

## Complexity Guide

| Level | Description |
|-------|-------------|
| Low | 2-3 nodes, simple data passing, minimal logic |
| Medium | 4-8 nodes, conditional logic, multiple integrations |
| High | 9+ nodes, complex transformations, AI processing, multi-step workflows |

## Contributing

Have an education workflow to share? Open a pull request with your workflow JSON and add an entry to the table above.

## License

MIT License. See the root repository LICENSE file for details.
