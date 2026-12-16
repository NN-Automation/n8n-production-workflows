# n8n Automation & System Integrations Portfolio

Production-grade automation workflows, AI pipelines, and ChatOps infrastructure tools built with **n8n**, **PostgreSQL**, **PGVector**, **Carbone**, **OpenAI**, **Anthropic**, and **Telegram**.

*\*Tasks taken from freelance job postings; proof of concept / production-ready templates. Sanitized for portfolio display; credentials and client-specific data removed.*

---

## Table of Contents
1. [Simple Invoice Generation](#1-simple-invoice-generation)
2. [RAG-Based Knowledge Base & Semantic Search Bot](#2-rag-based-knowledge-base--semantic-search-bot)
3. [Telegram VPS Management Bot](#3-telegram-vps-management-bot)
4. [Resilient AI Content Pipeline & Buffer Gatekeeper](#4-resilient-ai-content-pipeline--buffer-gatekeeper)
5. [Automated LLM Quota Guard & Billing Failover](#5-automated-llm-quota-guard--billing-failover)

---

## 1. Simple Invoice Generation
*Tasks taken from freelance job postings; proof of concept / production-ready template\**

![Simple Invoice Generation](create-invoice.png)

**Technical Specifications:** We needed to fully automate the creation of official documents and invoices, eliminating manual template routine and typos in requisites. The system had to automatically accept structured data for incoming invoices, inject it into the appropriate fields of a pre-defined template, and instantly generate the final document.

**Solution:**
1. **First Workflow:** A Telegram trigger receives a template with Carbone markup and uploads it to the Carbone container (whether text or readable PDF). It also handles commands for deleting templates, replacing them, and listing existing templates along with their names or IDs.
2. **Second Workflow:** Reacts to incoming data via a Webhook, identifies the target template by name, and populates it with the provided data.

**Tech Stack:** n8n, Carbone, Telegram.

**Optional Features & Scalability:**
* Invoices can be ingested from websites, emails, and other messengers.
* Document generation is not limited to invoices; it supports template-based contracts, greeting cards, or any custom format.
* Documents can be delivered via email, messengers, and any other file-transfer channels technically supported by n8n.
* A centralized error handler can be integrated to route failure alerts to supported messengers and emails.
* Highly scalable architecture supporting multiple templates.
* Optimized for low-to-medium loads of up to 20 generations per minute.
* Deployable on both VPS and local machines.

**Result:** Templates are uploaded to Carbone seamlessly, and documents are generated in the correct format with accurate customer data injected.

---

## 2. RAG-Based Knowledge Base & Semantic Search Bot
*Tasks taken from freelance job postings; proof of concept / production-ready template\**

![RAG Knowledge Base & Semantic Search Bot](rag-searcher.png)

**Technical Specifications:** The company required an internal knowledge base accessible directly via a Telegram bot for fast, document-based retrieval. The team struggled with chaos during uploads, as employees shared raw files and text snippets that needed to be automatically parsed, converted into vector embeddings, and stored in a database without cluttering server storage. Furthermore, search failures caused by downtime of the primary AI provider frequently left users without answers.

**Solution:**
A Telegram trigger receives either a message or a file. If a file is provided, binary data is extracted and immediately sent for embedding generation and ingestion into the RAG database. If plain text is sent, a temporary text file is created locally, processed for embeddings, and inserted into the RAG storage; once processing is complete, the temporary file is automatically deleted to prevent memory bloat. Upon command, the AI initiates a semantic search across the RAG database, returning results formatted to user specifications and matching the requested number of matches directly in Telegram. In case of AI provider downtime, a fallback route to an alternative AI provider ensures seamless request processing. Additional commands support deleting uploaded files/texts and retrieving a list of existing items currently in the RAG database.

**Tech Stack:** n8n, PostgreSQL, Anthropic, OpenAI, Telegram.

**Optional Features & Scalability:**
* Deployable on both VPS and local machines.
* Capability to route search results to other messengers natively supported by n8n.
* Integration of a centralized error handler for sending failure alerts to supported messengers and emails.
* Built-in functionality for data deletion and database cleanup.

**Result:** All data is seamlessly ingested into and deleted from the RAG database, with accurate subsequent semantic search operations performed exclusively on active records.

---

## 3. Telegram VPS Management Bot
*Tasks taken from freelance job postings; proof of concept / production-ready template\**

![Telegram VPS Management Bot](autovps.png)

**Purpose:** Infrastructure management (start, stop, restart, logs, listing) and deployment of new virtual machines (VMs) directly through a Telegram chat, complete with templating and action auditing (provisioning new servers).

**Solution:**
**First Workflow (Core Manager):** Receives commands from the Telegram chat and routes them to the appropriate branch, returning the execution result to the user. Allows users to stop, start, and restart specific servers, retrieve server details, and fetch action logs (system journals). It also supports provisioning new servers: upon entering a deployment command, the bot sends a template with prompt placeholders. Once the user fills out and returns the template via chat, the structured data is immediately transmitted to the VPS API to spin up the new server (basic post-provisioning configurations via the host's web panel may still be required). This is primarily used for rapid deployment of multiple pre-configured servers with standard characteristics.

**Tech Stack:** n8n, VPS API, Telegram.

**Optional Features & Scalability:**
* Deployable on both VPS and local machines.
* Integration of a centralized error handler for routing failure notifications to supported messengers and emails.

**Result:** All infrastructure commands executed as intended without interruptions.

---

## 4. Resilient AI Content Pipeline & Buffer Gatekeeper
*Tasks taken from freelance job postings; proof of concept / production-ready template\**

![Webhook Buffer Gatekeeper](buffer.png)
![Resilient AI Content Pipeline](handler.png)

**Technical Specifications:** High-throughput content and data pipelines often suffer from noisy incoming payloads, rate-limit errors, and single-provider LLM outages. The system needed to ingest external events safely, buffer them in a database, process items in batches with dynamic model routing, and clean up processed records automatically.

**Solution:**
* **First Workflow (Webhook Ingestion & Buffer Gatekeeper):** Receives incoming data via a POST Webhook, filters and validates payloads through custom logic, formats the structure, and inserts valid records into a PostgreSQL buffer table while dropping irrelevant traffic.
* **Second Workflow (Queue Handler & Dual-LLM Execution):** Triggered on a schedule to pull pending records from the PostgreSQL buffer and iterate over them in batches. Routes tasks through a primary AI agent (OpenAI) with automatic fallback to a secondary provider (Anthropic Claude) on failure, parses and filters the output, applies rate-limit delays (`Wait`), publishes results to Telegram, and removes processed items from the buffer.

**Tech Stack:** n8n, PostgreSQL, OpenAI, Anthropic, JavaScript, Telegram.

**Optional Features & Scalability:**
* Deployable on both VPS and local machines.
* Easily adaptable to other output channels (CRM, Slack, email, REST APIs) and queues (Redis, message brokers).
* Supports custom validation rules, batch sizing, and configurable rate-limit intervals.
* Can be paired with a centralized error handler to route alerts to messengers and email.
* Designed for reliable queued execution with automatic state cleanup after delivery.

**Result:** Incoming payloads are validated and buffered cleanly, LLM failures are absorbed via automatic fallback, and processed queue items are published and purged without manual intervention.

---

## 5. Automated LLM Quota Guard & Billing Failover
*Tasks taken from freelance job postings; proof of concept / production-ready template\**

**Technical Specifications:** Exhausted API credits or sudden quota limits can silently disrupt automated AI pipelines if nobody notices billing warnings in time. The system needed to monitor incoming billing alerts automatically and switch execution flags so workflows could continue operating on cost-effective or fallback configurations.

**Solution:**
**First Workflow (Quota Alert Monitor & Flag Switcher):** Watches incoming emails via Gmail Trigger for billing or quota threshold notifications, extracts and evaluates the alert conditions, and updates a feature/routing flag in PostgreSQL when a limit condition is met. Immediately sends a status notification to Telegram so operators know the failover state has changed.

**Tech Stack:** n8n, Gmail, PostgreSQL, Telegram.

**Optional Features & Scalability:**
* Deployable on both VPS and local machines.
* Can trigger multiple downstream actions beyond database flags (pausing schedules, switching models, or notifying on-call channels).
* Supports integration with a centralized error handler for multi-channel incident alerts.
* Scalable across multiple environments and projects sharing a centralized configuration store.

**Result:** Quota and billing alerts are detected automatically, database routing flags update without delay, and operators receive instant visibility in Telegram.

---

## Contact
* **Telegram:** `@newgate76`
