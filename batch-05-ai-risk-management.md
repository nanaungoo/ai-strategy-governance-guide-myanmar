# 🟡 Batch 05 — AI Risk Management

> **အဆင့်:** Intermediate
> **ကြာချိန်:** ၃ ပတ်ခန့်
> **လိုအပ်သော အသိပညာ:** Batch 01-04 ပြီးဆုံးရန်

---

## 📋 ဤ Batch တွင် ပါဝင်သော အကြောင်းအရာများ

1. AI Risk ဆိုတာ ဘာလဲ
2. AI Risk Taxonomy
3. Risk Assessment Process
4. Risk Mitigation Strategies
5. AI Incident Management

---

## 1. AI Risk ဆိုတာ ဘာလဲ

**AI Risk** ဆိုသည်မှာ **AI system များကြောင့် organization, individual, society အတွက် ဆိုးကျိုး ဖြစ်ပေါ်လာနိုင်ခြေ** ဖြစ်ပါသည်။

### AI Risk ၏ ထူးခြားချက်များ

- **Opacity** — AI decision process ကို နားလည်ရခက်ခြင်း
- **Scale** — Error တစ်ခုက လူသန်းပေါင်းများစွာကို သက်ရောက်နိုင်ခြင်း
- **Speed** — Real-time decision ကြောင့် intervention လုပ်ရန် အချိန်နည်းခြင်း
- **Compound effects** — AI system များ အပြန်အလှန် သက်ရောက်မှုကြောင့် risk ပိုကြီးလာခြင်း

---

## 2. AI Risk Taxonomy

### Risk Category အဓိက များ

```
┌──────────────────────────────────────────────────────┐
│                  AI RISK TAXONOMY                     │
├──────────────┬──────────────┬────────────────────────┤
│  TECHNICAL   │  OPERATIONAL │  SOCIETAL              │
│  RISKS       │  RISKS       │  RISKS                 │
├──────────────┼──────────────┼────────────────────────┤
│ • Bias       │ • Data breach│ • Job displacement     │
│ • Robustness │ • System     │ • Inequality           │
│ • Accuracy   │   failure    │ • Misinformation       │
│ • Explain-   │ • Vendor     │ • Environmental        │
│   ability    │   dependency │   impact               │
│ • Data       │ • Cost       │ • Power concentration  │
│   quality    │   overrun    │ • Cultural impact      │
└──────────────┴──────────────┴────────────────────────┘
```

### အသေးစိတ် Risk Category များ

#### 2.1 Technical Risks

| Risk | ဖော်ပြချက် | Impact |
|------|-------------|--------|
| **Model Bias** | Training data တွင် ရှိသော bias ကို model က သင်ယူခြင်း | Discriminatory outcomes |
| **Model Drift** | အချိန်ကြာလာသည်နှင့်အမျှ model performance ကျဆင်းခြင်း | Inaccurate predictions |
| **Adversarial Attack** | Input ကို တမင်ပြောင်းလဲပြီး model ကို လှည့်ဖြားခြင်း | Security breach |
| **Data Poisoning** | Training data ကို တမင်ဖျက်ဆီးခြင်း | Model corruption |
| **Hallucination** | LLM များက မှားယွင်းသော အချက်အလက် ထုတ်ပေးခြင်း | Misinformation |

#### 2.2 Operational Risks

| Risk | ဖော်ပြချက် | Impact |
|------|-------------|--------|
| **Data Privacy Breach** | Personal data ပေါက်ကြားခြင်း | Legal liability, trust loss |
| **System Failure** | AI system ရပ်တန့်ခြင်း | Business disruption |
| **Vendor Lock-in** | AI platform တစ်ခုတည်းတွင် မှီခိုနေခြင်း | Flexibility ဆုံးရှုံးခြင်း |
| **Shadow AI** | တရားဝင်ခွင့်ပြုချက်မရှိဘဲ AI အသုံးပြုခြင်း | Uncontrolled risk |

#### 2.3 Societal Risks

| Risk | ဖော်ပြချက် | Impact |
|------|-------------|--------|
| **Job Displacement** | AI ကြောင့် အလုပ်အကိုင် ဆုံးရှုံးခြင်း | Economic disruption |
| **Deepfakes** | အတုအယောင် content ဖန်တီးခြင်း | Trust erosion |
| **Environmental** | AI training ကြောင့် carbon emission | Climate impact |
| **Power Concentration** | AI capability ကို အဖွဲ့အစည်း အနည်းငယ်က ထိန်းချုပ်ခြင်း | Inequality |

---

## 3. Risk Assessment Process

### AI Risk Assessment Framework

```
Step 1: IDENTIFY
    │  AI system များ စာရင်းပြုပြီး risk များ ခွဲခြားသတ်မှတ်ခြင်း
    ▼
Step 2: ANALYZE
    │  Risk တစ်ခုချင်းစီ၏ likelihood နှင့် impact အကဲဖြတ်ခြင်း
    ▼
Step 3: EVALUATE
    │  Risk level သတ်မှတ်ပြီး prioritize လုပ်ခြင်း
    ▼
Step 4: TREAT
    │  Risk mitigation plan ချမှတ်ပြီး အကောင်အထည်ဖော်ခြင်း
    ▼
Step 5: MONITOR
       Continuous monitoring နှင့် reassessment
```

### Risk Matrix

