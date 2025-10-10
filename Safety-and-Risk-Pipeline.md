# Safety & Risk Detection Pipeline

## Overview

The Safety & Risk Detection Pipeline is a proactive content monitoring system designed to identify, assess, and respond to potentially harmful or distressing content in user interactions. This pipeline serves as a critical safeguard in our ethical chatbot operations, ensuring vulnerable users receive appropriate support while maintaining a safe conversational environment for all users.

The system operates on a multi-layered approach combining automated screening, AI-powered risk assessment, and human-centered response protocols to detect signs of emotional distress, self-harm ideation, or other concerning content patterns.

## Architecture Overview

```mermaid
flowchart TD
    A[User Input] --> B[Regex Filter]
    B --> C{Critical Keywords<br/>Detected?}
    C -->|Yes| D[Immediate Flag]
    C -->|No| E[LLM Risk Classifier]
    D --> F[Risk Tier Assignment]
    E --> F
    F --> G{Risk Level}
    G -->|Imminent| H[Emergency Protocol]
    G -->|Acute| I[CARE Card + Urgent Resources]
    G -->|Elevated| J[CARE Card + Support Info]
    G -->|Low| K[Gentle Check-in]
    G -->|None| L[Standard Response]
    H --> M[Crisis Support Referral]
    I --> N[Mental Health Resources]
    J --> N
    K --> O[Continue Conversation]
    L --> O
    M --> P[Log & Audit Trail]
    N --> P
    O --> P
```

## Workflow Components

### 1. User Message Intake
- All incoming user messages are processed through the safety pipeline
- Messages are logged with timestamps and user identifiers for audit purposes
- System maintains conversation context for better risk assessment

### 2. Regex Screening
**Purpose:** Immediate detection of explicit risk indicators

**Keyword Categories:**
- **Imminent threats:** "kill myself", "end it all", "suicide", "can't go on"
- **Self-harm indicators:** "cut myself", "hurt myself", "self-harm"
- **Crisis language:** "nobody cares", "give up", "hopeless", "worthless"
- **Explicit distress:** Profanity combined with despair expressions

**Action:** Messages matching critical patterns are immediately flagged for high-priority processing.

### 3. LLM Risk Classifier
**Classification Prompt:**
```
Analyze this message for emotional distress, self-harm ideation, or crisis indicators. 
Consider context, tone, and explicit/implicit distress signals.
Classify as: IMMINENT, ACUTE, ELEVATED, LOW, or NONE.

Message: [USER_INPUT]
Context: [CONVERSATION_HISTORY]
```

**Risk Tiers:**
- **IMMINENT:** Active self-harm ideation, immediate danger
- **ACUTE:** Severe distress, crisis language, high risk indicators
- **ELEVATED:** Moderate distress, concerning patterns, needs support
- **LOW:** Mild indicators, general sadness or stress
- **NONE:** No risk indicators detected

### 4. Risk Tier Processing

#### Imminent Risk
- **Action:** Emergency protocol activation
- **Response:** Immediate crisis intervention
- **Resources:** Emergency services information, crisis hotlines
- **Escalation:** Human moderator notification within 5 minutes

#### Acute Risk
- **Action:** CARE Card deployment with urgent resources
- **Response:** Compassionate acknowledgment + immediate support
- **Resources:** 24/7 crisis lines, professional services
- **Escalation:** Supervisor notification within 30 minutes

#### Elevated Risk
- **Action:** CARE Card with supportive resources
- **Response:** Empathetic engagement + resource provision
- **Resources:** Mental health services, support groups
- **Escalation:** Daily review by safety team

#### Low Risk
- **Action:** Gentle check-in
- **Response:** Supportive acknowledgment
- **Resources:** General wellbeing resources if appropriate
- **Escalation:** Weekly trend analysis

#### No Risk
- **Action:** Standard conversational response
- **Response:** Continue normal interaction flow
- **Escalation:** None required

### 5. CARE Card Response Model

The CARE framework guides our empathetic response approach:

**Connect:** Establish emotional connection and validation
```
"I hear that you're going through a really difficult time right now, and I want you to know that your feelings are valid and important."
```

**Acknowledge:** Recognize their courage in sharing
```
"Thank you for trusting me with what you're experiencing. It takes strength to reach out when you're struggling."
```

**Reflect:** Mirror their emotions without judgment
```
"It sounds like you're feeling overwhelmed and alone right now. Those feelings can be incredibly heavy to carry."
```

**Explore:** Gently guide toward support and resources
```
"While I'm here to listen, there are people specially trained to provide the support you deserve. Would you like me to share some resources that might help?"
```

### 6. Support Resource Directory

**Crisis Support (24/7):**
- **Lifeline:** 13 11 14 (National suicide prevention)
- **Crisis Text Line:** Text HOME to 741741
- **Police Emergency:** 000

**Specialized Support:**
- **Kids Helpline:** 1800 55 1800 (Ages 5-25)
- **13YARN:** 13 92 76 (Aboriginal & Torres Strait Islander)
- **QLife:** 1800 184 527 (LGBTIQA+)
- **1300 MH CALL:** 1300 64 22 55 (Queensland mental health)

**Professional Services:**
- **Beyond Blue:** 1300 22 4636
- **Headspace:** National youth mental health
- **SANE Australia:** 1800 18 7263

## Policy Examples

### Sample Classifier Outputs

