# Content & CMS Automation Workflows

> **250+ n8n workflows** for content creation, publishing, SEO optimization, media management, editorial workflows, localization, podcast & video production, documentation, and content operations across every major CMS platform.

**Top Integrations:** [WordPress](https://wordpress.org) · [Ghost](https://ghost.org) · [Contentful](https://contentful.com) · [Strapi](https://strapi.io) · [Sanity](https://sanity.io) · [Webflow](https://webflow.com) · [Medium](https://medium.com) · [Notion](https://notion.so) · [Airtable](https://airtable.com) · [Canva](https://canva.com) · [Figma](https://figma.com) · [Cloudinary](https://cloudinary.com) · [S3](https://aws.amazon.com/s3) · [OpenAI](https://openai.com) · [SurferSEO](https://surferseo.com) · [Ahrefs](https://ahrefs.com) · [Semrush](https://semrush.com) · [Buffer](https://buffer.com)

---

## Content Creation (35 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | AI blog post draft generator | Webhook | OpenAI + Notion | Generate blog post drafts from topic briefs using AI | High |
| 2 | Content brief builder | Webhook | Ahrefs + OpenAI + Notion | Create SEO-optimized content briefs from target keywords | High |
| 3 | Social media post generator | Webhook | OpenAI + Airtable + Buffer | Generate platform-specific social posts from blog articles | Medium |
| 4 | Product description writer | Webhook | Shopify + OpenAI + Google Sheets | Auto-generate product descriptions from specs and images | High |
| 5 | Email newsletter draft from blog | Cron | WordPress + OpenAI + Mailchimp | Compile weekly newsletter from published blog posts | Medium |
| 6 | Meta description generator | Webhook | WordPress + OpenAI | Generate SEO meta descriptions for published articles | Medium |
| 7 | Content calendar populator | Cron | Airtable + OpenAI + Notion | Suggest content topics based on trends and gaps | High |
| 8 | Image alt text generator | Webhook | Cloudinary + OpenAI + WordPress | Generate accessible alt text for uploaded images | Medium |
| 9 | Case study template filler | Webhook | Salesforce + OpenAI + Google Docs | Pre-fill case study templates from CRM deal data | High |
| 10 | FAQ content generator | Webhook | Zendesk + OpenAI + WordPress | Generate FAQ articles from common support questions | High |
| 11 | Content repurposer | Webhook | Notion + OpenAI + Airtable | Repurpose long-form content into tweets, quotes, infographics | High |
| 12 | Competitor content analyzer | Cron | Ahrefs + OpenAI + Notion | Analyze competitor content and suggest differentiation angles | High |
| 13 | AI headline A/B variant creator | Webhook | OpenAI + Google Sheets | Generate multiple headline variants for A/B testing | Medium |
| 14 | Content outline generator | Webhook | SurferSEO + OpenAI + Notion | Generate article outlines optimized for target keywords | High |
| 15 | User-generated content curator | Cron | Twitter + Instagram + Airtable | Curate and organize UGC for marketing use | Medium |
| 16 | Press release drafter | Webhook | Notion + OpenAI + Google Docs | Draft press releases from product announcements | High |
| 17 | Glossary entry creator | Webhook | Notion + OpenAI + WordPress | Create glossary entries with definitions and examples | Medium |
| 18 | Content freshness checker | Cron | WordPress + Custom Logic + Notion | Identify outdated content needing updates | Medium |
| 19 | Interview transcription to article | Webhook | Google Drive + OpenAI + Notion | Convert interview transcripts into structured articles | High |
| 20 | Whitepaper section drafter | Webhook | Google Docs + OpenAI | Draft whitepaper sections from research notes | High |
| 21 | Social proof content collector | Cron | G2 + Trustpilot + Airtable | Aggregate reviews and testimonials for content use | Medium |
| 22 | Content gap identifier | Cron | Ahrefs + Semrush + Notion | Identify topics competitors rank for that you do not | High |
| 23 | Internal knowledge to blog converter | Webhook | Notion + OpenAI + WordPress | Convert internal docs into public-facing blog content | High |
| 24 | AI image prompt generator | Webhook | OpenAI + DALL-E + Cloudinary | Generate and create featured images for blog posts | High |
| 25 | Seasonal content planner | Cron | Google Trends + Airtable + Notion | Plan seasonal content based on search trend data | Medium |
| 26 | Content style guide enforcer | Webhook | OpenAI + Custom Logic | Check draft content against brand style guidelines | High |
| 27 | Landing page copy generator | Webhook | OpenAI + Webflow | Generate landing page copy variants from product briefs | High |
| 28 | Changelog entry writer | Webhook | GitHub + OpenAI + Ghost | Auto-write changelog entries from merged pull requests | Medium |
| 29 | Comparison article builder | Webhook | Custom Data + OpenAI + WordPress | Build product comparison articles from structured data | High |
| 30 | Content ideation from search queries | Cron | Google Search Console + OpenAI + Notion | Generate content ideas from actual search queries | High |
| 31 | Quote graphics creator | Webhook | Airtable + Canva + Cloudinary | Create shareable quote graphics from content highlights | Medium |
| 32 | Content collaboration assigner | Webhook | Notion + Slack + Gmail | Assign content tasks to writers with brief and deadline | Medium |
| 33 | Research summary compiler | Webhook | Google Scholar API + OpenAI + Notion | Compile research summaries on given topics for content use | High |
| 34 | Content tagging engine | Webhook | WordPress + OpenAI | Auto-tag and categorize content using AI classification | Medium |
| 35 | Microcopy and UX writing generator | Webhook | Figma + OpenAI + Google Sheets | Generate UI microcopy from design component descriptions | High |

---

## Publishing & Distribution (30 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | WordPress auto-publisher | Webhook | Notion + WordPress | Publish approved Notion drafts to WordPress automatically | Medium |
| 2 | Cross-platform blog syndicator | Webhook | WordPress + Medium + Dev.to + Hashnode | Syndicate blog posts across multiple platforms | High |
| 3 | Ghost newsletter publisher | Webhook | Notion + Ghost | Push approved content from Notion to Ghost for email delivery | Medium |
| 4 | Social media post scheduler | Webhook | Airtable + Buffer + Slack | Schedule social posts from content calendar with approval | Medium |
| 5 | Content embargo release scheduler | Cron | Notion + WordPress + Social | Auto-publish content at scheduled embargo lift times | High |
| 6 | Webflow CMS item publisher | Webhook | Airtable + Webflow | Push approved content to Webflow CMS collections | Medium |
| 7 | RSS feed distributor | Webhook | WordPress + RSS + Email + Slack | Distribute new posts via RSS to subscribers and channels | Low |
| 8 | Contentful entry publisher | Webhook | Notion + Contentful | Sync content from Notion to Contentful with field mapping | High |
| 9 | Strapi content deployer | Webhook | Google Docs + Strapi | Deploy approved content to Strapi headless CMS | Medium |
| 10 | Medium story crossporter | Webhook | WordPress + Medium | Crosspost WordPress articles to Medium with canonical links | Medium |
| 11 | Email digest from new posts | Cron | WordPress + SendGrid | Send weekly digest of new posts to subscriber list | Medium |
| 12 | Content approval and publish pipeline | Webhook | Notion + Slack + WordPress | Multi-stage approval before auto-publishing | High |
| 13 | Social snippet extractor and poster | Webhook | WordPress + OpenAI + Buffer | Extract quotable snippets and schedule social posts | Medium |
| 14 | Sanity document publisher | Webhook | Notion + Sanity | Push content from Notion editorial board to Sanity CMS | Medium |
| 15 | Multi-format content exporter | Webhook | Notion + Custom + S3 | Export content as PDF, EPUB, and Markdown for distribution | High |
| 16 | YouTube video description publisher | Webhook | Notion + YouTube | Push optimized video descriptions from content calendar | Medium |
| 17 | Press release wire distributor | Webhook | Google Docs + PR Newswire API + Gmail | Distribute press releases to wire services and contacts | High |
| 18 | Content staging environment deployer | Webhook | GitHub + Contentful + Slack | Deploy content to staging for review before production | High |
| 19 | Evergreen content recycler | Cron | WordPress + Buffer + Analytics | Re-share top-performing evergreen content periodically | Medium |
| 20 | Knowledge base article publisher | Webhook | Notion + Zendesk Guide | Publish help articles from Notion to Zendesk help center | Medium |
| 21 | Internal blog to external sync | Webhook | Notion + WordPress | Selectively sync internal articles to public blog | Medium |
| 22 | AMP page generator | Webhook | WordPress + Custom Logic | Generate AMP versions of articles for mobile distribution | High |
| 23 | Content version controller | Webhook | Notion + GitHub | Track content versions with Git for audit and rollback | High |
| 24 | Gated content delivery system | Webhook | Typeform + S3 + SendGrid | Deliver gated content after form submission | Medium |
| 25 | Multi-site content distributor | Webhook | Contentful + WordPress + Webflow | Distribute content across multiple websites from single source | High |
| 26 | Community post publisher | Webhook | Notion + Discord + Slack + Forum | Publish community posts across forums and channels | Medium |
| 27 | Content calendar to CMS scheduler | Cron | Airtable + WordPress + Ghost | Sync content calendar dates to CMS scheduled publish times | Medium |
| 28 | Release notes publisher | Webhook | GitHub + Ghost + Slack + Email | Compile and publish release notes across all channels | Medium |
| 29 | Guest post submission processor | Webhook | Typeform + Notion + Gmail | Process guest post submissions with editorial review | Medium |
| 30 | Automated content archival | Cron | WordPress + S3 + Custom Logic | Archive deprecated content and set up redirects | High |

---

## SEO Automation (30 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Keyword rank tracker | Cron | Ahrefs + Google Sheets + Slack | Track keyword rankings daily and alert on changes | Medium |
| 2 | Broken link detector and fixer | Cron | WordPress + Custom Crawler + Sheets | Scan for broken links and suggest replacements | High |
| 3 | Internal linking suggester | Webhook | WordPress + OpenAI | Suggest internal links for new and existing content | High |
| 4 | Schema markup generator | Webhook | WordPress + Custom Logic | Generate and inject JSON-LD schema for articles | High |
| 5 | SEO audit report generator | Cron | Semrush + Google Sheets + Gmail | Weekly SEO audit report with actionable recommendations | High |
| 6 | Google Search Console alert | Cron | Google Search Console + Slack | Alert on ranking drops, indexing issues, or crawl errors | Medium |
| 7 | Content optimization scorer | Webhook | SurferSEO + Notion | Score existing content and suggest optimizations | High |
| 8 | Competitor backlink monitor | Cron | Ahrefs + Google Sheets + Slack | Monitor new backlinks acquired by competitors | Medium |
| 9 | Meta tag auditor | Cron | WordPress + Custom Logic + Sheets | Audit meta titles and descriptions for length and keywords | Medium |
| 10 | Canonical URL validator | Cron | Custom Crawler + Google Sheets | Verify canonical URLs are set correctly across all pages | Medium |
| 11 | Page speed monitor | Cron | Google PageSpeed API + Sheets + Slack | Monitor Core Web Vitals and alert on performance drops | High |
| 12 | Sitemap generator and submitter | Cron | WordPress + Google Search Console | Auto-generate and submit updated sitemaps | Medium |
| 13 | Keyword clustering engine | Webhook | Ahrefs + OpenAI + Google Sheets | Cluster related keywords for content planning | High |
| 14 | Redirect chain detector | Cron | Custom Crawler + Google Sheets + Slack | Detect and report redirect chains and loops | High |
| 15 | Content decay detector | Cron | Google Analytics + Google Search Console + Sheets | Identify content losing traffic over time | High |
| 16 | Featured snippet optimizer | Cron | Google Search Console + OpenAI + Notion | Identify featured snippet opportunities and optimize content | High |
| 17 | Image SEO optimizer | Webhook | WordPress + Cloudinary | Optimize image file names, alt text, and compression | Medium |
| 18 | Duplicate content finder | Cron | Custom Crawler + OpenAI + Sheets | Detect duplicate or near-duplicate content across site | High |
| 19 | Link building opportunity finder | Cron | Ahrefs + OpenAI + Airtable | Find relevant link building prospects from competitor data | High |
| 20 | SERP feature tracker | Cron | Semrush + Google Sheets | Track SERP features (snippets, PAA, images) for keywords | Medium |
| 21 | Thin content identifier | Cron | WordPress + Google Analytics + Sheets | Identify thin content pages needing expansion | Medium |
| 22 | Local SEO citation auditor | Cron | Custom + Google Sheets | Audit local business citations for consistency | High |
| 23 | Backlink quality scorer | Cron | Ahrefs + Custom Logic + Sheets | Score backlink quality and flag toxic links | High |
| 24 | Keyword opportunity scorer | Cron | Ahrefs + Google Search Console + Sheets | Find keywords ranking 5-20 with optimization potential | High |
| 25 | Content readability analyzer | Webhook | WordPress + Custom Logic + Notion | Analyze readability scores and suggest improvements | Medium |
| 26 | Robots.txt and indexing monitor | Cron | Custom Crawler + Slack | Monitor changes to robots.txt and noindex directives | Medium |
| 27 | Topic authority mapper | Cron | Ahrefs + Google Sheets + Notion | Map topic clusters and identify authority gaps | High |
| 28 | SEO A/B test tracker | Cron | Google Search Console + Google Sheets | Track SEO A/B test results (title changes, etc.) | High |
| 29 | Hreflang tag validator | Cron | Custom Crawler + Google Sheets | Validate hreflang implementation across multilingual pages | High |
| 30 | Organic traffic anomaly detector | Cron | Google Analytics + Slack | Alert when organic traffic deviates from expected patterns | High |

---

## Media Management (20 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Image upload optimizer and CDN push | Webhook | S3 + Cloudinary + WordPress | Auto-optimize and push images to CDN on upload | Medium |
| 2 | Brand asset library organizer | Webhook | Google Drive + Cloudinary + Airtable | Tag, organize, and catalog brand assets on upload | Medium |
| 3 | Video thumbnail generator | Webhook | S3 + Cloudinary + Airtable | Generate and store video thumbnails from uploaded videos | Medium |
| 4 | Image format converter | Webhook | Cloudinary + S3 | Convert images to WebP/AVIF for web optimization | Medium |
| 5 | Digital asset metadata tagger | Webhook | Cloudinary + OpenAI + Airtable | Auto-tag images with AI-generated metadata and categories | High |
| 6 | Social media image resizer | Webhook | Cloudinary + Airtable | Resize images for each social platform's requirements | Medium |
| 7 | Stock photo downloader and cataloger | Webhook | Unsplash API + S3 + Airtable | Download and catalog stock photos for content use | Medium |
| 8 | Media usage tracker | Cron | WordPress + S3 + Google Sheets | Track which media assets are used where | Medium |
| 9 | Duplicate media detector | Cron | S3 + Custom Logic + Sheets | Find and flag duplicate media files to reduce storage | High |
| 10 | Video compression pipeline | Webhook | S3 + FFmpeg API + Cloudinary | Compress and transcode video uploads for web delivery | High |
| 11 | Canva design to CMS | Webhook | Canva + WordPress + S3 | Export Canva designs and push to CMS media library | Medium |
| 12 | Media expiry manager | Cron | Airtable + S3 + Slack | Track licensed media expiry dates and alert for renewal | Medium |
| 13 | Screenshot capture automation | Webhook | Custom + S3 + Notion | Auto-capture website screenshots for documentation | Medium |
| 14 | Image watermarker | Webhook | S3 + Cloudinary | Apply watermarks to images before external distribution | Medium |
| 15 | Media backup automation | Cron | S3 + Google Drive + Custom | Backup all media assets to secondary storage | Medium |
| 16 | Brand color palette extractor | Webhook | Cloudinary + Google Sheets | Extract color palettes from uploaded brand images | Medium |
| 17 | Figma export to media library | Webhook | Figma + S3 + Airtable | Export Figma assets to organized media library | Medium |
| 18 | Media access permission manager | Webhook | S3 + Airtable + Slack | Manage who can access which media assets | High |
| 19 | Responsive image set generator | Webhook | Cloudinary + WordPress | Generate responsive image sets (srcset) from originals | High |
| 20 | Media CDN cache purger | Webhook | Cloudinary + Cloudflare + Slack | Purge CDN cache when media assets are updated | Medium |

---

## Editorial Workflow (25 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Content pipeline Kanban manager | Webhook | Notion + Slack | Move content through Idea > Draft > Review > Published stages | Medium |
| 2 | Writer assignment auto-router | Webhook | Airtable + Slack + Gmail | Assign content tasks to writers based on expertise and capacity | Medium |
| 3 | Editorial calendar deadline enforcer | Cron | Notion + Slack + Gmail | Send escalating reminders as content deadlines approach | Medium |
| 4 | Peer review request dispatcher | Webhook | Notion + Slack + Gmail | Route content for peer review with structured feedback form | Medium |
| 5 | Editor approval gate | Webhook | Notion + Slack | Require editor sign-off before content moves to publish | Medium |
| 6 | Content revision tracker | Webhook | Notion + Google Sheets | Track revision history and feedback loop iterations | Medium |
| 7 | Plagiarism check on submission | Webhook | Copyscape API + Notion + Slack | Run plagiarism check when content is submitted for review | High |
| 8 | Fact-check request trigger | Webhook | Notion + Asana + Slack | Create fact-check tasks for claims in submitted content | Medium |
| 9 | Legal review for sensitive content | Webhook | Notion + Slack + Gmail | Route content with legal implications for legal team review | High |
| 10 | Freelancer invoice trigger | Webhook | Notion + QuickBooks + Gmail | Generate freelancer invoice when content is published | Medium |
| 11 | Content performance feedback loop | Cron | Google Analytics + Notion + Slack | Share content performance data with original author | Medium |
| 12 | Editorial standup summary | Cron | Notion + Slack | Post daily editorial pipeline status to team channel | Low |
| 13 | Guest author onboarding | Webhook | Typeform + Notion + Gmail | Onboard guest authors with guidelines and submission process | Medium |
| 14 | Content rewrite request handler | Webhook | Notion + Slack + Gmail | Process rewrite requests with context and deadline | Medium |
| 15 | Style guide compliance checker | Webhook | OpenAI + Notion | Check submitted content against editorial style guide | High |
| 16 | Content embargo enforcer | Cron | Notion + WordPress + Slack | Ensure embargoed content is not published before date | Medium |
| 17 | Multi-author collaboration coordinator | Webhook | Notion + Slack + Google Docs | Coordinate sections across multiple contributing authors | Medium |
| 18 | Content sprint planner | Cron | Notion + Slack | Plan bi-weekly content sprints with assigned tasks | Medium |
| 19 | Editorial metrics dashboard | Cron | Notion + Google Sheets + Slack | Track editorial velocity, quality scores, and bottlenecks | High |
| 20 | Content retirement workflow | Webhook | WordPress + Notion + Slack | Manage content retirement with redirects and archives | Medium |
| 21 | Brand voice consistency scorer | Webhook | OpenAI + Notion + Slack | Score content for brand voice consistency using AI | High |
| 22 | Content capacity planner | Cron | Notion + BambooHR + Sheets | Plan content capacity against team availability | High |
| 23 | Seasonal editorial calendar builder | Cron | Google Trends + Airtable + Notion | Build seasonal content plans from trend data | High |
| 24 | Content handoff from product team | Webhook | Jira + Notion + Slack | Receive product briefs and create editorial tasks | Medium |
| 25 | Post-publish quality audit | Cron | WordPress + Custom Logic + Notion | Audit published content for formatting, links, and SEO | High |

---

## Content Analytics (20 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Content performance dashboard | Cron | Google Analytics + Google Sheets + Slack | Weekly content performance report with top/bottom performers | High |
| 2 | Blog post ROI calculator | Cron | Google Analytics + Salesforce + Sheets | Calculate ROI per blog post from traffic to conversion | High |
| 3 | Social share tracker | Cron | Buffer + Twitter + LinkedIn + Sheets | Track social shares and engagement per content piece | Medium |
| 4 | Content attribution model | Cron | Google Analytics + Salesforce + BigQuery | Multi-touch content attribution for pipeline influence | High |
| 5 | Reader engagement heatmap data | Cron | Hotjar + Google Sheets | Collect scroll depth and engagement data per article | High |
| 6 | Email newsletter analytics compiler | Cron | Mailchimp + Google Sheets + Slack | Compile open rates, click rates, and subscriber growth | Medium |
| 7 | Content funnel analyzer | Cron | Google Analytics + Google Sheets | Track content consumption through awareness-to-purchase funnel | High |
| 8 | Keyword to content mapping report | Cron | Google Search Console + WordPress + Sheets | Map which keywords drive traffic to which content | High |
| 9 | Author performance scorecard | Cron | WordPress + Google Analytics + Sheets | Score authors by content volume, quality, and traffic | High |
| 10 | Content decay early warning | Cron | Google Analytics + Google Search Console + Slack | Alert when top content begins declining in traffic | High |
| 11 | Competitor content benchmark | Cron | Semrush + Ahrefs + Google Sheets | Benchmark content performance against competitors | High |
| 12 | Content type performance comparison | Cron | Google Analytics + Google Sheets | Compare performance across blogs, videos, guides, tools | Medium |
| 13 | CTA effectiveness tracker | Cron | Google Analytics + Google Sheets | Track which CTAs in content drive the most conversions | High |
| 14 | Time-on-page anomaly detector | Cron | Google Analytics + Slack | Alert when time-on-page drops significantly for key pages | Medium |
| 15 | Content inventory auditor | Cron | WordPress + Google Analytics + Sheets | Comprehensive content inventory with performance data | High |
| 16 | Backlink growth tracker per post | Cron | Ahrefs + Google Sheets | Track backlink acquisition for individual content pieces | Medium |
| 17 | Traffic source breakdown per article | Cron | Google Analytics + Google Sheets | Break down traffic sources for top-performing articles | Medium |
| 18 | Content experiment results aggregator | Cron | Google Optimize + Google Sheets + Slack | Aggregate and report on content experiment outcomes | High |
| 19 | Monthly content retrospective builder | Cron | Google Analytics + Notion + Slack | Auto-build monthly content retrospective with insights | High |
| 20 | Content to revenue pipeline tracker | Cron | Google Analytics + Salesforce + BigQuery + Sheets | Track content influence on revenue pipeline end-to-end | High |

---

## Localization (15 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Content translation orchestrator | Webhook | Notion + DeepL + Airtable | Orchestrate translation workflow for new content | High |
| 2 | AI translation with review | Webhook | OpenAI + Notion + Slack | AI-translate content and route for native review | High |
| 3 | Localized content publisher | Webhook | Contentful + WordPress WPML | Publish translated content to language-specific CMS entries | High |
| 4 | Translation memory updater | Webhook | Custom + Airtable | Maintain translation memory for consistent terminology | Medium |
| 5 | Locale-specific image swapper | Webhook | Cloudinary + Contentful | Swap images with locale-appropriate versions on publish | Medium |
| 6 | String extraction for localization | Webhook | GitHub + Google Sheets | Extract translatable strings from codebase for localization | Medium |
| 7 | Localization QA checker | Webhook | Custom Logic + Notion + Slack | Check translated content for truncation, encoding, and context | High |
| 8 | Regional content calendar sync | Cron | Airtable + Notion | Sync content calendars across regional teams | Medium |
| 9 | Currency and unit converter in content | Webhook | Custom Logic + WordPress | Convert currencies, units, and dates for target locales | Medium |
| 10 | Translation vendor manager | Webhook | Airtable + Gmail + Slack | Manage translation vendor assignments, deadlines, invoices | Medium |
| 11 | Multilingual SEO metadata generator | Webhook | OpenAI + WordPress WPML | Generate SEO titles and descriptions for each language | High |
| 12 | Localization progress tracker | Cron | Airtable + Slack | Track translation progress across all content and languages | Medium |
| 13 | Right-to-left content formatter | Webhook | Custom Logic + Contentful | Format content for RTL languages (Arabic, Hebrew) | High |
| 14 | Regional compliance content checker | Webhook | OpenAI + Custom Logic + Slack | Check localized content for regional legal compliance | High |
| 15 | Multilingual content sync monitor | Cron | WordPress WPML + Airtable + Slack | Monitor sync status across language versions and flag drift | High |

---

## Podcast & Video (20 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Podcast episode publisher | Webhook | Google Drive + Podbean + WordPress | Upload audio, generate show notes, publish episode | High |
| 2 | Video transcript generator | Webhook | YouTube + OpenAI + Notion | Generate and store transcripts for published videos | High |
| 3 | Podcast to blog post converter | Webhook | Podbean + OpenAI + WordPress | Convert podcast episodes into blog posts with key points | High |
| 4 | YouTube upload and optimize | Webhook | Google Drive + YouTube + Airtable | Upload videos with optimized titles, descriptions, and tags | Medium |
| 5 | Audiogram clip creator | Webhook | Podbean + Headliner API + Buffer | Create and schedule audiogram clips for social promotion | High |
| 6 | Video chapter marker generator | Webhook | YouTube + OpenAI | Generate chapter markers from video transcripts | Medium |
| 7 | Podcast guest outreach manager | Webhook | Airtable + Gmail + Calendly | Manage guest invitations, scheduling, and prep materials | Medium |
| 8 | Show notes auto-generator | Webhook | OpenAI + Notion | Generate show notes with timestamps from transcripts | High |
| 9 | Video SEO optimizer | Webhook | YouTube + Semrush + OpenAI | Optimize video titles, tags, and descriptions for search | High |
| 10 | Podcast analytics aggregator | Cron | Podbean + Spotify for Podcasters + Sheets | Aggregate download and listener data across platforms | High |
| 11 | Video repurposing pipeline | Webhook | YouTube + OpenAI + Buffer + WordPress | Repurpose videos into blog posts, tweets, and short clips | High |
| 12 | Podcast episode scheduler | Cron | Airtable + Podbean + Buffer | Schedule episodes and coordinate promotional posts | Medium |
| 13 | Live stream event coordinator | Webhook | YouTube Live + Slack + Gmail + Social | Coordinate live stream announcements and setup | High |
| 14 | Video accessibility checker | Webhook | YouTube + Custom Logic + Notion | Verify captions, descriptions, and accessibility compliance | Medium |
| 15 | Podcast RSS feed monitor | Cron | RSS + Slack + Notion | Monitor podcast RSS feed health and alert on issues | Low |
| 16 | Video content calendar manager | Cron | Airtable + YouTube + Slack | Manage video production pipeline with deadlines | Medium |
| 17 | Podcast review aggregator | Cron | Apple Podcasts + Spotify + Sheets + Slack | Aggregate and report podcast reviews across platforms | Medium |
| 18 | Video thumbnail A/B tester | Cron | YouTube + Google Sheets | Track thumbnail click-through rates for A/B tests | High |
| 19 | Podcast sponsorship tracker | Cron | Airtable + QuickBooks + Gmail | Track sponsorship deliverables, revenue, and contracts | Medium |
| 20 | Short-form video clip generator | Webhook | YouTube + OpenAI + Airtable | Identify key moments in videos for short-form clips | High |

---

## Documentation (25 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | API docs from OpenAPI spec | Webhook | GitHub + Custom Logic + Notion | Auto-generate API documentation from OpenAPI specs | High |
| 2 | README generator from codebase | Webhook | GitHub + OpenAI + GitHub | Generate README files from code analysis | High |
| 3 | Changelog auto-compiler | Webhook | GitHub + OpenAI + Ghost | Compile changelog from merged PRs and publish | Medium |
| 4 | Documentation freshness auditor | Cron | Notion + GitHub + Slack | Flag docs not updated since related code changed | High |
| 5 | Code comment to doc extractor | Webhook | GitHub + Custom Logic + Notion | Extract inline code comments into documentation | Medium |
| 6 | User guide screenshot updater | Webhook | Custom + S3 + Notion | Auto-capture and update UI screenshots in guides | High |
| 7 | Documentation search index builder | Webhook | Notion + Algolia | Index documentation for full-text search capability | High |
| 8 | Runbook template generator | Webhook | PagerDuty + OpenAI + Notion | Generate runbook templates from incident patterns | High |
| 9 | API endpoint change notifier | Webhook | GitHub + Slack + SendGrid | Notify API consumers when endpoints change | Medium |
| 10 | Internal wiki synchronizer | Cron | Notion + Confluence + Custom | Sync content between Notion and Confluence wikis | High |
| 11 | Documentation coverage reporter | Cron | GitHub + Custom Logic + Sheets | Report on documentation coverage percentage | High |
| 12 | Interactive tutorial builder | Webhook | Notion + Custom Logic + Webflow | Convert documentation into interactive step-by-step tutorials | High |
| 13 | Release notes template filler | Webhook | Jira + OpenAI + Notion | Pre-fill release notes from resolved tickets | Medium |
| 14 | Documentation feedback collector | Webhook | Notion + Typeform + Slack | Collect and route reader feedback on documentation | Medium |
| 15 | Knowledge base article suggester | Cron | Zendesk + OpenAI + Notion | Suggest new articles from common support queries | High |
| 16 | Architecture decision record creator | Webhook | Notion + GitHub + Slack | Create ADR entries from architecture discussions | Medium |
| 17 | Documentation link validator | Cron | Notion + Custom Crawler + Slack | Check all links in documentation for validity | Medium |
| 18 | Onboarding documentation personalizer | Webhook | BambooHR + Notion + Gmail | Customize onboarding docs based on role and team | Medium |
| 19 | SOP version controller | Webhook | Notion + Google Drive + Slack | Version control for Standard Operating Procedures | Medium |
| 20 | Documentation translation trigger | Webhook | Notion + DeepL + Airtable | Trigger translation workflow when English docs are updated | High |
| 21 | Product documentation update from PRD | Webhook | Notion + OpenAI + Notion | Update product docs when PRD is finalized | High |
| 22 | Glossary sync across platforms | Cron | Notion + WordPress + Zendesk | Keep glossary consistent across all documentation platforms | Medium |
| 23 | Error message documentation generator | Webhook | GitHub + OpenAI + Notion | Document error codes and troubleshooting from codebase | High |
| 24 | Documentation analytics reporter | Cron | Google Analytics + Notion + Slack | Report on most/least viewed documentation pages | Medium |
| 25 | Compliance documentation updater | Webhook | Notion + Custom Logic + Slack | Update compliance docs when policies or regulations change | High |

---

## Content Operations (30 workflows)

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|-------------|-------------|:----------:|
| 1 | Content calendar master sync | Cron | Notion + Airtable + Google Calendar | Sync content calendar across all planning tools | High |
| 2 | Brand guideline distributor | Webhook | Google Drive + Slack + Gmail | Distribute updated brand guidelines to all teams | Medium |
| 3 | Content request intake form processor | Webhook | Typeform + Notion + Slack | Process internal content requests with prioritization | Medium |
| 4 | Content tool license manager | Cron | Custom + Google Sheets + Slack | Track content tool subscriptions and license utilization | Medium |
| 5 | Writer onboarding automation | Webhook | BambooHR + Notion + Slack + Gmail | Onboard new writers with access, guidelines, and training | Medium |
| 6 | Content production cost tracker | Cron | Airtable + QuickBooks + Sheets | Track cost per content piece including freelancer fees | High |
| 7 | Quarterly content strategy reviewer | Cron | Google Analytics + Notion + Sheets | Compile quarterly content performance for strategy review | High |
| 8 | Content dependency mapper | Webhook | Notion + Custom Logic + Sheets | Map content dependencies for launches and campaigns | High |
| 9 | Asset expiry and rights manager | Cron | Airtable + Slack + Gmail | Track content and media rights expiration dates | Medium |
| 10 | Content governance policy enforcer | Webhook | WordPress + Custom Logic + Slack | Enforce governance policies on content changes | High |
| 11 | Multi-team content coordinator | Webhook | Notion + Slack + Asana | Coordinate content deliverables across marketing, product, sales | High |
| 12 | Content backlog groomer | Cron | Notion + Slack | Review and prioritize content backlog items biweekly | Medium |
| 13 | Template library manager | Webhook | Google Drive + Notion + Slack | Manage and distribute content templates across the org | Medium |
| 14 | Content approval SLA tracker | Cron | Notion + Slack + Gmail | Track content approval times and flag SLA breaches | Medium |
| 15 | Content taxonomy manager | Webhook | WordPress + Notion + Custom | Manage content categories, tags, and taxonomy hierarchy | High |
| 16 | Seasonal campaign content coordinator | Cron | Airtable + Slack + Notion | Coordinate all content for seasonal marketing campaigns | High |
| 17 | Content A/B test manager | Webhook | Google Optimize + WordPress + Sheets | Manage content A/B tests with structured setup and tracking | High |
| 18 | Legal content review router | Webhook | Notion + Slack + Gmail | Route content mentioning legal topics for compliance review | Medium |
| 19 | Content migration assistant | Manual | WordPress + Contentful + Custom | Assist in migrating content between CMS platforms | High |
| 20 | Style guide version manager | Webhook | Notion + Google Drive + Slack | Version and distribute style guide updates | Medium |
| 21 | Content distribution checklist automation | Webhook | Notion + Slack + Buffer | Auto-generate distribution checklist for each new content piece | Medium |
| 22 | Content team capacity dashboard | Cron | Notion + BambooHR + Google Sheets + Slack | Track team capacity, workload, and bandwidth | High |
| 23 | Cross-functional content brief collector | Webhook | Typeform + Notion + Slack | Collect content needs from product, sales, and CS teams | Medium |
| 24 | Content launch day coordinator | Webhook | Notion + Slack + Buffer + Gmail | Orchestrate all activities for content launch day | High |
| 25 | Competitive content monitoring | Cron | Ahrefs + RSS + Notion + Slack | Monitor competitor content publications and strategies | Medium |
| 26 | Content workflow SOP enforcer | Webhook | Notion + Custom Logic + Slack | Ensure all content follows SOP steps before advancing | Medium |
| 27 | Freelancer content tracker | Cron | Airtable + Gmail + Sheets | Track freelancer assignments, deadlines, and payments | Medium |
| 28 | Content repurposing scheduler | Cron | WordPress + Airtable + Buffer | Schedule repurposed content variants for redistribution | Medium |
| 29 | Annual content audit automation | Cron | WordPress + Google Analytics + Sheets + Notion | Full annual content audit with performance classification | High |
| 30 | Content ops metrics dashboard | Cron | Notion + Google Analytics + Sheets + Slack | Weekly content operations metrics for team leads | High |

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
