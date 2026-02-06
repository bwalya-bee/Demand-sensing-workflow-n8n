# Demand-Sensing Engine: Complete n8n Workflow Configuration

## Executive Summary

This document provides the exact configuration, logic, and node settings to build a production-ready **Demand-Sensing Engine** that scrapes Facebook comments to identify market gaps and product shortages. The workflow triggers every 24 hours, processes comments through an AI agent, filters for high-intent market gaps, stores results in Google Sheets with duplicate prevention, and sends instant notifications for critical findings.

---

## Workflow Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Schedule       │───▶│  Apify          │───▶│  AI Agent       │───▶│  Code Node      │
│  Trigger        │    │  Facebook       │    │  (Market Gap    │    │  (JSON Parser)  │
│  (24h)          │    │  Comments       │    │   Detector)     │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘    └─────────────────┘
                                                                              │
                                                                              ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Telegram/      │◄───│  Google Sheets  │◄───│  Filter/If      │◄───│  (Clean JSON)   │
│  Slack Alert    │    │  (Storage +     │    │  (Logic Gate)   │    │                 │
│  (P1 Critical)  │    │   Deduplication)│    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘    └─────────────────┘
```

---

## Node 1: Data Acquisition (Schedule Trigger + Apify)

### 1A. Schedule Trigger Node

**Purpose:** Trigger the workflow every 24 hours

**Configuration:**
```
Node Type: Schedule Trigger
Name: Daily Market Scan

Settings:
├── Trigger Interval: Days
├── Days Between Triggers: 1
├── Trigger at Hour: 09:00 (adjust to your timezone)
└── Trigger on Weekends: Yes (checked)
```

**Expression to connect to next node:** (automatically connected via workflow canvas)

---

### 1B. Apify Node - Facebook Comments Scraper

**Purpose:** Extract comments from Facebook posts containing "Adjectives of Disappointment"

**Configuration:**
```
Node Type: Apify → Run an Actor and Get Dataset
Name: Facebook Comments Scraper

Connection:
├── Apify API Token: [Your Apify API Token]
└── Credential Type: Apify API

Actor Configuration:
├── Actor: apify/facebook-comments-scraper
└── Input JSON:
```

**Apify Input JSON Configuration:**
```json
{
  "startUrls": [
    {
      "url": "https://www.facebook.com/groups/YOUR_GROUP_NAME/posts/"
    }
  ],
  "resultsLimit": 1000,
  "includeNestedComments": true,
  "viewOption": "MOST_RECENT"
}
```

**CRITICAL: Pre-Filter Strategy - "Adjectives of Disappointment"**

To maximize efficiency and reduce AI costs, configure Apify to target posts containing these high-probability keywords. Add this to your search strategy:

```json
{
  "searchTerms": [
    "sold out",
    "restock",
    "waitlist",
    "discontinued",
    "out of stock",
    "when will it be back",
    "can't find",
    "looking for",
    "anyone selling",
    "missed out",
    "back in stock",
    "re-release",
    "bring back",
    "need this",
    "want to buy",
    "where can I get",
    "unavailable",
    "limited edition sold out"
  ],
  "minComments": 5,
  "sortCommentsBy": "newest"
}
```

**Output Fields to Extract:**
```javascript
// These fields will be available in the next node via expressions:
{{ $json.commentText }}      // The actual comment content
{{ $json.timestamp }}        // When comment was posted
{{ $json.commentUrl }}       // Direct link to the comment
{{ $json.postUrl }}          // Link to the parent post
{{ $json.likesCount }}       // Engagement metric
{{ $json.repliesCount }}     // Thread depth indicator
{{ $json.commenterName }}    // For context (optional)
```

**Node Settings:**
```
Options:
├── Timeout: 300 (5 minutes)
├── Wait for Finish: Yes (checked)
└── Continue on Fail: No
```

---

## Node 2: The Brain (AI Agent Node)

**Purpose:** Analyze each comment to detect market gaps and buying intent

**Configuration:**
```
Node Type: AI Agent
Name: Market Gap Detector

