# IoT & Smart Automation Workflows

> **150+ ready-to-import n8n workflows** for smart home enthusiasts, IoT developers, industrial automation engineers, and connected device managers. Automate smart home control, sensor data processing, device management, energy monitoring, health wearables, alerting, and data visualization.

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange)](https://n8n.io)
[![Workflows](https://img.shields.io/badge/Workflows-150%2B-blue)](.)
[![License](https://img.shields.io/badge/License-MIT-green)](../LICENSE)

---

## Overview

This collection provides production-ready n8n workflows for the Internet of Things ecosystem. Whether you are controlling a smart home, processing industrial sensor data, managing fleets of connected devices, or building custom IoT dashboards, these workflows bridge the gap between your devices and your automation platform.

Each workflow is designed to handle real-time data ingestion, event-driven triggers, threshold-based alerting, and seamless integration between IoT protocols and business tools.

### Key Integrations

| Integration | Use Case |
|---|---|
| **MQTT** | Message broker for device communication, pub/sub messaging |
| **Home Assistant** | Smart home hub, device state management, automation engine |
| **Philips Hue** | Smart lighting control, scenes, schedules |
| **Arduino** | Microcontroller data ingestion, sensor readings |
| **Raspberry Pi** | Edge computing, GPIO control, local processing |
| **Tuya** | Smart device control (plugs, switches, cameras) |
| **IFTTT** | Cross-platform automation bridge, applet triggering |
| **Webhooks** | Custom HTTP triggers, device callbacks, API endpoints |
| **Telegram** | Real-time alerts, remote device control via chat commands |
| **Slack** | Team notifications, device status alerts, incident channels |
| **InfluxDB** | Time-series data storage, sensor data retention |
| **Grafana** | Data visualization, real-time dashboards, alerting |
| **AWS IoT** | Cloud IoT device management, rules engine, shadow states |

---

## Workflow Categories

### 1. Smart Home (25+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 1 | Morning Routine Automation | Cron (Daily) | Home Assistant, Philips Hue, MQTT | Executes morning routine: gradually brightens lights, adjusts thermostat, and starts coffee maker at set time | Medium |
| 2 | Goodnight Scene Activator | Webhook | Home Assistant, Philips Hue, MQTT | Triggers goodnight scene: locks doors, turns off all lights, arms security, and sets night thermostat | Medium |
| 3 | Motion-Activated Lighting | MQTT | MQTT, Home Assistant, Philips Hue | Turns on lights when motion detected and auto-dims after configurable inactivity period | Medium |
| 4 | Front Door Notification System | MQTT | MQTT, Telegram, Home Assistant | Sends push notification with camera snapshot when front door opens or doorbell is pressed | Medium |
| 5 | Smart Thermostat Scheduler | Cron (Multiple Daily) | Home Assistant, MQTT | Adjusts thermostat based on time-of-day schedule with weekend and weekday variations | Low |
| 6 | Away Mode Activator | Webhook | Home Assistant, Philips Hue, MQTT, Telegram | Activates away mode when all family members leave: adjusts climate, simulates occupancy, arms security | High |
| 7 | Welcome Home Automation | MQTT | Home Assistant, Philips Hue, MQTT | Detects first family member arriving home and sets welcome scene with lighting and climate preferences | Medium |
| 8 | Smart Lock Manager | Webhook | Home Assistant, MQTT, Telegram | Manages smart lock access codes, sends notifications on lock/unlock events, and tracks access history | Medium |
| 9 | Window & Door Sensor Monitor | MQTT | MQTT, Home Assistant, Telegram | Monitors window and door sensors, alerts if left open beyond threshold, and prevents HVAC waste | Medium |
| 10 | Garage Door Auto-Closer | Cron (Every 15 min) | Home Assistant, MQTT, Telegram | Checks garage door status periodically and auto-closes if left open past 10 PM with notification | Medium |
| 11 | Laundry Cycle Complete Notifier | MQTT | MQTT, Telegram, Slack | Detects washer/dryer cycle completion via power consumption drop and sends notification | Medium |
| 12 | Smart Irrigation Controller | Cron (Daily) | Webhook (Weather API), Home Assistant, MQTT | Controls garden irrigation based on weather forecast, soil moisture data, and watering schedule | High |
| 13 | TV & Entertainment Scene | Webhook | Home Assistant, Philips Hue, MQTT | Sets entertainment scene: dims lights, adjusts TV input, and sets surround sound when movie mode activated | Medium |
| 14 | Voice Command Processor | Webhook | Home Assistant, MQTT, Philips Hue | Processes custom voice commands from smart speakers and executes complex multi-device automations | High |
| 15 | Pet Feeder Scheduler | Cron (Multiple Daily) | MQTT, Telegram | Controls smart pet feeder on schedule and sends confirmation notification with portion details | Low |
| 16 | Smoke & CO Detector Alert Relay | MQTT | MQTT, Telegram, Twilio, Slack | Relays smoke and carbon monoxide detector alerts to all family members via multiple channels | High |
| 17 | Smart Blinds Sun Tracker | Cron (Hourly) | Webhook (Sun Position API), Home Assistant, MQTT | Adjusts smart blinds based on sun position to optimize natural light and reduce heat gain | High |
| 18 | Guest WiFi Credential Generator | Webhook | Home Assistant, Telegram | Generates temporary guest WiFi credentials and sends them via Telegram when guests arrive | Medium |
| 19 | Vacuum Robot Scheduler | Cron (Daily) | Home Assistant, MQTT, Telegram | Schedules robot vacuum runs when nobody is home and sends completion status with coverage map | Medium |
| 20 | Multi-Room Audio Controller | Webhook | Home Assistant, MQTT | Controls multi-room audio system with zone grouping, volume management, and source selection | High |
| 21 | Package Delivery Detector | MQTT | MQTT, Telegram, Home Assistant | Detects package delivery via doorbell camera or motion sensor and sends photo notification | Medium |
| 22 | Water Leak Detector & Shutoff | MQTT | MQTT, Home Assistant, Telegram, Twilio | Detects water leaks from sensors, triggers automatic shutoff valve, and sends emergency alerts | High |
| 23 | Home Energy Budget Tracker | Cron (Daily) | MQTT, InfluxDB, Telegram | Tracks daily energy consumption against monthly budget and sends alerts when approaching limits | Medium |
| 24 | Smart Mirror Dashboard Updater | Cron (Every 30 min) | Webhook (Weather API), Webhook (Calendar API), MQTT | Updates smart mirror display with weather, calendar events, commute time, and news headlines | Medium |
| 25 | Scene Button Programmer | Webhook | Home Assistant, MQTT, Philips Hue | Programs physical smart buttons to trigger complex scenes with single-press, double-press, and long-press actions | High |
| 26 | Child Safety Mode | Cron (Daily) | Home Assistant, MQTT, Telegram | Activates child safety settings at bedtime: locks cabinets, disables stove, monitors room sensors | Medium |

### 2. Sensor Data Processing (20+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 27 | Temperature Sensor Data Logger | MQTT | MQTT, InfluxDB | Ingests temperature readings from multiple sensors and stores in InfluxDB with proper tagging | Medium |
| 28 | Humidity Threshold Alert | MQTT | MQTT, InfluxDB, Telegram | Monitors humidity levels and alerts when readings exceed high or low thresholds for mold prevention | Medium |
| 29 | Air Quality Index Calculator | MQTT | MQTT, InfluxDB, Telegram | Processes particulate matter and VOC sensor data to calculate and log composite air quality index | High |
| 30 | Soil Moisture Aggregator | MQTT | MQTT, InfluxDB, Home Assistant | Aggregates soil moisture readings from garden sensors and triggers irrigation when levels drop | Medium |
| 31 | Multi-Sensor Fusion Engine | MQTT | MQTT, InfluxDB | Combines readings from multiple sensor types (temp, humidity, pressure) into unified data points | High |
| 32 | Sensor Data Outlier Detector | Cron (Every 5 min) | InfluxDB, Slack | Analyzes incoming sensor data for statistical outliers and flags potentially faulty readings | High |
| 33 | Rolling Average Calculator | Cron (Every 15 min) | InfluxDB, Google Sheets | Computes rolling averages for sensor data streams over configurable time windows | Medium |
| 34 | Sensor Calibration Offset Applier | MQTT | MQTT, InfluxDB, Airtable | Applies calibration offsets to raw sensor readings before storage using per-sensor correction factors | Medium |
| 35 | Light Level Data Processor | MQTT | MQTT, InfluxDB, Home Assistant | Processes ambient light sensor data and derives daylight hours, cloud cover estimates, and trends | Medium |
| 36 | Vibration Analysis Pipeline | MQTT | MQTT, InfluxDB, Slack | Processes vibration sensor data from machinery using FFT analysis to detect anomalous frequencies | High |
| 37 | GPS Location Tracker | MQTT | MQTT, InfluxDB, Telegram | Ingests GPS coordinates from tracking devices and stores location history with geofence detection | High |
| 38 | Pressure Sensor Trend Analyzer | Cron (Hourly) | InfluxDB, Slack | Analyzes barometric pressure trends from sensors and predicts weather changes based on patterns | Medium |
| 39 | Noise Level Monitor | MQTT | MQTT, InfluxDB, Telegram | Monitors ambient noise levels from sound sensors and alerts when exceeding configured decibel limits | Medium |
| 40 | Sensor Data Downsampler | Cron (Hourly) | InfluxDB | Downsamples high-frequency sensor data to lower resolution for long-term storage and archival | Medium |
| 41 | Multi-Zone Climate Data Aggregator | Cron (Every 10 min) | MQTT, InfluxDB, Google Sheets | Aggregates climate data across multiple building zones and calculates zone-level statistics | Medium |
| 42 | Sensor Battery Level Monitor | Cron (Daily) | MQTT, Airtable, Telegram | Tracks battery levels of wireless sensors and alerts when batteries need replacement | Low |
| 43 | Water Flow Rate Calculator | MQTT | MQTT, InfluxDB | Calculates water flow rates from pulse sensor data and converts to volume measurements | Medium |
| 44 | Electromagnetic Field Logger | MQTT | MQTT, InfluxDB, Slack | Logs EMF readings from sensors and flags areas or times with unusually high electromagnetic fields | Medium |
| 45 | Sensor Data Quality Scorer | Cron (Daily) | InfluxDB, Google Sheets, Slack | Evaluates sensor data quality metrics (completeness, consistency, timeliness) and generates reports | High |
| 46 | Differential Pressure Monitor | MQTT | MQTT, InfluxDB, Telegram | Monitors differential pressure across HVAC filters and cleanroom barriers with threshold alerts | Medium |

### 3. Device Management (20+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 47 | Device Registration Handler | Webhook | MQTT, Airtable, Slack | Processes new device registrations, assigns unique identifiers, and configures initial settings | Medium |
| 48 | Device Health Check Poller | Cron (Every 5 min) | MQTT, Airtable, Slack | Polls registered devices for heartbeat signals and flags unresponsive devices for investigation | Medium |
| 49 | Firmware Update Dispatcher | Webhook | MQTT, Airtable, Telegram | Dispatches firmware updates to device groups with staged rollout and success verification | High |
| 50 | Device Inventory Tracker | Cron (Daily) | Airtable, Google Sheets | Maintains inventory of all connected devices with hardware versions, firmware, and location data | Low |
| 51 | Offline Device Alert System | Cron (Every 10 min) | Airtable, Slack, Telegram | Detects devices that have gone offline beyond expected heartbeat interval and escalates alerts | Medium |
| 52 | Device Configuration Manager | Webhook | MQTT, Airtable | Pushes configuration updates to devices via MQTT and verifies application of new settings | High |
| 53 | OTA Update Scheduler | Cron (Weekly) | Airtable, MQTT, Slack | Schedules over-the-air updates during maintenance windows and tracks update completion rates | High |
| 54 | Device Lifecycle Manager | Cron (Monthly) | Airtable, Gmail, Slack | Tracks device lifecycle stages (provisioned, active, maintenance, deprecated, retired) with transitions | Medium |
| 55 | Device Group Manager | Webhook | Airtable, MQTT | Manages device grouping by location, function, or owner with bulk command capability | Medium |
| 56 | Device Authentication Monitor | MQTT | MQTT, Airtable, Slack | Monitors device authentication attempts and flags unauthorized connection attempts | High |
| 57 | Network Topology Mapper | Cron (Daily) | MQTT, Airtable, Google Sheets | Maps IoT network topology showing device connections, gateways, and signal strength metrics | High |
| 58 | Device Power Cycle Scheduler | Cron (Weekly) | MQTT, Airtable | Performs scheduled power cycles on devices requiring periodic restarts for stability | Medium |
| 59 | Device Certificate Manager | Cron (Monthly) | Airtable, Slack, Gmail | Monitors TLS/SSL certificate expiration dates for IoT devices and initiates renewal process | High |
| 60 | Sensor Replacement Predictor | Cron (Monthly) | InfluxDB, Airtable, Slack | Predicts sensor replacement needs based on data drift patterns and operational lifetime | High |
| 61 | Device Access Control Manager | Webhook | Airtable, MQTT, Slack | Manages device access permissions by user role and logs all access control changes | Medium |
| 62 | Bulk Device Provisioner | Webhook | Airtable, MQTT, Google Sheets | Provisions batches of new devices from CSV manifest with automatic configuration and testing | High |
| 63 | Device Log Collector | Cron (Hourly) | MQTT, InfluxDB, Google Drive | Collects and archives device diagnostic logs for troubleshooting and compliance purposes | Medium |
| 64 | Gateway Health Monitor | Cron (Every 5 min) | MQTT, Airtable, Slack, Telegram | Monitors IoT gateway health including CPU, memory, disk, and connectivity with failover alerting | High |
| 65 | Device Decommission Workflow | Webhook | Airtable, MQTT, Slack | Manages secure device decommissioning: revokes certificates, wipes data, and updates inventory | High |
| 66 | Shadow State Sync Engine | MQTT | MQTT, AWS IoT, Airtable | Synchronizes device shadow states between local MQTT broker and AWS IoT cloud shadow service | High |

### 4. Industrial IoT (20+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 67 | Machine Runtime Tracker | MQTT | MQTT, InfluxDB, Google Sheets | Tracks machine on/off cycles, calculates runtime hours, and predicts maintenance intervals | High |
| 68 | Production Line Counter | MQTT | MQTT, InfluxDB, Slack | Counts production units from line sensors and reports hourly/daily/shift production totals | Medium |
| 69 | OEE Calculator | Cron (Every Shift) | InfluxDB, Google Sheets, Slack | Calculates Overall Equipment Effectiveness from availability, performance, and quality metrics | High |
| 70 | Predictive Maintenance Alert | Cron (Daily) | InfluxDB, Airtable, Slack, Gmail | Analyzes equipment sensor patterns to predict potential failures before they occur | High |
| 71 | Conveyor Belt Speed Monitor | MQTT | MQTT, InfluxDB, Slack | Monitors conveyor belt speed variations and alerts when deviations exceed tolerance limits | Medium |
| 72 | Tank Level Monitor | MQTT | MQTT, InfluxDB, Telegram | Monitors fluid tank levels using ultrasonic sensors and alerts for low level or overflow conditions | Medium |
| 73 | Motor Temperature Guardian | MQTT | MQTT, InfluxDB, Slack, Telegram | Monitors motor temperature curves and triggers shutdown commands if thermal limits are approached | High |
| 74 | Shift Change Data Reporter | Cron (Every 8 hours) | InfluxDB, Google Sheets, Slack | Generates end-of-shift reports with production counts, downtime events, and quality metrics | Medium |
| 75 | Equipment Downtime Logger | MQTT | MQTT, Airtable, Slack | Logs equipment downtime events with reason codes, duration, and impact on production schedule | Medium |
| 76 | Quality Control Sensor Gate | MQTT | MQTT, InfluxDB, Airtable | Processes quality sensor readings at inspection points and flags out-of-spec units for rejection | High |
| 77 | Warehouse Climate Controller | MQTT | MQTT, Home Assistant, InfluxDB, Slack | Maintains warehouse climate conditions within specified ranges for product preservation | High |
| 78 | Compressed Air Leak Detector | MQTT | MQTT, InfluxDB, Slack | Monitors compressed air system pressure and flow to detect leaks and estimate energy waste | High |
| 79 | CNC Machine Job Tracker | MQTT | MQTT, Airtable, Slack | Tracks CNC machine job progress, tool wear counters, and program execution status | High |
| 80 | Safety Interlock Monitor | MQTT | MQTT, Slack, Telegram, Twilio | Monitors industrial safety interlocks and immediately alerts safety personnel on any bypass or fault | High |
| 81 | Production Batch Tracker | MQTT | MQTT, Airtable, Google Sheets | Tracks production batches through manufacturing stages with lot numbers and process parameters | High |
| 82 | Energy Consumption per Unit Calculator | Cron (Daily) | InfluxDB, Google Sheets | Calculates energy consumption per production unit to track efficiency and identify waste | Medium |
| 83 | Maintenance Work Order Generator | Webhook | Airtable, Slack, Gmail | Auto-generates maintenance work orders from predictive alerts with parts lists and procedures | High |
| 84 | PLC Data Bridge | MQTT | MQTT, InfluxDB | Bridges PLC (Programmable Logic Controller) data to MQTT topics for integration with cloud systems | High |
| 85 | Asset Tracking System | MQTT | MQTT, Airtable, InfluxDB | Tracks physical asset locations within facilities using BLE beacons or RFID tag data | High |
| 86 | Industrial Alarm Management | MQTT | MQTT, Airtable, Slack, Telegram | Manages industrial alarm hierarchies with suppression rules, acknowledgment tracking, and escalation | High |

### 5. Energy & Environment (15+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 87 | Solar Panel Output Monitor | MQTT | MQTT, InfluxDB, Telegram | Monitors solar panel power output and alerts when generation drops below expected levels | Medium |
| 88 | Grid Energy Cost Optimizer | Cron (Hourly) | Webhook (Utility API), Home Assistant, MQTT | Shifts high-consumption devices to off-peak hours based on real-time energy pricing | High |
| 89 | Carbon Footprint Calculator | Cron (Monthly) | InfluxDB, Google Sheets, Gmail | Calculates monthly carbon footprint from energy consumption data and tracks reduction progress | Medium |
| 90 | Battery Storage Manager | MQTT | MQTT, InfluxDB, Home Assistant | Manages home battery storage: charges during low rates, discharges during peak, maintains reserve | High |
| 91 | EV Charger Scheduler | Cron (Daily) | Home Assistant, MQTT, Webhook (Utility API) | Schedules EV charging during lowest cost periods while ensuring full charge by departure time | High |
| 92 | Weather Station Data Aggregator | MQTT | MQTT, InfluxDB, Google Sheets | Aggregates personal weather station data (wind, rain, UV, temp) into historical records | Medium |
| 93 | Indoor Air Quality Manager | MQTT | MQTT, Home Assistant, InfluxDB, Telegram | Monitors indoor air quality (CO2, VOCs, PM2.5) and triggers ventilation when levels are poor | High |
| 94 | Water Usage Monitor | MQTT | MQTT, InfluxDB, Telegram | Tracks household water usage from smart meter and alerts on unusual consumption patterns | Medium |
| 95 | Natural Gas Usage Tracker | MQTT | MQTT, InfluxDB, Google Sheets | Monitors natural gas consumption for heating and cooking with seasonal trend analysis | Medium |
| 96 | HVAC Efficiency Analyzer | Cron (Daily) | InfluxDB, Google Sheets, Slack | Analyzes HVAC system efficiency by comparing energy input vs. thermal output across seasons | High |
| 97 | Rainwater Harvest Optimizer | MQTT | MQTT, Webhook (Weather API), Home Assistant | Manages rainwater collection system based on tank levels, forecast, and irrigation demand | High |
| 98 | Electricity Bill Estimator | Cron (Daily) | InfluxDB, Webhook (Utility API), Telegram | Estimates current month electricity bill from real-time consumption and utility rate schedule | Medium |
| 99 | Ambient Light Harvesting Controller | MQTT | MQTT, Home Assistant, Philips Hue | Adjusts artificial lighting based on available natural light to minimize energy usage | Medium |
| 100 | Power Outage Detector & Reporter | MQTT | MQTT, Telegram, Twilio | Detects power outages from UPS battery switchover and reports duration and impact | Medium |
| 101 | Green Energy Mix Tracker | Cron (Hourly) | Webhook (Grid API), InfluxDB, Google Sheets | Tracks the renewable energy percentage of grid power and optimizes consumption for green periods | High |

### 6. Health & Wearables (15+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 102 | Daily Step Count Logger | Cron (Daily) | Webhook (Fitness API), InfluxDB, Google Sheets | Syncs daily step counts from fitness wearables and logs to time-series database for trend tracking | Medium |
| 103 | Heart Rate Anomaly Detector | Webhook | Webhook (Wearable API), InfluxDB, Telegram | Monitors heart rate data and alerts when resting heart rate exceeds personal threshold | High |
| 104 | Sleep Quality Analyzer | Cron (Daily) | Webhook (Fitness API), InfluxDB, Google Sheets | Processes sleep data from wearables and generates weekly sleep quality reports with recommendations | Medium |
| 105 | Hydration Reminder | Cron (Hourly) | Airtable, Telegram | Sends periodic hydration reminders adjusted based on activity level and environmental temperature | Low |
| 106 | Medication Reminder with Confirmation | Cron (Multiple Daily) | Airtable, Telegram | Sends medication reminders at scheduled times and requests confirmation of intake via chat reply | Medium |
| 107 | Weekly Health Summary Generator | Cron (Weekly) | Webhook (Fitness API), InfluxDB, Gmail | Compiles weekly health summary from wearable data: steps, heart rate, sleep, activity minutes | Medium |
| 108 | Blood Pressure Log Aggregator | Webhook | Google Forms, InfluxDB, Google Sheets | Aggregates blood pressure readings from manual entries or smart cuffs and tracks trends | Medium |
| 109 | Exercise Goal Progress Tracker | Cron (Daily) | Webhook (Fitness API), Airtable, Telegram | Tracks daily exercise against weekly goals and sends motivational updates or adjustment suggestions | Medium |
| 110 | Weight Trend Analyzer | Webhook | Webhook (Smart Scale API), InfluxDB, Google Sheets | Processes smart scale data including weight, BMI, body fat, and generates trend visualizations | Medium |
| 111 | Stress Level Monitor | Webhook | Webhook (Wearable API), InfluxDB, Telegram | Monitors stress indicators from wearable data (HRV, skin conductance) and suggests break activities | High |
| 112 | Calorie Intake Logger | Webhook | Google Forms, Airtable, Google Sheets | Logs daily calorie intake from manual entries and compares against calculated daily targets | Low |
| 113 | Posture Reminder System | Cron (Every 30 min) | Webhook (Posture Device API), Telegram | Monitors posture sensor data and sends reminders when poor posture is detected for extended periods | Medium |
| 114 | UV Exposure Tracker | Cron (Hourly) | Webhook (Weather API), Telegram | Monitors UV index and alerts when outdoor exposure may exceed safe thresholds based on skin type | Medium |
| 115 | Menstrual Cycle Tracker | Cron (Daily) | Airtable, Telegram | Tracks cycle data with prediction algorithms and sends health-related reminders and insights | Medium |
| 116 | Elderly Care Check-In System | Cron (Multiple Daily) | MQTT, Telegram, Twilio | Monitors activity sensors in elderly care settings and alerts caregivers to unusual inactivity | High |

### 7. Alerts & Monitoring (20+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 117 | Temperature Threshold Alert | MQTT | MQTT, Telegram, Slack | Sends instant alerts when temperature readings cross configurable high or low threshold boundaries | Low |
| 118 | Multi-Channel Alert Router | Webhook | Telegram, Slack, Twilio, Gmail | Routes alerts to appropriate channels based on severity level: info to Slack, critical to SMS and call | High |
| 119 | Alert Deduplication Engine | Webhook | Airtable, Slack | Prevents alert fatigue by deduplicating repeated alerts within configurable suppression windows | High |
| 120 | Flood Sensor Emergency Alert | MQTT | MQTT, Telegram, Twilio, Slack | Triggers emergency flood alerts from basement or crawlspace water sensors with shutoff commands | High |
| 121 | Internet Connectivity Monitor | Cron (Every 5 min) | Webhook, Telegram, Slack | Monitors internet connectivity by pinging external endpoints and alerts on sustained outages | Medium |
| 122 | Server Room Temperature Alert | MQTT | MQTT, Telegram, Slack, Twilio | Monitors server room temperatures and triggers escalating alerts from warning to emergency levels | High |
| 123 | Freezer Temperature Guardian | MQTT | MQTT, Telegram, Twilio | Monitors freezer temperatures and sends urgent alerts if temperature rises above safe threshold | Medium |
| 124 | Security Camera Motion Alert | MQTT | MQTT, Telegram, Home Assistant | Processes motion detection events from security cameras and sends snapshots to designated contacts | Medium |
| 125 | Alert Acknowledgment Tracker | Webhook | Slack, Airtable, Telegram | Tracks alert acknowledgments and escalates unacknowledged alerts to next-level responders | High |
| 126 | Geofence Entry/Exit Alert | MQTT | MQTT, Telegram, Airtable | Monitors GPS-tracked assets and sends alerts when they enter or exit defined geographic boundaries | High |
| 127 | Custom Alert Rule Engine | Webhook | MQTT, InfluxDB, Telegram, Slack | Configurable rule engine that evaluates complex multi-sensor conditions before triggering alerts | High |
| 128 | Alert History Dashboard Updater | Cron (Every 15 min) | Airtable, Google Sheets | Updates alert history dashboard with frequency analysis, response times, and resolution metrics | Medium |
| 129 | Quiet Hours Alert Filter | Webhook | Airtable, Telegram | Filters non-critical alerts during configured quiet hours and batches them for morning delivery | Medium |
| 130 | Device Tamper Detection Alert | MQTT | MQTT, Telegram, Slack, Twilio | Detects physical tampering with IoT devices (accelerometer, case-open sensors) and sends alerts | High |
| 131 | Network Intrusion Alert | MQTT | MQTT, Slack, Telegram, Gmail | Monitors network traffic patterns and alerts on suspicious connection attempts to IoT devices | High |
| 132 | Aggregate Alert Summary | Cron (Daily) | Airtable, Gmail, Slack | Generates daily summary of all alerts: total count, by category, response times, and unresolved items | Medium |
| 133 | Predictive Alert Generator | Cron (Hourly) | InfluxDB, Airtable, Slack | Analyzes sensor trends and generates predictive alerts before actual threshold breaches occur | High |
| 134 | Cross-Sensor Correlation Alert | MQTT | MQTT, InfluxDB, Slack | Triggers alerts when correlated anomalies appear across multiple independent sensor systems | High |
| 135 | SLA Breach Warning | Cron (Every 10 min) | Airtable, Slack, Telegram | Monitors IoT service SLAs (uptime, response time, data freshness) and warns before breaches | High |
| 136 | Alert Runbook Executor | Webhook | Airtable, MQTT, Slack | Automatically executes predefined runbook actions for known alert types before notifying operators | High |

### 8. Data Logging & Visualization (15+ Workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---|---|---|---|---|
| 137 | InfluxDB Data Ingestion Pipeline | MQTT | MQTT, InfluxDB | High-throughput data ingestion pipeline with batching, tagging, and retention policy management | High |
| 138 | Grafana Dashboard Auto-Provisioner | Webhook | Grafana, Airtable | Auto-provisions Grafana dashboards for newly registered devices with standard panel configurations | High |
| 139 | Daily Sensor Report Generator | Cron (Daily) | InfluxDB, Google Sheets, Gmail | Generates daily PDF reports of sensor data with min/max/avg statistics and trend charts | Medium |
| 140 | Data Retention Policy Enforcer | Cron (Weekly) | InfluxDB, Airtable | Enforces data retention policies by downsampling old data and purging expired records | High |
| 141 | CSV Data Exporter | Cron (Weekly) | InfluxDB, Google Drive | Exports weekly sensor data to CSV files in organized Google Drive folders for archival | Medium |
| 142 | Real-Time Dashboard Notifier | Webhook | Grafana, Slack, Telegram | Sends dashboard screenshot notifications when Grafana alerts trigger from panel thresholds | Medium |
| 143 | Data Backfill Processor | Webhook | InfluxDB, Google Sheets | Processes manual data entries from Google Sheets to backfill gaps in time-series data | Medium |
| 144 | Multi-Source Data Correlator | Cron (Hourly) | InfluxDB, Google Sheets | Correlates data from multiple independent sources (weather, energy, occupancy) for analysis | High |
| 145 | Anomaly Detection Logger | Cron (Hourly) | InfluxDB, Airtable, Slack | Runs anomaly detection algorithms on sensor data and logs detected anomalies with context | High |
| 146 | Custom Metric Calculator | Cron (Every 15 min) | InfluxDB | Calculates custom derived metrics from raw sensor data (efficiency ratios, composite indexes) | Medium |
| 147 | Data Quality Report Generator | Cron (Weekly) | InfluxDB, Google Sheets, Gmail | Generates weekly data quality reports covering completeness, consistency, and sensor health metrics | Medium |
| 148 | Historical Data Migration Tool | Webhook | Google Sheets, InfluxDB | Migrates historical data from spreadsheets into InfluxDB with proper timestamp parsing and tagging | Medium |
| 149 | Dashboard Access Analytics | Cron (Monthly) | Grafana, Google Sheets | Tracks Grafana dashboard usage: views, active users, most-viewed panels, and engagement metrics | Medium |
| 150 | Cross-Building Comparison Dashboard | Cron (Daily) | InfluxDB, Google Sheets, Grafana | Generates comparative analytics across multiple buildings or facilities for benchmarking | High |
| 151 | Automated Report Distribution | Cron (Monthly) | InfluxDB, Google Sheets, Gmail | Generates and distributes monthly IoT performance reports to different stakeholder groups | Medium |
| 152 | Time-Series Data Annotation Tool | Webhook | InfluxDB, Airtable | Allows operators to annotate time-series data with event markers for contextual analysis | Medium |

---

## Getting Started

### Prerequisites

- A running [n8n instance](https://n8n.io) (self-hosted or cloud)
- An MQTT broker (e.g., Mosquitto, EMQX, HiveMQ) for device communication
- API credentials for the integrations you plan to use
- Basic understanding of n8n workflow concepts and IoT protocols

### Import a Workflow

1. Download the desired `.json` workflow file from this repository.
2. Open your n8n instance.
3. Go to **Workflows** > **Import from File**.
4. Select the downloaded JSON file.
5. Configure the credentials for each node (MQTT broker, API keys, tokens, etc.).
6. Activate the workflow.

### Configuration Tips

- **MQTT**: Configure your broker URL, port (default 1883 or 8883 for TLS), and authentication. Use topic naming conventions like `home/livingroom/temperature` for organized message routing.
- **Home Assistant**: Enable the REST API and create a long-lived access token in your HA profile. Use the HA webhook integration for real-time event triggers.
- **InfluxDB**: Create separate databases (or buckets in InfluxDB 2.x) for different data categories. Configure appropriate retention policies to manage storage.
- **Grafana**: Set up InfluxDB as a data source before importing dashboard-related workflows. Use provisioning files for automated dashboard deployment.
- **AWS IoT**: Register your n8n instance as an IoT thing or use custom authorizers. Configure IAM policies for least-privilege access to IoT Core operations.
- **Telegram**: Create a bot via BotFather and note the token. Create a group or channel for alerts and get the chat ID for notification routing.
- **Arduino/Raspberry Pi**: Use MQTT client libraries (PubSubClient for Arduino, paho-mqtt for Python on RPi) to publish sensor data to your MQTT broker.

---

## Disclaimer

These workflows are provided as templates and starting points. They must be reviewed, tested, and customized for your specific hardware, network environment, and safety requirements. IoT workflows that control physical devices (locks, valves, machinery) require thorough testing and appropriate fail-safe mechanisms. Always implement proper authentication and encryption for device communications.

---

<p align="center">
  <sub>Part of the <a href="../README.md">n8n Workflows Mega Collection</a></sub><br>
  <sub>Built with n8n — the workflow automation platform for technical teams</sub>
</p>
