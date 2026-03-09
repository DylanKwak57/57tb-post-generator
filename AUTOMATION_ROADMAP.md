# 57TB Post Generator - Full Automation Roadmap

## Current State (v2 - Manual)
Staff manually uses the web tool:
1. Select service from dropdown
2. Enter designer name + price
3. Upload 1-2 photos
4. Download PNG → Manually post to Facebook/Instagram

**Deployed at:** Vercel (import from https://github.com/DylanKwak57/57tb-post-generator)

---

## Phase 1: AI Copy Generation
**Goal:** Auto-generate Thai ad copy from uploaded photo

### Architecture
```
[Post Generator UI]
    ↓ Photo + Service + Designer + Price
[n8n Webhook]
    ↓
[AI Vision Node] (Claude / OpenAI GPT-4V)
    ↓ Analyze: hair style, color, treatment type, mood
[AI Text Generation]
    ↓
[Return to UI] → Thai caption + hashtags
```

### Implementation
- Add "Generate Caption" button to Post Generator UI
- n8n workflow: Webhook → AI Vision → Text Gen → Respond to Webhook
- AI prompt template: brand voice, Thai language, emoji style, hashtag strategy
- Output: Facebook caption, Instagram caption, hashtags

### AI Prompt Strategy
- Input: photo (base64), service type, designer name, price
- Context: 57 Total Beauty brand voice, Korean-Thai premium salon positioning
- Output format: { fbCaption, igCaption, hashtags[] }

---

## Phase 2: Auto Image Generation (Server-side)
**Goal:** Generate post image without browser (for full automation)

### Options
1. **Puppeteer/Playwright on n8n** - Headless browser renders the HTML template
2. **Sharp/Canvas Node.js** - Programmatic image composition
3. **Cloudflare Workers + HTMLRewriter** - Edge-based rendering

### Recommended: Puppeteer approach
- Deploy Post Generator HTML as a template endpoint
- n8n sends params via URL query → Puppeteer screenshots the result
- No manual interaction needed

---

## Phase 3: Auto-Post to Social Media
**Goal:** One-click or fully automatic posting to Facebook + Instagram

### Architecture
```
[Staff Input Form / n8n Form Trigger]
    ↓ Photo + Service + Designer + Price
[Phase 1: AI Caption Generation]
    ↓
[Phase 2: Auto Image Generation]
    ↓
[Meta Graph API]
    ├─→ Facebook Page Post (photo + caption)
    └─→ Instagram Business Post (photo + caption)
```

### Requirements
- Meta Business Suite API access (Facebook Page + Instagram Business account)
- Long-lived Page Access Token
- n8n HTTP Request nodes for Meta Graph API
- Image hosting (temporary URL for Meta API upload)

### Meta API Endpoints
- Facebook: `POST /{page-id}/photos` with `url` + `message`
- Instagram: `POST /{ig-user-id}/media` → `POST /{ig-user-id}/media_publish`

---

## Phase 4: Full Automation Pipeline
**Goal:** Staff only provides photo + minimal input → everything else is automatic

### Final Flow
```
1. Staff opens simple form (n8n Form Trigger or custom UI)
2. Uploads photo(s), selects service, enters designer name + price
3. System automatically:
   a. AI analyzes photo → generates Thai caption + hashtags
   b. Generates branded post image (1080x1080)
   c. Posts to Facebook Page
   d. Posts to Instagram Business
   e. Logs to Notion database (for tracking)
   f. Sends Line notification to manager (confirmation)
```

### n8n Workflow Structure
```
Form Trigger
  → AI Vision + Caption Gen
  → Image Generation (Puppeteer)
  → Facebook Post (Meta API)
  → Instagram Post (Meta API)
  → Log to Notion DB
  → Line Notification
```

---

## Tech Stack Summary
| Component | Tool |
|-----------|------|
| Staff Input | n8n Form Trigger or Custom Web UI |
| AI Vision | Claude API / OpenAI GPT-4V |
| Caption Gen | Claude API (Thai language) |
| Image Gen | Puppeteer + Post Generator HTML |
| Facebook | Meta Graph API |
| Instagram | Meta Graph API |
| Logging | Notion API |
| Notifications | Line Messaging API |
| Orchestration | n8n Cloud Pro |

---

## Timeline Estimate
| Phase | Effort | Dependencies |
|-------|--------|-------------|
| Phase 1 | 1-2 days | AI API key (Claude/OpenAI) |
| Phase 2 | 1-2 days | Server with Puppeteer |
| Phase 3 | 2-3 days | Meta Business API approval |
| Phase 4 | 1 day | Phases 1-3 complete |

---

*Document created: 2026-02-27*
*GitHub: https://github.com/DylanKwak57/57tb-post-generator*