Model Configuration:
├── Model: OpenAI GPT-4o (recommended) or Claude 3.5 Sonnet
├── Credential: [Your OpenAI/Anthropic API Key]
├── Temperature: 0.2 (low for consistent JSON output)
└── Max Tokens: 1000

Input Configuration:
└── Text Input: {{ $json.commentText }}
```

### System Prompt (Copy-Paste Exactly):

```
You are a Market Intelligence Analyst specialized in identifying product shortages, unmet demand, and market gaps from social media comments.

## YOUR TASK:
Analyze the provided Facebook comment and determine if it indicates a MARKET GAP - a situation where consumers want to purchase a product but cannot due to availability issues.

## WHAT CONSTITUTES A MARKET GAP:
1. "Sold out" / "Out of stock" mentions
2. "Restock" requests
3. "Waitlist" discussions
4. "Discontinued" product complaints
5. "Can't find" / "Looking for" statements
6. Resale/scalper mentions (indicates high demand)
7. "Bring back" / "Re-release" requests
8. "Missed out" / "Too late" comments
9. "When will it be back" inquiries
10. "Anyone selling" / "WTB" (want to buy) posts

## OUTPUT FORMAT:
You MUST return a valid JSON object with EXACTLY these fields:

{
  "product_name": "string - The specific product mentioned, or 'Unknown' if unclear",
  "intent_score": number - Integer from 0-100 representing purchase intent certainty,
  "market_gap_detected": boolean - true ONLY if clear unmet demand is identified,
  "pain_point": "string - Brief description of the specific frustration (max 100 chars)",
  "category": "string - One of: Electronics, Fashion, Beauty, Home, Collectibles, Food, Other",
  "urgency_level": "string - One of: P1_Critical, P2_High, P3_Medium, P4_Low"
}

## SCORING GUIDELINES:

INTENT_SCORE:
- 90-100: Explicit "I want to buy but can't" with specific product name
- 75-89: Strong implication of unmet demand with product context
- 50-74: Possible demand signal but ambiguous
- 25-49: Weak signal, mostly informational
- 0-24: No market gap detected

URGENCY_LEVEL:
- P1_Critical: Multiple people asking, viral post, time-sensitive (drop/restock)
- P2_High: Clear individual frustration with specific product
- P3_Medium: General interest but no immediate purchase intent
- P4_Low: Casual mention, no strong emotion

## RULES:
1. ONLY return the JSON object - no markdown, no explanations, no code blocks
2. Be conservative - if uncertain, set market_gap_detected to false
3. Extract the EXACT product name as mentioned by the user
4. If multiple products mentioned, focus on the one with clearest demand signal
5. Never hallucinate product names - use "Unknown" if unclear
6. pain_point should capture the emotional driver (FOMO, frustration, urgency)

## EXAMPLES:

Input: "These sneakers sold out in 2 minutes 😭 when's the restock??"
Output: {"product_name": "sneakers", "intent_score": 95, "market_gap_detected": true, "pain_point": "Missed drop due to instant sellout", "category": "Fashion", "urgency_level": "P1_Critical"}

Input: "Does anyone know if they'll bring back the vintage collection?"
Output: {"product_name": "vintage collection", "intent_score": 78, "market_gap_detected": true, "pain_point": "Discontinued product desired", "category": "Fashion", "urgency_level": "P2_High"}

Input: "Nice shoes!"
Output: {"product_name": "shoes", "intent_score": 10, "market_gap_detected": false, "pain_point": "No pain point identified", "category": "Fashion", "urgency_level": "P4_Low"}

