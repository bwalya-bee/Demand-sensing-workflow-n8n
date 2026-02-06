# Demand-Sensing Engine: Quick Reference Cheat Sheet

## Copy-Paste Expressions by Node

---

### Node 1B: Apify Input JSON
```json
{
  "startUrls": [{"url": "https://www.facebook.com/groups/YOUR_GROUP/posts/"}],
  "resultsLimit": 1000,
  "includeNestedComments": true,
  "viewOption": "MOST_RECENT",
  "searchTerms": ["sold out","restock","waitlist","discontinued","out of stock"]
}
```

---

### Node 2: AI Agent System Prompt
```
You are a Market Intelligence Analyst specialized in identifying product shortages and market gaps.

Analyze the comment and return ONLY this JSON:
{
  "product_name": "specific product or 'Unknown'",
  "intent_score": 0-100,
  "market_gap_detected": true/false,
  "pain_point": "frustration description (max 100 chars)",
  "category": "Electronics/Fashion/Beauty/Home/Collectibles/Food/Other",
  "urgency_level": "P1_Critical/P2_High/P3_Medium/P4_Low"
}

SCORING:
- 90-100: Explicit "want to buy but can't"
- 75-89: Strong unmet demand signal
- 50-74: Possible demand, ambiguous
- <50: No market gap

URGENCY:
- P1_Critical: Viral, multiple requests, time-sensitive
- P2_High: Clear individual frustration
- P3_Medium: General interest
- P4_Low: Casual mention

RULES:
1. ONLY return JSON - no markdown, no explanations
2. Be conservative - false if uncertain
3. Never hallucinate product names
4. Capture emotional driver in pain_point

Examples:
"sold out in 2 min 😭 restock??" → {"product_name":"Unknown","intent_score":95,"market_gap_detected":true,"pain_point":"Missed drop instant sellout","category":"Other","urgency_level":"P1_Critical"}
"Nice shoes!" → {"product_name":"shoes","intent_score":10,"market_gap_detected":false,"pain_point":"No pain point","category":"Fashion","urgency_level":"P4_Low"}
```

**Input:** `{{ $json.commentText }}`

---

### Node 3: Code Node (JSON Parser)
```javascript
const inputs = $input.all();
const results = [];

for (const input of inputs) {
  let rawOutput = input.json.output || input.json.response || input.json.text || '';
  
  // Remove markdown
  rawOutput = rawOutput.replace(/```json\s*/g, '').replace(/```\s*/g, '').replace(/`\s*/g, '').trim();
  
  // Extract JSON block
  const jsonMatch = rawOutput.match(/\{[\s\S]*\}/);
  if (jsonMatch) rawOutput = jsonMatch[0];
  
  // Fix common errors
  rawOutput = rawOutput.replace(/,\s*([}\]])/g, '$1').replace(/'/g, '"').replace(/\n/g, '\\n');
  
  let parsedData = {};
  let parseError = null;
  
  try {
    parsedData = JSON.parse(rawOutput);
  } catch (e) {
    parseError = e.message;
    // Regex fallback
    parsedData = {
      product_name: (rawOutput.match(/"product_name"\s*:\s*"([^"]*)"/)||[])[1]||'Unknown',
      intent_score: parseInt((rawOutput.match(/"intent_score"\s*:\s*(\d+)/)||[])[1]||0),
      market_gap_detected: (rawOutput.match(/"market_gap_detected"\s*:\s*(true|false)/)||[])[1]==='true',
      pain_point: (rawOutput.match(/"pain_point"\s*:\s*"([^"]*)"/)||[])[1]||'Parse error',
      category: (rawOutput.match(/"category"\s*:\s*"([^"]*)"/)||[])[1]||'Other',
      urgency_level: (rawOutput.match(/"urgency_level"\s*:\s*"([^"]*)"/)||[])[1]||'P4_Low'
    };
  }
  
  results.push({
    json: {
      product_name: parsedData.product_name || 'Unknown',
      intent_score: typeof parsedData.intent_score === 'number' ? parsedData.intent_score : 0,
      market_gap_detected: Boolean(parsedData.market_gap_detected),
      pain_point: parsedData.pain_point || 'No pain point',
      category: ['Electronics','Fashion','Beauty','Home','Collectibles','Food','Other'].includes(parsedData.category)?parsedData.category:'Other',
      urgency_level: ['P1_Critical','P2_High','P3_Medium','P4_Low'].includes(parsedData.urgency_level)?parsedData.urgency_level:'P4_Low',
      parse_error: parseError,
      original_comment: input.json.commentText,
      comment_url: input.json.commentUrl,
      post_url: input.json.postUrl,
      timestamp: input.json.timestamp,
      scraped_at: new Date().toISOString()
    }
  });
}

