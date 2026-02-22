# AI & Machine Learning Automation Workflows

> **350+ production-ready n8n workflows** for AI/ML automation -- from LLM chatbots and RAG pipelines to voice synthesis, image generation, and intelligent business processes.

---

## Linked Integrations

| LLMs | Embedding & Vector DBs | Speech & Audio | Image & Vision | Utilities |
|------|----------------------|----------------|----------------|-----------|
| [OpenAI (GPT-4, GPT-4o)](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.openai/) | [Pinecone](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-langchain.vectorstorepinecone/) | [ElevenLabs](https://elevenlabs.io/) | [DALL-E](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.openai/) | [LangChain](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/) |
| [Anthropic (Claude)](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.anthropic/) | [Weaviate](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-langchain.vectorstoreweaviate/) | [Deepgram](https://deepgram.com/) | [Stability AI](https://stability.ai/) | [Hugging Face](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.huggingface/) |
| [Google AI (Gemini)](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlegemini/) | [Qdrant](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-langchain.vectorstoreqdrant/) | [AssemblyAI](https://www.assemblyai.com/) | [Replicate](https://replicate.com/) | [Cohere](https://cohere.com/) |
| [Mistral](https://mistral.ai/) | [Chroma](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-langchain.vectorstorechroma/) | [Whisper (OpenAI)](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.openai/) | [Google Vision](https://cloud.google.com/vision) | [Ollama](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-langchain.lmollama/) |

---

## Table of Contents

1. [LLM Chatbots & Agents](#1-llm-chatbots--agents)
2. [RAG & Knowledge Systems](#2-rag--knowledge-systems)
3. [Content Generation](#3-content-generation)
4. [Image & Vision AI](#4-image--vision-ai)
5. [Voice & Audio AI](#5-voice--audio-ai)
6. [Email & Communication AI](#6-email--communication-ai)
7. [Data Processing AI](#7-data-processing-ai)
8. [Sales & Marketing AI](#8-sales--marketing-ai)
9. [Code & Developer AI](#9-code--developer-ai)
10. [Business Intelligence AI](#10-business-intelligence-ai)
11. [Document AI](#11-document-ai)
12. [Multi-Modal AI](#12-multi-modal-ai)
13. [Getting Started](#getting-started)

---

## 1. LLM Chatbots & Agents

Conversational AI assistants, autonomous agents, and multi-turn dialogue systems.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 1 | GPT-4o Slack Support Bot | Slack message | OpenAI GPT-4o, Slack, PostgreSQL | Customer support chatbot that answers product questions using conversation history stored in PostgreSQL | Medium |
| 2 | Claude Research Assistant | Webhook | Anthropic Claude, Google Search, Notion | Research agent that searches the web, synthesizes findings, and saves structured summaries to Notion | Advanced |
| 3 | Multi-LLM Router Agent | Webhook | OpenAI, Anthropic, Mistral, LangChain | Routes user queries to the best LLM based on task type -- coding to GPT-4, writing to Claude, math to Mistral | Advanced |
| 4 | Gemini Telegram Bot | Telegram message | Google Gemini, Telegram, Redis | Telegram chatbot powered by Gemini with Redis-backed session memory for multi-turn conversations | Medium |
| 5 | Ollama Private Chat Interface | Webhook | Ollama, n8n Chat UI | Self-hosted chat interface using local Ollama models with no data leaving your infrastructure | Basic |
| 6 | LangChain Conversational Agent | Webhook | LangChain, OpenAI, SerpAPI | Autonomous agent with tool-use capabilities -- can search the web, do math, and query APIs | Advanced |
| 7 | Customer Onboarding Bot | Chat trigger | OpenAI GPT-4o, Airtable, Twilio | Guided onboarding chatbot that collects user info through natural conversation and stores in Airtable | Medium |
| 8 | GPT-4 Discord Moderator | Discord message | OpenAI GPT-4, Discord, Google Sheets | Monitors Discord channels for policy violations, warns users, and logs incidents to Google Sheets | Medium |
| 9 | Claude Code Review Agent | GitHub webhook | Anthropic Claude, GitHub, Slack | Automatically reviews pull requests, provides inline code suggestions, and posts summary to Slack | Advanced |
| 10 | Mistral FAQ Chatbot | Webhook | Mistral, Supabase | Lightweight FAQ chatbot using Mistral 7B with answer caching in Supabase for fast repeated queries | Basic |
| 11 | Multi-Turn Therapy Companion | Chat trigger | OpenAI GPT-4o, MongoDB | Empathetic conversational companion with long-term memory stored in MongoDB for context continuity | Medium |
| 12 | GPT-4o Function Calling Agent | Webhook | OpenAI GPT-4o, HTTP Request, Calculator | Agent that uses OpenAI function calling to interact with external APIs, perform calculations, and format data | Advanced |
| 13 | WhatsApp Business AI Assistant | WhatsApp trigger | OpenAI GPT-4o, WhatsApp Business, Shopify | WhatsApp chatbot for e-commerce that handles product inquiries, order tracking, and returns via Shopify | Advanced |
| 14 | Cohere Command-R Chat | Webhook | Cohere, n8n Chat UI | Chat interface using Cohere Command-R model with built-in RAG grounding and citation support | Medium |
| 15 | IT Helpdesk Ticket Agent | Email trigger | Anthropic Claude, Jira, Slack | Reads incoming IT support emails, classifies issues, creates Jira tickets, and notifies the right team on Slack | Advanced |
| 16 | Real Estate Inquiry Bot | Webhook | OpenAI GPT-4o, Zillow API, Twilio SMS | Chatbot that answers real estate questions by querying property listings and sends results via SMS | Medium |
| 17 | Gemini Meeting Scheduler | Chat trigger | Google Gemini, Google Calendar, Gmail | Conversational agent that negotiates meeting times by checking calendar availability and sending invites | Medium |
| 18 | Multi-Agent Debate System | Cron schedule | OpenAI GPT-4, Anthropic Claude, Google Sheets | Two AI agents debate a topic from opposing perspectives; results logged for research and analysis | Advanced |
| 19 | Claude Travel Planner | Chat trigger | Anthropic Claude, Google Maps, Airtable | Interactive travel planner that builds itineraries, checks distances, and stores trip plans in Airtable | Medium |
| 20 | GPT-4o JSON Structured Bot | Webhook | OpenAI GPT-4o, PostgreSQL | Chatbot that always returns structured JSON responses for easy downstream parsing and database storage | Basic |
| 21 | Recursive Task Decomposition Agent | Webhook | OpenAI GPT-4o, LangChain, Todoist | Breaks complex user goals into subtasks recursively, creates a task tree, and pushes items to Todoist | Advanced |
| 22 | Ollama Code Assistant | Webhook | Ollama (CodeLlama), VS Code API | Local coding assistant that generates, explains, and refactors code using CodeLlama through Ollama | Medium |
| 23 | Personality-Adaptive Chatbot | Chat trigger | OpenAI GPT-4o, Supabase | Detects user communication style and adapts tone/formality; tracks personality profile in Supabase | Advanced |
| 24 | GPT-4 Legal Q&A Bot | Webhook | OpenAI GPT-4, Pinecone | Legal question answering bot that searches case law embeddings in Pinecone and cites specific sources | Advanced |
| 25 | Slack Standup Facilitator | Cron schedule | Anthropic Claude, Slack, Notion | Posts daily standup prompts in Slack, collects responses, summarizes blockers, and logs to Notion | Medium |
| 26 | Claude Document Analyst | File upload trigger | Anthropic Claude, Google Drive, Slack | Analyzes uploaded documents for key themes, risks, and action items, then posts findings to Slack | Medium |
| 27 | GPT-4o Multilingual Support Agent | Webhook | OpenAI GPT-4o, DeepL, Zendesk | Detects customer language, translates via DeepL, generates response in GPT-4o, translates back, and posts to Zendesk | Advanced |
| 28 | Autonomous Web Browsing Agent | Webhook | OpenAI GPT-4o, Browserless, LangChain | Agent that can browse websites, extract information, and fill out forms autonomously using tool-calling | Advanced |
| 29 | Gemini Study Tutor | Chat trigger | Google Gemini, Google Docs | Interactive study tutor that quizzes users, explains concepts with analogies, and tracks progress in Google Docs | Medium |
| 30 | GPT-4 Negotiation Simulator | Chat trigger | OpenAI GPT-4, MongoDB | Role-plays negotiation scenarios for sales training; scores performance and stores session analytics | Medium |
| 31 | Mistral Lightweight API Bot | Webhook | Mistral, Redis | Fast API chatbot using Mistral Small with Redis caching for high-throughput, low-latency responses | Basic |
| 32 | Claude Creative Writing Partner | Chat trigger | Anthropic Claude, Google Docs | Collaborative fiction writing assistant that maintains story continuity and character consistency | Medium |
| 33 | Multi-LLM Consensus Agent | Webhook | OpenAI, Anthropic, Google Gemini | Queries three LLMs with the same prompt, compares answers, and returns the consensus or flags disagreements | Advanced |
| 34 | GPT-4o Appointment Booking Bot | Chat trigger | OpenAI GPT-4o, Calendly, Twilio | Conversational appointment scheduler that checks availability on Calendly and confirms via SMS | Medium |
| 35 | LangChain ReAct Agent | Webhook | LangChain, OpenAI, Wikipedia API, Calculator | Implements the ReAct (Reason+Act) pattern for step-by-step reasoning with tool use | Advanced |
| 36 | Claude Compliance Checker | Webhook | Anthropic Claude, Google Sheets | Reviews text against compliance rules defined in Google Sheets and flags violations with explanations | Medium |
| 37 | GPT-4 Interview Prep Coach | Chat trigger | OpenAI GPT-4, Airtable | Simulates technical and behavioral interview questions, provides feedback, and tracks improvement over time | Medium |
| 38 | Ollama Summarization Service | Webhook | Ollama (Llama 3), HTTP Request | Self-hosted summarization API endpoint that processes long texts using local Llama 3 model | Basic |
| 39 | GPT-4o Context Window Manager | Webhook | OpenAI GPT-4o, Redis, PostgreSQL | Manages conversations exceeding context limits by summarizing old messages and maintaining rolling context | Advanced |
| 40 | Claude Ethical Review Agent | Webhook | Anthropic Claude, Slack | Reviews AI-generated content for ethical concerns, bias, and harmful language before publication | Medium |
| 41 | Gemini Data Analyst Chat | Chat trigger | Google Gemini, BigQuery | Natural language interface to BigQuery -- users ask questions in plain English and get SQL results back | Advanced |
| 42 | GPT-4 Persona Switcher | Chat trigger | OpenAI GPT-4, Supabase | Chatbot with multiple configurable personas (teacher, coach, therapist) that users can switch between | Medium |
| 43 | Mistral Email Draft Agent | Email trigger | Mistral, Gmail, Google Contacts | Reads incoming emails, drafts context-aware replies using Mistral, and queues them for user approval | Medium |
| 44 | LangChain Plan-and-Execute Agent | Webhook | LangChain, OpenAI GPT-4o, Multiple APIs | Creates a multi-step plan for complex tasks, executes each step, and adapts the plan based on results | Advanced |
| 45 | GPT-4o Feedback Collection Bot | Chat trigger | OpenAI GPT-4o, Typeform, Airtable | Conversational feedback collector that asks dynamic follow-up questions based on user sentiment | Medium |
| 46 | Claude System Prompt Optimizer | Webhook | Anthropic Claude, Google Sheets | Takes a rough system prompt, tests it against edge cases, and iteratively refines it for better performance | Advanced |

---

## 2. RAG & Knowledge Systems

Retrieval-Augmented Generation pipelines, vector search, knowledge bases, and semantic search systems.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 47 | Pinecone Document Q&A Pipeline | Webhook | OpenAI, Pinecone, PDF Parser | Ingests PDF documents, creates embeddings, stores in Pinecone, and answers questions with source citations | Advanced |
| 48 | Weaviate Knowledge Base Builder | Cron schedule | OpenAI, Weaviate, Confluence | Syncs Confluence pages into Weaviate vector store nightly with automatic chunking and embedding | Medium |
| 49 | Qdrant Semantic Search API | Webhook | Cohere, Qdrant, HTTP Request | Semantic search endpoint that finds the most relevant documents in Qdrant using Cohere embeddings | Medium |
| 50 | Chroma Local RAG System | Webhook | Ollama, Chroma, File System | Fully local RAG pipeline using Ollama for embeddings and generation with Chroma as the vector store | Medium |
| 51 | Multi-Source RAG Aggregator | Webhook | OpenAI, Pinecone, Google Drive, Notion, Slack | Ingests documents from multiple sources into a unified Pinecone index for cross-platform search | Advanced |
| 52 | Hybrid Search RAG Pipeline | Webhook | OpenAI, Weaviate | Combines dense vector search with BM25 keyword search in Weaviate for higher retrieval accuracy | Advanced |
| 53 | RAG with Reranking | Webhook | OpenAI, Cohere Rerank, Pinecone | Retrieves candidate documents from Pinecone, reranks with Cohere, and generates answers from top results | Advanced |
| 54 | Confluence Wiki RAG Bot | Slack message | OpenAI, Qdrant, Confluence, Slack | Slack bot that answers team questions by searching company wiki stored in Qdrant vector database | Medium |
| 55 | CSV Data RAG System | File upload trigger | OpenAI, Chroma | Uploads CSV files, converts rows to text chunks with metadata, embeds into Chroma for natural language queries | Medium |
| 56 | GitHub Repository RAG | Cron schedule | OpenAI, Pinecone, GitHub | Indexes an entire GitHub repository's code and docs into Pinecone for natural language code search | Advanced |
| 57 | Notion Knowledge Assistant | Chat trigger | Anthropic Claude, Weaviate, Notion | Indexes all Notion workspace pages into Weaviate and provides a chat interface for knowledge retrieval | Medium |
| 58 | Legal Document RAG Pipeline | Webhook | OpenAI, Pinecone, PDF Parser | Specialized RAG for legal documents with clause-level chunking, metadata tagging, and precedent citation | Advanced |
| 59 | Auto-Updating Knowledge Base | Cron schedule | OpenAI, Qdrant, RSS Feed | Monitors RSS feeds for new articles, automatically embeds and indexes them in Qdrant for up-to-date search | Medium |
| 60 | Customer Support RAG | Chat trigger | OpenAI GPT-4o, Pinecone, Zendesk | Searches support ticket history and help center articles to answer customer questions with relevant context | Advanced |
| 61 | Medical Literature RAG | Webhook | OpenAI, Weaviate, PubMed API | Indexes PubMed abstracts into Weaviate for evidence-based medical question answering with citations | Advanced |
| 62 | Embedding Model Comparison Pipeline | Webhook | OpenAI, Cohere, Hugging Face, Qdrant | Tests the same query against three embedding models and compares retrieval quality scores | Advanced |
| 63 | Chunking Strategy Optimizer | Webhook | OpenAI, Chroma | Experiments with different text chunking strategies (fixed, semantic, recursive) and evaluates retrieval quality | Advanced |
| 64 | Spreadsheet RAG Interface | Webhook | OpenAI, Qdrant, Google Sheets | Converts spreadsheet rows into embeddable text, indexes in Qdrant, and answers questions about the data | Medium |
| 65 | RAG Evaluation Pipeline | Cron schedule | OpenAI, Pinecone, Google Sheets | Runs test queries against the RAG system, scores answers for relevance and faithfulness, logs results | Advanced |
| 66 | Product Catalog RAG | Webhook | OpenAI, Weaviate, Shopify | Indexes Shopify product catalog into Weaviate for natural language product discovery and recommendations | Medium |
| 67 | Email Archive RAG System | Cron schedule | OpenAI, Pinecone, Gmail | Indexes email history into Pinecone for searching past conversations by topic or context | Medium |
| 68 | Wikipedia RAG Knowledge Base | Webhook | OpenAI, Chroma, Wikipedia API | Fetches Wikipedia articles on requested topics, embeds them into Chroma, and answers follow-up questions | Medium |
| 69 | Slack Channel RAG Archive | Cron schedule | OpenAI, Qdrant, Slack | Archives Slack channel history into Qdrant for searching past discussions and institutional knowledge | Medium |
| 70 | PDF Portfolio RAG | File upload trigger | OpenAI, Pinecone, PDF Parser | Batch ingests a folder of PDFs with metadata tagging per document for filtered retrieval queries | Medium |
| 71 | Multi-Language RAG Pipeline | Webhook | OpenAI, Cohere, Pinecone, DeepL | Handles queries in any language by translating, searching English embeddings, and translating responses back | Advanced |
| 72 | RAG Citation Validator | Webhook | OpenAI, Pinecone | Post-processes RAG answers to verify each claim is actually supported by the retrieved source chunks | Advanced |
| 73 | Real-Time News RAG | Webhook | OpenAI, Weaviate, NewsAPI | Continuously indexes breaking news articles and answers questions about current events with source links | Medium |
| 74 | Hierarchical RAG System | Webhook | OpenAI, Pinecone | Two-tier retrieval: first retrieves relevant document summaries, then drills into specific chunks for detail | Advanced |
| 75 | FAQ Auto-Generator from RAG | Cron schedule | OpenAI, Qdrant, Notion | Analyzes most-asked questions from the RAG system and auto-generates an FAQ page published to Notion | Medium |
| 76 | Agentic RAG with Self-Reflection | Webhook | OpenAI GPT-4o, LangChain, Pinecone | RAG agent that evaluates its own retrieval quality and re-queries with refined terms if results are poor | Advanced |
| 77 | Knowledge Graph RAG Hybrid | Webhook | OpenAI, Neo4j, Pinecone | Combines vector search in Pinecone with graph traversal in Neo4j for entity-aware knowledge retrieval | Advanced |
| 78 | Incremental Index Updater | File system trigger | OpenAI, Qdrant | Watches a folder for new/modified files and incrementally updates the Qdrant index without full re-indexing | Medium |
| 79 | RAG Guardrails Pipeline | Webhook | OpenAI, Pinecone, LangChain | Adds input/output guardrails to RAG -- blocks off-topic queries and validates answer relevance before returning | Advanced |
| 80 | Conversational RAG with Memory | Chat trigger | OpenAI, Weaviate, Redis | RAG chatbot that maintains conversation context in Redis and refines searches based on dialogue history | Advanced |
| 81 | Document Comparison RAG | File upload trigger | OpenAI, Chroma | Ingests two documents, indexes both, and answers comparative questions highlighting differences and similarities | Medium |

---

## 3. Content Generation

Automated content creation for blogs, social media, newsletters, and marketing materials.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 82 | Blog Post Auto-Writer | Cron schedule | OpenAI GPT-4o, WordPress, Unsplash | Generates weekly blog posts on trending topics with AI-sourced images and publishes directly to WordPress | Medium |
| 83 | Social Media Content Calendar | Cron schedule | Anthropic Claude, Buffer, Airtable | Creates a month of social media posts across platforms, schedules via Buffer, and tracks in Airtable | Medium |
| 84 | LinkedIn Post Generator | Webhook | OpenAI GPT-4o, LinkedIn API, Google Trends | Generates thought leadership LinkedIn posts based on trending industry topics | Medium |
| 85 | Newsletter Writer & Sender | Cron schedule | OpenAI GPT-4o, Mailchimp, RSS Feed | Curates top articles from RSS feeds, writes newsletter summaries, and sends via Mailchimp weekly | Medium |
| 86 | Product Description Generator | Webhook | Anthropic Claude, Shopify, Google Sheets | Generates SEO-optimized product descriptions from specs in Google Sheets and updates Shopify listings | Medium |
| 87 | Twitter/X Thread Creator | Webhook | OpenAI GPT-4o, Twitter API | Converts long-form content into engaging Twitter thread format with hooks, numbered points, and CTAs | Basic |
| 88 | YouTube Script Writer | Webhook | Anthropic Claude, Google Docs, YouTube API | Writes video scripts with intro hooks, chapters, and CTAs; analyzes top-performing videos for inspiration | Medium |
| 89 | AI Copywriting A/B Variants | Webhook | OpenAI GPT-4o, Google Sheets | Generates multiple copy variants for headlines, CTAs, and ad copy with different tones and angles | Basic |
| 90 | SEO Article Optimizer | Webhook | OpenAI GPT-4o, Ahrefs API, WordPress | Analyzes keyword opportunities, writes SEO-optimized articles with proper heading structure, and publishes | Advanced |
| 91 | Podcast Show Notes Generator | Webhook | OpenAI GPT-4o, AssemblyAI, Notion | Transcribes podcast episodes, generates show notes with timestamps and key takeaways, saves to Notion | Medium |
| 92 | Email Campaign Copywriter | Webhook | Anthropic Claude, Mailchimp | Writes a 5-email drip campaign sequence with personalization tokens based on campaign brief and audience | Medium |
| 93 | Press Release Generator | Webhook | OpenAI GPT-4o, Google Docs, Slack | Drafts press releases from bullet points, follows AP style, and sends draft for review in Slack | Medium |
| 94 | Instagram Caption Creator | Webhook | OpenAI GPT-4o, Instagram API | Generates engaging Instagram captions with relevant hashtags and emoji usage calibrated to brand voice | Basic |
| 95 | Technical Documentation Writer | GitHub webhook | Anthropic Claude, GitHub, Markdown | Auto-generates API documentation from code comments and function signatures when code is pushed | Advanced |
| 96 | Gemini Creative Story Generator | Webhook | Google Gemini, Google Docs | Generates short fiction stories based on genre, theme, and character prompts with consistent narrative voice | Basic |
| 97 | Content Repurposer Pipeline | Webhook | OpenAI GPT-4o, Buffer, WordPress, LinkedIn | Takes one blog post and repurposes it into tweets, LinkedIn posts, email snippet, and Instagram caption | Medium |
| 98 | Landing Page Copy Generator | Webhook | Anthropic Claude, Webflow API | Generates hero copy, feature descriptions, testimonials layout, and CTA text for landing pages | Medium |
| 99 | Multilingual Content Translator | Webhook | OpenAI GPT-4o, DeepL, WordPress | Translates blog posts into 5 languages while preserving tone and cultural nuances, publishes all versions | Medium |
| 100 | Case Study Auto-Writer | Webhook | OpenAI GPT-4o, Airtable, Google Docs | Pulls client metrics from Airtable, generates narrative case studies with data highlights, outputs to Google Docs | Medium |
| 101 | Quora Answer Generator | Cron schedule | Anthropic Claude, Quora API, Google Search | Finds relevant Quora questions in your niche, drafts authoritative answers with supporting evidence | Medium |
| 102 | White Paper Outline Generator | Webhook | OpenAI GPT-4, Google Docs | Creates detailed white paper outlines with section summaries, data requirements, and narrative arc | Medium |
| 103 | AI Ad Copy for Google Ads | Webhook | OpenAI GPT-4o, Google Ads API, Google Sheets | Generates responsive search ad headlines and descriptions that comply with character limits and policies | Medium |
| 104 | Content Tone Adjuster | Webhook | Anthropic Claude | Rewrites existing content to match a target tone -- professional, casual, humorous, urgent, empathetic | Basic |
| 105 | Video Description & Tags Generator | Webhook | OpenAI GPT-4o, YouTube API | Generates optimized YouTube video descriptions, tags, and thumbnail text suggestions from video titles | Basic |
| 106 | Product Review Summarizer & Responder | Cron schedule | OpenAI GPT-4o, Shopify, Slack | Summarizes new product reviews, drafts personalized responses, and flags negative reviews for urgent attention | Medium |
| 107 | Ebook Chapter Drafter | Webhook | Anthropic Claude, Google Docs | Generates ebook chapters from outlines with consistent style, transitions, and internal cross-references | Medium |
| 108 | AI-Powered RSS to Blog | Cron schedule | OpenAI GPT-4o, RSS Feed, WordPress | Monitors industry RSS feeds, identifies trending themes, and writes original commentary blog posts | Medium |
| 109 | Meta Description Bulk Generator | Webhook | Mistral, Google Sheets | Generates SEO meta descriptions for hundreds of pages from a spreadsheet of URLs and page titles | Basic |
| 110 | Social Proof Content Creator | Webhook | OpenAI GPT-4o, Typeform, Airtable | Converts customer survey responses into polished testimonials and social proof snippets | Basic |
| 111 | Content Gap Analyzer & Writer | Cron schedule | OpenAI GPT-4o, Ahrefs API, WordPress | Identifies content gaps vs. competitors, generates topic briefs, writes articles to fill the gaps | Advanced |
| 112 | AI Meme Caption Generator | Webhook | OpenAI GPT-4o, Imgflip API | Generates contextually relevant meme captions for popular templates based on topic or brand messaging | Basic |
| 113 | Changelog Auto-Writer | GitHub webhook | Anthropic Claude, GitHub, Slack | Reads merged PRs and commit messages, generates human-readable changelogs, and posts to Slack | Medium |
| 114 | Content Calendar Planner | Cron schedule | OpenAI GPT-4o, Airtable, Google Calendar | Plans 30 days of content with topics, formats, and publish dates; creates calendar events for deadlines | Medium |
| 115 | Personalized Outreach Emailer | Webhook | Anthropic Claude, Apollo.io, Gmail | Generates personalized cold outreach emails based on prospect LinkedIn data and company information | Medium |
| 116 | AI Recipe Content Creator | Webhook | OpenAI GPT-4o, WordPress, DALL-E | Generates original recipes with ingredient lists, step-by-step instructions, and AI-generated food photography | Medium |

---

## 4. Image & Vision AI

Image generation, analysis, enhancement, and computer vision workflows.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 117 | DALL-E Bulk Image Generator | Webhook | OpenAI DALL-E, Google Drive | Generates batches of images from text prompts and organizes them in labeled Google Drive folders | Basic |
| 118 | Stability AI Product Photo Creator | Webhook | Stability AI, Shopify, AWS S3 | Generates professional product photos on clean backgrounds and uploads to Shopify and S3 | Medium |
| 119 | GPT-4o Vision Invoice Extractor | File upload trigger | OpenAI GPT-4o Vision, Google Sheets, QuickBooks | Extracts line items, totals, and vendor info from invoice images and enters into accounting systems | Advanced |
| 120 | AI Brand Logo Generator Pipeline | Webhook | DALL-E, Stability AI, Google Drive | Generates multiple logo concepts from brand brief, creates variations in different styles and color schemes | Medium |
| 121 | Image Alt-Text Generator | Cron schedule | OpenAI GPT-4o Vision, WordPress | Scans WordPress media library for images missing alt-text and generates descriptive, SEO-friendly alt tags | Medium |
| 122 | Replicate Image Upscaler | Webhook | Replicate (Real-ESRGAN), AWS S3 | Upscales low-resolution images to 4x resolution using Real-ESRGAN on Replicate and stores in S3 | Basic |
| 123 | AI Social Media Graphics | Webhook | DALL-E, Stability AI, Buffer | Generates branded social media graphics for quotes, announcements, and promotions in platform-specific sizes | Medium |
| 124 | GPT-4o Screenshot Analyzer | Webhook | OpenAI GPT-4o Vision, Slack | Analyzes UI screenshots for accessibility issues, design inconsistencies, and UX improvement suggestions | Medium |
| 125 | Damage Assessment from Photos | Webhook | OpenAI GPT-4o Vision, Airtable, Email | Insurance claim photo analyzer that estimates damage severity and generates preliminary assessment reports | Advanced |
| 126 | AI Interior Design Visualizer | Webhook | Stability AI (SDXL), Replicate, Google Drive | Generates interior design concepts from room photos and style preferences using image-to-image models | Advanced |
| 127 | Product Photo Background Remover | Webhook | Replicate (RemBG), Shopify, AWS S3 | Automatically removes backgrounds from product photos and replaces with clean white or custom backgrounds | Basic |
| 128 | DALL-E Blog Header Generator | Webhook | OpenAI DALL-E, WordPress | Auto-generates unique blog header images based on article title and topic when new posts are created | Basic |
| 129 | Hugging Face Image Classifier | Webhook | Hugging Face, Google Sheets | Classifies uploaded images into categories using pre-trained models and logs predictions with confidence scores | Medium |
| 130 | Batch Image Watermarker | File system trigger | Replicate, Google Drive, AWS S3 | Applies AI-generated watermarks to batches of images while preserving visual quality | Basic |
| 131 | Real Estate Photo Enhancer | Webhook | Replicate, Stability AI, Zillow API | Enhances real estate listing photos with better lighting, decluttering suggestions, and virtual staging | Advanced |
| 132 | AI Mood Board Generator | Webhook | DALL-E, Stability AI, Google Slides | Creates visual mood boards for design projects by generating themed image collections and assembling layouts | Medium |
| 133 | Receipt Scanner & Expense Logger | File upload trigger | OpenAI GPT-4o Vision, Google Sheets, QuickBooks | Photographs receipts, extracts merchant/amount/date/category, and logs expenses automatically | Medium |
| 134 | Compliance Badge Detector | Webhook | OpenAI GPT-4o Vision, Airtable | Scans product packaging images to verify required compliance badges and certification marks are present | Medium |
| 135 | AI Fashion Outfit Recommender | Webhook | OpenAI GPT-4o Vision, Replicate, Email | Analyzes wardrobe photos and generates outfit combination recommendations with visual previews | Advanced |
| 136 | DALL-E Children's Book Illustrator | Webhook | OpenAI DALL-E, Google Docs, Google Drive | Generates consistent character illustrations for children's stories based on character descriptions | Medium |
| 137 | Satellite Image Change Detector | Cron schedule | Hugging Face, Google Earth API, Slack | Compares satellite images over time to detect land use changes, construction, or environmental shifts | Advanced |
| 138 | AI Thumbnail A/B Tester | Webhook | DALL-E, Stability AI, Google Sheets | Generates multiple thumbnail variations for YouTube/blog posts and tracks click-through rates for optimization | Medium |
| 139 | Vehicle Damage Classifier | Webhook | Hugging Face, OpenAI GPT-4o Vision, Airtable | Classifies vehicle damage types from photos (dent, scratch, crack) with severity ratings for fleet management | Advanced |
| 140 | QR Code & Barcode Reader Pipeline | Webhook | OpenAI GPT-4o Vision, Google Sheets | Reads QR codes and barcodes from images, decodes content, and logs results for inventory tracking | Medium |
| 141 | AI Style Transfer Pipeline | Webhook | Replicate, Stability AI, Google Drive | Applies artistic style transfer to photos (e.g., impressionist, watercolor, pixel art) for marketing assets | Medium |

---

## 5. Voice & Audio AI

Speech synthesis, transcription, voice cloning, and audio processing workflows.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 142 | ElevenLabs Podcast Generator | Cron schedule | OpenAI GPT-4o, ElevenLabs, AWS S3, RSS | Generates podcast scripts, synthesizes them with ElevenLabs voices, and publishes to podcast RSS feed | Advanced |
| 143 | Whisper Meeting Transcriber | File upload trigger | OpenAI Whisper, Google Docs, Slack | Transcribes meeting recordings with speaker diarization and posts formatted notes to Slack and Google Docs | Medium |
| 144 | Deepgram Live Transcription Pipeline | Webhook | Deepgram, WebSocket, PostgreSQL | Real-time streaming transcription with keyword spotting and automatic database logging of transcripts | Advanced |
| 145 | AssemblyAI Sentiment Call Analyzer | Webhook | AssemblyAI, Airtable, Slack | Transcribes sales calls, performs sentiment analysis per speaker, and flags calls needing manager review | Advanced |
| 146 | Text-to-Speech Newsletter | Cron schedule | OpenAI GPT-4o, ElevenLabs, Mailchimp | Converts weekly newsletter to audio format with professional narration and sends both text and audio versions | Medium |
| 147 | Voice Note to Task Converter | Webhook | OpenAI Whisper, OpenAI GPT-4o, Todoist | Records voice notes, transcribes with Whisper, extracts action items with GPT-4o, and creates Todoist tasks | Medium |
| 148 | Multilingual Audio Translator | Webhook | OpenAI Whisper, OpenAI GPT-4o, ElevenLabs | Transcribes audio in any language, translates to target language, and synthesizes translated speech | Advanced |
| 149 | Podcast Episode Summarizer | Webhook | Deepgram, Anthropic Claude, Notion | Transcribes full podcast episodes, generates chapter summaries and key quotes, saves to Notion database | Medium |
| 150 | AI Radio Station Content | Cron schedule | OpenAI GPT-4o, ElevenLabs, AWS S3 | Generates news updates, weather reports, and transitions for automated radio programming | Advanced |
| 151 | Customer Call Quality Monitor | Cron schedule | AssemblyAI, OpenAI GPT-4o, Google Sheets | Batch transcribes customer service calls, scores agent performance, and identifies training opportunities | Advanced |
| 152 | Voice-Activated Home Automation | Webhook | OpenAI Whisper, OpenAI GPT-4o, Home Assistant | Processes voice commands through Whisper, interprets intent with GPT-4o, and controls smart home devices | Advanced |
| 153 | Audio Content Moderation | Webhook | Deepgram, OpenAI GPT-4o, Slack | Transcribes user-submitted audio, checks for policy violations and harmful content, flags for review | Medium |
| 154 | Lecture Note Generator from Audio | File upload trigger | OpenAI Whisper, Anthropic Claude, Notion | Transcribes university lectures, generates structured study notes with key concepts and definitions | Medium |
| 155 | ElevenLabs Voice Clone Narrator | Webhook | ElevenLabs, Google Docs, AWS S3 | Narrates documents using a cloned voice for consistent brand audio across all content | Medium |
| 156 | Real-Time Language Interpreter | Webhook | Deepgram, OpenAI GPT-4o, ElevenLabs | Near-real-time speech-to-speech translation pipeline for multilingual video conferences | Advanced |
| 157 | Audio Book Chapter Creator | Webhook | Anthropic Claude, ElevenLabs, AWS S3 | Converts written chapters into audio book format with character voices and dramatic pacing | Medium |
| 158 | Voicemail Transcription & Routing | Webhook | OpenAI Whisper, OpenAI GPT-4o, Twilio, Slack | Transcribes voicemails, classifies urgency and department, routes summaries to appropriate Slack channels | Medium |
| 159 | Music Metadata Tagger | File upload trigger | AssemblyAI, Hugging Face, Google Sheets | Analyzes audio files to detect genre, mood, tempo, and key; tags metadata for music library management | Medium |
| 160 | Accessibility Audio Descriptions | Webhook | OpenAI GPT-4o Vision, ElevenLabs | Generates audio descriptions of images and videos for visually impaired users using vision AI and TTS | Advanced |
| 161 | Interview Transcription & Highlights | File upload trigger | Deepgram, OpenAI GPT-4o, Notion | Transcribes job interviews, extracts key competency signals, and generates structured evaluation summaries | Medium |
| 162 | Pronunciation Assessment Bot | Webhook | Deepgram, OpenAI GPT-4o, ElevenLabs | Language learning tool that compares user pronunciation against reference audio and provides feedback | Advanced |
| 163 | Ambient Sound Classifier | Webhook | Hugging Face, Airtable | Classifies environmental audio (traffic, nature, construction) for noise monitoring and urban planning data | Medium |
| 164 | AI DJ Transition Generator | Webhook | AssemblyAI, ElevenLabs, OpenAI GPT-4o | Generates spoken DJ transitions between songs based on metadata, mood, and tempo analysis | Medium |
| 165 | Call Center Analytics Dashboard | Cron schedule | AssemblyAI, OpenAI GPT-4o, Google Sheets, Slack | Processes daily call recordings, extracts CSAT indicators, common issues, and resolution rates | Advanced |
| 166 | Voice Emotion Detector | Webhook | Deepgram, Hugging Face, Airtable | Detects emotions from voice recordings using acoustic analysis and logs emotional patterns over time | Advanced |

---

## 6. Email & Communication AI

Intelligent email processing, automated responses, and communication enhancement.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 167 | Smart Email Classifier & Router | Email trigger | OpenAI GPT-4o, Gmail, Slack, Airtable | Classifies incoming emails by intent (support, sales, billing, spam) and routes to appropriate channels | Medium |
| 168 | AI Email Response Drafter | Email trigger | Anthropic Claude, Gmail, Google Sheets | Drafts context-aware email replies based on email thread history and approved response templates | Medium |
| 169 | Meeting Summary Email Dispatcher | Calendar trigger | OpenAI GPT-4o, Google Calendar, Gmail | After meetings, sends AI-generated summary emails with action items to all attendees automatically | Medium |
| 170 | Sentiment-Based Email Escalation | Email trigger | OpenAI GPT-4o, Gmail, Slack, PagerDuty | Detects angry or frustrated customer emails and immediately escalates to managers via Slack and PagerDuty | Medium |
| 171 | Multilingual Email Auto-Responder | Email trigger | OpenAI GPT-4o, DeepL, Gmail | Detects email language, translates to English for processing, generates reply, translates back and sends | Medium |
| 172 | Email Newsletter Curator | Cron schedule | OpenAI GPT-4o, Gmail, Mailchimp | Scans inbox for industry newsletters, extracts top stories, compiles a digest, and forwards to your list | Medium |
| 173 | AI Follow-Up Email Scheduler | Cron schedule | Anthropic Claude, Gmail, Google Sheets | Tracks sent emails without replies, generates personalized follow-ups, and schedules them at optimal times | Medium |
| 174 | Customer Feedback Email Analyzer | Email trigger | OpenAI GPT-4o, Gmail, Airtable, Slack | Extracts themes, sentiment, and feature requests from customer feedback emails and logs to Airtable | Medium |
| 175 | AI Cold Email Personalizer | Webhook | Anthropic Claude, Apollo.io, Gmail | Researches prospects, crafts hyper-personalized cold emails referencing specific company news and pain points | Medium |
| 176 | Email Thread Summarizer | Webhook | OpenAI GPT-4o, Gmail, Slack | Summarizes long email threads into concise bullet points with decisions, action items, and open questions | Basic |
| 177 | Invoice Email Processor | Email trigger | OpenAI GPT-4o Vision, Gmail, QuickBooks, Google Sheets | Extracts invoice data from email attachments, validates amounts, and creates entries in QuickBooks | Advanced |
| 178 | Smart Unsubscribe Manager | Cron schedule | OpenAI GPT-4o, Gmail, Google Sheets | Identifies promotional and newsletter emails, categorizes them, and recommends which to unsubscribe from | Medium |
| 179 | AI Email Subject Line Optimizer | Webhook | OpenAI GPT-4o, Mailchimp, Google Sheets | Generates and A/B tests email subject lines to maximize open rates based on historical performance data | Medium |
| 180 | Slack-to-Email Digest Generator | Cron schedule | OpenAI GPT-4o, Slack, Gmail | Summarizes daily Slack activity across channels into a formatted email digest for executives | Medium |
| 181 | Automated RFP Email Responder | Email trigger | Anthropic Claude, Gmail, Google Drive | Detects RFP/RFI emails, pulls relevant case studies and pricing from Drive, and drafts initial responses | Advanced |
| 182 | Email Attachment Analyzer | Email trigger | OpenAI GPT-4o Vision, Gmail, Slack, Google Drive | Scans email attachments for content type, extracts key information, and routes to appropriate folders | Medium |
| 183 | AI Out-of-Office Responder | Email trigger | OpenAI GPT-4o, Gmail, Google Calendar | Intelligent OOO that checks urgency, provides relevant resources for urgent queries, and queues non-urgent | Medium |
| 184 | Email Campaign Performance Reporter | Cron schedule | OpenAI GPT-4o, Mailchimp, Google Sheets, Slack | Analyzes email campaign metrics, generates narrative performance reports, and posts insights to Slack | Medium |
| 185 | Contract Email Tracker | Email trigger | Anthropic Claude, Gmail, Airtable, Slack | Detects contract-related emails, extracts terms and deadlines, updates tracking database, sends reminders | Medium |
| 186 | AI Email Compliance Checker | Email trigger | Anthropic Claude, Gmail, Slack | Scans outgoing emails for compliance issues (GDPR, financial regulations, legal risks) before sending | Medium |
| 187 | Customer Win-Back Email Generator | Cron schedule | OpenAI GPT-4o, Stripe, Gmail | Identifies churned customers from Stripe, generates personalized win-back emails with special offers | Medium |
| 188 | Email-to-CRM Logger | Email trigger | OpenAI GPT-4o, Gmail, HubSpot | Extracts contact info and interaction details from emails and logs them as activities in HubSpot CRM | Medium |
| 189 | Vendor Communication Tracker | Email trigger | OpenAI GPT-4o, Gmail, Airtable | Tracks vendor emails, extracts delivery dates and pricing changes, and maintains a vendor communication log | Medium |
| 190 | AI Meeting Request Processor | Email trigger | OpenAI GPT-4o, Gmail, Google Calendar | Reads meeting request emails, checks availability, proposes times, and drafts acceptance/decline responses | Medium |
| 191 | Email Tone Adjuster | Webhook | Anthropic Claude, Gmail | Rewrites drafted emails to match desired tone (formal, friendly, assertive, diplomatic) before sending | Basic |
| 192 | Multi-Inbox Priority Dashboard | Cron schedule | OpenAI GPT-4o, Gmail, Outlook, Slack | Monitors multiple email accounts, prioritizes messages by urgency and sender importance, posts daily digest | Medium |
| 193 | AI Event Invitation Manager | Email trigger | OpenAI GPT-4o, Gmail, Google Calendar, Slack | Processes event invitation emails, evaluates relevance, adds to calendar or declines with appropriate response | Medium |
| 194 | Email Knowledge Extractor | Email trigger | OpenAI GPT-4o, Gmail, Notion | Extracts useful knowledge, tips, and resources from emails and organizes into a Notion knowledge base | Medium |
| 195 | Customer Complaint Resolution Pipeline | Email trigger | Anthropic Claude, Gmail, Zendesk, Slack | Classifies complaint severity, generates empathetic responses with resolution steps, creates support tickets | Advanced |
| 196 | Weekly Email Analytics Report | Cron schedule | OpenAI GPT-4o, Gmail, Google Sheets | Analyzes email patterns -- response times, volume, top senders -- and generates productivity insights | Medium |

---

## 7. Data Processing AI

Intelligent data cleaning, transformation, enrichment, and analysis workflows.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 197 | AI Data Cleaner & Normalizer | Webhook | OpenAI GPT-4o, Google Sheets | Cleans messy spreadsheet data -- standardizes formats, fixes typos, fills missing values using AI inference | Medium |
| 198 | Automated Survey Analyzer | Webhook | OpenAI GPT-4o, Typeform, Google Sheets, Slack | Processes survey responses, performs sentiment analysis, identifies themes, and generates summary reports | Medium |
| 199 | AI Entity Extraction Pipeline | Webhook | OpenAI GPT-4o, Hugging Face, Airtable | Extracts named entities (people, companies, locations, dates) from unstructured text and stores structured data | Medium |
| 200 | CSV Anomaly Detector | File upload trigger | OpenAI GPT-4o, Google Sheets, Slack | Scans CSV data for statistical anomalies, outliers, and data quality issues and flags them for review | Medium |
| 201 | Natural Language SQL Generator | Webhook | OpenAI GPT-4o, PostgreSQL | Converts plain English questions into SQL queries, executes them, and returns formatted results | Medium |
| 202 | AI Data Deduplication Pipeline | Webhook | OpenAI GPT-4o, Cohere, Airtable | Uses embeddings to find fuzzy duplicate records that exact matching would miss and merges them | Advanced |
| 203 | Competitor Price Monitor | Cron schedule | OpenAI GPT-4o, HTTP Request, Google Sheets, Slack | Scrapes competitor pricing pages, extracts price data with AI, tracks changes, and alerts on significant shifts | Medium |
| 204 | Web Scraping Data Enrichment | Webhook | OpenAI GPT-4o, HTTP Request, Airtable | Enriches contact or company records by scraping public web data and extracting relevant information | Medium |
| 205 | AI JSON Schema Validator | Webhook | OpenAI GPT-4o, Google Sheets | Validates incoming JSON data against expected schemas and auto-corrects minor formatting issues | Basic |
| 206 | Sentiment Trend Tracker | Cron schedule | OpenAI GPT-4o, Twitter API, Google Sheets | Monitors brand mentions on social media, performs sentiment analysis, and tracks sentiment trends over time | Medium |
| 207 | AI Address Standardizer | Webhook | OpenAI GPT-4o, Google Maps, Google Sheets | Standardizes messy address data to consistent format, validates with Google Maps, and geocodes locations | Medium |
| 208 | Unstructured-to-Structured Converter | Webhook | Anthropic Claude, Google Sheets | Converts unstructured text blobs (meeting notes, emails, reports) into structured database-ready rows | Medium |
| 209 | AI-Powered ETL Pipeline | Cron schedule | OpenAI GPT-4o, PostgreSQL, BigQuery | Extracts data from multiple sources, uses AI to resolve schema conflicts, transforms, and loads to BigQuery | Advanced |
| 210 | Product Review Sentiment Aggregator | Cron schedule | OpenAI GPT-4o, Shopify, Airtable | Aggregates product reviews across platforms, analyzes sentiment by product and feature, stores in Airtable | Medium |
| 211 | AI Data Categorizer | Webhook | Mistral, Airtable | Categorizes large datasets of text entries into predefined or AI-discovered categories with confidence scores | Medium |
| 212 | Log File Analyzer | File upload trigger | OpenAI GPT-4o, Slack, Google Sheets | Parses application log files, identifies error patterns and root causes, and summarizes findings | Medium |
| 213 | AI Resume Parser | Webhook | OpenAI GPT-4o, Airtable | Extracts structured candidate information from resume files -- skills, experience, education, contact info | Medium |
| 214 | Time Series Pattern Detector | Cron schedule | OpenAI GPT-4o, PostgreSQL, Slack | Analyzes time series data for seasonal patterns, trends, and anomalies; generates natural language insights | Advanced |
| 215 | AI Data Mapping Assistant | Webhook | OpenAI GPT-4o, Google Sheets | Maps fields between two different data schemas by understanding semantic meaning of column names and content | Medium |
| 216 | Multi-Source Data Reconciler | Cron schedule | OpenAI GPT-4o, PostgreSQL, Google Sheets, Slack | Compares data across multiple sources, identifies discrepancies, and generates reconciliation reports | Advanced |
| 217 | AI Regex Generator | Webhook | OpenAI GPT-4o | Generates regular expressions from natural language descriptions and validates them against test cases | Basic |
| 218 | Customer Segmentation Pipeline | Cron schedule | OpenAI GPT-4o, PostgreSQL, Google Sheets | Analyzes customer data to create behavioral segments with descriptive labels and targeting recommendations | Advanced |
| 219 | Spreadsheet Formula Generator | Webhook | OpenAI GPT-4o, Google Sheets | Converts plain English descriptions into complex spreadsheet formulas and inserts them into the correct cells | Basic |
| 220 | AI Data Profiling Tool | Webhook | OpenAI GPT-4o, Google Sheets | Generates comprehensive data profiles -- distributions, quality scores, completeness, and relationship analysis | Medium |
| 221 | Fuzzy Record Matcher | Webhook | Cohere, Airtable | Matches records across datasets using semantic similarity when exact keys are unavailable or inconsistent | Advanced |
| 222 | AI-Powered Pivot Table Generator | Webhook | OpenAI GPT-4o, Google Sheets | Creates pivot table configurations from natural language descriptions and generates summary statistics | Medium |
| 223 | Data Lineage Tracker | Webhook | OpenAI GPT-4o, PostgreSQL, Notion | Traces data transformations across pipeline steps and documents data lineage for governance compliance | Advanced |
| 224 | Social Media Analytics Aggregator | Cron schedule | OpenAI GPT-4o, Twitter API, LinkedIn API, Google Sheets | Pulls engagement metrics from multiple social platforms, normalizes data, and generates unified reports | Medium |
| 225 | AI Batch Geocoder | Webhook | OpenAI GPT-4o, Google Maps, Google Sheets | Geocodes large batches of addresses with intelligent fallback handling for ambiguous or partial addresses | Medium |
| 226 | Text Classification Pipeline | Webhook | Hugging Face, Cohere, Google Sheets | Classifies text data using multiple models, ensembles predictions, and exports results with confidence intervals | Medium |

---

## 8. Sales & Marketing AI

Lead generation, pipeline management, campaign optimization, and revenue intelligence.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 227 | AI Lead Scoring Engine | Cron schedule | OpenAI GPT-4o, HubSpot, Clearbit | Scores inbound leads using firmographic data, behavioral signals, and AI-predicted conversion probability | Advanced |
| 228 | Competitor Analysis Autopilot | Cron schedule | Anthropic Claude, Google Search, Notion, Slack | Monitors competitor websites, product launches, and pricing changes; generates weekly intelligence reports | Advanced |
| 229 | AI Sales Email Sequencer | Webhook | OpenAI GPT-4o, Apollo.io, Gmail, HubSpot | Creates personalized multi-touch email sequences based on prospect profile and engagement behavior | Advanced |
| 230 | Chatbot Lead Qualifier | Chat trigger | OpenAI GPT-4o, HubSpot, Slack | Website chatbot that qualifies leads through conversational discovery and routes hot leads to sales reps | Medium |
| 231 | Social Media Ad Copy Optimizer | Cron schedule | OpenAI GPT-4o, Facebook Ads API, Google Sheets | Analyzes ad performance, generates improved copy variants, and suggests budget reallocation | Advanced |
| 232 | AI Proposal Generator | Webhook | Anthropic Claude, Google Docs, HubSpot | Generates customized business proposals from CRM deal data with pricing tables and case study references | Advanced |
| 233 | Customer Churn Predictor | Cron schedule | OpenAI GPT-4o, Stripe, PostgreSQL, Slack | Analyzes usage patterns and billing data to predict churn risk and generates retention action plans | Advanced |
| 234 | AI Product Launch Planner | Webhook | OpenAI GPT-4o, Airtable, Slack, Google Docs | Creates comprehensive product launch plans with timelines, channel strategies, and messaging frameworks | Medium |
| 235 | Review Response Generator | Cron schedule | OpenAI GPT-4o, Google Business API, Yelp | Monitors new reviews across platforms, generates brand-consistent responses, and queues for approval | Medium |
| 236 | AI Pricing Optimizer | Cron schedule | OpenAI GPT-4o, Stripe, Google Sheets | Analyzes pricing data, competitor rates, and demand signals to recommend optimal pricing strategies | Advanced |
| 237 | Marketing Attribution Analyzer | Cron schedule | OpenAI GPT-4o, Google Analytics, HubSpot, Google Sheets | Maps customer journeys across touchpoints and generates AI-powered multi-touch attribution reports | Advanced |
| 238 | AI Customer Persona Builder | Webhook | OpenAI GPT-4o, HubSpot, Google Docs | Generates detailed buyer personas from CRM data with demographics, motivations, and objection patterns | Medium |
| 239 | Event Follow-Up Campaign | Webhook | Anthropic Claude, Eventbrite, Gmail, HubSpot | Generates personalized post-event follow-up emails based on attendee profile and session interests | Medium |
| 240 | AI SEO Keyword Researcher | Webhook | OpenAI GPT-4o, Ahrefs API, Google Sheets | Discovers keyword opportunities, clusters by topic, estimates traffic potential, and prioritizes by difficulty | Medium |
| 241 | Sales Call Prep Assistant | Webhook | OpenAI GPT-4o, HubSpot, LinkedIn API | Generates pre-call briefings with prospect background, recent activity, talking points, and objection handles | Medium |
| 242 | AI Testimonial Collector | Webhook | OpenAI GPT-4o, Typeform, Airtable, Slack | Sends intelligent follow-up questions to positive survey respondents to craft polished testimonials | Medium |
| 243 | Campaign ROI Calculator | Cron schedule | OpenAI GPT-4o, Google Ads, Facebook Ads, Google Sheets | Calculates ROI across all marketing channels, generates performance comparisons, and recommends budget shifts | Advanced |
| 244 | AI Deal Risk Assessor | Cron schedule | OpenAI GPT-4o, Salesforce, Slack | Analyzes pipeline deals for risk factors (stale, no next step, competitor involved) and alerts sales managers | Advanced |
| 245 | Influencer Research Agent | Webhook | OpenAI GPT-4o, Instagram API, Google Sheets | Identifies and scores potential brand influencer partners based on audience overlap and engagement quality | Medium |
| 246 | AI Win/Loss Analyzer | Cron schedule | OpenAI GPT-4o, Salesforce, Google Sheets | Analyzes closed deals to identify win/loss patterns by segment, competitor, and selling behavior | Advanced |
| 247 | Dynamic Landing Page Personalizer | Webhook | OpenAI GPT-4o, Webflow, HubSpot | Generates personalized landing page copy variants based on traffic source, industry, and visitor persona | Advanced |
| 248 | Sales Battlecard Generator | Webhook | Anthropic Claude, Google Docs, Notion | Creates competitive battlecards from competitor intelligence with objection handlers and differentiators | Medium |
| 249 | AI Referral Request Generator | Cron schedule | OpenAI GPT-4o, HubSpot, Gmail | Identifies happy customers likely to refer, generates personalized referral request emails | Medium |
| 250 | Webinar Lead Nurture Pipeline | Webhook | OpenAI GPT-4o, Zoom, Mailchimp, HubSpot | Post-webinar automation: segments attendees by engagement, generates tailored follow-up sequences | Medium |
| 251 | AI Content Performance Predictor | Webhook | OpenAI GPT-4o, Google Analytics, Google Sheets | Predicts content performance before publishing based on historical data patterns and topic trends | Advanced |
| 252 | Quarterly Business Review Generator | Cron schedule | OpenAI GPT-4o, Salesforce, Google Slides | Generates executive QBR presentations from CRM data with charts, insights, and strategic recommendations | Advanced |
| 253 | Brand Mention Sentiment Tracker | Cron schedule | OpenAI GPT-4o, Twitter API, Google Sheets, Slack | Monitors brand mentions across social platforms, tracks sentiment trends, and alerts on negative spikes | Medium |
| 254 | AI Partnership Evaluator | Webhook | Anthropic Claude, Clearbit, Google Sheets | Evaluates potential business partnerships by analyzing company fit, market overlap, and strategic alignment | Medium |
| 255 | Product-Market Fit Survey Analyzer | Webhook | OpenAI GPT-4o, Typeform, Airtable, Slack | Processes PMF survey responses, calculates key metrics, identifies patterns, and generates action recommendations | Medium |
| 256 | AI Upsell Opportunity Finder | Cron schedule | OpenAI GPT-4o, Stripe, HubSpot, Slack | Analyzes customer usage and purchase history to identify and score upsell opportunities for account managers | Advanced |

---

## 9. Code & Developer AI

Code generation, review, debugging, DevOps automation, and developer productivity.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 257 | AI Pull Request Reviewer | GitHub webhook | Anthropic Claude, GitHub, Slack | Reviews PRs for bugs, style issues, and security vulnerabilities; posts inline comments and summary | Advanced |
| 258 | Bug Report to Fix Suggester | Jira trigger | OpenAI GPT-4o, Jira, GitHub | Reads new bug reports, searches codebase for related files, and suggests potential fix approaches | Advanced |
| 259 | API Documentation Generator | GitHub webhook | Anthropic Claude, GitHub, Notion | Auto-generates REST API documentation from code when endpoints are added or modified | Medium |
| 260 | AI Unit Test Writer | Webhook | OpenAI GPT-4o, GitHub | Generates unit tests for functions and classes by analyzing code structure and edge cases | Medium |
| 261 | Dependency Vulnerability Scanner | Cron schedule | OpenAI GPT-4o, GitHub, Snyk API, Slack | Scans project dependencies for known vulnerabilities, assesses impact, and recommends upgrade paths | Medium |
| 262 | Database Migration Generator | Webhook | OpenAI GPT-4o, PostgreSQL, GitHub | Generates database migration scripts from natural language descriptions of schema changes | Medium |
| 263 | AI Commit Message Writer | GitHub webhook | OpenAI GPT-4o, GitHub | Analyzes git diffs and generates descriptive, conventional commit messages following project standards | Basic |
| 264 | Error Log Root Cause Analyzer | Webhook | OpenAI GPT-4o, Datadog, Slack | Ingests error logs, identifies root causes across stack traces, and suggests fixes with code snippets | Advanced |
| 265 | CI/CD Pipeline Failure Explainer | GitHub webhook | Anthropic Claude, GitHub Actions, Slack | Explains CI/CD build failures in plain English and suggests fixes when pipelines fail | Medium |
| 266 | AI Code Refactoring Assistant | Webhook | OpenAI GPT-4o, GitHub | Analyzes code for complexity, identifies refactoring opportunities, and generates improved versions | Medium |
| 267 | Infrastructure as Code Generator | Webhook | OpenAI GPT-4o, GitHub, AWS | Generates Terraform/CloudFormation templates from natural language infrastructure descriptions | Advanced |
| 268 | AI Sprint Planning Assistant | Cron schedule | OpenAI GPT-4o, Jira, Slack | Analyzes backlog items, estimates story points using historical velocity, and suggests sprint compositions | Medium |
| 269 | Regex to Code Converter | Webhook | OpenAI GPT-4o | Converts natural language pattern descriptions to regex and generates code implementations in any language | Basic |
| 270 | Codebase Architecture Documenter | Webhook | Anthropic Claude, GitHub, Notion | Generates architecture documentation by analyzing repository structure, dependencies, and code patterns | Advanced |
| 271 | AI Code Translation Tool | Webhook | OpenAI GPT-4o | Translates code between programming languages while preserving logic, idioms, and error handling patterns | Medium |
| 272 | Release Notes Auto-Generator | GitHub webhook | OpenAI GPT-4o, GitHub, Slack | Generates user-friendly release notes from merged PRs, categorizes changes, and publishes to Slack | Medium |
| 273 | Performance Profiling Advisor | Webhook | OpenAI GPT-4o, Datadog, Slack | Analyzes application performance metrics, identifies bottlenecks, and recommends optimization strategies | Advanced |
| 274 | SQL Query Optimizer | Webhook | OpenAI GPT-4o, PostgreSQL | Analyzes slow SQL queries, suggests index additions and query rewrites for better performance | Medium |
| 275 | AI README Generator | GitHub webhook | Anthropic Claude, GitHub | Generates comprehensive README files from repository code structure, configuration, and existing documentation | Medium |
| 276 | Incident Postmortem Writer | Webhook | OpenAI GPT-4o, PagerDuty, Notion | Generates structured incident postmortems from alerts, logs, and resolution timelines | Medium |
| 277 | API Endpoint Health Monitor | Cron schedule | OpenAI GPT-4o, HTTP Request, Slack, PagerDuty | Monitors API endpoints, detects anomalies in response patterns, and generates intelligent alert summaries | Medium |
| 278 | Code Complexity Reporter | Cron schedule | Anthropic Claude, GitHub, Google Sheets | Weekly analysis of code complexity trends across the repository with refactoring priority recommendations | Medium |
| 279 | AI Feature Flag Manager | Webhook | OpenAI GPT-4o, LaunchDarkly, Slack | Analyzes feature flag usage, identifies stale flags, and suggests cleanup actions for tech debt reduction | Medium |
| 280 | Stack Overflow Answer Finder | Webhook | OpenAI GPT-4o, Google Search, Slack | Searches for relevant Stack Overflow answers to developer questions and synthesizes a custom solution | Basic |
| 281 | Docker Compose Generator | Webhook | OpenAI GPT-4o | Generates Docker Compose configurations from natural language descriptions of multi-service architectures | Medium |

---

## 10. Business Intelligence AI

Reporting, analytics, forecasting, and data-driven decision support.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 282 | AI Weekly KPI Reporter | Cron schedule | OpenAI GPT-4o, Google Sheets, Slack | Generates narrative weekly KPI reports with trend analysis, anomaly explanations, and recommendations | Medium |
| 283 | Revenue Forecasting Pipeline | Cron schedule | OpenAI GPT-4o, Stripe, Salesforce, Google Sheets | Combines historical revenue data with pipeline signals to generate AI-enhanced revenue forecasts | Advanced |
| 284 | Customer Cohort Analyzer | Cron schedule | OpenAI GPT-4o, PostgreSQL, Google Sheets | Performs cohort analysis on customer data, identifies retention patterns, and generates actionable insights | Advanced |
| 285 | Natural Language Dashboard Query | Webhook | OpenAI GPT-4o, BigQuery, Google Sheets | Ask business questions in plain English and get formatted answers with data visualizations | Advanced |
| 286 | Competitive Intelligence Tracker | Cron schedule | Anthropic Claude, Google Search, Airtable, Slack | Tracks competitor hiring, product launches, and market positioning changes; generates weekly briefings | Medium |
| 287 | AI Financial Report Narrator | Cron schedule | OpenAI GPT-4o, QuickBooks, Google Docs | Converts financial data into narrative reports with executive summaries and variance explanations | Advanced |
| 288 | Supply Chain Risk Analyzer | Cron schedule | OpenAI GPT-4o, Airtable, NewsAPI, Slack | Monitors news for supply chain disruption signals and assesses impact on current vendor relationships | Medium |
| 289 | Employee Engagement Analyzer | Cron schedule | OpenAI GPT-4o, Slack, Google Sheets | Analyzes Slack communication patterns to generate anonymized team engagement and collaboration metrics | Advanced |
| 290 | Market Trend Detector | Cron schedule | OpenAI GPT-4o, NewsAPI, Google Trends API, Notion | Identifies emerging market trends from news and search data; generates weekly trend briefings for strategy teams | Medium |
| 291 | AI Budget Variance Explainer | Cron schedule | OpenAI GPT-4o, QuickBooks, Google Sheets, Slack | Compares actual vs. budgeted spending, explains variances with context, and flags concerning trends | Medium |
| 292 | Customer Lifetime Value Calculator | Cron schedule | OpenAI GPT-4o, Stripe, PostgreSQL | Calculates and predicts customer LTV using transaction history and AI-enhanced behavioral modeling | Advanced |
| 293 | Product Usage Analytics Reporter | Cron schedule | OpenAI GPT-4o, Mixpanel, Slack, Notion | Summarizes product usage patterns, identifies feature adoption trends, and generates growth recommendations | Medium |
| 294 | AI Board Meeting Prep | Cron schedule | OpenAI GPT-4o, Google Sheets, Google Slides | Generates board meeting materials with financial summaries, KPI dashboards, and strategic talking points | Advanced |
| 295 | Sales Territory Optimizer | Cron schedule | OpenAI GPT-4o, Salesforce, Google Sheets | Analyzes sales data by territory, identifies imbalances, and recommends territory realignment strategies | Advanced |
| 296 | Pricing Elasticity Analyzer | Cron schedule | OpenAI GPT-4o, Stripe, Google Sheets | Analyzes how price changes affect demand and generates elasticity reports with pricing recommendations | Advanced |
| 297 | AI Executive Dashboard Narrator | Cron schedule | OpenAI GPT-4o, Multiple APIs, Slack | Pulls data from multiple business systems and generates a daily narrative executive summary | Medium |
| 298 | Inventory Demand Forecaster | Cron schedule | OpenAI GPT-4o, Shopify, Google Sheets | Predicts inventory demand based on historical sales, seasonality, and market signals | Advanced |
| 299 | NPS Trend Analyzer | Cron schedule | OpenAI GPT-4o, Typeform, Google Sheets, Slack | Tracks Net Promoter Score over time, correlates with product changes, and identifies satisfaction drivers | Medium |
| 300 | AI Benchmarking Reporter | Cron schedule | OpenAI GPT-4o, Google Sheets, Industry APIs | Compares company metrics against industry benchmarks and generates gap analysis reports | Medium |
| 301 | Cash Flow Predictor | Cron schedule | OpenAI GPT-4o, QuickBooks, Stripe, Slack | Forecasts cash flow using AR/AP data, recurring revenue, and seasonal patterns; alerts on potential shortfalls | Advanced |
| 302 | Website Conversion Funnel Analyzer | Cron schedule | OpenAI GPT-4o, Google Analytics, Slack | Identifies conversion funnel drop-off points, generates hypotheses for causes, and suggests A/B tests | Medium |
| 303 | AI Risk Assessment Dashboard | Cron schedule | Anthropic Claude, Multiple APIs, Google Sheets | Aggregates business risk indicators (financial, operational, market) and generates risk score narratives | Advanced |
| 304 | Customer Health Score Calculator | Cron schedule | OpenAI GPT-4o, HubSpot, Stripe, Slack | Calculates customer health scores from product usage, support tickets, and billing data; flags at-risk accounts | Advanced |
| 305 | Market Sizing Estimator | Webhook | OpenAI GPT-4o, Google Search, Google Sheets | Estimates Total Addressable Market using public data, growth rates, and AI reasoning for new market entries | Medium |
| 306 | AI OKR Progress Tracker | Cron schedule | OpenAI GPT-4o, Airtable, Slack | Tracks OKR progress across teams, identifies at-risk objectives, and generates status update narratives | Medium |

---

## 11. Document AI

Intelligent document processing, extraction, summarization, and management.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 307 | AI Contract Analyzer | File upload trigger | Anthropic Claude, Google Drive, Airtable | Extracts key terms, obligations, deadlines, and risk clauses from legal contracts and stores structured data | Advanced |
| 308 | PDF Summarizer Pipeline | Webhook | OpenAI GPT-4o, PDF Parser, Notion | Summarizes long PDF documents into structured notes with key points, action items, and executive summary | Medium |
| 309 | Invoice Data Extraction System | Email trigger | OpenAI GPT-4o Vision, Gmail, QuickBooks, Google Sheets | Processes invoice attachments, extracts all fields, validates data, and creates accounting entries | Advanced |
| 310 | AI Document Classifier | File upload trigger | OpenAI GPT-4o, Google Drive, Airtable | Classifies uploaded documents by type (contract, invoice, resume, report) and routes to appropriate folders | Medium |
| 311 | Meeting Minutes Auto-Generator | Webhook | OpenAI Whisper, Anthropic Claude, Notion | Transcribes meeting recordings and generates structured minutes with decisions, actions, and next steps | Medium |
| 312 | Multi-Document Comparison Engine | Webhook | Anthropic Claude, Google Drive | Compares multiple documents side-by-side and generates a diff report highlighting changes and conflicts | Advanced |
| 313 | AI Form Extraction Pipeline | Webhook | OpenAI GPT-4o Vision, Airtable | Extracts data from scanned forms and handwritten documents using vision AI and populates structured records | Advanced |
| 314 | Compliance Document Checker | File upload trigger | Anthropic Claude, Google Drive, Slack | Reviews documents against regulatory compliance checklists and flags missing elements or violations | Advanced |
| 315 | AI NDA Reviewer | Webhook | Anthropic Claude, Google Drive, Slack | Reviews NDAs for common pitfalls, unfavorable terms, and missing standard protections | Medium |
| 316 | Academic Paper Summarizer | Webhook | OpenAI GPT-4o, PDF Parser, Notion | Extracts abstract, methodology, key findings, and limitations from academic papers into structured summaries | Medium |
| 317 | Automated Report Generator | Cron schedule | OpenAI GPT-4o, PostgreSQL, Google Docs | Pulls data from databases, generates narrative reports with charts, and publishes formatted Google Docs | Advanced |
| 318 | AI Patent Analyzer | Webhook | Anthropic Claude, PDF Parser, Airtable | Extracts claims, prior art references, and technical specifications from patent documents | Advanced |
| 319 | Document Translation Pipeline | File upload trigger | OpenAI GPT-4o, DeepL, Google Drive | Translates entire documents while preserving formatting, tables, and specialized terminology | Medium |
| 320 | Receipt Batch Processor | File upload trigger | OpenAI GPT-4o Vision, Google Sheets, QuickBooks | Processes batches of receipt images, extracts line items and totals, and creates expense reports | Medium |
| 321 | AI Proposal Reviewer | Webhook | Anthropic Claude, Google Drive, Slack | Reviews business proposals for completeness, persuasiveness, and competitive positioning | Medium |
| 322 | Document Redaction Pipeline | Webhook | OpenAI GPT-4o, PDF Parser, Google Drive | Identifies and redacts PII, financial data, and sensitive information from documents before sharing | Advanced |
| 323 | AI Literature Review Builder | Webhook | OpenAI GPT-4o, PubMed API, Google Docs | Searches academic databases, analyzes papers, and generates structured literature review drafts | Advanced |
| 324 | Insurance Claim Document Processor | File upload trigger | OpenAI GPT-4o Vision, Anthropic Claude, Airtable | Processes insurance claim documents, extracts claim details, and populates tracking database | Advanced |
| 325 | Tax Document Organizer | File upload trigger | OpenAI GPT-4o Vision, Google Drive, Google Sheets | Classifies tax documents (W-2, 1099, receipts), extracts relevant figures, and organizes by tax category | Medium |
| 326 | AI Standard Operating Procedure Writer | Webhook | Anthropic Claude, Notion, Slack | Generates SOPs from process descriptions with step-by-step instructions, decision trees, and checklists | Medium |
| 327 | Document Version Differ | Webhook | Anthropic Claude, Google Drive, Slack | Compares document versions, generates human-readable change summaries, and highlights substantive edits | Medium |
| 328 | AI Real Estate Document Analyzer | File upload trigger | OpenAI GPT-4o, Airtable | Extracts key data from property documents -- deed details, liens, easements, zoning information | Advanced |
| 329 | Automated RFP Response Drafter | Webhook | Anthropic Claude, Google Drive, Google Docs | Matches RFP requirements to company capabilities and drafts initial response sections with evidence | Advanced |
| 330 | Document Accessibility Converter | File upload trigger | OpenAI GPT-4o, ElevenLabs, Google Drive | Converts documents to accessible formats -- generates alt text, creates audio versions, simplifies language | Medium |
| 331 | AI Policy Document Updater | Cron schedule | Anthropic Claude, Google Drive, Slack | Monitors regulatory changes, flags affected internal policies, and drafts recommended policy updates | Advanced |

---

## 12. Multi-Modal AI

Workflows combining text, image, audio, and video AI capabilities for complex tasks.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|--------------|---------|--------------|-------------|------------|
| 332 | AI Social Media Content Suite | Webhook | OpenAI GPT-4o, DALL-E, ElevenLabs, Buffer | Generates complete social media packages: text post, matching image, and audio version for accessibility | Advanced |
| 333 | Product Listing Auto-Creator | Webhook | OpenAI GPT-4o Vision, DALL-E, Shopify | Photographs products, generates descriptions from images, creates enhanced product photos, and lists on Shopify | Advanced |
| 334 | Multi-Modal Customer Feedback Analyzer | Webhook | OpenAI Whisper, OpenAI GPT-4o Vision, Airtable | Processes feedback from multiple formats (text, voice recordings, screenshots) into unified analysis | Advanced |
| 335 | AI Training Material Generator | Webhook | OpenAI GPT-4o, DALL-E, ElevenLabs, Google Slides | Creates training presentations with AI-generated illustrations and audio narration for each slide | Advanced |
| 336 | Real Estate Listing Enhancer | Webhook | OpenAI GPT-4o Vision, Stability AI, ElevenLabs | Takes property photos, generates descriptions, creates virtual staging images, and produces audio tour narration | Advanced |
| 337 | AI News Digest Multi-Format | Cron schedule | OpenAI GPT-4o, DALL-E, ElevenLabs, Mailchimp | Curates daily news, generates summary article with illustrations, creates audio podcast version, distributes both | Advanced |
| 338 | Video Content Analyzer & Clipper | Webhook | OpenAI Whisper, OpenAI GPT-4o Vision, Anthropic Claude | Transcribes video, analyzes visual content, identifies highlight moments, and generates clip descriptions | Advanced |
| 339 | Multi-Modal Q&A Bot | Chat trigger | OpenAI GPT-4o Vision, OpenAI Whisper, ElevenLabs | Chatbot that accepts text, image, and audio inputs; responds in text and optionally synthesized speech | Advanced |
| 340 | AI Course Content Creator | Webhook | Anthropic Claude, DALL-E, ElevenLabs, Notion | Generates complete course modules with written lessons, illustrations, quizzes, and audio explanations | Advanced |
| 341 | Brand Asset Generator | Webhook | OpenAI GPT-4o, DALL-E, Stability AI, Google Drive | Creates brand asset packages: logo concepts, color palettes, typography suggestions, and brand voice guidelines | Advanced |
| 342 | Multilingual Video Subtitle Generator | Webhook | OpenAI Whisper, OpenAI GPT-4o, DeepL | Transcribes video audio, generates timed subtitles, translates to multiple languages, outputs SRT files | Advanced |
| 343 | AI Event Recap Creator | Webhook | OpenAI Whisper, OpenAI GPT-4o Vision, ElevenLabs, Notion | Processes event recordings and photos into comprehensive recaps with written summary, photo highlights, and audio digest | Advanced |
| 344 | Interactive Product Demo Builder | Webhook | OpenAI GPT-4o Vision, ElevenLabs, Google Slides | Creates product demo presentations from screenshots with narrated walkthroughs and annotated visuals | Advanced |
| 345 | AI Accessibility Audit Pipeline | Webhook | OpenAI GPT-4o Vision, ElevenLabs, Google Sheets | Audits websites for accessibility issues using screenshots, generates remediation report and audio summary | Advanced |
| 346 | Multi-Modal Sentiment Dashboard | Cron schedule | OpenAI Whisper, OpenAI GPT-4o Vision, Google Sheets | Aggregates sentiment from text reviews, voice call analysis, and social media image posts into unified dashboard | Advanced |
| 347 | AI Children's Story Suite | Webhook | Anthropic Claude, DALL-E, ElevenLabs, Google Docs | Generates illustrated children's stories with matching artwork for each page and narrated audio version | Advanced |
| 348 | Visual Data Report Generator | Cron schedule | OpenAI GPT-4o, DALL-E, Google Slides | Creates visual data reports by generating charts, infographics, and narrative analysis slides | Advanced |
| 349 | AI Museum Tour Guide | Webhook | OpenAI GPT-4o Vision, ElevenLabs, Deepgram | Analyzes artwork images, generates informative descriptions, and provides audio narration in multiple languages | Advanced |
| 350 | Multi-Modal Research Assistant | Webhook | OpenAI GPT-4o Vision, OpenAI Whisper, Anthropic Claude, Notion | Processes research from papers (PDF), interviews (audio), and diagrams (images) into unified research notes | Advanced |
| 351 | AI Podcast Production Suite | Webhook | Anthropic Claude, ElevenLabs, DALL-E, AWS S3 | End-to-end podcast production: scriptwriting, multi-voice narration, cover art generation, and publishing | Advanced |
| 352 | Smart Inventory Auditor | Webhook | OpenAI GPT-4o Vision, Deepgram, Airtable | Processes shelf photos for stock counts, accepts voice corrections, and updates inventory database | Advanced |

---

## Getting Started

### Prerequisites

- **n8n** (self-hosted or cloud): [n8n.io](https://n8n.io/)
- **API keys** for the integrations you plan to use (OpenAI, Anthropic, etc.)
- **Node.js 18+** (for self-hosted n8n)

### Quick Setup

1. **Install n8n** (if self-hosted):
   ```bash
   npm install n8n -g
   n8n start
   ```

2. **Configure credentials** in n8n Settings > Credentials for each integration.

3. **Import a workflow**: Copy the workflow JSON file and paste it into n8n using the import function (Ctrl+O / Cmd+O).

4. **Set environment variables**: Many workflows reference environment variables for API keys:
   ```
   OPENAI_API_KEY=sk-...
   ANTHROPIC_API_KEY=sk-ant-...
   PINECONE_API_KEY=...
   PINECONE_ENVIRONMENT=...
   ```

5. **Activate the workflow**: Toggle the workflow to active in the n8n editor.

### Complexity Guide

| Level | Description | Estimated Setup Time |
|-------|-------------|---------------------|
| **Basic** | Single integration, few nodes, minimal configuration | 5-15 minutes |
| **Medium** | 2-4 integrations, conditional logic, some customization needed | 15-45 minutes |
| **Advanced** | 5+ integrations, complex logic, error handling, requires domain knowledge | 45-120 minutes |

### Folder Organization

```
ai-ml/
├── README.md                    # This file
├── llm-chatbots-agents/         # Workflows 1-46
├── rag-knowledge-systems/       # Workflows 47-81
├── content-generation/          # Workflows 82-116
├── image-vision-ai/             # Workflows 117-141
├── voice-audio-ai/              # Workflows 142-166
├── email-communication-ai/      # Workflows 167-196
├── data-processing-ai/          # Workflows 197-226
├── sales-marketing-ai/          # Workflows 227-256
├── code-developer-ai/           # Workflows 257-281
├── business-intelligence-ai/    # Workflows 282-306
├── document-ai/                 # Workflows 307-331
└── multi-modal-ai/              # Workflows 332-352
```

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b add-new-workflow`
3. Follow the naming conventions above
4. Include a `workflow.json` and a brief description in a `README.md` per subfolder
5. Submit a pull request

## License

MIT License -- see [LICENSE](../LICENSE) for details.

---

> **Maintained by the n8n Workflows Mega community.** Star this repo if you find it useful!