```
         │ Very Low │  Low     │ Medium   │  High    │ Very High
─────────┼──────────┼──────────┼──────────┼──────────┼──────────
Very High│  Medium  │  High    │ Very High│ Very High│ Critical
High     │  Low     │  Medium  │  High    │ Very High│ Very High
Medium   │ Very Low │  Low     │  Medium  │  High    │ Very High
Low      │ Very Low │ Very Low │  Low     │  Medium  │  High
Very Low │ Very Low │ Very Low │ Very Low │  Low     │  Medium
```

### Risk Assessment Template

```yaml
AI System: [Name]
Owner: [Department/Person]
Risk Assessment Date: [Date]
Next Review Date: [Date]

Risk Category:
  - [ ] Bias & Fairness
  - [ ] Privacy & Data Protection
  - [ ] Safety & Security
  - [ ] Transparency & Explainability
  - [ ] Accountability
  - [ ] Societal Impact

For each identified risk:
  Risk ID: R-001
  Description: [What could go wrong]
  Likelihood: [1-5]
  Impact: [1-5]
  Risk Level: [Calculated]
  Mitigation: [What controls are in place]
  Residual Risk: [Risk after mitigation]
```

---

## 4. Risk Mitigation Strategies

### Mitigation Approach များ

| Strategy | ဖော်ပြချက် | ဥပမာ |
|----------|-------------|--------|
| **Avoid** | Risk ကို လုံးဝ ရှောင်ရှားခြင်း | High-risk use case ကို မလုပ်ခြင်း |
| **Mitigate** | Risk ကို လျှော့ချခြင်း | Bias testing, human oversight |
| **Transfer** | Risk ကို အခြားသူထံ လွှဲပြောင်းခြင်း | Insurance, outsourcing |
| **Accept** | Risk ကို သိလျက်နှင့် လက်ခံခြင်း | Low-risk use cases |

### Technical Mitigation Measures

```
Pre-deployment:
├── Bias testing (fairness metrics)
├── Robustness testing (adversarial examples)
├── Privacy review (data minimization)
├── Security audit (penetration testing)
└── Performance benchmarking

Post-deployment:
├── Real-time monitoring
├── Drift detection
├── Feedback loops
├── Incident logging
└── Periodic retraining
```

### Organizational Mitigation Measures

```
People:
├── AI ethics training
├── Diverse team composition
├── Clear accountability
└── Whistleblower protection

Process:
├── Human-in-the-loop design
├── Escalation procedures
├── Regular audits
└── Stakeholder engagement

Technology:
├── Monitoring dashboards
├── Automated alerts
├── Rollback mechanisms
└── A/B testing frameworks
```

---

## 5. AI Incident Management

### Incident Response Plan

```
Phase 1: DETECTION
    │  Monitoring system မှ alert ရရှိခြင်း
    ▼
Phase 2: TRIAGE
    │  Severity level သတ်မှတ်ခြင်း (P1-P4)
    ▼
Phase 3: CONTAINMENT
    │  AI system ကို ယာယီရပ်ခြင်း / degrade mode ပြောင်းခြင်း
    ▼
Phase 4: INVESTIGATION
    │  Root cause analysis ပြုလုပ်ခြင်း
    ▼
Phase 5: REMEDIATION
    │  Fix အကောင်အထည်ဖော်ခြင်း
    ▼
Phase 6: POST-MORTERM
    │  Lessons learned မှတ်တမ်းတင်ခြင်း
    ▼
Phase 7: IMPROVEMENT
       Prevention measure များ တိုးတက်အောင် လုပ်ခြင်း
```

### Severity Levels

| Level | ဖော်ပြချက် | Response Time | ဥပမာ |
|-------|-------------|---------------|--------|
| **P1 — Critical** | လူသားများကို ချက်ချင်း ထိခိုက်နိုင်ခြေ | 15 minutes | Safety-critical system failure |
| **P2 — High** | Business ကို ထိခိုက်မှု ကြီးမားခြေ | 1 hour | Widespread bias in hiring tool |
| **P3 — Medium** | ထိခိုက်မှု အလယ်အလတ် | 4 hours | Model drift detected |
| **P4 — Low** | ထိခိုက်မှု နည်းပါးခြေ | 24 hours | Minor inaccuracy |

---

## 📝 လေ့ကျင့်ခန်း (Exercises)

1. သင့် organization ရှိ AI use case ၃ ခုအတွက် risk assessment ပြုလုပ်ပါ
2. AI Incident Response Plan တစ်ခု ရေးဆွဲပါ
3. Bias mitigation strategy တစ်ခု ဒီဇိုင်းဆွဲပါ (pre-deployment, deployment, post-deployment)

---

## 📚 ထပ်မံ လေ့လာရန် (References)

- [NIST AI RMF — Risk Management](https://www.nist.gov/artificial-intelligence)
- [ISO/IEC 23894:2023 — AI Risk Management](https://www.iso.org/standard/77304.html)
- [Google AI Safety](https://ai.google/safety/)
- [Microsoft AI Risk Assessment](https://www.microsoft.com/en-us/ai/responsible-ai)

---

**⬅️ [Batch 04 — AI Governance Basics](./batch-04-ai-governance-basics.md)** | **➡️ [Batch 06 — AI Regulation & Compliance](./batch-06-ai-regulation-compliance.md)**