return results;
```

---

### Node 4: Filter Node (Logic Gate)

**Condition 1:**
- Field: `{{ $json.market_gap_detected }}`
- Operation: Is Equal To
- Value: `true`

**Operator:** AND

**Condition 2:**
- Field: `{{ $json.intent_score }}`
- Operation: Is Greater Than
- Value: `75`

---

### Node 5A: Google Sheets Lookup (Duplicate Check)

- Operation: Lookup Spreadsheet Row
- Document: `[YOUR_SPREADSHEET_ID]`
- Sheet: `Market_Gaps`
- Lookup Column: `comment_url` (or column E)
- Lookup Value: `{{ $json.comment_url }}`
- Options → Always Output Data: ✅ Yes

---

### Node 5B: If Node (Is New Entry?)

- Mode: Simple
- Field: `{{ $json }}`
- Operation: Is Empty
- Value: (blank)

**TRUE branch:** New entry → proceed to append  
**FALSE branch:** Duplicate → end

---

### Node 5C: Google Sheets Append

| Column | Expression |
|--------|------------|
| Date | `{{ $json.timestamp ? new Date($json.timestamp).toISOString().split('T')[0] : new Date().toISOString().split('T')[0] }}` |
| Product | `{{ $json.product_name }}` |
| Pain Point | `{{ $json.pain_point }}` |
| Score | `{{ $json.intent_score }}` |
| Original Comment | `{{ $json.original_comment }}` |
| Link | `{{ $json.comment_url }}` |
| Category | `{{ $json.category }}` |
| Urgency | `{{ $json.urgency_level }}` |
| Post URL | `{{ $json.post_url }}` |
| Scraped At | `{{ $json.scraped_at }}` |

---

### Node 6A: P1 Critical Filter

- Field: `{{ $json.urgency_level }}`
- Operation: Is Equal To
- Value: `P1_Critical`

---

### Node 6B: Telegram Message

**Chat ID:** `[YOUR_CHAT_ID]`

**Text:**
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

⚡ **Action Required:** Evaluate for immediate product sourcing.
```

**Parse Mode:** Markdown

---

## Workflow Connection Map

```
[Schedule Trigger] 
      ↓
[Apify Facebook Scraper]
      ↓
[AI Agent] → Input: {{ $json.commentText }}
      ↓
[Code: Parse AI Response]
      ↓
[Filter: intent_score > 75 AND market_gap_detected = true]
      ↓
[Google Sheets: Lookup comment_url]
      ↓
[If: Result is empty?]
   TRUE ↓          FALSE ↓
[Sheets: Append]  [No Action]
      ↓
[Filter: urgency_level = P1_Critical]
      ↓
[Telegram/Slack Alert]
```

---

## Pre-Flight Checklist

Before activating the workflow:

- [ ] Apify API token added to credentials
- [ ] OpenAI/Anthropic API key added
- [ ] Google OAuth2 credentials configured
- [ ] Telegram bot token + chat ID verified
- [ ] Facebook post URLs are PUBLIC
- [ ] Google Sheet created with headers in Row 1
- [ ] Test run completed with single post
- [ ] All expressions validated (no red underlines)
- [ ] Filter conditions show expected results
- [ ] P1 notification received in Telegram/Slack

---

## Cost Estimates (Monthly)

| Service | Usage | Est. Cost |
|---------|-------|-----------|
| Apify | 30k comments/day | $50-100 |
| OpenAI GPT-4o | 30k analyses | $30-60 |
| n8n Cloud | 30k executions | $20-50 |
| Google Sheets | Free tier | $0 |
| Telegram Bot | Free | $0 |
| **Total** | | **$100-210/mo** |

**Cost reduction tips:**
- Use GPT-4o-mini for 60% cost savings
- Start with 1k comments/day for testing
- Pre-filter reduces AI calls by 70%

---

## Emergency Contacts

| Issue | Resource |
|-------|----------|
| n8n errors | [community.n8n.io](https://community.n8n.io) |
| Apify issues | [apify.com/support](https://apify.com/support) |
| OpenAI API | [status.openai.com](https://status.openai.com) |
| Workflow JSON | Export from n8n → Settings → Export |

---

*Quick Reference v1.0 - Print and keep handy while building*
