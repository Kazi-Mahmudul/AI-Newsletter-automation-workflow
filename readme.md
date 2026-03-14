# AI Newsletter Automation Workflow

![Workflow Screenshot](https://i.postimg.cc/zD63hvbQ/Screenshot-2026-03-14-121648.png)

## Overview
This **n8n workflow** automates the generation, safety compliance, and approval process for a professional tax and regulation newsletter. It integrates **OpenAI’s GPT-4o-mini** to synthesize articles from approved sources into neutral, professional summaries while maintaining a strict human-in-the-loop (HITL) approval gate.


---

## Workflow Features
* **Role-Based Access Control**: Validates user permissions (e.g., "editor" or "admin") before processing.
* **Automated Content Collection**: Filters input articles against a list of pre-approved reputable sources such as the *European Commission*, *OECD*, and *Rijksoverheid*.
* **Safety & Compliance Engine**: Scans AI-generated text for "danger words" (e.g., "invest in," "guaranteed," "best option") to ensure the content remains informational and non-advisory.
* **Bulk Approval Logic**: Features a custom "Prep - Parse Webhook Decision" node that applies a single editorial decision across all articles in the batch.
* **Database Persistence**: Automatically stores finalized content in **Supabase** with versioning, timestamps, and editor metadata.

---

## Technical Architecture

### 1. Verification Phase
* **Auth - Role Validation**: Ensures only authorized roles can trigger the generation.
* **Validate - Scope & Rules**: Checks that the language (English/Dutch) and content type (Informational) match project rules.

### 2. Generation Phase
* **Collect Input Content (CMS)**: Gathers news articles and validates them against the `APPROVED_SOURCES` list.
* **Build - AI Prompt**: Constructs a structured prompt for OpenAI, enforcing a neutral tone and JSON output format.
* **AI - Generate Content**: Makes a POST request to OpenAI's API. *Note: The workflow includes a security recommendation to use n8n credentials instead of hardcoded keys*.

### 3. Safety Phase
* **Safety & Compliance Check**: Uses regex to extract multiple JSON blocks and flags any compliance violations.
* **Check - Is Content Safe**: An IF node that halts the workflow if "danger words" are detected.

### 4. Human Approval (HITL) Phase
* **Wait Node**: Suspends execution and presents a form to the editor for approval, rejection, or manual editing.
* **Prep - Parse Webhook Decision**: Merges the editor’s single decision with the multi-article dataset to prevent data loss.

### 5. Finalization Phase
* **Finalize - Lock Approved Content**: Generates version IDs and applies the final content (either AI-original or editor-modified).
* **Store the Contents**: Inserts the records into the `newsletter_content` table in Supabase.

---

## Configuration Requirements

| Dependency | Required Setting |
| :--- | :--- |
| **n8n Version** | 2.10.4 (Cloud) or higher |
| **OpenAI API** | GPT-4o-mini model access |
| **Supabase** | `newsletter_content` table with matching schema |

---

## Setup Instructions
1. **Import**: Copy the JSON content into your n8n workspace.
2. **Credentials**: Create and link your **OpenAI API** and **Supabase API** credentials in the respective nodes.
3. **Environment Variables**: Update the `APPROVED_SOURCES` array in the *Collect Input Content* node to add or remove news outlets.
4. **Execute**: Click "Execute Workflow" to start the manual trigger.

---
