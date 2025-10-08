# Safety & Risk Detection Pipeline

**Goal:** Identify emotional distress and escalate safely.

## Components
1. **Regex filter** — detects critical keywords.
2. **LLM classifier** — categorizes risk levels:
   - Imminent
   - Acute
   - Elevated
   - Low
   - None
3. **CARE Card** — Connect · Acknowledge · Reflect · Explore
4. **Supports Directory:**
   - Lifeline: 13 11 14
   - Kids Helpline: 1800 55 1800
   - 13YARN (Indigenous support): 13 92 76
   - 1300 MH CALL (QLD)

**Pipeline Flow**
User Message → Regex Screen → LLM Classifier → Tier → CARE Response → Support Referral