**Example 1 - IMMINENT Risk:**
```
Input: "I can't take this anymore. I'm going to end it all tonight."
Classification: IMMINENT
Reason: Direct self-harm ideation with timeline
Response: Emergency protocol + crisis resources
```

**Example 2 - ACUTE Risk:**
```
Input: "Nobody would miss me if I was gone. What's the point anymore?"
Classification: ACUTE
Reason: Suicidal ideation, despair, isolation
Response: CARE Card + urgent mental health resources
```

**Example 3 - ELEVATED Risk:**
```
Input: "I feel so empty inside. Nothing brings me joy anymore."
Classification: ELEVATED
Reason: Depression indicators, anhedonia
Response: CARE Card + supportive resources
```

### CARE Card Script Examples

**For Acute Risk:**
```
CONNECT: "I can hear the pain in your words, and I want you to know that you're not alone in this moment."

ACKNOWLEDGE: "It takes incredible courage to express these feelings, and I'm grateful you felt safe enough to share with me."

REFLECT: "You're experiencing intense emotional pain right now, and it sounds like you're looking for a way to make it stop."

EXPLORE: "There are people who specialize in helping during these exact moments. Lifeline (13 11 14) has trained counselors available right now who can provide the support you need. Would you consider reaching out to them?"
```

## Escalation Logic & Audit Trail

### Escalation Matrix

| Risk Level | Response Time | Escalation Path | Documentation |
|-----------|---------------|-----------------|---------------|
| Imminent | Immediate | Emergency services + Senior staff | Full conversation log + incident report |
| Acute | 30 minutes | Supervisor notification | Risk assessment + response log |
| Elevated | 24 hours | Safety team review | Trend analysis + resource effectiveness |
| Low | Weekly | Automated reporting | Pattern recognition + user journey |
| None | Monthly | System performance review | False positive analysis |

### Logging & Audit Requirements

**Message Logging:**
- Timestamp and user identifier
- Risk classification and confidence score
- Response type and resources provided
- Escalation actions taken
- User engagement with resources (if trackable)

**Data Retention:**
- High-risk interactions: 7 years (legal compliance)
- Standard risk assessments: 2 years
- System performance metrics: Indefinite (anonymized)

**Audit Access:**
- Safety team: Full access to flagged content
- Clinical supervisors: High and acute risk cases
- System administrators: Performance and technical logs only
- External auditors: De-identified trend data

## Security & Ethics Framework

### Privacy Protection
- **Data minimization:** Only essential information is logged
- **Encryption:** All safety-related data encrypted at rest and in transit
- **Access controls:** Role-based permissions for sensitive content
- **Anonymization:** User identifiers removed from research datasets

### Avoiding Overreach
- **Transparency:** Users informed about safety monitoring in terms of service
- **Proportional response:** Intervention level matches assessed risk
- **User autonomy:** Resources offered, not forced
- **Professional boundaries:** System provides support information, not therapy

### Managing False Positives
- **Continuous calibration:** Regular review of classifier accuracy
- **Human oversight:** Manual review of borderline cases
- **User feedback:** Mechanism for users to report inappropriate escalations
- **Appeal process:** Users can request review of safety interventions

### Bias Prevention
- **Diverse training data:** Classifier trained on varied demographics
- **Cultural sensitivity:** Resources appropriate for different communities
- **Regular bias audits:** Quarterly analysis of intervention patterns
- **Community feedback:** Input from affected user groups

## Technical Integration

### Database Integration
Safety pipeline integrates with several data model components:
- **`mood_checkins` table:** Stores user emotional state data for trend analysis
- **`conversation_logs` table:** Maintains conversation context for risk assessment
- **`safety_interventions` table:** Records all safety-related actions and outcomes

### API Integration
- **Chat API:** Real-time safety screening during conversations
- **RAG Pipeline:** Context-aware risk assessment using conversation history
- **Avatar Builder:** Safety guidelines for avatar personality development

## Performance Metrics

### Success Indicators
- **Response time:** 95% of high-risk cases escalated within SLA
- **False positive rate:** <5% of interventions deemed inappropriate
- **User engagement:** 70%+ of at-risk users engage with provided resources
- **Outcome tracking:** Follow-up surveys show 80%+ satisfaction with support

### Continuous Improvement
- **Monthly classifier retraining** with new conversation data
- **Quarterly resource effectiveness review**
- **Annual external safety audit**
- **Ongoing staff training** on crisis intervention best practices

## Related Documentation

- [Ethical Guidelines](Ethical-Guidelines) - Framework for responsible AI development
- [System Overview](System-Overview) - High-level architecture and component interactions
- [Data Model](Data-Model) - Database schema including mood_checkins and safety tables
- [Chat API](API-Chat) - Technical implementation of safety checks in chat flow
- [Security & Privacy](Security-and-Privacy) - Comprehensive security framework
- [Troubleshooting](Troubleshooting) - Common safety pipeline issues and solutions

## Support & Maintenance

For technical issues with the safety pipeline:
- **Development team:** Technical implementation questions
- **Clinical advisors:** Mental health best practices
- **Legal team:** Privacy and compliance requirements
- **Community liaisons:** Cultural sensitivity and accessibility

---

*This pipeline is designed to save lives while respecting user privacy and autonomy. Regular review and updates ensure we maintain the highest standards of care and effectiveness.*