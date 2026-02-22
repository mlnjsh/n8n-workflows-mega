# Data & Analytics Automation Workflows

A comprehensive collection of **300+ data and analytics automation workflows** built with [n8n](https://n8n.io). These workflows automate the entire data lifecycle -- from ingestion and transformation to warehousing, quality assurance, and reporting. Whether you are building ETL pipelines, orchestrating real-time data streams, or generating executive dashboards, this collection provides production-ready templates you can deploy immediately.

All workflows leverage n8n's visual workflow builder and integrate with the most widely adopted data infrastructure: PostgreSQL, MySQL, MongoDB, Redis, BigQuery, Snowflake, Redshift, Airtable, Google Sheets, Supabase, Firebase, Elasticsearch, ClickHouse, Metabase, dbt, Airbyte, and Segment.

---

## Table of Contents

1. [ETL Pipelines](#etl-pipelines)
2. [Data Warehouse](#data-warehouse)
3. [Web Scraping](#web-scraping)
4. [Business Intelligence](#business-intelligence)
5. [Data Quality](#data-quality)
6. [Real-Time Data](#real-time-data)
7. [Data Migration](#data-migration)
8. [API Data Integration](#api-data-integration)
9. [Reporting & Dashboards](#reporting--dashboards)
10. [Data Governance](#data-governance)
11. [Event Analytics](#event-analytics)

---

## ETL Pipelines

Automated extract-transform-load workflows for moving data between systems with built-in validation, error handling, and scheduling.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Daily Sales Data ETL | Cron (daily 2am) | MySQL, BigQuery | Extracts daily sales records from MySQL, normalizes currency fields, and loads into BigQuery partitioned tables | Medium |
| 2 | Multi-Source Customer Merge | Cron (daily 6am) | PostgreSQL, MongoDB, Snowflake | Pulls customer data from PostgreSQL and MongoDB, deduplicates by email, merges profiles, and loads into Snowflake | High |
| 3 | CSV Upload to Data Warehouse | Webhook | Google Sheets, BigQuery | Accepts CSV uploads via webhook, validates schema, transforms column types, and appends to BigQuery staging table | Low |
| 4 | Incremental Inventory Sync | Cron (hourly) | MySQL, Redshift | Detects changed inventory records since last run using timestamps, transforms stock levels, and upserts into Redshift | Medium |
| 5 | API Response to Parquet Converter | Cron (daily) | HTTP Request, Supabase | Fetches paginated API responses, converts nested JSON to flat schema, and stores as structured rows in Supabase | Medium |
| 6 | Log File Aggregation Pipeline | Cron (every 15 min) | FTP, Elasticsearch | Downloads rotating log files from FTP, parses structured fields, and indexes into Elasticsearch with daily rotation | Medium |
| 7 | E-commerce Order ETL | Cron (every 30 min) | Shopify API, PostgreSQL | Extracts new orders from Shopify, enriches with customer and product data, normalizes addresses, loads into PostgreSQL | Medium |
| 8 | Multi-Database Join Pipeline | Cron (daily 3am) | PostgreSQL, MySQL, BigQuery | Reads from PostgreSQL and MySQL in parallel, performs cross-database joins on shared keys, loads joined dataset to BigQuery | High |
| 9 | Stripe Payment ETL | Cron (daily 1am) | Stripe API, Snowflake | Extracts payment events from Stripe, calculates net revenue after fees and refunds, loads financial summary to Snowflake | Medium |
| 10 | SaaS Subscription ETL | Cron (daily 4am) | HTTP Request, Redshift | Pulls subscription data from multiple SaaS billing APIs, unifies schema, computes MRR and churn metrics, loads to Redshift | High |
| 11 | IoT Sensor Data ETL | Cron (every 5 min) | MQTT, ClickHouse | Subscribes to IoT sensor topics, validates reading ranges, aggregates per-device averages, and bulk inserts into ClickHouse | Medium |
| 12 | Social Media Metrics ETL | Cron (daily 7am) | Twitter API, Facebook API, BigQuery | Collects engagement metrics from social platforms, standardizes metric names across platforms, loads unified table to BigQuery | Medium |
| 13 | CRM Contact ETL | Cron (daily 5am) | HubSpot API, PostgreSQL | Extracts contacts and deals from HubSpot, maps lifecycle stages to internal categories, loads enriched records into PostgreSQL | Medium |
| 14 | Airtable to Snowflake Sync | Cron (hourly) | Airtable, Snowflake | Reads all records from Airtable bases, flattens linked record fields, handles attachments metadata, and syncs to Snowflake | Low |
| 15 | Google Analytics ETL | Cron (daily 8am) | Google Analytics API, BigQuery | Pulls session, pageview, and conversion data from GA4, transforms event parameters into columns, loads to BigQuery | Medium |
| 16 | Email Campaign Results ETL | Cron (daily 9am) | Mailchimp API, PostgreSQL | Extracts campaign send, open, click, and bounce data, calculates engagement rates, loads historical trends to PostgreSQL | Low |
| 17 | Product Catalog ETL | Cron (daily midnight) | MongoDB, Elasticsearch | Reads product catalog from MongoDB, enriches with category hierarchies, indexes searchable fields into Elasticsearch | Medium |
| 18 | Financial Transaction Reconciliation | Cron (daily 6am) | PostgreSQL, MySQL, Supabase | Pulls transactions from two sources, matches by reference numbers, flags discrepancies, stores reconciliation report in Supabase | High |
| 19 | Weather Data ETL | Cron (every 6 hours) | OpenWeather API, ClickHouse | Fetches weather forecasts and actuals for tracked locations, computes forecast accuracy, loads time-series data to ClickHouse | Low |
| 20 | Survey Response Pipeline | Webhook | Typeform, Google Sheets, BigQuery | Receives survey completions via webhook, scores NPS and satisfaction, stores raw in Sheets and aggregated in BigQuery | Medium |
| 21 | Ad Spend Consolidation ETL | Cron (daily 10am) | Google Ads API, Facebook Ads API, Redshift | Collects spend data across ad platforms, normalizes to unified cost model with CPC and CPM metrics, loads to Redshift | High |
| 22 | Warehouse Shipping ETL | Cron (every 30 min) | REST API, PostgreSQL | Pulls shipping status updates from warehouse management system, computes delivery time estimates, updates PostgreSQL tracking table | Medium |
| 23 | Healthcare Claims ETL | Cron (daily 3am) | SFTP, Snowflake | Downloads daily claims files from SFTP, parses fixed-width records, validates against code tables, loads to Snowflake | High |
| 24 | Clickstream Event ETL | Cron (every 10 min) | Segment, ClickHouse | Reads raw clickstream events from Segment, sessionizes by user, enriches with UTM parameters, loads session data to ClickHouse | High |
| 25 | Employee Payroll ETL | Cron (bi-weekly) | ADP API, PostgreSQL | Extracts payroll run data, anonymizes personal identifiers, computes departmental cost allocations, loads to PostgreSQL | Medium |
| 26 | Real Estate Listing ETL | Cron (daily 6am) | HTTP Request, Supabase | Scrapes real estate listing feeds, normalizes price and property attributes, geocodes addresses, stores in Supabase | Medium |
| 27 | GitHub Repository Metrics ETL | Cron (daily midnight) | GitHub API, BigQuery | Pulls stars, forks, issues, and PR data for tracked repos, computes velocity metrics, loads time-series to BigQuery | Low |
| 28 | Change Data Capture Pipeline | Cron (every 5 min) | PostgreSQL (WAL), Redshift | Monitors PostgreSQL write-ahead log for changes, transforms CDC events into dimension updates, applies SCD Type 2 in Redshift | High |
| 29 | XML Feed Transformation ETL | Cron (daily) | HTTP Request, PostgreSQL | Downloads XML product feeds, transforms nested XML to flat relational structure, validates required fields, loads to PostgreSQL | Medium |
| 30 | Marketing Attribution ETL | Cron (daily 4am) | Google Analytics, Salesforce API, Snowflake | Combines web analytics with CRM conversion data, computes multi-touch attribution across channels, loads results to Snowflake | High |
| 31 | Support Ticket ETL | Cron (hourly) | Zendesk API, BigQuery | Extracts ticket lifecycle events, computes resolution times and SLA compliance, loads agent performance data to BigQuery | Medium |
| 32 | Inventory Forecasting Data Prep | Cron (weekly) | MySQL, MongoDB, Supabase | Aggregates historical sales velocity, seasonality indices, and stock levels, prepares feature matrices for ML forecasting in Supabase | High |
| 33 | Error Log Classification ETL | Cron (every 15 min) | Elasticsearch, PostgreSQL | Reads application error logs from Elasticsearch, classifies error types with regex patterns, stores categorized summaries in PostgreSQL | Medium |
| 34 | Exchange Rate ETL | Cron (daily 9am) | Fixer.io API, Redis, BigQuery | Fetches daily exchange rates, caches in Redis for real-time lookups, loads historical rates to BigQuery for trend analysis | Low |
| 35 | Podcast Analytics ETL | Cron (daily) | Spotify API, Apple Podcasts API, PostgreSQL | Collects download and listener data from podcast platforms, unifies metrics, computes episode performance scores, loads to PostgreSQL | Medium |
| 36 | Supply Chain ETL | Cron (every 2 hours) | SAP API, Snowflake | Extracts purchase orders, shipments, and receipts from SAP, computes lead times and fill rates, loads KPIs to Snowflake | High |
| 37 | Mobile App Event ETL | Cron (hourly) | Firebase, BigQuery | Reads app events from Firebase, enriches with device and geo data, sessionizes user journeys, loads analysis-ready data to BigQuery | Medium |
| 38 | Legal Document Metadata ETL | Cron (daily) | SharePoint API, PostgreSQL | Scans legal document repositories, extracts metadata (dates, parties, types), builds searchable index in PostgreSQL | Medium |
| 39 | A/B Test Results ETL | Webhook | HTTP Request, Snowflake | Receives experiment completion signals, pulls variant data, computes statistical significance and confidence intervals, stores in Snowflake | High |
| 40 | Subscription Revenue ETL | Cron (daily 2am) | Chargebee API, BigQuery | Extracts subscription events, computes cohort-level MRR, expansion, contraction, and churn revenue, loads to BigQuery | Medium |
| 41 | Data Lake Compaction Pipeline | Cron (weekly) | S3 API, Redshift Spectrum | Identifies fragmented small files in S3 data lake, merges into optimally-sized partitions, updates Redshift Spectrum external tables | High |
| 42 | Geospatial Data ETL | Cron (daily) | GeoJSON API, PostGIS (PostgreSQL) | Fetches geospatial boundary data, transforms coordinates to standard projections, loads polygons and points into PostGIS tables | Medium |

---

## Data Warehouse

Workflows for managing data warehouse operations including schema management, data loading, optimization, and maintenance.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Snowflake Schema Builder | Webhook | Snowflake, Airtable | Reads schema definitions from Airtable, generates and executes DDL statements in Snowflake, logs schema version history | High |
| 2 | BigQuery Partition Manager | Cron (daily midnight) | BigQuery | Scans tables for partition expiry, drops old partitions beyond retention policy, logs freed storage and cost savings | Medium |
| 3 | Redshift Vacuum and Analyze | Cron (weekly Sunday 2am) | Redshift | Identifies tables needing vacuum based on unsorted row percentage, runs vacuum and analyze, reports reclaimed space | Medium |
| 4 | dbt Run Orchestrator | Cron (daily 5am) | dbt Cloud API, Slack | Triggers dbt Cloud job runs, monitors execution status, sends success or failure notifications with model-level details to Slack | Medium |
| 5 | Snowflake Cost Monitor | Cron (daily 8am) | Snowflake, Google Sheets | Queries Snowflake credit usage by warehouse and user, computes daily and monthly burn rates, updates cost tracking spreadsheet | Low |
| 6 | BigQuery Materialized View Refresher | Cron (every 4 hours) | BigQuery | Identifies stale materialized views, triggers refresh operations in dependency order, monitors for query failures | Medium |
| 7 | Data Warehouse User Access Audit | Cron (weekly) | Snowflake, PostgreSQL | Exports user roles, privileges, and login history from Snowflake, stores audit trail in PostgreSQL compliance database | Medium |
| 8 | Redshift Spectrum External Table Sync | Cron (daily) | S3 API, Redshift | Scans S3 prefixes for new data partitions, generates ALTER TABLE ADD PARTITION statements, executes in Redshift Spectrum | Medium |
| 9 | ClickHouse Table Optimization | Cron (daily 3am) | ClickHouse | Identifies tables with excessive parts, runs OPTIMIZE TABLE FINAL on fragmented tables, monitors merge progress | Medium |
| 10 | Snowflake Warehouse Auto-Scaler | Cron (every 10 min) | Snowflake | Monitors query queue depth and execution times, scales warehouse size up during peak and down during idle periods | High |
| 11 | BigQuery Slot Utilization Report | Cron (daily 9am) | BigQuery, Google Sheets | Analyzes slot utilization across projects, identifies underutilized reservations and peak periods, exports to Sheets | Low |
| 12 | dbt Test Failure Alerter | Webhook | dbt Cloud API, Slack, PagerDuty | Receives dbt Cloud webhook on test failures, extracts failing test details and affected models, routes alerts by severity | Medium |
| 13 | Snowflake Time Travel Cleanup | Cron (weekly) | Snowflake | Reviews tables with extended time travel retention, identifies candidates for reduction, reclaims storage costs | Low |
| 14 | Cross-Warehouse Data Validator | Cron (daily 7am) | BigQuery, Snowflake, Supabase | Runs identical aggregation queries across warehouses, compares row counts and checksums, flags sync discrepancies in Supabase | High |
| 15 | Redshift WLM Queue Monitor | Cron (every 5 min) | Redshift, Slack | Checks workload management queue depths, identifies blocked queries, alerts when queue wait times exceed thresholds | Medium |
| 16 | BigQuery Dataset Cloner | Webhook | BigQuery | Clones specified BigQuery datasets to staging environments for testing, applies row-level sampling for large tables | Medium |
| 17 | Snowflake Data Sharing Manager | Webhook | Snowflake, Airtable | Reads sharing configurations from Airtable, creates and updates Snowflake secure shares with consumer accounts, logs access grants | High |
| 18 | Warehouse Table Lineage Tracker | Cron (daily) | Snowflake, PostgreSQL | Parses query history to extract table dependencies, builds lineage graph, stores relationships in PostgreSQL metadata catalog | High |
| 19 | BigQuery Streaming Insert Monitor | Cron (every 5 min) | BigQuery, Slack | Monitors streaming buffer sizes across tables, alerts when buffers approach limits, tracks insert error rates | Medium |
| 20 | ClickHouse Replica Lag Monitor | Cron (every minute) | ClickHouse, PagerDuty | Checks replication lag across ClickHouse cluster nodes, pages on-call when lag exceeds defined SLA thresholds | Medium |
| 21 | Snowflake Query Performance Analyzer | Cron (daily) | Snowflake, Google Sheets | Identifies slowest queries, analyzes execution plans for common anti-patterns, generates optimization recommendations in Sheets | Medium |
| 22 | Data Warehouse Capacity Planner | Cron (monthly) | BigQuery, Snowflake, Google Sheets | Projects storage growth based on historical trends, estimates future costs, produces capacity planning report | Medium |
| 23 | Redshift Distribution Key Advisor | Cron (weekly) | Redshift, Slack | Analyzes query patterns and table join frequencies, recommends optimal distribution keys, sends weekly advisory to Slack | High |
| 24 | Snowflake Tag-Based Masking Policy | Webhook | Snowflake, Airtable | Reads column classification tags from Airtable, applies dynamic data masking policies in Snowflake based on sensitivity levels | High |
| 25 | BigQuery BI Engine Reservation Manager | Cron (daily) | BigQuery, Google Sheets | Reviews BI Engine acceleration usage, adjusts reservation sizes based on query patterns, logs utilization metrics to Sheets | Medium |
| 26 | Warehouse Freshness SLA Monitor | Cron (every 30 min) | Snowflake, BigQuery, Slack | Checks data freshness of critical tables against defined SLAs, alerts data engineering when tables are stale | Medium |
| 27 | dbt Model Documentation Generator | Cron (weekly) | dbt Cloud API, Supabase | Pulls model and column descriptions from dbt manifest, generates browsable documentation metadata, stores in Supabase | Medium |
| 28 | ClickHouse Dictionary Refresher | Cron (hourly) | ClickHouse, PostgreSQL | Syncs lookup dictionaries in ClickHouse from PostgreSQL source tables, validates record counts after refresh | Low |
| 29 | Snowflake Resource Monitor Alerter | Cron (every 15 min) | Snowflake, Slack | Checks resource monitor credit thresholds, sends graduated alerts at 50%, 75%, and 90% consumption levels | Low |
| 30 | BigQuery Scheduled Query Watchdog | Cron (hourly) | BigQuery, Slack | Monitors scheduled query execution history, detects failures and timeout patterns, sends consolidated status digest | Medium |
| 31 | Multi-Warehouse Cost Comparison | Cron (monthly) | BigQuery, Snowflake, Redshift, Google Sheets | Compiles compute and storage costs across all warehouse platforms, generates comparative cost analysis spreadsheet | Medium |

---

## Web Scraping

Automated workflows for extracting, parsing, and storing data from websites, APIs, and online sources.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Competitor Price Monitor | Cron (every 6 hours) | HTTP Request, PostgreSQL, Slack | Scrapes product prices from competitor websites, compares against own pricing, alerts on significant changes via Slack | Medium |
| 2 | Job Listing Aggregator | Cron (daily 8am) | HTTP Request, Supabase | Scrapes job postings from multiple career sites, extracts titles, companies, salaries, and requirements, stores in Supabase | Medium |
| 3 | News Article Collector | Cron (every 2 hours) | HTTP Request, MongoDB, Slack | Monitors news sites and RSS feeds for keyword matches, extracts article content and metadata, stores in MongoDB | Medium |
| 4 | E-commerce Product Catalog Scraper | Cron (weekly) | HTTP Request, PostgreSQL | Crawls product category pages, extracts specs, images, reviews, and pricing, maintains product comparison database | High |
| 5 | Real Estate Listing Tracker | Cron (daily) | HTTP Request, Supabase, Email | Scrapes property listings from real estate portals, detects new listings matching criteria, sends email alerts with details | Medium |
| 6 | Social Media Profile Scraper | Cron (daily) | HTTP Request, Airtable | Collects public profile data and posting frequency from social platforms, builds influencer database in Airtable | Medium |
| 7 | Government Data Portal Scraper | Cron (weekly) | HTTP Request, BigQuery | Downloads datasets from open government data portals, parses various formats (CSV, JSON, XML), loads to BigQuery | Medium |
| 8 | Academic Paper Metadata Collector | Cron (daily) | HTTP Request, PostgreSQL | Scrapes paper titles, abstracts, authors, and citations from academic databases, builds research literature index | Medium |
| 9 | App Store Review Scraper | Cron (daily) | HTTP Request, MongoDB, Slack | Collects new app reviews from iOS and Android stores, extracts ratings and sentiment keywords, alerts on negative trends | Medium |
| 10 | Flight Price Tracker | Cron (every 4 hours) | HTTP Request, Redis, Supabase | Monitors flight prices for defined routes, caches current prices in Redis, stores historical trends in Supabase | Medium |
| 11 | Patent Filing Monitor | Cron (weekly) | HTTP Request, PostgreSQL | Scrapes patent databases for new filings in specified technology domains, extracts claims and assignee data | Medium |
| 12 | Cryptocurrency Exchange Rate Scraper | Cron (every 5 min) | HTTP Request, ClickHouse | Collects bid/ask prices from multiple crypto exchanges, computes cross-exchange arbitrage spreads, stores in ClickHouse | Medium |
| 13 | Restaurant Menu Aggregator | Cron (weekly) | HTTP Request, MongoDB | Scrapes restaurant menus from delivery platforms, normalizes item names and prices, builds cross-platform comparison database | Medium |
| 14 | Weather Forecast Scraper | Cron (every 3 hours) | HTTP Request, ClickHouse | Collects multi-day forecasts from weather services, stores predictions for later accuracy analysis in ClickHouse | Low |
| 15 | Stock Earnings Report Collector | Cron (daily 6pm) | HTTP Request, PostgreSQL | Scrapes quarterly earnings data from financial sites, extracts EPS, revenue, and guidance, stores for fundamental analysis | Medium |
| 16 | Event Listing Aggregator | Cron (daily) | HTTP Request, Supabase, Google Calendar | Collects event listings from ticketing platforms, filters by location and category, syncs relevant events to Google Calendar | Medium |
| 17 | Product Review Sentiment Tracker | Cron (daily) | HTTP Request, MongoDB, Google Sheets | Scrapes product reviews from multiple retailers, scores sentiment, tracks rating trends over time in Google Sheets | Medium |
| 18 | Domain Expiry Monitor | Cron (daily) | WHOIS API, Slack, Airtable | Checks WHOIS data for tracked domains, alerts 30/60/90 days before expiry, maintains domain portfolio in Airtable | Low |
| 19 | Regulatory Filing Scraper | Cron (daily 7am) | HTTP Request, PostgreSQL | Monitors SEC EDGAR and similar portals for new regulatory filings from tracked entities, stores filing metadata | Medium |
| 20 | Conference Schedule Scraper | Cron (daily) | HTTP Request, Airtable | Scrapes tech conference websites for session schedules, speaker bios, and topics, builds conference planning database | Low |
| 21 | Scholarship Database Builder | Cron (weekly) | HTTP Request, Supabase | Crawls scholarship listing websites, extracts eligibility criteria, deadlines, and amounts, maintains searchable database | Medium |
| 22 | Podcast Directory Scraper | Cron (weekly) | HTTP Request, PostgreSQL | Collects podcast metadata from directories, extracts episode counts, ratings, categories, and update frequency | Low |
| 23 | Forum Discussion Monitor | Cron (every 2 hours) | HTTP Request, Elasticsearch | Monitors technical forums for threads mentioning specified products or topics, indexes discussions for search | Medium |
| 24 | Sitemap Change Detector | Cron (daily) | HTTP Request, Supabase, Slack | Downloads and parses XML sitemaps from tracked websites, detects new and removed pages, notifies via Slack | Low |
| 25 | Hotel Rate Scraper | Cron (every 8 hours) | HTTP Request, PostgreSQL | Collects room rates from hotel booking platforms for tracked properties and dates, stores for price trend analysis | Medium |
| 26 | GitHub Trending Scraper | Cron (daily 10am) | HTTP Request, Airtable, Slack | Scrapes GitHub trending repos across languages, tracks multi-day trending patterns, shares notable discoveries on Slack | Low |
| 27 | Public API Directory Scraper | Cron (weekly) | HTTP Request, Supabase | Collects data from public API directories, categorizes by type and auth method, maintains developer resource database | Low |
| 28 | Online Course Price Tracker | Cron (daily) | HTTP Request, Airtable | Monitors course prices on Udemy, Coursera, and similar platforms, detects sales and price drops, updates tracking sheet | Low |
| 29 | Sports Scores and Stats Scraper | Cron (every 30 min) | HTTP Request, ClickHouse | Collects live scores, player stats, and standings from sports data sites, stores time-series data for analysis | Medium |
| 30 | Tech Stack Detector | Webhook | HTTP Request, Supabase | Analyzes websites to detect technology stack (frameworks, CDN, analytics), builds competitive technology landscape database | Medium |
| 31 | Government Contract Scraper | Cron (daily) | HTTP Request, PostgreSQL | Monitors government procurement portals for new contract opportunities matching specified NAICS codes and keywords | Medium |
| 32 | Book Price Comparison Scraper | Cron (daily) | HTTP Request, Airtable | Collects book prices from multiple online bookstores by ISBN, identifies cheapest option and price history trends | Low |

---

## Business Intelligence

Workflows that power analytics dashboards, KPI tracking, executive reporting, and data-driven decision making.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Executive KPI Dashboard Feeder | Cron (daily 7am) | BigQuery, Metabase, Slack | Computes daily KPIs (revenue, users, churn), loads to Metabase source tables, sends morning summary to executive Slack channel | Medium |
| 2 | Cohort Analysis Automation | Cron (weekly Monday) | Snowflake, Google Sheets | Generates weekly user cohort retention matrices, computes period-over-period changes, exports analysis to Google Sheets | High |
| 3 | Revenue Forecasting Pipeline | Cron (monthly 1st) | PostgreSQL, BigQuery, Google Sheets | Pulls historical revenue data, applies moving average and seasonal decomposition, generates next-quarter forecast in Sheets | High |
| 4 | Funnel Conversion Tracker | Cron (daily) | Segment, BigQuery, Metabase | Computes step-by-step funnel conversion rates from Segment events, identifies biggest drop-off points, updates Metabase dashboard | Medium |
| 5 | Customer Lifetime Value Calculator | Cron (weekly) | PostgreSQL, Snowflake | Computes CLV per customer using purchase history and churn probability, segments customers into value tiers in Snowflake | High |
| 6 | Metabase Alert Dispatcher | Cron (every 30 min) | Metabase API, Slack, Email | Polls Metabase alert states, dispatches triggered alerts to appropriate Slack channels and email distribution lists | Low |
| 7 | Weekly Business Review Generator | Cron (weekly Friday 4pm) | BigQuery, Google Slides API | Compiles weekly metrics, generates trend charts, and auto-populates a Google Slides deck for weekly business review meetings | High |
| 8 | Product Usage Analytics | Cron (daily) | Firebase, BigQuery | Aggregates product feature usage counts and session durations from Firebase, computes feature adoption curves in BigQuery | Medium |
| 9 | Market Basket Analysis | Cron (weekly) | PostgreSQL, Supabase | Analyzes purchase co-occurrence patterns to identify frequently bought-together products, stores association rules in Supabase | High |
| 10 | Churn Risk Scoring | Cron (daily) | Snowflake, PostgreSQL, Slack | Computes churn risk scores based on usage decline, support tickets, and billing patterns, alerts CSM team of high-risk accounts | High |
| 11 | Geographic Sales Heatmap Data | Cron (daily) | BigQuery, Supabase | Aggregates sales by postal code, computes regional growth rates, prepares geospatial dataset for heatmap visualization | Medium |
| 12 | Marketing Channel ROI Calculator | Cron (weekly) | Google Ads API, Facebook Ads API, BigQuery | Combines ad spend with attributed conversions, computes ROAS and CAC per channel, stores in BigQuery for trending | Medium |
| 13 | Customer Segmentation Refresher | Cron (weekly) | Snowflake, Airtable | Applies RFM (recency, frequency, monetary) scoring to customer base, updates segment labels in Airtable CRM integration | Medium |
| 14 | NPS Score Trend Analyzer | Cron (daily) | Typeform, PostgreSQL, Slack | Collects NPS responses, computes rolling 30/60/90-day scores, detects statistically significant trend changes, alerts on Slack | Medium |
| 15 | Inventory Turnover Analyzer | Cron (weekly) | MySQL, Google Sheets | Calculates inventory turnover ratios by product category, identifies slow-moving and dead stock, exports analysis to Sheets | Medium |
| 16 | SaaS Unit Economics Tracker | Cron (monthly) | Stripe API, Snowflake, Google Sheets | Computes CAC, LTV, LTV:CAC ratio, payback period, and gross margin per plan tier, maintains historical trends | High |
| 17 | Employee Productivity Metrics | Cron (weekly) | Jira API, PostgreSQL, Metabase | Aggregates sprint velocity, cycle time, and throughput per team, loads metrics to PostgreSQL for Metabase dashboards | Medium |
| 18 | Website Performance BI | Cron (daily) | Google Analytics API, BigQuery | Tracks core web vitals, bounce rates, and conversion rates by landing page, computes SEO impact scores in BigQuery | Medium |
| 19 | Subscription Plan Comparison | Cron (monthly) | PostgreSQL, Google Sheets | Analyzes user distribution across subscription plans, models revenue impact of pricing changes, exports scenario analysis | Medium |
| 20 | Support SLA Compliance Dashboard | Cron (hourly) | Zendesk API, Metabase, Slack | Tracks real-time SLA compliance rates by priority level, updates Metabase dashboard, alerts when compliance drops below target | Medium |
| 21 | Sales Pipeline Velocity Tracker | Cron (daily) | Salesforce API, BigQuery | Measures deal velocity through pipeline stages, identifies bottleneck stages, computes win rate by source and rep | Medium |
| 22 | Content Performance Analytics | Cron (daily) | Google Analytics, Airtable | Tracks page views, time on page, and conversion rates per content piece, ranks content by engagement score in Airtable | Low |
| 23 | Competitive Pricing Intelligence | Cron (daily) | HTTP Request, PostgreSQL, Metabase | Aggregates competitor price data, computes price positioning indices, feeds competitive pricing dashboard in Metabase | Medium |
| 24 | Financial Ratio Calculator | Cron (quarterly) | PostgreSQL, Google Sheets | Computes key financial ratios (current ratio, debt-to-equity, profit margin) from accounting data, exports to Sheets | Medium |
| 25 | Customer Health Score | Cron (daily) | Snowflake, HubSpot API | Combines product usage, support interactions, billing data, and NPS to compute composite customer health scores, syncs to HubSpot | High |
| 26 | Email Marketing Benchmarks | Cron (weekly) | Mailchimp API, Google Sheets | Computes industry benchmark comparisons for open rates, click rates, and unsubscribe rates, generates weekly benchmark report | Low |
| 27 | Warehouse Operational BI | Cron (daily) | MySQL, Metabase | Tracks order fulfillment speed, pick accuracy, and shipping costs, computes warehouse efficiency KPIs for Metabase | Medium |
| 28 | Mobile App Engagement Scoring | Cron (daily) | Firebase, BigQuery | Computes daily and weekly active user ratios, feature stickiness scores, and session depth metrics in BigQuery | Medium |
| 29 | Vendor Performance Scorecard | Cron (monthly) | PostgreSQL, Airtable | Evaluates supplier delivery times, defect rates, and pricing competitiveness, generates monthly vendor scorecards | Medium |
| 30 | Customer Journey Mapping | Cron (weekly) | Segment, BigQuery | Maps multi-touchpoint customer journeys from acquisition to conversion, identifies optimal path-to-purchase patterns | High |
| 31 | Revenue Attribution Model | Cron (monthly) | BigQuery, Google Sheets | Implements linear, time-decay, and position-based attribution models on marketing touches, compares model outputs | High |

---

## Data Quality

Workflows for monitoring, validating, and improving data quality across your data infrastructure.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Schema Drift Detector | Cron (daily 6am) | PostgreSQL, Snowflake, Slack | Compares current table schemas against stored baselines, detects added, removed, or changed columns, alerts on drift | Medium |
| 2 | Null Value Monitor | Cron (daily) | BigQuery, Slack | Scans critical columns for unexpected null percentages exceeding thresholds, sends data quality alerts with affected tables | Low |
| 3 | Duplicate Record Finder | Cron (weekly) | PostgreSQL, Google Sheets | Identifies duplicate records across key tables using fuzzy matching on name and email fields, exports duplicates to Sheets | Medium |
| 4 | Referential Integrity Checker | Cron (daily 5am) | Snowflake, Slack | Validates foreign key relationships across tables, identifies orphaned records and missing references, alerts on violations | Medium |
| 5 | Data Freshness Monitor | Cron (every 15 min) | BigQuery, Snowflake, PagerDuty | Checks max timestamps of critical tables against expected update intervals, pages on-call when data goes stale | Medium |
| 6 | Row Count Anomaly Detector | Cron (daily 7am) | PostgreSQL, Slack | Compares daily row counts against rolling averages, detects significant deviations suggesting load failures or duplications | Medium |
| 7 | Email Format Validator | Cron (weekly) | MySQL, Airtable | Scans email columns for invalid formats, common typos, and disposable domains, exports invalid records for cleanup | Low |
| 8 | Address Standardization Pipeline | Cron (weekly) | PostgreSQL, Google Maps API | Validates and standardizes postal addresses against geocoding API, flags undeliverable addresses, updates corrected records | Medium |
| 9 | dbt Test Results Dashboard | Webhook | dbt Cloud API, Supabase, Metabase | Receives dbt test results via webhook, stores historical pass/fail rates, feeds data quality trend dashboard in Metabase | Medium |
| 10 | Cross-System Data Consistency | Cron (daily 4am) | PostgreSQL, MongoDB, Slack | Compares matching records across operational and analytical databases, flags count and value mismatches between systems | High |
| 11 | Phone Number Validator | Cron (weekly) | PostgreSQL, Supabase | Validates phone number formats against country-specific patterns, classifies as mobile or landline, flags invalid entries | Low |
| 12 | Currency and Unit Consistency | Cron (daily) | BigQuery, Slack | Scans financial columns for mixed currency formats and unit inconsistencies, reports tables needing standardization | Low |
| 13 | Date Range Validator | Cron (daily) | Snowflake, Slack | Checks date columns for future dates, impossibly old dates, and logical inconsistencies like end-before-start patterns | Low |
| 14 | Data Type Mismatch Detector | Cron (weekly) | PostgreSQL, Google Sheets | Scans string columns for data that should be numeric, date, or boolean types, recommends schema type corrections | Medium |
| 15 | PII Exposure Scanner | Cron (daily 3am) | Snowflake, Slack, Airtable | Scans non-PII tables for patterns matching SSN, credit card, and email formats, alerts on potential PII leakage | High |
| 16 | Statistical Distribution Monitor | Cron (daily) | BigQuery, Supabase | Computes statistical distributions of numeric columns, detects shifts in mean, variance, and outlier frequency over time | High |
| 17 | Enum Value Validator | Cron (daily) | PostgreSQL, Slack | Checks categorical columns against approved value lists, identifies new unexpected values suggesting upstream changes | Low |
| 18 | Data Completeness Scorecard | Cron (weekly) | Snowflake, Google Sheets | Scores each table and column on completeness (non-null percentage), tracks improvement trends, generates weekly scorecard | Medium |
| 19 | Geolocation Data Validator | Cron (weekly) | PostgreSQL, Supabase | Validates latitude and longitude values are within valid ranges and match expected countries, flags impossible coordinates | Low |
| 20 | Revenue Data Reconciliation | Cron (daily 8am) | Stripe API, PostgreSQL, Slack | Compares internal revenue records with Stripe payment data, identifies discrepancies in amounts and transaction counts | High |
| 21 | Timestamp Timezone Consistency | Cron (daily) | BigQuery, Slack | Detects mixed timezone formats in timestamp columns, identifies UTC offset inconsistencies across related tables | Medium |
| 22 | String Length Anomaly Detector | Cron (weekly) | PostgreSQL, Slack | Monitors string column length distributions, detects unusually long or truncated values suggesting data quality issues | Low |
| 23 | Data Quality Score Aggregator | Cron (daily 9am) | Supabase, Metabase, Slack | Aggregates all quality check results into composite table-level and database-level quality scores, updates Metabase dashboard | Medium |
| 24 | Historical Data Backfill Validator | Webhook | BigQuery, Slack | After backfill operations, validates row counts, date ranges, and aggregate values match expectations before promotion | Medium |
| 25 | Machine Learning Feature Validator | Cron (daily) | Snowflake, Slack | Validates ML feature tables for null rates, cardinality, range, and distribution against training data baseline statistics | High |
| 26 | JSON Schema Validator | Cron (daily) | MongoDB, Slack | Validates documents in MongoDB collections against expected JSON schemas, reports structural violations and new fields | Medium |

---

## Real-Time Data

Workflows for processing streaming data, event-driven pipelines, and low-latency data delivery.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Webhook Event Router | Webhook | Redis, PostgreSQL, ClickHouse | Receives high-volume webhook events, validates signatures, routes to Redis queue for real-time and ClickHouse for analytics | Medium |
| 2 | Live User Activity Tracker | Webhook | Segment, Redis, Supabase | Processes user activity events in real time, maintains active user count in Redis, stores session data in Supabase | Medium |
| 3 | Real-Time Inventory Updater | Webhook | Shopify Webhook, Redis, MySQL | Processes order and restock events, maintains real-time stock levels in Redis, persists changes to MySQL | Medium |
| 4 | Payment Fraud Detector | Webhook | Stripe Webhook, Redis, Slack | Evaluates incoming payments against velocity rules and risk patterns in real time, flags suspicious transactions | High |
| 5 | Live Price Ticker Pipeline | Cron (every 1 min) | HTTP Request, Redis, ClickHouse | Fetches live asset prices from exchange APIs, caches latest prices in Redis, stores tick data in ClickHouse | Medium |
| 6 | Real-Time Notification Dispatcher | Webhook | Redis, Firebase Cloud Messaging | Receives notification trigger events, deduplicates within time window using Redis, dispatches push notifications via FCM | Medium |
| 7 | Stream Processing Error Handler | Webhook | Kafka REST, Slack, PostgreSQL | Monitors stream processing dead letter queues, classifies error types, alerts engineering, and stores error logs | High |
| 8 | Live Chat Sentiment Monitor | Webhook | HTTP Request, Redis, Slack | Analyzes incoming support chat messages for negative sentiment in real time, escalates angry customers to senior agents | Medium |
| 9 | IoT Device Health Monitor | Webhook | MQTT, Redis, ClickHouse, PagerDuty | Processes device heartbeat signals, detects missed heartbeats using Redis TTLs, pages ops team on device failures | High |
| 10 | Real-Time Order Status Updater | Webhook | Shipping API Webhook, Supabase, Firebase | Processes shipping status change events, updates order status in Supabase, pushes updates to customer app via Firebase | Medium |
| 11 | Live Conversion Tracking | Webhook | Segment, Redis, BigQuery | Captures conversion events in real time, computes running conversion rates in Redis, batches to BigQuery for reporting | Medium |
| 12 | Real-Time Search Index Updater | Webhook | PostgreSQL Notify, Elasticsearch | Listens for database change notifications, transforms changed records, and updates Elasticsearch search index within seconds | Medium |
| 13 | Streaming Data Deduplication | Webhook | Redis, ClickHouse | Deduplicates incoming event streams using Redis bloom filters, ensures exactly-once processing to ClickHouse | High |
| 14 | Live Error Rate Calculator | Cron (every 1 min) | Elasticsearch, Redis, Slack | Computes rolling error rates from application logs, maintains rate in Redis, alerts when exceeding SLA thresholds | Medium |
| 15 | Real-Time A/B Test Assignment | Webhook | Redis, Supabase | Assigns users to experiment variants in real time using consistent hashing in Redis, logs assignments to Supabase | Medium |
| 16 | WebSocket Event Processor | Webhook | HTTP Request, Redis, PostgreSQL | Processes events from WebSocket connections, debounces rapid-fire events, persists meaningful state changes to PostgreSQL | Medium |
| 17 | Streaming Aggregation Window | Cron (every 1 min) | Redis, ClickHouse | Maintains tumbling and sliding window aggregations in Redis, flushes completed windows as summary rows to ClickHouse | High |
| 18 | Live Campaign Spend Tracker | Cron (every 5 min) | Google Ads API, Facebook Ads API, Redis, Slack | Polls ad platform APIs for current-day spend, computes real-time burn rate against daily budget, alerts on overspend risk | Medium |
| 19 | Real-Time Geofence Trigger | Webhook | HTTP Request, Redis, PostgreSQL | Evaluates incoming device locations against defined geofences, triggers entry and exit events, logs to PostgreSQL | High |
| 20 | Event Stream Data Quality Gate | Webhook | Redis, Slack | Validates incoming events against schema in real time, rejects malformed events, accumulates quality metrics in Redis | Medium |
| 21 | Streaming CDC to Analytics | Webhook | PostgreSQL, ClickHouse | Captures change data events from PostgreSQL logical replication, transforms to analytical format, loads to ClickHouse in near-real-time | High |
| 22 | Real-Time Feature Store Updater | Webhook | Redis, PostgreSQL | Computes ML features from incoming events in real time, maintains feature vectors in Redis for online serving, persists to PostgreSQL | High |
| 23 | Live Dashboard Data Pump | Cron (every 30 sec) | Redis, Supabase Realtime | Aggregates key metrics from Redis, pushes updates to Supabase Realtime channels for live dashboard consumption | Medium |
| 24 | Real-Time Rate Limiter Monitor | Cron (every 1 min) | Redis, Slack | Tracks API rate limit consumption across services, projects exhaustion times, pre-alerts before limits are hit | Low |
| 25 | Streaming Log Anomaly Detector | Cron (every 5 min) | Elasticsearch, Redis, PagerDuty | Analyzes recent log volumes and error patterns against baselines, detects anomalous spikes, triggers incident alerts | High |
| 26 | Live Bidding Data Processor | Webhook | HTTP Request, Redis, ClickHouse | Processes real-time auction bid events, maintains current highest bid in Redis, stores bid history in ClickHouse for analytics | Medium |

---

## Data Migration

Workflows for migrating data between systems, platforms, and formats with validation and rollback capabilities.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | MySQL to PostgreSQL Migration | Manual/Webhook | MySQL, PostgreSQL | Migrates tables from MySQL to PostgreSQL with data type mapping, foreign key recreation, and index rebuilding | High |
| 2 | MongoDB to Snowflake Migration | Manual/Webhook | MongoDB, Snowflake | Flattens MongoDB document collections into relational tables, handles nested arrays and embedded documents, loads to Snowflake | High |
| 3 | Airtable to PostgreSQL Migration | Manual/Webhook | Airtable, PostgreSQL | Exports all Airtable bases with linked records, formula fields, and attachments metadata, creates normalized PostgreSQL schema | Medium |
| 4 | Google Sheets to Supabase Migration | Manual/Webhook | Google Sheets, Supabase | Reads all worksheets from Google Sheets, infers column types, creates Supabase tables, loads data with type validation | Low |
| 5 | Legacy CSV to Data Warehouse | Webhook | FTP, BigQuery | Reads historical CSV files from FTP archive, handles inconsistent formats across time periods, loads to BigQuery with lineage | Medium |
| 6 | Redshift to BigQuery Migration | Manual/Webhook | Redshift, BigQuery | Extracts table definitions and data from Redshift, maps Redshift-specific types to BigQuery equivalents, transfers data | High |
| 7 | Firebase to Supabase Migration | Manual/Webhook | Firebase Realtime DB, Supabase | Exports Firebase collections, converts NoSQL document structure to relational schema, migrates authentication users | High |
| 8 | On-Premise SQL Server to Cloud | Manual/Webhook | HTTP Request, Snowflake | Extracts data from on-premise SQL Server via secure API bridge, applies schema transformations, loads to Snowflake | High |
| 9 | Elasticsearch Index Migration | Manual/Webhook | Elasticsearch (source), Elasticsearch (target) | Reindexes Elasticsearch indices to new cluster with mapping updates, validates document counts and query results | Medium |
| 10 | PostgreSQL Cross-Region Replication | Cron (every 5 min) | PostgreSQL (source), PostgreSQL (target) | Performs incremental replication between PostgreSQL instances across regions using logical replication slots | High |
| 11 | ClickHouse Cluster Migration | Manual/Webhook | ClickHouse (source), ClickHouse (target) | Migrates tables between ClickHouse clusters preserving partitioning schemes, distributed table configs, and materialized views | High |
| 12 | Flat File Archive Digitization | Manual/Webhook | FTP, PostgreSQL, Elasticsearch | Processes archived flat files (fixed-width, pipe-delimited), parses records, loads to PostgreSQL, indexes in Elasticsearch | Medium |
| 13 | Multi-Tenant Data Isolation | Manual/Webhook | PostgreSQL, Snowflake | Splits shared multi-tenant database into isolated per-tenant schemas in Snowflake with data verification and access controls | High |
| 14 | Data Warehouse Schema Version Migration | Webhook | Snowflake, PostgreSQL | Applies versioned schema migrations (add columns, rename tables, transform data) with rollback scripts and validation | High |
| 15 | Cloud Storage Format Converter | Manual/Webhook | S3 API, BigQuery | Converts large CSV files in cloud storage to Parquet format with compression, updates external table definitions in BigQuery | Medium |
| 16 | CRM Platform Migration | Manual/Webhook | HubSpot API, Salesforce API, PostgreSQL | Migrates contacts, deals, and activities between CRM platforms with field mapping, relationship preservation, and audit trail | High |
| 17 | Time-Series Database Migration | Manual/Webhook | InfluxDB API, ClickHouse | Extracts time-series measurements from InfluxDB, maps tags and fields to ClickHouse column schema, preserves retention policies | High |
| 18 | Spreadsheet to Application Database | Webhook | Google Sheets, PostgreSQL, Supabase | Converts spreadsheet-based business processes into structured database applications with data validation and relational integrity | Medium |
| 19 | Data Migration Validation Suite | Webhook | PostgreSQL, Snowflake, Slack | Runs comprehensive post-migration validation: row counts, checksums, sample comparisons, referential integrity, sends report | High |
| 20 | Redis Cache Migration | Manual/Webhook | Redis (source), Redis (target) | Migrates Redis key spaces between instances with TTL preservation, data type verification, and gradual cutover support | Medium |
| 21 | Graph Database Migration | Manual/Webhook | Neo4j API, PostgreSQL | Exports nodes and relationships from Neo4j, converts graph structure to relational adjacency tables in PostgreSQL | High |

---

## API Data Integration

Workflows for connecting, synchronizing, and orchestrating data across multiple APIs and services.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Stripe to Accounting Sync | Cron (daily) | Stripe API, QuickBooks API, PostgreSQL | Syncs payments, refunds, and payouts from Stripe to accounting system, handles currency conversion, logs reconciliation | Medium |
| 2 | CRM to Marketing Platform Sync | Cron (hourly) | HubSpot API, Mailchimp API | Syncs contact segments and lifecycle stages from HubSpot to Mailchimp audience lists, handles unsubscribes bidirectionally | Medium |
| 3 | Multi-API Data Enrichment | Webhook | Clearbit API, Hunter API, PostgreSQL | Enriches incoming lead records with company data from Clearbit and email verification from Hunter, stores enriched profiles | Medium |
| 4 | Calendar to Analytics Sync | Cron (daily) | Google Calendar API, BigQuery | Extracts meeting data, computes time allocation by category and attendee, loads meeting analytics to BigQuery | Low |
| 5 | Support to Product Feedback Loop | Cron (daily) | Zendesk API, Jira API, Airtable | Aggregates support ticket themes from Zendesk, creates or updates feature request issues in Jira, tracks in Airtable | Medium |
| 6 | E-commerce Multi-Platform Sync | Cron (every 30 min) | Shopify API, WooCommerce API, PostgreSQL | Synchronizes product catalogs, inventory levels, and orders across Shopify and WooCommerce stores via central PostgreSQL | High |
| 7 | Social Media to CRM Integration | Cron (hourly) | Twitter API, LinkedIn API, HubSpot API | Monitors social media interactions with brand accounts, creates or updates CRM contact records with social engagement data | Medium |
| 8 | Payment Gateway Aggregator | Cron (hourly) | Stripe API, PayPal API, Square API, BigQuery | Consolidates payment data from multiple gateways into unified transaction format, loads to BigQuery for financial reporting | High |
| 9 | Project Management Data Aggregator | Cron (daily) | Jira API, Asana API, Trello API, PostgreSQL | Pulls task and project data from multiple PM tools, unifies status taxonomy, creates consolidated project database | Medium |
| 10 | HR System Integration Hub | Cron (daily) | BambooHR API, Greenhouse API, PostgreSQL | Syncs employee and candidate data between HR platforms, maintains unified people database with change history | Medium |
| 11 | API Rate Limit-Aware Pagination | Webhook | HTTP Request, Redis, PostgreSQL | Generic paginated API consumer that respects rate limits using Redis token buckets, extracts all pages, loads to PostgreSQL | Medium |
| 12 | Webhook Relay and Fan-Out | Webhook | Redis, HTTP Request | Receives webhooks from external services, validates signatures, fans out to multiple downstream consumers with retry logic | Medium |
| 13 | OAuth Token Refresh Manager | Cron (every 30 min) | Redis, HTTP Request | Monitors OAuth token expiry times stored in Redis, proactively refreshes tokens before expiry, handles refresh failures | Medium |
| 14 | Cloud Service Usage Aggregator | Cron (daily) | AWS Cost Explorer API, GCP Billing API, BigQuery | Collects cloud usage and cost data from multiple providers, normalizes to common taxonomy, loads to BigQuery for FinOps | High |
| 15 | Customer 360 Data Assembler | Cron (daily) | Salesforce API, Stripe API, Zendesk API, Snowflake | Assembles customer 360 profiles from CRM, billing, and support data, resolves identities, loads unified view to Snowflake | High |
| 16 | Shipping Carrier API Aggregator | Webhook | UPS API, FedEx API, USPS API, PostgreSQL | Provides unified shipment tracking across carriers, normalizes status codes, stores tracking history in PostgreSQL | Medium |
| 17 | Financial Data Feed Aggregator | Cron (daily) | Alpha Vantage API, IEX Cloud API, ClickHouse | Collects stock prices, fundamentals, and economic indicators from financial APIs, stores time-series data in ClickHouse | Medium |
| 18 | Communication Platform Unifier | Cron (every 15 min) | Slack API, Teams API, Discord API, PostgreSQL | Aggregates messages and activity from multiple communication platforms into unified activity feed in PostgreSQL | Medium |
| 19 | Inventory Multi-Warehouse Sync | Cron (every 15 min) | REST API, Redis, MySQL | Synchronizes stock levels across multiple warehouse management systems, maintains aggregate availability in Redis cache | High |
| 20 | Survey Data Multi-Platform Collector | Cron (daily) | Typeform API, Google Forms API, SurveyMonkey API, Supabase | Collects survey responses from multiple platforms, unifies response schema, stores in Supabase with source tracking | Medium |
| 21 | API Health Monitor and Failover | Cron (every 1 min) | HTTP Request, Redis, Slack | Monitors health endpoints of critical API dependencies, tracks latency and error rates in Redis, routes to fallback on failure | Medium |
| 22 | Email Provider Sync Bridge | Cron (hourly) | SendGrid API, Mailgun API, PostgreSQL | Syncs email delivery events (sends, opens, clicks, bounces) from multiple ESPs into unified engagement database | Medium |
| 23 | Content Management API Bridge | Webhook | Contentful API, Supabase | Syncs content model changes and published entries from headless CMS to Supabase for application consumption | Medium |
| 24 | Geolocation Enrichment Pipeline | Webhook | MaxMind API, IP-API, PostgreSQL | Enriches IP addresses with geolocation data, caches resolutions, appends geographic attributes to event records | Low |
| 25 | Third-Party Data Marketplace Loader | Cron (weekly) | HTTP Request, BigQuery | Downloads purchased datasets from third-party data providers, validates against schema contracts, loads to BigQuery | Medium |
| 26 | API Change Detection Monitor | Cron (daily) | HTTP Request, Supabase, Slack | Calls API endpoints and compares response schemas against baselines, detects breaking changes, alerts development teams | Medium |
| 27 | Multi-Cloud Object Storage Sync | Cron (hourly) | AWS S3 API, GCS API, Azure Blob API | Synchronizes files across cloud storage providers for redundancy, verifies checksums, handles conflict resolution | High |
| 28 | Authentication Provider Aggregator | Webhook | Auth0 API, Firebase Auth, PostgreSQL | Consolidates user authentication events from multiple identity providers into unified authentication audit log | Medium |
| 29 | Bidirectional Database Sync | Cron (every 5 min) | PostgreSQL, Supabase | Maintains bidirectional sync between two databases with conflict detection based on last-modified timestamps and merge rules | High |
| 30 | API Response Cache Manager | Webhook | HTTP Request, Redis | Implements intelligent API response caching with TTL management, cache invalidation on updates, and stale-while-revalidate | Medium |
| 31 | Product Information Distribution | Webhook | PostgreSQL, Shopify API, Google Merchant Center | Distributes product data updates from central database to multiple sales channels with format adaptation per platform | Medium |

---

## Reporting & Dashboards

Workflows for generating scheduled reports, building dashboards, and delivering insights to stakeholders.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Daily Revenue Report | Cron (daily 8am) | BigQuery, Email, Slack | Generates daily revenue summary with comparisons to previous day, week, and month, delivers via email and Slack | Low |
| 2 | Weekly Marketing Performance Report | Cron (weekly Monday 9am) | Google Ads API, Facebook Ads API, Google Sheets, Email | Compiles cross-channel marketing metrics, spend, and conversion data into formatted Google Sheets report, emails stakeholders | Medium |
| 3 | Monthly Executive Dashboard Refresh | Cron (monthly 1st 7am) | Snowflake, Metabase, Google Slides API | Computes monthly KPIs, refreshes Metabase dashboards, generates board-ready Google Slides presentation with key charts | High |
| 4 | Real-Time Ops Dashboard Feeder | Cron (every 5 min) | PostgreSQL, Redis, Supabase | Computes operational metrics (orders, errors, latency), caches in Redis, pushes to Supabase for real-time dashboard | Medium |
| 5 | Sales Team Leaderboard | Cron (daily 6pm) | Salesforce API, Slack, Google Sheets | Ranks sales reps by monthly quota attainment, posts leaderboard to Slack, maintains historical rankings in Sheets | Low |
| 6 | Infrastructure Cost Report | Cron (weekly Friday) | AWS Cost Explorer API, Google Sheets, Slack | Breaks down cloud infrastructure costs by service and team, identifies cost anomalies, shares weekly digest | Medium |
| 7 | Customer Churn Report | Cron (weekly) | Snowflake, Email, Slack | Identifies recently churned customers, analyzes churn reasons, computes churn rate trends, delivers to retention team | Medium |
| 8 | Inventory Status Report | Cron (daily 7am) | MySQL, Google Sheets, Slack | Reports current stock levels, reorder alerts for items below threshold, days-of-supply calculations per SKU | Low |
| 9 | SEO Performance Report | Cron (weekly Monday) | Google Search Console API, Airtable, Email | Compiles keyword rankings, click-through rates, and impression trends, identifies ranking changes, emails SEO report | Medium |
| 10 | Compliance Audit Report | Cron (monthly) | PostgreSQL, Google Sheets, Email | Generates monthly compliance metrics including data access logs, policy violations, and remediation status | Medium |
| 11 | Sprint Velocity Report | Cron (bi-weekly Friday) | Jira API, Google Sheets, Slack | Computes sprint velocity, burndown accuracy, and carryover rates, generates retro-ready metrics for engineering teams | Low |
| 12 | Customer Support Digest | Cron (daily 9am) | Zendesk API, Slack | Summarizes overnight ticket volume, response times, satisfaction scores, and trending issues in morning Slack digest | Low |
| 13 | Financial Reconciliation Report | Cron (daily 10am) | Stripe API, PostgreSQL, Email | Compares Stripe settlements with internal booking records, highlights discrepancies, emails finance team | Medium |
| 14 | Product Launch Metrics Report | Webhook | Segment, BigQuery, Slack | Generates on-demand launch day metrics including adoption rate, activation funnel, and early feedback sentiment | Medium |
| 15 | Data Quality Weekly Report | Cron (weekly) | Supabase, Google Sheets, Slack | Aggregates all data quality check results, computes quality scores by domain, identifies worst offenders, shares weekly digest | Medium |
| 16 | Supplier Performance Report | Cron (monthly) | PostgreSQL, Google Sheets, Email | Reports on-time delivery rates, rejection rates, and pricing competitiveness for each supplier, distributes to procurement | Medium |
| 17 | User Engagement Heatmap Report | Cron (weekly) | Firebase, Google Sheets | Generates feature engagement heatmap showing usage intensity by time of day and day of week, exports to Sheets | Medium |
| 18 | Revenue by Geography Report | Cron (monthly) | BigQuery, Google Sheets | Breaks down revenue by country, region, and city with currency-adjusted totals and growth rates | Medium |
| 19 | API Usage Report | Cron (daily) | Redis, PostgreSQL, Slack | Reports API endpoint call volumes, error rates, and latency percentiles, identifies degraded endpoints | Medium |
| 20 | Content Publishing Schedule | Cron (daily 8am) | Airtable, Google Calendar, Slack | Reports upcoming content publishing schedule, highlights overdue items and upcoming deadlines, syncs to team calendar | Low |
| 21 | Employee Onboarding Progress Report | Cron (weekly) | BambooHR API, Airtable, Email | Tracks new hire onboarding task completion rates, identifies bottlenecks, sends progress summaries to HR managers | Low |
| 22 | Conversion Funnel Report | Cron (daily) | BigQuery, Google Sheets, Slack | Generates step-by-step conversion funnel with drop-off rates and comparison to previous periods, shares on Slack | Medium |
| 23 | Monthly Board Report Generator | Cron (monthly last day 5pm) | BigQuery, Snowflake, Google Slides API | Auto-generates monthly board presentation with ARR, burn rate, headcount, and product metrics charts | High |
| 24 | A/B Test Results Report | Webhook | Snowflake, Google Sheets, Slack | Generates statistical analysis of completed experiments including confidence intervals, lift, and recommended actions | High |
| 25 | Budget vs Actual Report | Cron (monthly) | PostgreSQL, Google Sheets, Email | Compares actual spending against budgets across departments, computes variance percentages, emails finance leadership | Medium |
| 26 | SLA Compliance Report | Cron (daily) | PostgreSQL, Metabase, Email | Computes SLA compliance metrics for each service tier, identifies breaches, generates client-facing compliance reports | Medium |
| 27 | Website Traffic Anomaly Report | Cron (daily 8am) | Google Analytics API, Slack | Compares daily traffic metrics against historical baselines, highlights anomalous pages and traffic sources | Medium |
| 28 | Marketplace Seller Dashboard | Cron (daily) | Amazon SP-API, Google Sheets | Reports daily sales, returns, buy box percentage, and seller rating across marketplace listings | Medium |
| 29 | Customer Feedback Digest | Cron (weekly) | Typeform, Intercom API, Slack, Google Sheets | Consolidates customer feedback from surveys and in-app messages, categorizes themes, shares weekly summary | Medium |
| 30 | Security Incident Report | Cron (daily 6am) | Elasticsearch, Slack, Email | Summarizes security events from previous 24 hours including failed logins, permission changes, and suspicious activities | Medium |
| 31 | Cash Flow Projection Report | Cron (weekly) | PostgreSQL, Google Sheets | Projects cash flow based on receivables, payables, and recurring revenue patterns, generates 13-week rolling forecast | High |

---

## Data Governance

Workflows for managing data policies, compliance, access controls, privacy, and metadata management.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Data Catalog Auto-Discovery | Cron (weekly) | PostgreSQL, Snowflake, BigQuery, Supabase | Scans all connected databases for new tables and columns, registers in central metadata catalog with inferred types | High |
| 2 | GDPR Data Subject Request Handler | Webhook | PostgreSQL, MongoDB, Elasticsearch, Email | Processes data subject access requests by locating all PII across systems, compiles portable data export, sends to requestor | High |
| 3 | Data Retention Policy Enforcer | Cron (daily 2am) | PostgreSQL, Snowflake, BigQuery | Applies retention policies by archiving or deleting data older than defined retention periods per table classification | High |
| 4 | Column-Level Lineage Tracker | Cron (daily) | dbt Cloud API, Snowflake, Supabase | Parses dbt compiled SQL to extract column-level data lineage, stores dependency graph in Supabase metadata store | High |
| 5 | Data Classification Scanner | Cron (weekly) | Snowflake, BigQuery, Airtable | Scans column names and sample data to classify sensitivity levels (public, internal, confidential, restricted), stores in Airtable | High |
| 6 | Access Permission Auditor | Cron (weekly) | Snowflake, PostgreSQL, Google Sheets | Exports all user and role permissions across databases, flags overly permissive grants, generates access review spreadsheet | Medium |
| 7 | Data Owner Assignment Tracker | Webhook | Airtable, Slack | Manages data ownership assignments for tables and domains, notifies owners of pending review tasks, tracks attestation status | Low |
| 8 | Privacy Impact Assessment Trigger | Webhook | Supabase, Email | Detects new tables or schema changes containing PII-like columns, triggers privacy impact assessment workflow, notifies DPO | Medium |
| 9 | Data Sharing Agreement Tracker | Cron (monthly) | Airtable, Email | Monitors data sharing agreements for renewal dates and compliance terms, sends reminders before expiry | Low |
| 10 | Right to Erasure Executor | Webhook | PostgreSQL, MongoDB, Redis, Elasticsearch | Processes GDPR erasure requests by deleting or anonymizing personal data across all systems, logs compliance evidence | High |
| 11 | Metadata Change Log | Cron (daily) | Snowflake, BigQuery, PostgreSQL | Records all schema changes (DDL events) across data platforms, maintains immutable change history for compliance | Medium |
| 12 | Data Usage Tracking | Cron (daily) | Snowflake, PostgreSQL | Monitors query logs to track which users and applications access which tables, builds data usage heatmaps | Medium |
| 13 | Consent Management Sync | Webhook | HTTP Request, PostgreSQL, Redis | Processes consent updates from cookie and marketing preferences, propagates opt-out signals to all downstream systems | High |
| 14 | Cross-Border Data Transfer Monitor | Cron (daily) | Snowflake, Slack | Monitors data replication and sharing for cross-border transfers, validates against approved data transfer agreements | Medium |
| 15 | Data Quality SLA Reporter | Cron (weekly) | Supabase, Google Sheets, Email | Reports data quality metric compliance against SLAs for each data domain and table, escalates persistent violations | Medium |
| 16 | Sensitive Data Masking Validator | Cron (daily) | Snowflake, Slack | Validates that dynamic data masking policies are correctly applied by testing masked and unmasked access patterns | Medium |
| 17 | Data Contract Validator | Webhook | GitHub API, dbt Cloud API, Slack | Validates data contract changes in pull requests against schema compatibility rules, blocks breaking changes | High |
| 18 | Regulatory Compliance Checklist | Cron (quarterly) | Airtable, Email, Slack | Generates quarterly regulatory compliance checklists, assigns review tasks, tracks completion, produces compliance report | Medium |
| 19 | PII Data Inventory | Cron (monthly) | PostgreSQL, Snowflake, BigQuery, Google Sheets | Maintains complete inventory of all PII data fields across systems with purpose, legal basis, and retention period | High |
| 20 | Data Access Request Workflow | Webhook | Slack, Snowflake, Airtable | Manages self-service data access requests through Slack approval flow, provisions access on approval, logs in Airtable | Medium |
| 21 | Anonymization Pipeline | Webhook | PostgreSQL, Supabase | Applies k-anonymity and data generalization techniques to create anonymized analytical datasets from production data | High |

---

## Event Analytics

Workflows for tracking, analyzing, and acting on user and system events.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | User Onboarding Funnel Analytics | Cron (daily) | Segment, BigQuery | Tracks completion of onboarding steps by user cohort, computes activation rates, identifies biggest friction points | Medium |
| 2 | Feature Adoption Tracker | Cron (daily) | Segment, ClickHouse, Slack | Monitors feature usage events after launches, computes adoption curves, alerts product team on underperforming features | Medium |
| 3 | Session Recording Tagger | Cron (hourly) | Segment, PostgreSQL | Analyzes event sequences in sessions, tags sessions with behaviors (rage clicks, error encounters, feature discovery) | High |
| 4 | Event Schema Registry | Webhook | Segment, Supabase | Validates incoming events against registered schemas, rejects non-conforming events, maintains event catalog in Supabase | Medium |
| 5 | User Engagement Scoring | Cron (daily) | Segment, Redis, PostgreSQL | Computes engagement scores based on weighted event types and frequency, maintains scores in Redis for real-time access | Medium |
| 6 | Click Path Analysis | Cron (weekly) | BigQuery, Google Sheets | Mines most common user navigation paths, identifies loops and dead ends, generates path optimization recommendations | High |
| 7 | Error Event Correlation | Cron (every 15 min) | Segment, Elasticsearch, PagerDuty | Correlates error events across frontend and backend, groups related errors into incidents, escalates new error patterns | High |
| 8 | Event Volume Forecaster | Cron (daily) | ClickHouse, Supabase | Forecasts event volumes by type using time-series analysis, predicts infrastructure scaling needs, flags volume anomalies | Medium |
| 9 | Cart Abandonment Event Analyzer | Cron (daily) | Segment, BigQuery, Slack | Analyzes add-to-cart to purchase event funnels, identifies abandonment triggers, computes abandonment rates by segment | Medium |
| 10 | In-App Notification Analytics | Cron (daily) | Firebase, BigQuery | Tracks notification delivery, view, click, and dismiss events, computes engagement rates by notification type and user segment | Medium |
| 11 | Event-Driven Workflow Trigger | Webhook | Segment, Redis | Receives real-time events and evaluates against configurable trigger rules, dispatches downstream workflow executions | High |
| 12 | Cross-Device Event Stitching | Cron (daily) | Segment, BigQuery | Resolves anonymous device events to identified user profiles across devices, builds unified cross-device event timelines | High |
| 13 | Retention Event Analysis | Cron (weekly) | BigQuery, Google Sheets | Computes Day 1, 7, 14, and 30 retention rates from activation events, segments by acquisition channel and user properties | Medium |
| 14 | Search Query Analytics | Cron (daily) | Elasticsearch, PostgreSQL, Slack | Analyzes search queries for zero-result searches, popular terms, and click-through rates, identifies content gaps | Medium |
| 15 | Video Playback Event Analytics | Cron (daily) | Segment, ClickHouse | Tracks video play, pause, seek, and completion events, computes average watch time and drop-off points per video | Medium |
| 16 | Payment Event Funnel | Cron (daily) | Segment, BigQuery, Slack | Analyzes payment initiation to completion funnel, identifies failure points by payment method and region, alerts on spikes | Medium |
| 17 | Feature Flag Impact Analyzer | Cron (daily) | LaunchDarkly API, Segment, BigQuery | Correlates feature flag states with user behavior events, measures impact of flag changes on engagement and conversion | High |
| 18 | Custom Event Aggregation Service | Webhook | Segment, ClickHouse | Provides configurable event aggregation endpoints, computes counts, sums, and averages over custom time windows | Medium |
| 19 | User Journey Attribution | Cron (weekly) | Segment, BigQuery, Google Sheets | Maps complete user journeys from first touch to conversion, applies multi-touch attribution models, exports analysis | High |
| 20 | Webhook Event Replay System | Webhook | Redis, PostgreSQL | Stores all incoming webhook events with replay capability, supports filtered replay for debugging and recovery | Medium |
| 21 | Event-Based Alerting Engine | Cron (every 5 min) | ClickHouse, Redis, Slack, PagerDuty | Evaluates configurable alert rules against real-time event aggregates, supports threshold, anomaly, and trend-based alerts | High |
| 22 | Experiment Event Collector | Webhook | Segment, Snowflake | Captures experiment exposure and conversion events, partitions by experiment and variant for statistical analysis | Medium |

---

## Contributing

To add a new workflow to this collection:

1. Create the workflow in n8n and export the JSON definition.
2. Place the JSON file in the appropriate subcategory folder.
3. Add an entry to the relevant table in this README.
4. Include setup instructions and required credentials in the workflow description.
5. Submit a pull request with your additions.

## License

This collection is provided under the MIT License. Individual workflow integrations may require their own API keys and service agreements.