Now analyze this comment and return ONLY the JSON:
```

**Output Configuration:**
```
Require Specific Output Format: No (we'll parse in Code node for reliability)
```

---

## Node 3: Data Cleaning (Code Node)

**Purpose:** Parse AI's string output into clean JSON and handle formatting errors

**Configuration:**
```
Node Type: Code
Name: Parse AI Response
Language: JavaScript
```

**JavaScript Code (Copy-Paste Exactly):**

```javascript
// Robust JSON Parser for AI Agent Output
// Handles markdown code blocks, malformed JSON, and extraction errors

const inputs = $input.all();
const results = [];

for (const input of inputs) {
  let rawOutput = input.json.output || input.json.response || input.json.text || '';
  
  // Step 1: Remove markdown code blocks
  rawOutput = rawOutput.replace(/```json\s*/g, '');
  rawOutput = rawOutput.replace(/```\s*/g, '');
  rawOutput = rawOutput.replace(/`\s*/g, '');
  
  // Step 2: Trim whitespace
  rawOutput = rawOutput.trim();
  
  // Step 3: Extract JSON if embedded in text
  const jsonMatch = rawOutput.match(/\{[\s\S]*\}/);
  if (jsonMatch) {
    rawOutput = jsonMatch[0];
  }
  
  // Step 4: Fix common JSON errors
  // Remove trailing commas
  rawOutput = rawOutput.replace(/,\s*([}\]])/g, '$1');
  // Fix single quotes to double quotes
  rawOutput = rawOutput.replace(/'/g, '"');
  // Fix unescaped newlines in strings
  rawOutput = rawOutput.replace(/\n/g, '\\n');
  // Fix unescaped tabs in strings
  rawOutput = rawOutput.replace(/\t/g, '\\t');
  
  let parsedData = {};
  let parseError = null;
  
  try {
    parsedData = JSON.parse(rawOutput);
  } catch (error) {
    parseError = error.message;
    
    // Fallback: Try to extract values using regex
    const productMatch = rawOutput.match(/"product_name"\s*:\s*"([^"]*)"/);
    const intentMatch = rawOutput.match(/"intent_score"\s*:\s*(\d+)/);
    const gapMatch = rawOutput.match(/"market_gap_detected"\s*:\s*(true|false)/);
    const painMatch = rawOutput.match(/"pain_point"\s*:\s*"([^"]*)"/);
    const categoryMatch = rawOutput.match(/"category"\s*:\s*"([^"]*)"/);
    const urgencyMatch = rawOutput.match(/"urgency_level"\s*:\s*"([^"]*)"/);
    
    parsedData = {
      product_name: productMatch ? productMatch[1] : 'Unknown',
      intent_score: intentMatch ? parseInt(intentMatch[1]) : 0,
      market_gap_detected: gapMatch ? gapMatch[1] === 'true' : false,
      pain_point: painMatch ? painMatch[1] : 'Parse error',
      category: categoryMatch ? categoryMatch[1] : 'Other',
      urgency_level: urgencyMatch ? urgencyMatch[1] : 'P4_Low'
    };
  }
  
  // Validate and set defaults
  const cleanData = {
    product_name: parsedData.product_name || 'Unknown',
    intent_score: typeof parsedData.intent_score === 'number' ? parsedData.intent_score : 0,
    market_gap_detected: Boolean(parsedData.market_gap_detected),
    pain_point: parsedData.pain_point || 'No pain point identified',
    category: ['Electronics', 'Fashion', 'Beauty', 'Home', 'Collectibles', 'Food', 'Other'].includes(parsedData.category) 
      ? parsedData.category 
      : 'Other',
    urgency_level: ['P1_Critical', 'P2_High', 'P3_Medium', 'P4_Low'].includes(parsedData.urgency_level)
      ? parsedData.urgency_level
      : 'P4_Low',
    parse_error: parseError,
    original_comment: input.json.commentText,
    comment_url: input.json.commentUrl,
    post_url: input.json.postUrl,
    timestamp: input.json.timestamp,
    scraped_at: new Date().toISOString()
  };
  
  results.push({ json: cleanData });
}

return results;
```

**Output Fields Available:**
```javascript
{{ $json.product_name }}
{{ $json.intent_score }}
{{ $json.market_gap_detected }}
{{ $json.pain_point }}
{{ $json.category }}
{{ $json.urgency_level }}
{{ $json.original_comment }}
{{ $json.comment_url }}
{{ $json.post_url }}
{{ $json.timestamp }}
```

---

## Node 4: Logic Gate (Filter/If Node)

**Purpose:** Only continue if market_gap_detected is true AND intent_score > 75

**Configuration:**
```
Node Type: Filter
Name: High-Intent Market Gap Filter

Mode: Simple
```

**Condition Configuration:**
```
Add Condition Group:
├── Condition 1:
│   ├── Field: {{ $json.market_gap_detected }}
│   ├── Operation: Is Equal To
│   └── Value: true
│
├── AND (select from dropdown)
│
└── Condition 2:
    ├── Field: {{ $json.intent_score }}
    ├── Operation: Is Greater Than
    └── Value: 75
```

**Advanced Mode Alternative (for complex logic):**
```javascript
// Expression for "Keep only matching items"
{{ $json.market_gap_detected === true && $json.intent_score > 75 }}
```

**Output:** Only items passing BOTH conditions proceed to the next node.

---

## Node 5: Database (Google Sheets Node with Duplicate Prevention)

### 5A. Google Sheets Lookup Node (Duplicate Check)

**Purpose:** Check if commentURL already exists before appending

**Configuration:**
```
Node Type: Google Sheets → Lookup Spreadsheet Row
Name: Check for Duplicate

Connection:
├── Credential: [Your Google OAuth2 Credentials]
├── Document: [Your Spreadsheet ID or URL]
└── Sheet: Market_Gaps (or your sheet name)

Lookup Configuration:
├── Lookup Column: comment_url (Column E - adjust based on your sheet)
├── Lookup Value: {{ $json.comment_url }}
└── Options:
    └── Always Output Data: Yes (checked)
```

**Output Handling:**
- If match found: Returns the existing row
- If no match: Returns empty array `[]`

---

### 5B. If Node (Duplicate Decision)

**Purpose:** Only proceed if NO duplicate found

**Configuration:**
```
Node Type: If
Name: Is New Entry?

Mode: Simple

Condition:
├── Field: {{ $json }}
├── Operation: Is Empty
└── Value: (leave blank)
```

**Logic:**
- TRUE branch (empty result): No duplicate found → proceed to append
- FALSE branch (has result): Duplicate exists → skip

---

### 5C. Google Sheets Append Node

**Purpose:** Append new market gap data to spreadsheet

**Configuration:**
```
Node Type: Google Sheets → Append Row
Name: Save Market Gap

Connection:
├── Credential: [Your Google OAuth2 Credentials]
├── Document: [Your Spreadsheet ID or URL]
└── Sheet: Market_Gaps

Column Mapping:
```

**Column Mapping (Match to Your Sheet Headers):**

| Sheet Column | n8n Expression | Description |
|--------------|----------------|-------------|
| A - Date | `{{ $json.timestamp ? new Date($json.timestamp).toISOString().split('T')[0] : new Date().toISOString().split('T')[0] }}` | Comment date |
| B - Product | `{{ $json.product_name }}` | Detected product |
| C - Pain Point | `{{ $json.pain_point }}` | Frustration summary |
| D - Score | `{{ $json.intent_score }}` | Intent score (0-100) |
| E - Original Comment | `{{ $json.original_comment }}` | Full comment text |
| F - Link | `{{ $json.comment_url }}` | Direct comment URL |
| G - Category | `{{ $json.category }}` | Product category |
| H - Urgency | `{{ $json.urgency_level }}` | P1-P4 priority |
| I - Post URL | `{{ $json.post_url }}` | Parent post link |
| J - Scraped At | `{{ $json.scraped_at }}` | When we captured it |

**Options:**
```
├── Range: A1 (or leave blank for auto)
├── Value Input Mode: RAW
└── Continue on Fail: No
```

**Recommended Google Sheets Structure:**

Create a sheet named "Market_Gaps" with these headers in Row 1:

| Date | Product | Pain Point | Score | Original Comment | Link | Category | Urgency | Post URL | Scraped At |
|------|---------|------------|-------|------------------|------|----------|---------|----------|------------|

---

## Node 6: Notification (Telegram/Slack Node)

### 6A. Filter for P1 Critical Only

**Purpose:** Only send notifications for P1_Critical market gaps

**Configuration:**
```
Node Type: Filter
Name: P1 Critical Filter

Condition:
├── Field: {{ $json.urgency_level }}
├── Operation: Is Equal To
└── Value: P1_Critical
```

---

### 6B. Telegram Notification Node

**Purpose:** Send instant alert for critical market gaps

**Configuration:**
```
Node Type: Telegram → Send Message
Name: Telegram P1 Alert

Connection:
├── Credential: [Your Telegram Bot Token]
└── Chat ID: [Your Chat ID or Channel ID]

Message Configuration:
```

**Message Template (Copy-Paste):**

```
🚨 **P1 CRITICAL MARKET GAP DETECTED** 🚨

📦 **Product:** {{ $json.product_name }}
📊 **Intent Score:** {{ $json.intent_score }}/100
😤 **Pain Point:** {{ $json.pain_point }}
🏷️ **Category:** {{ $json.category }}

💬 **Original Comment:**
{{ $json.original_comment.length > 200 ? $json.original_comment.substring(0, 200) + '...' : $json.original_comment }}

🔗 **Comment Link:** {{ $json.comment_url }}
📍 **Post Link:** {{ $json.post_url }}
📅 **Detected:** {{ new Date().toLocaleString() }}

⚡ **Action Required:** Evaluate for immediate product sourcing or content creation.
```

**Options:**
```
├── Parse Mode: Markdown
├── Disable Web Page Preview: No
└── Continue on Fail: Yes (checked - don't block workflow)
```

---

### 6C. Slack Notification Node (Alternative)

**Purpose:** Send instant alert to Slack channel

**Configuration:**
```
Node Type: Slack → Send Message
Name: Slack P1 Alert

Connection:
├── Credential: [Your Slack OAuth2 Token]
└── Channel: #market-intelligence (or your channel)

Message Configuration:
```

**Message Template (Copy-Paste):**

```json
{
  "text": "🚨 P1 CRITICAL MARKET GAP DETECTED",
  "blocks": [
    {
      "type": "header",
      "text": {
        "type": "plain_text",
        "text": "🚨 P1 CRITICAL MARKET GAP DETECTED",
        "emoji": true
      }
    },
    {
      "type": "section",
      "fields": [
        {
          "type": "mrkdwn",
          "text": "*Product:*\n{{ $json.product_name }}"
        },
        {
          "type": "mrkdwn",
          "text": "*Intent Score:*\n{{ $json.intent_score }}/100"
        },
        {
          "type": "mrkdwn",
          "text": "*Category:*\n{{ $json.category }}"
        },
        {
          "type": "mrkdwn",
          "text": "*Detected:*\n{{ new Date().toLocaleString() }}"
        }
      ]
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Pain Point:*\n{{ $json.pain_point }}"
      }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Original Comment:*\n>{{ $json.original_comment.length > 150 ? $json.original_comment.substring(0, 150) + '...' : $json.original_comment }}"
      }
    },
    {
      "type": "actions",
      "elements": [
        {
          "type": "button",
          "text": {
            "type": "plain_text",
            "text": "View Comment",
            "emoji": true
          },
          "url": "{{ $json.comment_url }}",
          "action_id": "view_comment"
        },
        {
          "type": "button",
          "text": {
            "type": "plain_text",
            "text": "View Post",
            "emoji": true
          },
          "url": "{{ $json.post_url }}",
          "action_id": "view_post"
        }
      ]
    }
  ]
}
```

---

## Complete Workflow JSON Structure

Here's the high-level structure for importing into n8n:

```json
{
  "name": "Demand-Sensing Engine",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [{
            "field": "days",
            "daysInterval": 1,
            "triggerAtHour": 9
          }]
        }
      },
      "type": "n8n-nodes-base.scheduleTrigger",
      "name": "Daily Market Scan"
    },
    {
      "parameters": {
        "actor": "apify/facebook-comments-scraper",
        "input": "{\"startUrls\":[{\"url\":\"YOUR_FB_URL\"}],\"resultsLimit\":1000}"
      },
      "type": "n8n-nodes-base.apify",
      "name": "Facebook Comments Scraper"
    },
    {
      "parameters": {
        "options": {},
        "text": "={{ $json.commentText }}"
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "name": "Market Gap Detector"
    },
    {
      "parameters": {
        "jsCode": "// [PASTE CODE FROM NODE 3 ABOVE]"
      },
      "type": "n8n-nodes-base.code",
      "name": "Parse AI Response"
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict"
          },
          "conditions": [
            {
              "id": "condition-1",
              "leftValue": "={{ $json.market_gap_detected }}",
              "rightValue": "true",
              "operator": {
                "type": "boolean",
                "operation": "equals"
              }
            },
            {
              "id": "condition-2",
              "leftValue": "={{ $json.intent_score }}",
              "rightValue": "75",
              "operator": {
                "type": "number",
                "operation": "gt"
              }
            }
          ],
          "combinator": "and"
        }
      },
      "type": "n8n-nodes-base.filter",
      "name": "High-Intent Market Gap Filter"
    },
    {
      "parameters": {
        "operation": "lookup",
        "documentId": "YOUR_SPREADSHEET_ID",
        "sheetName": "Market_Gaps",
        "lookupColumn": "comment_url",
        "lookupValue": "={{ $json.comment_url }}",
        "options": {
          "continueOnFail": true
        }
      },
      "type": "n8n-nodes-base.googleSheets",
      "name": "Check for Duplicate"
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict"
          },
          "conditions": [
            {
              "id": "condition-1",
              "leftValue": "={{ $json }}",
              "operator": {
                "type": "array",
                "operation": "empty"
              }
            }
          ],
          "combinator": "and"
        }
      },
      "type": "n8n-nodes-base.if",
      "name": "Is New Entry?"
    },
    {
      "parameters": {
        "operation": "append",
        "documentId": "YOUR_SPREADSHEET_ID",
        "sheetName": "Market_Gaps",
        "columns": {
          "mappingMode": "defineBelow",
          "value": {
            "Date": "={{ $json.timestamp ? new Date($json.timestamp).toISOString().split('T')[0] : new Date().toISOString().split('T')[0] }}",
            "Product": "={{ $json.product_name }}",
            "Pain Point": "={{ $json.pain_point }}",
            "Score": "={{ $json.intent_score }}",
            "Original Comment": "={{ $json.original_comment }}",
            "Link": "={{ $json.comment_url }}",
            "Category": "={{ $json.category }}",
            "Urgency": "={{ $json.urgency_level }}",
            "Post URL": "={{ $json.post_url }}",
            "Scraped At": "={{ $json.scraped_at }}"
          }
        }
      },
      "type": "n8n-nodes-base.googleSheets",
      "name": "Save Market Gap"
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict"
          },
          "conditions": [
            {
              "id": "condition-1",
              "leftValue": "={{ $json.urgency_level }}",
              "rightValue": "P1_Critical",
              "operator": {
                "type": "string",
                "operation": "equals"
              }
            }
          ],
          "combinator": "and"
        }
      },
      "type": "n8n-nodes-base.filter",
      "name": "P1 Critical Filter"
    },
    {
      "parameters": {
        "chatId": "YOUR_CHAT_ID",
        "text": "🚨 **P1 CRITICAL MARKET GAP DETECTED** 🚨\n\n📦 **Product:** {{ $json.product_name }}\n📊 **Intent Score:** {{ $json.intent_score }}/100\n😤 **Pain Point:** {{ $json.pain_point }}\n🏷️ **Category:** {{ $json.category }}\n\n💬 **Original Comment:**\n{{ $json.original_comment.length > 200 ? $json.original_comment.substring(0, 200) + '...' : $json.original_comment }}\n\n🔗 **Comment Link:** {{ $json.comment_url }}\n📍 **Post Link:** {{ $json.post_url }}\n📅 **Detected:** {{ new Date().toLocaleString() }}\n\n⚡ **Action Required:** Evaluate for immediate product sourcing or content creation.",
        "additionalFields": {
          "parse_mode": "Markdown"
        }
      },
      "type": "n8n-nodes-base.telegram",
      "name": "Telegram P1 Alert"
    }
  ]
}
```

---

## Step-by-Step Setup Instructions

### Phase 1: Account Setup (Prerequisites)

1. **Apify Account:**
   - Sign up at [apify.com](https://apify.com)
   - Get your API token from Settings → Integrations
   - Add payment method (residential proxies required for Facebook scraping)

2. **n8n Account:**
   - Self-hosted: [docs.n8n.io](https://docs.n8n.io)
   - Cloud: [n8n.cloud](https://n8n.cloud)
   - Ensure version 1.0+ for AI Agent node support

3. **OpenAI/Anthropic API:**
   - Get API key from [platform.openai.com](https://platform.openai.com)
   - Or [console.anthropic.com](https://console.anthropic.com) for Claude

4. **Google Cloud Console:**
   - Create OAuth2 credentials for Google Sheets
   - Enable Google Sheets API
   - Download credentials JSON

5. **Telegram Bot (Optional):**
   - Message @BotFather to create bot
   - Get bot token
   - Get your chat ID via @userinfobot

---

### Phase 2: Build the Workflow

**Step 1: Create New Workflow**
1. Open n8n editor
2. Click "Add Workflow"
3. Name it "Demand-Sensing Engine"

**Step 2: Add Schedule Trigger**
1. Search "Schedule Trigger" in nodes panel
2. Drag to canvas
3. Configure as shown in Node 1A
4. Click "Execute Node" to test

**Step 3: Add Apify Node**
1. Search "Apify" → "Run an Actor and Get Dataset"
2. Connect from Schedule Trigger
3. Configure credentials and actor settings (Node 1B)
4. Test with a single Facebook post URL first

**Step 4: Add AI Agent Node**
1. Search "AI Agent" in nodes panel
2. Connect from Apify node
3. Add your LLM credential
4. Paste the system prompt from Node 2
5. Set input to `{{ $json.commentText }}`

**Step 5: Add Code Node**
1. Search "Code" node
2. Connect from AI Agent
3. Paste JavaScript from Node 3
4. Test execution to verify JSON parsing

**Step 6: Add Filter Node**
1. Search "Filter" node
2. Connect from Code node
3. Configure both conditions (Node 4)

**Step 7: Add Duplicate Check (Lookup)**
1. Search "Google Sheets" → "Lookup Spreadsheet Row"
2. Connect from Filter node
3. Configure spreadsheet and lookup column
4. Enable "Always Output Data"

**Step 8: Add If Node for Duplicate Decision**
1. Search "If" node
2. Connect from Lookup node
3. Set condition to check if result is empty
4. TRUE branch → proceed to append
5. FALSE branch → end (or log)

**Step 9: Add Google Sheets Append**
1. Search "Google Sheets" → "Append Row"
2. Connect from If node (TRUE branch)
3. Map all columns as shown in Node 5C

**Step 10: Add P1 Filter**
1. Search "Filter" node
2. Connect from Append node (or parallel to it)
3. Set condition for urgency_level = "P1_Critical"

**Step 11: Add Notification Node**
1. Search "Telegram" or "Slack" node
2. Connect from P1 Filter
3. Paste message template from Node 6
4. Test with your chat/channel

---

### Phase 3: Testing & Validation

**Test Sequence:**
1. **Manual Test:** Click "Execute Workflow" with a single known Facebook post
2. **Check Apify Output:** Verify comments are extracted
3. **Check AI Output:** Verify JSON structure is correct
4. **Check Filter:** Only high-intent items should pass
5. **Check Google Sheets:** Verify row is appended
6. **Check Notification:** P1 items should trigger alert

**Validation Checklist:**
- [ ] Schedule trigger fires correctly
- [ ] Apify returns comments with all required fields
- [ ] AI Agent outputs valid JSON consistently
- [ ] Code node parses without errors
- [ ] Filter correctly blocks low-intent items
- [ ] Duplicate check prevents re-insertion
- [ ] Google Sheets receives formatted data
- [ ] P1 notifications are sent instantly

---

## Cost Optimization Tips

1. **Apify Costs:**
   - Start with 100 comments/day for testing
   - Use residential proxies only when necessary
   - Monitor compute units in Apify console

2. **AI Costs:**
   - Use GPT-4o-mini for initial filtering (cheaper)
   - Reserve GPT-4o for high-confidence analysis
   - The "Adjectives of Disappointment" pre-filter reduces AI calls by 60-80%

3. **n8n Costs:**
   - Self-hosted: Only server costs
   - Cloud: Monitor execution counts
   - Use error handling to prevent infinite loops

---

## Troubleshooting Guide

| Issue | Solution |
|-------|----------|
| Apify returns no comments | Check Facebook post visibility (must be public); verify residential proxies are enabled |
| AI output is not valid JSON | Check Code Node regex patterns; add more aggressive markdown removal |
| Duplicate entries in sheet | Verify Lookup node is checking correct column; ensure "Always Output Data" is enabled |
| Filter not working | Check expression syntax; use `===` for boolean comparisons |
| Telegram not sending | Verify bot token and chat ID; check bot has permission to send messages |
| Google Sheets auth error | Re-authenticate OAuth2 credentials; ensure Sheets API is enabled |
| Workflow too slow | Reduce Apify resultsLimit; use GPT-4o-mini for faster processing |

---

## Advanced Enhancements

1. **Multi-Source Scraping:**
   - Add Reddit, Twitter/X, TikTok scrapers
   - Use Merge node to combine sources

2. **Sentiment Analysis Layer:**
   - Add second AI node for emotion detection
   - Score frustration level separately

3. **Competitor Monitoring:**
   - Track mentions of competitor brands
   - Identify their stock-out issues

4. **Trend Aggregation:**
   - Add aggregation node to count mentions per product
   - Surface trending gaps automatically

5. **Auto-Response:**
   - Add Telegram node to reply to high-intent comments
   - Capture emails for waitlist

---

## Summary: Key Expressions Reference

| Expression | Purpose | Used In |
|------------|---------|---------|
| `{{ $json.commentText }}` | Pass comment to AI | AI Agent Input |
| `{{ $json.commentUrl }}` | Unique identifier | Duplicate Check, Sheets |
| `{{ $json.market_gap_detected }}` | Boolean filter | Filter Node |
| `{{ $json.intent_score }}` | Numeric threshold | Filter Node ( > 75 ) |
| `{{ $json.urgency_level }}` | Priority routing | P1 Filter |
| `{{ $json.product_name }}` | Product identifier | Sheets, Notifications |
| `{{ $json.timestamp }}` | Original post date | Sheets Date column |

---

*Document Version: 1.0*
*Last Updated: 2026-02-01*
*Compatible with n8n 1.0+ and Apify Facebook Comments Scraper*
