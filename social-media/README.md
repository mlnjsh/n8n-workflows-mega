# Social Media Automation Workflows

A comprehensive collection of **300+ n8n workflows** for automating every aspect of social media management. From content publishing and AI-powered creation to social listening, engagement, analytics, and platform-specific automations, these workflows help teams scale their social media presence without scaling headcount.

All workflows are designed for [n8n](https://n8n.io), the fair-code workflow automation platform, and leverage native integrations with major social networks, AI services, scheduling tools, and analytics platforms.

---

## Table of Contents

1. [Content Publishing](#content-publishing)
2. [Content Creation & AI](#content-creation--ai)
3. [Social Listening](#social-listening)
4. [Engagement & Community](#engagement--community)
5. [Analytics & Reporting](#analytics--reporting)
6. [Influencer Marketing](#influencer-marketing)
7. [Social Commerce](#social-commerce)
8. [Platform-Specific: Twitter/X](#platform-specific-twitterx)
9. [Platform-Specific: LinkedIn](#platform-specific-linkedin)
10. [Platform-Specific: Instagram](#platform-specific-instagram)
11. [Platform-Specific: YouTube](#platform-specific-youtube)
12. [Platform-Specific: TikTok, Reddit & Pinterest](#platform-specific-tiktok-reddit--pinterest)

---

## Content Publishing

Workflows for scheduling, publishing, and distributing content across multiple social media platforms.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Cross-Platform Post Scheduler | Cron (daily) | Buffer, Twitter/X API, LinkedIn API, Facebook API | Reads a weekly content calendar from a spreadsheet and publishes posts to all platforms at optimal times | Medium |
| 2 | Blog-to-Social Distributor | Webhook (RSS) | WordPress, Twitter/X API, LinkedIn API, Facebook API | Detects new blog posts via RSS and auto-creates platform-specific excerpts for each social channel | Medium |
| 3 | Notion Content Pipeline | Notion trigger | Notion, Buffer, Slack | Monitors a Notion database for posts marked "Ready to Publish" and queues them in Buffer with notifications | Medium |
| 4 | Airtable Editorial Calendar Sync | Airtable trigger | Airtable, Buffer, Google Sheets | Syncs an Airtable editorial calendar to Buffer queue and logs publish status back to the sheet | Medium |
| 5 | Multi-Image Carousel Publisher | Manual trigger | Canva, Instagram Graph API, Facebook API | Fetches approved carousel designs from Canva, formats them, and publishes as multi-image posts | High |
| 6 | Video Clip Auto-Publisher | Webhook | Dropbox, Twitter/X API, LinkedIn API, YouTube Data API | Watches a Dropbox folder for new short video clips, uploads them to Twitter, LinkedIn, and YouTube Shorts | High |
| 7 | Quote Image Generator & Poster | Cron (daily) | Google Sheets, Canva, Instagram Graph API | Picks a daily quote from a spreadsheet, generates a branded image via Canva template, and posts to Instagram | Medium |
| 8 | Holiday Content Auto-Scheduler | Cron (weekly) | Google Sheets, Buffer, Slack | Scans an upcoming holiday calendar, matches pre-written content, and schedules posts 3 days in advance | Medium |
| 9 | Evergreen Content Recycler | Cron (weekly) | Airtable, Twitter/X API, LinkedIn API | Resurfaces high-performing evergreen content on a rotating schedule with varied captions | Medium |
| 10 | RSS Multi-Feed Aggregator & Poster | Cron (hourly) | RSS, Twitter/X API, LinkedIn API, Slack | Aggregates multiple industry RSS feeds, selects top stories, and shares curated content across channels | Medium |
| 11 | Google Docs Draft-to-Social | Google Drive trigger | Google Docs, Twitter/X API, LinkedIn API, Facebook API | Converts finalized Google Docs drafts into threaded social posts with auto-generated hashtags | Medium |
| 12 | Podcast Episode Promoter | Webhook (RSS) | Spotify, Twitter/X API, LinkedIn API, Instagram Graph API | Detects new podcast episodes and creates audiogram teasers with episode links for each platform | High |
| 13 | Event Countdown Publisher | Cron (daily) | Google Calendar, Twitter/X API, Instagram Graph API, Canva | Generates daily countdown graphics for upcoming events and posts them with dynamic copy | Medium |
| 14 | Product Launch Sequence Automator | Manual trigger | Airtable, Buffer, Twitter/X API, LinkedIn API, Slack | Executes a multi-day product launch content sequence with teasers, announcements, and follow-ups | High |
| 15 | User-Generated Content Republisher | Webhook | Slack, Instagram Graph API, Twitter/X API | Team members submit UGC via Slack; workflow formats and republishes approved content with credits | Medium |
| 16 | Scheduled Story Publisher | Cron (multiple daily) | Google Sheets, Instagram Graph API, Facebook API | Publishes pre-designed Instagram/Facebook Stories at optimal time slots throughout the day | Medium |
| 17 | Link-in-Bio Auto-Updater | Webhook | Airtable, HTTP Request | Automatically updates a link-in-bio page whenever new content is published or a campaign launches | Low |
| 18 | Multi-Language Post Translator & Publisher | Airtable trigger | Airtable, DeepL, Twitter/X API, LinkedIn API | Translates approved posts into 5 languages and publishes localized versions to region-specific accounts | High |
| 19 | Press Release Social Amplifier | Email trigger | Gmail, Twitter/X API, LinkedIn API, Facebook API | Parses incoming press releases and creates a series of social posts highlighting key announcements | Medium |
| 20 | Thread Scheduler for Twitter/X | Cron (daily) | Google Sheets, Twitter/X API | Reads multi-tweet threads from a spreadsheet and publishes them as connected tweet threads at set times | Medium |
| 21 | Dark Mode Content Variant Publisher | Cron (daily) | Canva, Instagram Graph API, Twitter/X API | Generates both light and dark mode variants of graphics and publishes the right one based on time of day | High |
| 22 | Content Approval Gate | Webhook | Notion, Slack, Buffer | Routes new content drafts through a Slack approval flow before scheduling in Buffer | Medium |
| 23 | Seasonal Template Swapper | Cron (monthly) | Canva, Google Sheets, Buffer | Automatically switches branded templates based on the current season or campaign period | Medium |
| 24 | GIF & Meme Post Scheduler | Cron (daily) | Giphy, Google Sheets, Twitter/X API, Facebook API | Selects trending GIFs matching brand themes from Giphy and posts with witty captions from a caption bank | Low |
| 25 | Employee Advocacy Content Pusher | Cron (daily) | Airtable, Slack, LinkedIn API | Distributes approved company content to employee Slack channels with one-click LinkedIn sharing prompts | Medium |
| 26 | Instagram Reels Scheduler | Cron (daily) | Google Drive, Instagram Graph API | Picks approved Reels from a Google Drive folder and publishes at peak engagement times | Medium |
| 27 | Webinar Promotion Sequencer | Manual trigger | Zoom, Buffer, Twitter/X API, LinkedIn API, Slack | Creates a 2-week promotion sequence for upcoming webinars across all channels with registration links | High |
| 28 | Content Expiry & Takedown Automator | Cron (daily) | Airtable, Twitter/X API, Facebook API, Slack | Checks for posts past their campaign end date and archives or removes time-sensitive content | Medium |
| 29 | Cross-Post Formatter | Webhook | Slack, Twitter/X API, LinkedIn API, Facebook API, Instagram Graph API | Accepts a single long-form post via Slack and reformats it for each platform's character and media limits | High |
| 30 | Bulk Upload & Schedule Utility | Manual trigger | Google Sheets, Buffer | Reads hundreds of pre-written posts from a spreadsheet and bulk-schedules them across weeks in Buffer | Medium |
| 31 | Newsletter-to-Social Snippet Extractor | Webhook (RSS) | Mailchimp, Twitter/X API, LinkedIn API | Extracts key quotes from sent newsletters and creates social snippets with links to web archives | Medium |
| 32 | Poll & Question Auto-Poster | Cron (weekly) | Google Sheets, Twitter/X API, LinkedIn API | Posts pre-written engagement polls and questions on a weekly rotating schedule | Low |
| 33 | Live Event Social Coverage Bot | Webhook | Slack, Twitter/X API, Instagram Graph API | Team members post real-time updates to Slack during events; workflow formats and publishes to social | Medium |
| 34 | Case Study Highlight Publisher | Airtable trigger | Airtable, Canva, LinkedIn API, Twitter/X API | Generates branded case study highlight cards and publishes them when new case studies are approved | High |
| 35 | Platform-Specific Hashtag Injector | Webhook | Airtable, Twitter/X API, Instagram Graph API, LinkedIn API | Automatically appends platform-optimized hashtag sets to outgoing posts based on topic categories | Low |
| 36 | Content Calendar Gap Filler | Cron (weekly) | Airtable, OpenAI, Buffer | Identifies empty slots in the content calendar and suggests or auto-fills posts from an evergreen library | Medium |
| 37 | Social Media A/B Test Publisher | Manual trigger | Google Sheets, Twitter/X API, Facebook API | Publishes two variants of the same post to different audience segments and tracks which performs better | High |
| 38 | Team Content Request Fulfiller | Slack trigger | Slack, Airtable, Buffer | Sales or support teams request specific social content via Slack; workflow queues and tracks requests | Medium |
| 39 | Automated Throwback Post Creator | Cron (weekly) | Airtable, Canva, Instagram Graph API, Facebook API | Finds content from exactly one year ago, creates a "Throwback" graphic, and publishes it | Medium |
| 40 | Conference Talk Promotion Automator | Google Calendar trigger | Google Calendar, Twitter/X API, LinkedIn API, Canva | Detects upcoming conference events and creates speaker promotion posts with event details | Medium |
| 41 | Content Batch Uploader from CSV | Manual trigger | CSV Upload, Buffer, Google Sheets | Imports a batch of social posts from a CSV file and schedules them evenly across the next month | Low |
| 42 | Pinterest Pin Auto-Publisher | Cron (daily) | Google Sheets, Pinterest API, Canva | Creates and publishes pins to categorized boards based on a content schedule | Medium |
| 43 | Social Media Takeover Coordinator | Manual trigger | Slack, Twitter/X API, Instagram Graph API | Manages guest social media takeovers with scheduled handoff, content approval gates, and auto-revert | High |
| 44 | Real-Time News Newsjacking Publisher | Webhook | News API, OpenAI, Twitter/X API, LinkedIn API | Monitors breaking news in your industry, generates timely hot-take posts, and queues them for fast review | High |
| 45 | Instagram Guide Auto-Builder | Cron (monthly) | Instagram Graph API, Airtable | Compiles top-performing Instagram posts from the past month into themed Instagram Guides | Medium |
| 46 | Facebook Group Cross-Poster | Cron (daily) | Facebook API, Google Sheets | Publishes curated content to multiple Facebook Groups on a rotating schedule from a content bank | Medium |
| 47 | Micro-Content Splitter & Scheduler | Webhook | Google Docs, OpenAI, Buffer, Twitter/X API | Takes a long-form article and splits it into 10-15 micro-content pieces scheduled over two weeks | High |

---

## Content Creation & AI

Workflows for generating, enhancing, and optimizing social media content using AI and creative tools.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | AI Caption Generator | Webhook | OpenAI, Airtable, Slack | Generates 5 caption variants for each image upload using GPT, stores in Airtable for team selection | Medium |
| 2 | Brand Voice Content Rewriter | Webhook | OpenAI, Slack, Google Sheets | Rewrites generic content into brand-specific tone and voice using a custom GPT system prompt | Medium |
| 3 | Trending Topic Content Suggester | Cron (daily) | Twitter/X API, OpenAI, Slack, Notion | Analyzes trending topics and generates 10 content ideas with draft captions delivered to Slack each morning | Medium |
| 4 | AI Image Prompt-to-Post Pipeline | Airtable trigger | Airtable, OpenAI (DALL-E), Instagram Graph API | Reads creative briefs from Airtable, generates images via DALL-E, pairs with AI captions, and posts | High |
| 5 | Hashtag Research & Recommendation Engine | Cron (weekly) | Twitter/X API, Instagram Graph API, OpenAI, Google Sheets | Analyzes trending and competitor hashtags, generates optimized sets per content category, logs to spreadsheet | Medium |
| 6 | AI Thread Writer for Twitter/X | Manual trigger | OpenAI, Twitter/X API, Slack | Takes a topic or article URL, generates an engaging Twitter thread draft, and sends for approval in Slack | Medium |
| 7 | Video Script Generator | Webhook | OpenAI, Google Docs, Slack | Generates short-form video scripts (30-60 sec) from topic briefs with hooks, body, and CTA structure | Medium |
| 8 | Content Repurposer: Blog to Social | Webhook (RSS) | WordPress, OpenAI, Buffer, Twitter/X API, LinkedIn API | Transforms each new blog post into 8 platform-optimized social posts across the week | High |
| 9 | AI-Powered Alt Text Generator | Webhook | OpenAI (Vision), Airtable, Instagram Graph API | Analyzes images using GPT Vision and generates accessible alt text before publishing | Medium |
| 10 | Competitor Content Analyzer & Idea Generator | Cron (weekly) | HTTP Request, OpenAI, Notion, Slack | Scrapes competitor social profiles, analyzes content themes with AI, and suggests differentiated content ideas | High |
| 11 | Social Media Copy Localizer | Airtable trigger | Airtable, OpenAI, DeepL, Google Sheets | Takes approved English posts and creates culturally-adapted versions for 8 regional markets using AI | High |
| 12 | Canva Template Auto-Filler | Webhook | Canva, Airtable, Google Sheets | Populates Canva templates with dynamic text, stats, and branding from a data source for batch graphic creation | Medium |
| 13 | AI Meme Generator | Cron (daily) | OpenAI, Giphy, Twitter/X API, Slack | Generates industry-relevant meme concepts with AI, pairs with appropriate images, and posts after approval | Medium |
| 14 | Content Tone Analyzer & Adjuster | Webhook | OpenAI, Slack | Analyzes drafted posts for tone consistency with brand guidelines and suggests adjustments | Low |
| 15 | Dynamic Quote Card Creator | Cron (daily) | OpenAI, Canva, Instagram Graph API, Twitter/X API | Generates original thought-leadership quotes, creates branded quote cards, and publishes across platforms | Medium |
| 16 | AI-Powered Content Calendar Generator | Cron (monthly) | OpenAI, Airtable, Slack | Generates a full monthly content calendar with themes, topics, and draft captions based on brand strategy | High |
| 17 | Social Proof Screenshot Formatter | Webhook | Slack, Canva, Instagram Graph API | Receives customer testimonial screenshots, formats them into branded social proof graphics | Medium |
| 18 | Emoji & Formatting Optimizer | Webhook | OpenAI, Slack | Enhances plain-text post drafts with strategic emoji placement and platform-specific formatting | Low |
| 19 | AI Persona Content Rotator | Cron (daily) | OpenAI, Google Sheets, Buffer | Rotates between 4 distinct brand personas (educational, humorous, inspirational, promotional) in AI content | Medium |
| 20 | Infographic Data Visualizer | Webhook | Google Sheets, Canva, LinkedIn API, Twitter/X API | Converts spreadsheet data into infographic designs via Canva templates and publishes to visual-heavy platforms | High |
| 21 | AI Product Description to Social Post | Shopify trigger | Shopify, OpenAI, Instagram Graph API, Facebook API | Transforms product descriptions into compelling social media posts with benefit-focused copy | Medium |
| 22 | Seasonal Content Theme Generator | Cron (quarterly) | OpenAI, Airtable, Slack | Generates themed content series ideas for the upcoming quarter based on holidays, events, and industry trends | Medium |
| 23 | AI-Enhanced User Story Converter | Webhook | Typeform, OpenAI, Canva, Instagram Graph API | Converts customer survey responses into polished social media testimonial stories with branded graphics | High |
| 24 | Headline Optimizer for Social | Webhook | OpenAI, Slack, Google Sheets | Tests and scores multiple headline variants using AI engagement prediction and recommends the best option | Medium |
| 25 | Auto-Captioned Video Generator | Webhook | Dropbox, OpenAI (Whisper), FFmpeg (HTTP), Instagram Graph API | Transcribes uploaded videos, generates burned-in captions, and publishes captioned versions | High |
| 26 | Content Pillar Ideation Engine | Cron (monthly) | OpenAI, Google Trends (HTTP), Notion, Slack | Researches trending topics within content pillars and generates a month of sub-topic ideas | Medium |
| 27 | AI Social Media Bio Optimizer | Manual trigger | OpenAI, Slack | Generates optimized social media bios for multiple platforms based on brand positioning and keywords | Low |
| 28 | Interactive Poll Question Generator | Cron (weekly) | OpenAI, Twitter/X API, LinkedIn API | Creates engaging poll questions with strategic answer options designed to maximize participation | Low |
| 29 | Newsjacking Content Drafter | Webhook | News API, OpenAI, Slack, Buffer | Detects relevant breaking news and drafts timely reaction posts within minutes for team review | High |
| 30 | Long-Form to Carousel Converter | Webhook | Google Docs, OpenAI, Canva, Instagram Graph API, LinkedIn API | Distills long-form content into 10-slide carousel presentations with AI-written slide copy | High |
| 31 | AI Engagement Reply Suggester | Cron (hourly) | Twitter/X API, OpenAI, Slack | Monitors mentions and generates contextual reply suggestions for the social team to review and post | Medium |
| 32 | Content Brief-to-Draft Pipeline | Notion trigger | Notion, OpenAI, Google Docs, Slack | Converts structured content briefs in Notion into full social media post drafts across all formats | Medium |
| 33 | AI Hook Line Generator | Webhook | OpenAI, Google Sheets | Generates 20 scroll-stopping opening lines for any given topic optimized for different platforms | Low |
| 34 | Competitor Ad Copy Analyzer | Cron (weekly) | HTTP Request, OpenAI, Notion | Collects visible competitor ad copy, analyzes messaging patterns, and suggests counter-positioning ideas | High |
| 35 | AI-Powered Content Gap Finder | Cron (monthly) | OpenAI, Google Sheets, Airtable, Slack | Analyzes published content against audience interests and competitor coverage to identify content gaps | Medium |
| 36 | Dynamic Testimonial Animator | Webhook | Airtable, OpenAI, Canva, Instagram Graph API | Takes raw customer reviews, extracts key phrases with AI, and creates animated testimonial graphics | High |
| 37 | Multi-Format Content Atomizer | Webhook | OpenAI, Canva, Buffer, Twitter/X API, LinkedIn API, Instagram Graph API | Takes one piece of content and generates 15+ atomic pieces: quotes, stats, tips, questions, and graphics | High |

---

## Social Listening

Workflows for monitoring brand mentions, tracking conversations, and gathering audience intelligence across platforms.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Brand Mention Alerter | Cron (every 15 min) | Twitter/X API, Reddit API, Slack | Monitors Twitter and Reddit for brand name mentions and sends real-time alerts to Slack with sentiment tags | Medium |
| 2 | Competitor Activity Tracker | Cron (daily) | Twitter/X API, LinkedIn API, Airtable, Slack | Tracks competitor social posts, logs content themes and engagement metrics, and sends daily digest | Medium |
| 3 | Sentiment Analysis Dashboard Feeder | Cron (hourly) | Twitter/X API, OpenAI, Google Sheets | Collects brand mentions, classifies sentiment via AI, and feeds a real-time Google Sheets dashboard | High |
| 4 | Crisis Detection Early Warning System | Cron (every 5 min) | Twitter/X API, Reddit API, OpenAI, Slack, PagerDuty | Detects sudden spikes in negative mentions and triggers escalation alerts to the crisis management team | High |
| 5 | Industry Keyword Trend Tracker | Cron (daily) | Twitter/X API, Google Trends (HTTP), Google Sheets, Slack | Monitors trending industry keywords and reports emerging topics before they peak | Medium |
| 6 | Product Feedback Aggregator | Cron (hourly) | Twitter/X API, Reddit API, G2 (HTTP), Airtable | Collects product-related mentions and feedback, categorizes by feature area, and logs to Airtable | Medium |
| 7 | Influencer Mention Detector | Cron (hourly) | Twitter/X API, Instagram Graph API, Airtable, Slack | Detects when influencers or high-follower accounts mention your brand and alerts the partnerships team | Medium |
| 8 | Hashtag Performance Monitor | Cron (daily) | Twitter/X API, Instagram Graph API, Google Sheets | Tracks branded and campaign hashtag usage, reach, and engagement over time | Medium |
| 9 | Reddit Thread Monitor | Cron (every 30 min) | Reddit API, Slack, Airtable | Monitors specific subreddits for brand or product discussions and alerts the team to relevant threads | Medium |
| 10 | Customer Complaint Escalator | Cron (every 15 min) | Twitter/X API, Facebook API, Zendesk, Slack | Detects negative customer posts mentioning the brand and auto-creates support tickets with priority flags | High |
| 11 | Share of Voice Calculator | Cron (weekly) | Twitter/X API, HTTP Request, Google Sheets, Slack | Calculates weekly share of voice versus competitors and trends it over time with percentage breakdowns | High |
| 12 | Social Media Trend Spotter | Cron (daily) | Twitter/X API, TikTok API (HTTP), OpenAI, Slack | Identifies emerging trends relevant to your niche using AI analysis of trending content and sounds | Medium |
| 13 | Feature Request Extractor | Cron (daily) | Twitter/X API, Reddit API, OpenAI, Notion | Uses AI to identify and categorize feature requests from social mentions and adds them to a product backlog | High |
| 14 | Event & Conference Monitor | Cron (hourly) | Twitter/X API, LinkedIn API, Slack, Airtable | Tracks event hashtags during industry conferences and surfaces relevant conversations for engagement | Medium |
| 15 | Brand Ambassador Activity Tracker | Cron (daily) | Twitter/X API, Instagram Graph API, Airtable | Monitors ambassador posts for brand mentions, verifies compliance with guidelines, and logs activity | Medium |
| 16 | Content Virality Detector | Cron (every 15 min) | Twitter/X API, LinkedIn API, Slack | Detects when any company content starts gaining unusual traction and alerts the team to amplify it | Medium |
| 17 | Negative Review Social Cross-Checker | Cron (daily) | Google Business (HTTP), Twitter/X API, Slack, Zendesk | Cross-references negative Google reviews with social media complaints to identify repeat issues | Medium |
| 18 | Audience Conversation Mapper | Cron (weekly) | Twitter/X API, OpenAI, Notion | Maps common audience conversation themes and pain points into a structured insight document | High |
| 19 | Competitor Launch Detector | Cron (daily) | Twitter/X API, LinkedIn API, Slack, Notion | Detects competitor product launches or major announcements and triggers competitive intelligence alerts | Medium |
| 20 | Job Posting Competitor Intel | Cron (weekly) | LinkedIn API, Slack, Airtable | Monitors competitor job postings on LinkedIn to infer strategic priorities and technology choices | Medium |
| 21 | Social Media Misinformation Detector | Cron (hourly) | Twitter/X API, Reddit API, OpenAI, Slack | Detects false claims about your brand spreading online and alerts PR team with context and reach estimates | High |
| 22 | Geographic Mention Heatmap Builder | Cron (weekly) | Twitter/X API, Google Sheets, Slack | Categorizes brand mentions by geographic region and generates a weekly heatmap report | Medium |
| 23 | Media Coverage Social Amplifier Tracker | Cron (daily) | News API, Twitter/X API, LinkedIn API, Airtable | Finds media articles mentioning your brand and tracks how they spread across social channels | Medium |
| 24 | Partnership Opportunity Spotter | Cron (daily) | Twitter/X API, LinkedIn API, OpenAI, Slack | Identifies potential partnership opportunities based on complementary brands engaging with similar audiences | High |
| 25 | Regulatory & Compliance Mention Monitor | Cron (daily) | Twitter/X API, Reddit API, Slack, Airtable | Tracks social discussions about regulatory changes affecting your industry for compliance awareness | Medium |
| 26 | Audience Pain Point Extractor | Cron (weekly) | Twitter/X API, Reddit API, OpenAI, Google Sheets | Uses AI to extract and categorize audience pain points from social conversations for content and product strategy | High |
| 27 | Multi-Platform Mention Consolidator | Cron (hourly) | Twitter/X API, LinkedIn API, Facebook API, Reddit API, Airtable | Aggregates all brand mentions across platforms into a single unified Airtable dashboard with deduplication | High |
| 28 | Social Signal Stock Correlation Tracker | Cron (daily) | Twitter/X API, Alpha Vantage (HTTP), Google Sheets | Correlates social media sentiment spikes about public companies with stock price movements for insight | High |
| 29 | User Persona Discovery Engine | Cron (monthly) | Twitter/X API, Instagram Graph API, OpenAI, Notion | Analyzes follower demographics, interests, and behavior patterns to refine audience personas | High |
| 30 | Content Resonance Tracker | Cron (daily) | Twitter/X API, LinkedIn API, Instagram Graph API, Google Sheets | Tracks which content topics and formats generate the most saves, shares, and meaningful engagement | Medium |
| 31 | Employee Social Activity Monitor | Cron (daily) | LinkedIn API, Airtable, Slack | Monitors employee LinkedIn activity for brand mentions and advocacy, providing recognition and compliance checks | Medium |

---

## Engagement & Community

Workflows for managing community interactions, automating engagement, and fostering audience relationships.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Auto-Reply to New Followers | Webhook | Twitter/X API, Slack | Sends a personalized welcome DM to new followers with a link to top resources and community guidelines | Low |
| 2 | Comment Response Queue Manager | Cron (every 30 min) | Instagram Graph API, Facebook API, Slack, Airtable | Collects unanswered comments across platforms and queues them in Slack for team response assignment | Medium |
| 3 | FAQ Auto-Responder | Cron (every 15 min) | Twitter/X API, Facebook API, OpenAI | Detects common questions in replies and auto-responds with relevant FAQ answers using AI matching | High |
| 4 | Community Member Milestone Celebrator | Cron (daily) | Discord, Twitter/X API, Canva | Detects community milestone achievements and creates celebratory social posts tagging the members | Medium |
| 5 | Engagement Rate Booster Scheduler | Cron (hourly) | Twitter/X API, LinkedIn API, Google Sheets | Schedules engagement activities (likes, replies, shares) on strategic content to boost algorithmic reach | Medium |
| 6 | Negative Comment Escalation Pipeline | Cron (every 15 min) | Instagram Graph API, Facebook API, OpenAI, Slack, Zendesk | Detects negative comments, classifies severity with AI, and escalates urgent ones to support team | High |
| 7 | Discord-to-Social Highlights Bridge | Cron (daily) | Discord, Twitter/X API, LinkedIn API | Extracts top discussions and insights from Discord community and reposts as social media highlights | Medium |
| 8 | Social Media Contest Manager | Cron (hourly) | Instagram Graph API, Twitter/X API, Airtable, Slack | Tracks contest entries via hashtags, validates participation rules, and logs eligible entries for drawing | High |
| 9 | DM Inquiry Router | Cron (every 30 min) | Twitter/X API, Instagram Graph API, Slack, HubSpot | Routes incoming DM inquiries to the correct department and logs them as leads or support tickets | Medium |
| 10 | Community Event RSVP Collector | Webhook | Typeform, Airtable, Slack, Google Calendar | Collects event RSVPs from social media links, confirms attendance, and sends calendar invites | Medium |
| 11 | User-Generated Content Curator | Cron (hourly) | Instagram Graph API, Twitter/X API, Airtable, Slack | Discovers UGC via branded hashtags, requests permission from creators, and queues approved content | Medium |
| 12 | Social Listening to CRM Enrichment | Cron (daily) | Twitter/X API, LinkedIn API, HubSpot, OpenAI | Enriches CRM contact records with social media activity data and engagement signals | High |
| 13 | Automated Thank You for Shares | Cron (hourly) | Twitter/X API, LinkedIn API | Detects when users share your content and automatically likes and thanks them with a personalized reply | Low |
| 14 | Community Challenge Launcher | Manual trigger | Twitter/X API, Instagram Graph API, Airtable, Canva | Launches social media challenges with branded graphics, tracking hashtag participation and showcasing entries | High |
| 15 | Weekly Community Spotlight | Cron (weekly) | Discord, Twitter/X API, Instagram Graph API, Canva | Selects an outstanding community member, creates a spotlight graphic, and posts recognition across platforms | Medium |
| 16 | Support Ticket from Social Complaint | Cron (every 15 min) | Twitter/X API, Facebook API, Zendesk, Slack | Converts social media complaints into Zendesk tickets with full context, sentiment, and conversation history | Medium |
| 17 | AMA Session Coordinator | Manual trigger | Twitter/X API, Reddit API, Slack, Google Sheets | Manages Ask Me Anything sessions by collecting questions, queuing answers, and posting responses in real time | High |
| 18 | Multi-Platform Reply Aggregator | Cron (every 30 min) | Twitter/X API, Instagram Graph API, LinkedIn API, Facebook API, Slack | Consolidates all replies and comments into a single Slack channel organized by platform and sentiment | Medium |
| 19 | Social Engagement Gamification Tracker | Cron (daily) | Twitter/X API, Instagram Graph API, Airtable, Slack | Tracks community member engagement levels and awards points, badges, and recognition tiers | High |
| 20 | Post-Engagement Follow-Up Sequencer | Cron (daily) | Twitter/X API, LinkedIn API, HubSpot | Follows up with highly engaged users who liked or shared multiple posts with personalized outreach | Medium |
| 21 | Content Co-Creation Coordinator | Webhook | Typeform, Airtable, Slack, Twitter/X API | Manages community content co-creation projects from submission through review to publication with credits | High |
| 22 | Dormant Follower Re-Engagement | Cron (monthly) | Twitter/X API, Instagram Graph API, Airtable | Identifies followers who have stopped engaging and triggers targeted content to re-activate them | Medium |
| 23 | Real-Time Poll Results Announcer | Cron (hourly) | Twitter/X API, LinkedIn API, Slack | Monitors active polls, posts interim results for engagement, and announces final results with commentary | Low |
| 24 | Community Feedback Loop Closer | Webhook | Notion, Slack, Twitter/X API | When product features requested by community members ship, notifies them publicly on social media | Medium |
| 25 | Spam & Bot Comment Filter | Cron (every 15 min) | Instagram Graph API, Facebook API, OpenAI, Airtable | Detects and hides spam comments using AI classification, logging flagged accounts for review | Medium |
| 26 | Cross-Platform Conversation Merger | Cron (hourly) | Twitter/X API, LinkedIn API, Facebook API, Airtable | Identifies the same user across platforms and merges their conversation history for unified engagement | High |
| 27 | Social Media Office Hours Bot | Cron (hourly) | Twitter/X API, Slack, Google Calendar | Manages weekly social media office hours by collecting questions, posting answers, and archiving sessions | Medium |
| 28 | Birthday & Anniversary Greetings Automator | Cron (daily) | HubSpot, Twitter/X API, LinkedIn API, Canva | Sends personalized birthday or work anniversary greetings to key contacts on social media | Low |
| 29 | Advocacy Program Content Distributor | Cron (daily) | Airtable, Slack, LinkedIn API, Twitter/X API | Provides brand advocates with pre-approved shareable content and tracks their sharing activity | Medium |
| 30 | Comment Sentiment Trend Reporter | Cron (weekly) | Instagram Graph API, Facebook API, OpenAI, Google Sheets | Analyzes comment sentiment trends over time and generates a weekly mood report with actionable insights | Medium |
| 31 | Community Health Scorecard Generator | Cron (weekly) | Discord, Twitter/X API, Instagram Graph API, Google Sheets, Slack | Calculates community health metrics (growth, engagement rate, sentiment) and delivers a weekly scorecard | High |
| 32 | Social Peer-to-Peer Referral Tracker | Webhook | Twitter/X API, Instagram Graph API, Airtable | Tracks peer referrals driven by social media advocacy and attributes new sign-ups to referring community members | High |
| 33 | Live Stream Chat Moderator | Webhook | YouTube Data API, Slack, OpenAI | Monitors live stream chat in real time, flags inappropriate messages, and escalates questions to presenters | High |
| 34 | Engagement-Based Lead Scorer | Cron (daily) | Twitter/X API, LinkedIn API, HubSpot, Google Sheets | Scores leads based on their social media engagement patterns and feeds scores into the CRM for sales prioritization | High |
| 35 | Collaborative Playlist or List Builder | Cron (weekly) | Twitter/X API, Spotify (HTTP), Airtable | Collects community music or resource suggestions via social posts and builds collaborative public playlists or lists | Medium |

---

## Analytics & Reporting

Workflows for tracking performance, generating reports, and deriving insights from social media data.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Daily Social Metrics Digest | Cron (daily) | Twitter/X API, Instagram Graph API, LinkedIn API, Slack | Compiles daily follower counts, engagement rates, and top posts into a Slack morning digest | Medium |
| 2 | Weekly Performance Dashboard Builder | Cron (weekly) | Twitter/X API, Instagram Graph API, LinkedIn API, Facebook API, Google Sheets | Populates a Google Sheets dashboard with weekly metrics across all platforms including charts | High |
| 3 | Monthly Executive Social Report | Cron (monthly) | Twitter/X API, Instagram Graph API, LinkedIn API, Google Sheets, Slack | Generates a comprehensive monthly report with KPIs, trends, and recommendations delivered to leadership | High |
| 4 | Post-Level Performance Tracker | Cron (daily) | Twitter/X API, Instagram Graph API, LinkedIn API, Airtable | Logs individual post performance metrics for historical analysis and content optimization | Medium |
| 5 | Engagement Rate Benchmarker | Cron (weekly) | Twitter/X API, Instagram Graph API, LinkedIn API, Google Sheets | Calculates weekly engagement rates and compares them against industry benchmarks and historical averages | Medium |
| 6 | Best Posting Time Analyzer | Cron (monthly) | Twitter/X API, Instagram Graph API, LinkedIn API, Google Sheets | Analyzes historical post performance to identify optimal posting times for each platform and content type | Medium |
| 7 | Follower Growth Rate Tracker | Cron (daily) | Twitter/X API, Instagram Graph API, LinkedIn API, YouTube Data API, Google Sheets | Tracks daily follower counts across all platforms and calculates growth rates and projections | Low |
| 8 | Content Type Performance Comparator | Cron (weekly) | Twitter/X API, Instagram Graph API, LinkedIn API, Google Sheets | Compares performance metrics across content types (video, image, text, carousel) to optimize content mix | Medium |
| 9 | UTM Link Click Tracker for Social | Cron (daily) | Google Analytics (HTTP), Google Sheets, Slack | Tracks clicks and conversions from UTM-tagged social media links and reports on traffic attribution | Medium |
| 10 | Competitor Benchmarking Report | Cron (monthly) | Twitter/X API, Instagram Graph API, HTTP Request, Google Sheets | Compiles monthly competitor social metrics for benchmarking including follower growth and engagement rates | High |
| 11 | Campaign ROI Calculator | Manual trigger | Google Sheets, Facebook API, Google Analytics (HTTP), Slack | Calculates social media campaign ROI by combining ad spend, organic reach, and attributed conversions | High |
| 12 | Hashtag Performance Report Generator | Cron (weekly) | Twitter/X API, Instagram Graph API, Google Sheets | Generates weekly reports on branded and campaign hashtag performance with reach and usage trends | Medium |
| 13 | Audience Demographics Tracker | Cron (monthly) | Instagram Graph API, Facebook API, LinkedIn API, Google Sheets | Collects and trends audience demographic data across platforms for content strategy alignment | Medium |
| 14 | Social-to-Revenue Attribution Tracker | Cron (daily) | Google Analytics (HTTP), Shopify, Google Sheets, Slack | Tracks the revenue pipeline from social media touchpoints through to purchase for attribution modeling | High |
| 15 | Viral Content Post-Mortem Generator | Webhook | Twitter/X API, Instagram Graph API, OpenAI, Notion | When content goes viral, auto-generates an analysis document breaking down what worked and why | High |
| 16 | Link Performance Aggregator | Cron (daily) | Bitly (HTTP), Google Sheets, Slack | Tracks click performance of all shortened links shared across social media with geographic and device data | Low |
| 17 | A/B Test Results Analyzer | Manual trigger | Twitter/X API, Facebook API, Google Sheets, Slack | Compares A/B test variants with statistical significance calculations and declares winning versions | High |
| 18 | Video Performance Analytics Compiler | Cron (weekly) | YouTube Data API, Instagram Graph API, TikTok API (HTTP), Google Sheets | Aggregates video metrics across platforms including watch time, completion rates, and engagement | Medium |
| 19 | Audience Overlap Analyzer | Cron (monthly) | Twitter/X API, Instagram Graph API, LinkedIn API, Google Sheets | Estimates audience overlap between platforms to optimize cross-posting strategy and unique reach | High |
| 20 | Social Media Budget vs. Actuals Tracker | Cron (weekly) | Facebook API, Google Sheets, Slack | Compares social media ad spend against budget allocations and alerts when campaigns are over or under-pacing | Medium |
| 21 | Content Lifespan Analyzer | Cron (weekly) | Twitter/X API, LinkedIn API, Instagram Graph API, Google Sheets | Measures how long different content types remain relevant (getting engagement) after initial publication | Medium |
| 22 | Platform Algorithm Change Detector | Cron (daily) | Twitter/X API, Instagram Graph API, LinkedIn API, Google Sheets, Slack | Detects unusual changes in reach or engagement that may indicate algorithm shifts and alerts the team | Medium |
| 23 | Influencer Campaign Performance Reporter | Manual trigger | Instagram Graph API, Twitter/X API, Google Sheets, Slack | Compiles influencer campaign metrics including reach, engagement, clicks, and cost-per-engagement | High |
| 24 | Social Listening Volume Trends Report | Cron (weekly) | Twitter/X API, Reddit API, Google Sheets | Tracks weekly mention volume trends with spikes annotated against known events and campaigns | Medium |
| 25 | Cross-Platform Funnel Analyzer | Cron (weekly) | Google Analytics (HTTP), Facebook API, Google Sheets | Maps the social media customer journey from awareness through engagement to conversion across platforms | High |
| 26 | Story & Reel Analytics Aggregator | Cron (daily) | Instagram Graph API, Facebook API, Google Sheets | Tracks ephemeral content performance including Story completion rates, tap-forwards, and exits | Medium |
| 27 | Paid vs. Organic Performance Comparator | Cron (weekly) | Facebook API, Instagram Graph API, Google Sheets, Slack | Compares paid and organic content performance side-by-side to inform budget allocation decisions | Medium |
| 28 | Real-Time Campaign War Room Dashboard | Cron (every 15 min) | Twitter/X API, Instagram Graph API, Facebook API, Google Sheets | Feeds real-time campaign metrics to a live dashboard during major launches or events | High |
| 29 | Year-over-Year Growth Comparison Report | Cron (monthly) | Twitter/X API, Instagram Graph API, LinkedIn API, Google Sheets | Generates year-over-year comparisons for all major metrics to track long-term social media growth | Medium |
| 30 | Social Media Health Check Automator | Cron (weekly) | Twitter/X API, Instagram Graph API, LinkedIn API, Facebook API, Slack | Runs a comprehensive audit of profile completeness, posting consistency, and engagement health with a grade | High |
| 31 | Content Saturation Index Calculator | Cron (weekly) | Twitter/X API, Instagram Graph API, Google Sheets | Measures whether audience engagement is declining due to content saturation and recommends frequency adjustments | Medium |

---

## Influencer Marketing

Workflows for discovering, managing, and measuring influencer partnerships and collaborations.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Influencer Discovery Engine | Cron (weekly) | Instagram Graph API, Twitter/X API, OpenAI, Airtable | Discovers potential influencers by analyzing followers of competitors and industry hashtag participants | High |
| 2 | Influencer Outreach Sequencer | Airtable trigger | Airtable, Gmail, Slack | Automates personalized outreach sequences to potential influencer partners with follow-up reminders | Medium |
| 3 | Influencer Content Approval Workflow | Webhook | Slack, Airtable, Gmail | Routes influencer-submitted content through brand approval with revision requests and final sign-off | Medium |
| 4 | Influencer Post Tracking & Verification | Cron (hourly) | Instagram Graph API, Twitter/X API, Airtable, Slack | Monitors influencer accounts for contracted post deliverables and verifies compliance with campaign briefs | Medium |
| 5 | Influencer Payment Trigger | Airtable trigger | Airtable, Slack, QuickBooks (HTTP) | Triggers influencer payments upon verified content delivery and updates financial records | Medium |
| 6 | Affiliate Link Performance Tracker | Cron (daily) | Bitly (HTTP), Google Sheets, Airtable, Slack | Tracks clicks and conversions from influencer-specific affiliate links and reports individual ROI | Medium |
| 7 | Influencer Engagement Rate Calculator | Cron (weekly) | Instagram Graph API, Twitter/X API, Google Sheets | Calculates and trends influencer engagement rates to identify top and declining performers | Medium |
| 8 | Micro-Influencer Identification Pipeline | Cron (monthly) | Instagram Graph API, Twitter/X API, Airtable, Slack | Identifies high-engagement micro-influencers (1K-50K followers) in niche verticals relevant to the brand | High |
| 9 | Influencer Contract Expiry Alerter | Cron (daily) | Airtable, Slack, Gmail | Alerts partnership managers when influencer contracts are approaching expiry with renewal recommendations | Low |
| 10 | Fake Follower & Bot Detection Scanner | Manual trigger | Instagram Graph API, Twitter/X API, OpenAI, Google Sheets | Analyzes influencer follower quality to detect fake followers, bots, and engagement pods before partnerships | High |
| 11 | Influencer Campaign Brief Generator | Manual trigger | Airtable, OpenAI, Google Docs, Slack | Generates customized campaign briefs for each influencer based on their audience, style, and past performance | Medium |
| 12 | Gifting & Seeding Tracker | Airtable trigger | Airtable, Shopify, Slack | Manages product gifting programs by tracking shipments, follow-ups, and resulting organic posts | Medium |
| 13 | Influencer UGC Rights Manager | Webhook | Airtable, Gmail, Google Drive | Manages content usage rights for influencer-generated content including licensing terms and expiration dates | Medium |
| 14 | Multi-Campaign Influencer Portfolio Viewer | Cron (weekly) | Airtable, Google Sheets, Slack | Aggregates an influencer's performance across multiple campaigns to inform long-term partnership decisions | Medium |
| 15 | Influencer Audience Overlap Detector | Manual trigger | Instagram Graph API, OpenAI, Google Sheets | Analyzes audience overlap between shortlisted influencers to maximize unique reach in campaign planning | High |
| 16 | Ambassador Program Onboarding Automator | Webhook | Typeform, Airtable, Gmail, Slack, Notion | Automates the full ambassador onboarding process from application through vetting to welcome kit delivery | High |
| 17 | Influencer Content Repurposing Pipeline | Cron (daily) | Instagram Graph API, Airtable, Canva, Buffer | Repurposes approved influencer content across brand-owned channels with proper attribution | Medium |
| 18 | Influencer Sentiment & Brand Safety Monitor | Cron (daily) | Twitter/X API, Instagram Graph API, OpenAI, Slack | Monitors influencer accounts for controversial content that could create brand safety risks | High |
| 19 | Seasonal Influencer Campaign Planner | Cron (quarterly) | Airtable, OpenAI, Google Sheets, Slack | Generates quarterly influencer campaign plans matched to seasonal opportunities and product launches | Medium |
| 20 | Influencer Collaboration Matchmaker | Manual trigger | Airtable, OpenAI, Slack | Uses AI to match brand campaigns with the most suitable influencers based on audience fit and content style | High |
| 21 | Influencer Tax Document Collector | Cron (annually) | Airtable, Gmail, Google Drive | Automates the collection and organization of tax documents (W-9/W-8BEN) from paid influencer partners | Medium |

---

## Social Commerce

Workflows for driving sales, managing social storefronts, and connecting social media to e-commerce platforms.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Shoppable Post Auto-Tagger | Shopify trigger | Shopify, Instagram Graph API, Facebook API | Automatically creates shoppable posts when new products are added to the Shopify catalog | Medium |
| 2 | Flash Sale Social Announcer | Webhook | Shopify, Twitter/X API, Instagram Graph API, Facebook API | Broadcasts flash sale announcements across all social platforms with countdown urgency messaging | Medium |
| 3 | Low Stock Alert Social Promoter | Webhook | Shopify, Twitter/X API, Instagram Graph API | Posts scarcity-driven social content when popular products reach low stock thresholds | Medium |
| 4 | Product Review-to-Social Post Converter | Webhook | Yotpo (HTTP), Canva, Instagram Graph API, Twitter/X API | Converts five-star reviews into branded social proof posts with reviewer quotes and product images | Medium |
| 5 | Social DM Order Status Responder | Cron (every 30 min) | Instagram Graph API, Twitter/X API, Shopify | Detects order status inquiries in DMs and auto-responds with real-time tracking information | High |
| 6 | Abandoned Cart Social Retargeting Trigger | Webhook | Shopify, Facebook API, Google Sheets | Feeds abandoned cart data to Facebook Custom Audiences for social media retargeting campaigns | High |
| 7 | New Arrival Social Launch Sequence | Shopify trigger | Shopify, Buffer, Instagram Graph API, Twitter/X API, Pinterest API | Executes a multi-day new product launch content sequence across all social channels | High |
| 8 | Influencer Product Seeding & Tracking | Airtable trigger | Airtable, Shopify, Instagram Graph API, Slack | Creates complimentary orders for influencers and tracks resulting social media mentions | Medium |
| 9 | Social Proof Counter Updater | Cron (daily) | Shopify, Instagram Graph API, Twitter/X API, Canva | Updates "X customers served" or "Y units sold" social proof graphics with live data | Medium |
| 10 | Pinterest Shopping Pin Creator | Shopify trigger | Shopify, Pinterest API | Auto-creates rich shopping pins for new or updated products with pricing and availability data | Medium |
| 11 | Social Customer Purchase Thank-You | Webhook | Shopify, Twitter/X API, Instagram Graph API | Detects first-time customer purchases and sends personalized social thank-you messages (with consent) | Medium |
| 12 | User Photo Product Gallery Builder | Cron (daily) | Instagram Graph API, Airtable, Shopify | Curates customer product photos from Instagram into a social proof gallery linked to product pages | Medium |
| 13 | Seasonal Collection Social Campaign Launcher | Manual trigger | Shopify, Canva, Buffer, Instagram Graph API, Facebook API | Creates a full seasonal collection campaign with teaser, launch, and ongoing promotion content sequences | High |
| 14 | Social Commerce Revenue Attribution | Cron (daily) | Shopify, Google Analytics (HTTP), Google Sheets, Slack | Tracks and attributes revenue from social media channels with UTM parameter analysis and reporting | High |
| 15 | Facebook Shop Catalog Sync | Cron (daily) | Shopify, Facebook API | Keeps the Facebook Shop catalog in sync with Shopify product data including prices, inventory, and descriptions | Medium |
| 16 | Social Gifting & Wishlist Promoter | Cron (weekly) | Shopify, Instagram Graph API, Pinterest API | Promotes wishlist and gift registry features on social media during gifting seasons with shoppable links | Medium |
| 17 | Live Shopping Event Coordinator | Manual trigger | Instagram Graph API, Facebook API, Shopify, Slack | Manages live shopping events by queuing products, updating pricing in real time, and tracking live sales | High |
| 18 | Customer Unboxing Content Aggregator | Cron (daily) | Instagram Graph API, TikTok API (HTTP), Airtable | Collects and catalogs customer unboxing videos and posts for social proof and repurposing | Medium |
| 19 | Social Coupon Code Distributor | Manual trigger | Shopify, Twitter/X API, Instagram Graph API, Facebook API | Distributes unique coupon codes through social media posts and tracks redemption rates per platform | Medium |
| 20 | Product Restock Social Notifier | Webhook | Shopify, Twitter/X API, Instagram Graph API, Facebook API | Automatically announces product restocks on social media targeting users who expressed interest | Medium |
| 21 | Referral Program Social Amplifier | Cron (weekly) | Airtable, Twitter/X API, Instagram Graph API, Shopify | Promotes top referrers and referral program benefits through branded social content | Medium |

---

## Platform-Specific: Twitter/X

Workflows specifically designed for Twitter/X features, APIs, and best practices.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Twitter Thread Auto-Publisher | Cron (daily) | Google Sheets, Twitter/X API | Reads pre-written thread tweets from a spreadsheet and publishes them as connected threads with proper timing | Medium |
| 2 | Twitter Spaces Event Promoter | Google Calendar trigger | Google Calendar, Twitter/X API, Slack | Promotes upcoming Twitter Spaces events with countdown tweets and pinned Space links | Low |
| 3 | Quote Tweet Engager | Cron (hourly) | Twitter/X API, OpenAI | Finds strategic tweets to quote-tweet with insightful commentary, generating drafts for team approval | Medium |
| 4 | Twitter List Auto-Curator | Cron (weekly) | Twitter/X API, Airtable | Automatically adds or removes accounts from curated Twitter Lists based on activity and relevance criteria | Medium |
| 5 | Viral Tweet Detector & Amplifier | Cron (every 15 min) | Twitter/X API, Slack | Detects when your tweets are gaining unusual momentum and alerts the team to engage and amplify | Low |
| 6 | Twitter Poll Results Announcer | Cron (hourly) | Twitter/X API, Canva, Slack | Monitors active polls and posts branded results graphics after they conclude | Medium |
| 7 | New Follower Welcome Thread | Webhook | Twitter/X API | When batches of new followers arrive, posts a welcome thread with key links, popular content, and community info | Low |
| 8 | Twitter Bookmark-to-Content Pipeline | Cron (daily) | Twitter/X API, Notion, Slack | Converts bookmarked tweets into content research notes organized by topic in Notion | Medium |
| 9 | Tweetstorm Scheduler with Optimal Gaps | Cron (daily) | Google Sheets, Twitter/X API | Publishes tweetstorm threads with strategically timed gaps between tweets for maximum engagement | Medium |
| 10 | Twitter Community Post Scheduler | Cron (daily) | Google Sheets, Twitter/X API | Schedules and publishes posts to Twitter Communities you manage with community-specific content | Medium |
| 11 | Twitter Analytics Exporter | Cron (weekly) | Twitter/X API, Google Sheets, Slack | Exports weekly tweet performance data to Google Sheets and highlights top and underperforming content | Medium |
| 12 | Twitter Mentions Categorizer | Cron (every 30 min) | Twitter/X API, OpenAI, Slack, Airtable | Categorizes incoming mentions as praise, complaint, question, or spam and routes to appropriate Slack channels | Medium |
| 13 | Twitter Trending Topic Surfer | Cron (every 2 hours) | Twitter/X API, OpenAI, Slack | Monitors trending topics for opportunities to join relevant conversations with brand-appropriate commentary | Medium |
| 14 | Twitter DM Auto-Responder for Business | Cron (every 15 min) | Twitter/X API, OpenAI, Slack | Provides instant helpful responses to common DM inquiries and escalates complex questions to humans | High |
| 15 | Twitter Header Image Auto-Updater | Cron (weekly) | Canva, Twitter/X API | Rotates the Twitter profile header image weekly with fresh campaign-specific or seasonal designs | Low |
| 16 | Tweet Archiver & Best-Of Compiler | Cron (monthly) | Twitter/X API, Notion, Google Sheets | Archives all tweets with metrics and compiles a monthly "best of" list for content recycling | Medium |
| 17 | Twitter Competitor Tweet Tracker | Cron (daily) | Twitter/X API, Airtable, Slack | Logs competitor tweets with engagement metrics and surfaces their highest-performing content strategies | Medium |
| 18 | Automated Twitter Bio Updater | Cron (weekly) | Twitter/X API, Google Sheets | Rotates Twitter bio text weekly with campaign-specific CTAs, events, or seasonal messaging | Low |
| 19 | Twitter Follower Churn Monitor | Cron (daily) | Twitter/X API, Google Sheets, Slack | Tracks daily follower gains and losses, identifies notable unfollows, and alerts on unusual churn spikes | Medium |
| 20 | Twitter Reply Chain Monitor | Cron (every 30 min) | Twitter/X API, Slack | Monitors active reply chains on your tweets to detect conversations that need brand engagement | Low |
| 21 | Twitter Circle Content Strategy | Cron (daily) | Google Sheets, Twitter/X API, Slack | Manages exclusive content distribution to Twitter Circle for VIP audience segments | Medium |
| 22 | Twitter API Rate Limit Monitor | Cron (every 5 min) | Twitter/X API, Slack | Monitors API rate limit consumption across all Twitter automations and throttles when approaching limits | Medium |
| 23 | Twitter Thread Performance Ranker | Cron (weekly) | Twitter/X API, Google Sheets | Ranks all published threads by engagement to identify top-performing formats and topics | Medium |
| 24 | Tweet Sentiment Time Series Builder | Cron (daily) | Twitter/X API, OpenAI, Google Sheets | Builds a time series of mention sentiment for brand health tracking with trend annotations | Medium |
| 25 | Twitter Account Audit Automator | Cron (monthly) | Twitter/X API, Google Sheets, Slack | Runs a comprehensive Twitter account audit covering profile optimization, following ratio, and content health | Medium |

---

## Platform-Specific: LinkedIn

Workflows specifically designed for LinkedIn features, APIs, and professional networking best practices.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | LinkedIn Article Auto-Publisher | Webhook (RSS) | WordPress, LinkedIn API | Republishes blog posts as LinkedIn Articles with proper formatting and canonical URL attribution | Medium |
| 2 | LinkedIn Connection Request Manager | Cron (daily) | LinkedIn API, Airtable, Slack | Reviews incoming connection requests, categorizes them, and auto-accepts based on configurable criteria | Medium |
| 3 | LinkedIn Post Engagement Booster | Cron (hourly) | LinkedIn API, Slack | Notifies the internal team when new LinkedIn posts are published so they can engage early to boost reach | Low |
| 4 | LinkedIn Company Page Update Automator | Cron (daily) | Airtable, LinkedIn API | Schedules and publishes company page updates with approved content from an editorial calendar | Medium |
| 5 | LinkedIn Job Posting Social Amplifier | Webhook | LinkedIn API, Twitter/X API, Facebook API, Slack | Automatically cross-posts new LinkedIn job listings to other social channels with customized messaging | Medium |
| 6 | LinkedIn Newsletter Subscriber Growth Tracker | Cron (weekly) | LinkedIn API, Google Sheets, Slack | Tracks LinkedIn Newsletter subscriber growth with weekly reports and milestone celebrations | Low |
| 7 | LinkedIn Event Promotion Sequencer | Manual trigger | LinkedIn API, Google Calendar, Slack | Creates a multi-week LinkedIn event promotion sequence with registration links and speaker highlights | Medium |
| 8 | LinkedIn Carousel PDF Creator & Poster | Webhook | Google Slides, LinkedIn API | Converts Google Slides presentations into LinkedIn carousel-format PDFs and publishes with captions | Medium |
| 9 | LinkedIn Profile View Surge Detector | Cron (daily) | LinkedIn API, Slack | Detects unusual spikes in profile views and alerts with context about likely causes and engagement opportunities | Low |
| 10 | LinkedIn Group Content Scheduler | Cron (daily) | Google Sheets, LinkedIn API | Schedules value-first content distribution to managed LinkedIn Groups with automated variety rotation | Medium |
| 11 | LinkedIn Sales Navigator Lead Enrichment | Cron (daily) | LinkedIn API, HubSpot, Google Sheets | Enriches inbound leads with LinkedIn profile data including job title, company, and mutual connections | High |
| 12 | LinkedIn Recommendation Request Automator | Cron (monthly) | LinkedIn API, Gmail, Airtable | Identifies key connections for recommendation requests and sends personalized ask messages | Medium |
| 13 | LinkedIn Thought Leadership Index Tracker | Cron (weekly) | LinkedIn API, Google Sheets | Tracks thought leadership metrics including post reach, article reads, and profile search appearances | Medium |
| 14 | LinkedIn Employee Post Aggregator | Cron (daily) | LinkedIn API, Airtable, Slack | Collects and catalogs employee posts mentioning the company for advocacy reporting and amplification | Medium |
| 15 | LinkedIn Document Post Creator | Webhook | Google Docs, LinkedIn API | Converts formatted Google Docs into LinkedIn document posts (native PDF carousels) with slide-by-slide content | Medium |
| 16 | LinkedIn Comment Engagement Strategy Bot | Cron (hourly) | LinkedIn API, OpenAI, Slack | Identifies high-value posts from target accounts and generates thoughtful comment drafts for team review | Medium |
| 17 | LinkedIn Analytics Weekly Digest | Cron (weekly) | LinkedIn API, Google Sheets, Slack | Generates a weekly LinkedIn analytics digest with follower demographics, post performance, and visitor data | Medium |
| 18 | LinkedIn Content Pillar Rotator | Cron (daily) | Airtable, LinkedIn API | Ensures content variety by rotating between defined content pillars (industry insights, culture, tips, news) | Medium |
| 19 | LinkedIn Lead Gen Form to CRM Pipeline | Webhook | LinkedIn API, HubSpot, Slack | Routes LinkedIn Lead Gen Form submissions directly to CRM with enriched data and sales team notifications | High |
| 20 | LinkedIn Company Milestone Announcer | Webhook | Airtable, LinkedIn API, Canva | Publishes branded milestone announcements (employee count, revenue, awards) with automated graphic generation | Medium |
| 21 | LinkedIn InMail Campaign Tracker | Cron (daily) | LinkedIn API, Airtable, Google Sheets | Tracks InMail campaign response rates, follow-up cadences, and conversion metrics | Medium |
| 22 | LinkedIn SEO Profile Optimizer | Cron (quarterly) | LinkedIn API, OpenAI, Slack | Analyzes LinkedIn profiles against trending industry keywords and suggests optimization updates | Medium |
| 23 | LinkedIn Competitor Page Benchmarker | Cron (monthly) | LinkedIn API, HTTP Request, Google Sheets | Benchmarks company page performance against competitor pages including follower growth and engagement rates | Medium |
| 24 | LinkedIn Content Collaboration Coordinator | Webhook | Slack, LinkedIn API, Airtable | Coordinates co-authored LinkedIn posts between team members and external partners with approval workflows | Medium |
| 25 | LinkedIn Live Event Follow-Up Automator | Webhook | LinkedIn API, Gmail, HubSpot | Sends personalized follow-up messages to LinkedIn Live attendees with recording links and next step CTAs | Medium |
| 26 | LinkedIn Poll Strategy Automator | Cron (weekly) | Google Sheets, LinkedIn API, Slack | Creates and publishes strategic LinkedIn polls designed to generate engagement and gather audience insights | Low |

---

## Platform-Specific: Instagram

Workflows specifically designed for Instagram features, APIs, and visual content best practices.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | Instagram Grid Planner & Publisher | Cron (daily) | Airtable, Instagram Graph API, Canva | Plans and publishes posts to maintain a cohesive visual grid layout with alternating content types | High |
| 2 | Instagram Story Highlight Auto-Organizer | Cron (weekly) | Instagram Graph API, Airtable | Categorizes and organizes Stories into themed Highlights based on content tags and campaign periods | Medium |
| 3 | Instagram Reels Trending Audio Tracker | Cron (daily) | Instagram Graph API, Airtable, Slack | Monitors trending Reels audio tracks relevant to your niche and alerts the creative team | Medium |
| 4 | Instagram Bio Link Rotator | Cron (daily) | Instagram Graph API, Airtable | Rotates the bio link daily to match the most recent or highest-priority content or campaign | Low |
| 5 | Instagram Comment Auto-Responder | Cron (every 15 min) | Instagram Graph API, OpenAI, Airtable | Detects comments with purchase intent or common questions and responds with relevant product links or info | High |
| 6 | Instagram Collab Post Coordinator | Webhook | Slack, Instagram Graph API, Airtable | Coordinates Instagram Collab posts between brand accounts and partners with content approval workflows | Medium |
| 7 | Instagram Shopping Tag Automator | Cron (daily) | Instagram Graph API, Shopify | Ensures all product posts are properly tagged with Instagram Shopping product tags from the catalog | Medium |
| 8 | Instagram Aesthetic Consistency Checker | Webhook | Instagram Graph API, OpenAI (Vision), Slack | Analyzes new post images against the established brand aesthetic using AI vision and flags inconsistencies | High |
| 9 | Instagram Story Sticker Engagement Tracker | Cron (daily) | Instagram Graph API, Google Sheets | Tracks engagement metrics on Story stickers (polls, questions, quizzes) and reports on audience preferences | Medium |
| 10 | Instagram Reel-to-Other-Platform Distributor | Webhook | Instagram Graph API, TikTok API (HTTP), YouTube Data API, Twitter/X API | Repurposes Instagram Reels to TikTok, YouTube Shorts, and Twitter with platform-specific captions | High |
| 11 | Instagram Hashtag Set Performance Tester | Cron (weekly) | Instagram Graph API, Google Sheets | Rotates different hashtag sets across posts and measures which combinations drive the most discovery | Medium |
| 12 | Instagram User Tagging & Mention Tracker | Cron (daily) | Instagram Graph API, Airtable, Slack | Tracks all user tags and mentions in posts and stories, categorizing them for UGC and engagement | Medium |
| 13 | Instagram Broadcast Channel Content Scheduler | Cron (daily) | Google Sheets, Instagram Graph API | Schedules exclusive content distribution to Instagram Broadcast Channels for subscriber engagement | Medium |
| 14 | Instagram Saved Posts Analyzer | Cron (weekly) | Instagram Graph API, Google Sheets, Slack | Tracks which posts get the most saves (a key algorithmic signal) and identifies content patterns to replicate | Medium |
| 15 | Instagram Close Friends Story Strategy | Cron (daily) | Airtable, Instagram Graph API | Manages exclusive Close Friends Story content for VIP audience segments with special offers and previews | Medium |
| 16 | Instagram Feed Post to Story Cross-Promoter | Webhook | Instagram Graph API | Automatically creates a Story teaser whenever a new feed post is published to drive more engagement | Low |
| 17 | Instagram Location Tag Strategy Automator | Cron (daily) | Google Sheets, Instagram Graph API | Applies strategic location tags to posts based on target audience geography and local event calendars | Low |
| 18 | Instagram Carousel Performance Optimizer | Cron (weekly) | Instagram Graph API, Google Sheets, Slack | Analyzes carousel post metrics to determine optimal slide count, content order, and CTA placement | Medium |
| 19 | Instagram Creator Marketplace Opportunity Scanner | Cron (daily) | Instagram Graph API, Airtable, Slack | Scans the Instagram Creator Marketplace for collaboration opportunities matching brand criteria | Medium |
| 20 | Instagram Content Archive & Compliance Logger | Cron (daily) | Instagram Graph API, Google Drive, Airtable | Archives all published Instagram content with metadata for compliance, FTC disclosure tracking, and reporting | Medium |
| 21 | Instagram Engagement Pod Detector | Cron (weekly) | Instagram Graph API, OpenAI, Slack | Detects suspicious engagement patterns that may indicate engagement pods affecting authentic metrics | High |

---

## Platform-Specific: YouTube

Workflows specifically designed for YouTube features, the YouTube Data API, and video content management.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | YouTube Video Upload & SEO Optimizer | Webhook | Google Drive, YouTube Data API, OpenAI | Uploads videos from Google Drive, generates SEO-optimized titles, descriptions, and tags using AI | High |
| 2 | YouTube Comment Moderator | Cron (every 30 min) | YouTube Data API, OpenAI, Slack | Monitors video comments, auto-hides spam, flags negative sentiment, and surfaces valuable questions | Medium |
| 3 | YouTube Thumbnail A/B Tester | Manual trigger | YouTube Data API, Google Sheets | Rotates between thumbnail variants and tracks CTR to identify the best performer for each video | Medium |
| 4 | YouTube to Social Media Clip Extractor | Webhook | YouTube Data API, Twitter/X API, Instagram Graph API, LinkedIn API | Creates short clips from new YouTube uploads and distributes them as teasers across social platforms | High |
| 5 | YouTube Playlist Auto-Organizer | Cron (weekly) | YouTube Data API, Airtable | Automatically organizes videos into playlists based on topics, series, and popularity | Medium |
| 6 | YouTube Community Post Scheduler | Cron (daily) | Google Sheets, YouTube Data API | Schedules community tab posts including polls, images, and text updates from a content calendar | Medium |
| 7 | YouTube Subscriber Milestone Celebrator | Cron (daily) | YouTube Data API, Twitter/X API, Instagram Graph API, Canva | Detects subscriber milestones and creates celebration posts across all social channels with branded graphics | Medium |
| 8 | YouTube Video Performance Weekly Report | Cron (weekly) | YouTube Data API, Google Sheets, Slack | Generates weekly performance reports with views, watch time, CTR, and audience retention metrics | Medium |
| 9 | YouTube Shorts Repurposer from Long-Form | Webhook | YouTube Data API, OpenAI | Analyzes long-form video transcripts, identifies the best segments, and suggests Shorts with timestamps | Medium |
| 10 | YouTube End Screen & Card Optimizer | Cron (monthly) | YouTube Data API, Google Sheets | Analyzes end screen and card click-through rates and recommends optimization changes for older videos | Medium |
| 11 | YouTube Channel Audit Automator | Cron (monthly) | YouTube Data API, Google Sheets, Slack | Runs a comprehensive channel audit covering SEO, metadata consistency, playlist organization, and thumbnail quality | High |
| 12 | YouTube Premiere Promotion Sequencer | Manual trigger | YouTube Data API, Twitter/X API, Instagram Graph API, Slack | Creates a promotion sequence for YouTube Premieres with countdown posts, reminder notifications, and live alerts | Medium |
| 13 | YouTube Competitor Channel Tracker | Cron (weekly) | YouTube Data API, Google Sheets | Tracks competitor channel metrics including upload frequency, views, and subscriber growth trends | Medium |
| 14 | YouTube Caption & Subtitle Auto-Generator | Webhook | YouTube Data API, OpenAI (Whisper) | Auto-generates accurate captions and multi-language subtitles for new video uploads | High |
| 15 | YouTube Video Description Template Enforcer | Webhook | YouTube Data API, Airtable | Ensures all video descriptions follow a standard template with links, timestamps, and SEO keywords | Medium |
| 16 | YouTube Watch Time Optimization Analyzer | Cron (weekly) | YouTube Data API, Google Sheets, Slack | Analyzes audience retention curves across videos to identify patterns in where viewers drop off | Medium |

---

## Platform-Specific: TikTok, Reddit & Pinterest

Workflows specifically designed for TikTok, Reddit, and Pinterest features and APIs.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | TikTok Trending Sound Alert | Cron (daily) | TikTok API (HTTP), Slack, Airtable | Monitors trending TikTok sounds in your niche and alerts the creative team with usage ideas | Medium |
| 2 | TikTok Video Cross-Poster | Webhook | TikTok API (HTTP), Instagram Graph API, YouTube Data API | Repurposes TikTok videos to Instagram Reels and YouTube Shorts with adapted captions and hashtags | High |
| 3 | TikTok Comment Engagement Tracker | Cron (hourly) | TikTok API (HTTP), Airtable, Slack | Monitors TikTok comments for engagement opportunities, questions, and viral comment threads | Medium |
| 4 | TikTok Hashtag Challenge Tracker | Cron (daily) | TikTok API (HTTP), Google Sheets, Slack | Tracks branded hashtag challenge participation, views, and user-generated content volume | Medium |
| 5 | TikTok Creator Marketplace Scout | Cron (weekly) | TikTok API (HTTP), Airtable, Slack | Identifies high-potential TikTok creators for brand partnerships based on audience alignment and engagement | Medium |
| 6 | TikTok Analytics Weekly Report | Cron (weekly) | TikTok API (HTTP), Google Sheets, Slack | Compiles weekly TikTok performance metrics including views, likes, shares, and follower growth | Medium |
| 7 | Reddit Subreddit Monitor & Engager | Cron (every 30 min) | Reddit API, Slack, Airtable | Monitors target subreddits for brand-relevant discussions and queues appropriate engagement responses | Medium |
| 8 | Reddit AMA Scheduler & Manager | Manual trigger | Reddit API, Slack, Google Sheets | Manages Reddit AMA sessions from scheduling through question collection to organized response posting | High |
| 9 | Reddit Post Karma Tracker | Cron (daily) | Reddit API, Google Sheets | Tracks karma and engagement on brand-related Reddit posts over time for content strategy insights | Low |
| 10 | Reddit Comment Sentiment Analyzer | Cron (daily) | Reddit API, OpenAI, Airtable, Slack | Analyzes sentiment in Reddit threads mentioning your brand and categorizes common themes and complaints | Medium |
| 11 | Reddit Cross-Post Amplifier | Webhook | Reddit API, Slack | Identifies high-performing Reddit posts that could be cross-posted to relevant subreddits for broader reach | Low |
| 12 | Pinterest Pin Scheduler with Board Rotation | Cron (daily) | Google Sheets, Pinterest API | Schedules pins across boards with strategic rotation to maximize discoverability and avoid spam signals | Medium |
| 13 | Pinterest SEO Keyword Optimizer | Cron (weekly) | Pinterest API, OpenAI, Google Sheets | Optimizes pin titles, descriptions, and board names with trending Pinterest search keywords | Medium |
| 14 | Pinterest Shopping Catalog Sync | Cron (daily) | Shopify, Pinterest API | Syncs the full product catalog with Pinterest Shopping to keep prices, availability, and descriptions current | Medium |
| 15 | Pinterest Idea Pin Creator | Cron (weekly) | Canva, Pinterest API, Google Sheets | Creates and publishes multi-page Idea Pins from templates with how-to content and step-by-step guides | Medium |
| 16 | Pinterest Competitor Pin Analyzer | Cron (monthly) | Pinterest API, Google Sheets, Slack | Analyzes competitor pin performance, board strategy, and trending content themes for inspiration | Medium |
| 17 | Pinterest Seasonal Board Strategy Automator | Cron (monthly) | Pinterest API, Airtable | Creates and populates seasonal boards 45-60 days before peak search periods based on Pinterest Trends data | Medium |

---

## Contributing

To add a new workflow to this collection:

1. Create the workflow JSON file in the appropriate subcategory folder
2. Test the workflow end-to-end with real integrations
3. Add the workflow entry to the relevant table in this README
4. Include any required credential setup notes in the workflow file
5. Submit a pull request with a description of the workflow's use case

---

## License

This collection is open source. Individual workflows may reference third-party APIs subject to their own terms of service. Always review API usage limits and pricing before deploying workflows in production.
