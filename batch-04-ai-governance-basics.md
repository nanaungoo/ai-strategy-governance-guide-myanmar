# 🟡 Batch 04 — AI Governance အခြေခံ (AI Governance Fundamentals)

> **အဆင့်:** Intermediate
> **ကြာချိန်:** ၃ ပတ်ခန့်
> **လိုအပ်သော အသိပညာ:** Batch 01-03 ပြီးဆုံးရန်

---

## 📋 ဤ Batch တွင် ပါဝင်သော အကြောင်းအရာများ

1. AI Governance ဆိုတာ ဘာလဲ
2. AI Governance Framework များ
3. AI Ethics အခြေခံ
4. AI Policy Development
5. AI Governance Organizational Structure

---

## 1. AI Governance ဆိုတာ ဘာလဲ

**AI Governance** ဆိုသည်မှာ **AI system များ၏ development, deployment, operation ကို ထိန်းချုပ်ရန် decision-making framework, policies, processes, standards များ** ဖြစ်ပါသည်။

### AI Governance ဘာကြောင့် အရေးကြီးသနည်း

**က) Trust တည်ဆောက်ခြင်း**
AI system များကို ယုံကြည်ရကြောင်း သက်သေပြခြင်း

**ခ) Risk စီမံခန့်ခွဲခြင်း**
AI ကြောင့် ဖြစ်ပေါ်လာနိုင်သော အန္တရာယ်များကို ကြိုတင်ကာကွယ်ခြင်း

**ဂ) Compliance ဖြည့်ဆည်းခြင်း**
ဥပဒေ၊ regulation များနှင့် ကိုက်ညီအောင် ဆောင်ရွက်ခြင်း

**ဃ) Stakeholder များကို ကာကွယ်ခြင်း**
Customer, employee, society အတွက် အကာအကွယ် ပေးခြင်း

### AI Governance vs Data Governance vs IT Governance

| Aspect | AI Governance | Data Governance | IT Governance |
|--------|---------------|-----------------|---------------|
| Focus | AI system lifecycle | Data management | IT infrastructure |
| Key concern | Model behavior, bias, fairness | Data quality, privacy | Security, availability |
| Scope | Algorithm, model, output | Data assets | Technology assets |
| Outcome | Responsible AI | Trusted data | Reliable IT |

---

## 2. AI Governance Framework များ

### 2.1 NIST AI Risk Management Framework (AI RMF)

**NIST AI RMF** သည် US National Institute of Standards and Technology မှ ထုတ်ပြန်သော voluntary framework ဖြစ်ပါသည်။

```
┌──────────────────────────────────────────────────┐
│              NIST AI RMF                           │
├──────────────┬──────────────┬────────────────────┤
│   GOVERN     │   MAP        │   MEASURE          │
│              │              │                    │
│ Risk mgmt    │ Context &    │ AI risk            │
│ culture &    │ risk         │ assessment         │
│ processes    │ identification│ & tracking         │
├──────────────┴──────────────┴────────────────────┤
│                    MANAGE                         │
│          Risk treatment & monitoring              │
└──────────────────────────────────────────────────┘
```

**GOVERN (ထိန်းချုပ်ခြင်း)**
- AI risk management culture တည်ဆောက်ခြင်း
- Policies နှင့် responsibilities သတ်မှတ်ခြင်း
- Accountability mechanism ချမှတ်ခြင်း

**MAP (မြေပုံရေးဆွဲခြင်း)**
- AI system ၏ context နှင့် intended use နားလည်ခြင်း
- Potential risk များ ခွဲခြားသတ်မှတ်ခြင်း
- Stakeholder impact အကဲဖြတ်ခြင်း

**MEASURE (တိုင်းတာခြင်း)**
- AI risk များကို quantitative/qualitative တိုင်းတာခြင်း
- Performance metrics ချမှတ်ခြင်း
- Bias, fairness, accuracy စစ်ဆေးခြင်း

**MANAGE (စီမံခန့်ခွဲခြင်း)**
- Risk treatment plan အကောင်အထည်ဖော်ခြင်း
- Incident response ပြင်ဆင်ခြင်း
- Continuous monitoring ပြုလုပ်ခြင်း

### 2.2 OECD AI Principles

OECD AI Principles တွင် principle ၅ ခု ပါဝင်ပါသည် —

1. **Inclusive growth, sustainable development, well-being**
2. **Human-centered values and fairness**
3. **Transparency and explainability**
4. **Robustness, security, and safety**
5. **Accountability**

### 2.3 EU AI Act Framework

EU AI Act သည် **risk-based approach** ကို အသုံးပြုပါသည် —

```
┌───────────────────────────────────────────────┐
│            EU AI ACT RISK LEVELS               │
├──────────────┬────────────────────────────────┤
│ UNACCEPTABLE│ Social scoring, manipulation    │ → တားမြစ်ထားသည်
│    RISK      │                                │
├──────────────┼────────────────────────────────┤
│    HIGH      │ Critical infrastructure,       │ → တင်းကျပ်စွာ ထိန်းချုပ်
│    RISK      │ education, employment, law     │
├──────────────┼────────────────────────────────┤
│  LIMITED     │ Chatbots, deepfakes            │ → ပွင့်လင်းမြင်သာမှု လိုအပ်
│    RISK      │                                │
├──────────────┼────────────────────────────────┤
│  MINIMAL     │ Spam filters, AI in games      │ → အနည်းဆုံး regulation
│    RISK      │                                │
└──────────────┴────────────────────────────────┘
```

---

## 3. AI Ethics အခြေခံ

### AI Ethics Principle များ

**က) Fairness (တရားမျှတမှု)**
- AI system သည် လူမျိုး၊ ကျား/မ၊ အသက် စသည့် protected attribute များအပေါ် ခွဲခြားဆက်ဆံခြင်း မရှိရ
- **Types of fairness:**
  - Demographic parity
  - Equal opportunity
  - Individual fairness

**ခ) Transparency (ပွင့်လင်းမြင်သာမှု)**
- AI decision process ကို နားလည်နိုင်ရမည်
- Model card, data sheet များဖြင့် documentation

**ဂ) Accountability (တာဝန်ခံမှု)**
- AI decision အတွက် တာဝန်ရှိသူ ရှိရမည်
- Audit trail ထားရှိရမည်

**ဃ) Privacy (ကိုယ်ရေးလုံခြုံမှု)**
- Personal data ကို ကာကွယ်ရမည်
- Data minimization principle လိုက်နာရမည်

**င) Safety & Security (လုံခြုံမှု)**
- AI system ကို adversarial attack မှ ကာကွယ်ရမည်
- Harm prevention mechanism ရှိရမည်

### Ethics Review Board ဖွဲ့စည်းပုံ

```
AI Ethics Board
├── Chair: Chief AI Officer / Chief Ethics Officer
├── Members:
│   ├── Legal & Compliance representative
│   ├── Technical AI lead
│   ├── Domain expert
│   ├── External ethicist
│   └── Community/stakeholder representative
└── Responsibilities:
    ├── Review high-risk AI projects
    ├── Approve AI ethics guidelines
    ├── Investigate AI incidents
    └── Publish transparency reports
```

---

## 4. AI Policy Development

### AI Policy Template အဓိက အစိတ်အပိုင်းများ

```
1. Purpose & Scope
   - ဤ policy ကို ဘာကြောင့် ချမှတ်သနည်း
   - မည်သည့် AI system များ အကျုံးဝင်သနည်း

2. Guiding Principles
   - မည်သည့် ethical principle များကို လိုက်နာမည်နည်း

3. Risk Classification
   - AI system များကို risk level အလိုက် ခွဲခြားသတ်မှတ်ခြင်း

4. Requirements by Risk Level
   - Risk level အလိုက် လိုက်နာရမည့် အချက်များ

5. Roles & Responsibilities
   - တာဝန်ရှိသူများနှင့် ၎င်းတို့၏ လုပ်ငန်းတာဝန်များ

6. Approval Process
   - AI system deployment မတိုင်မီ ဖြတ်သန်းရမည့် အဆင့်များ

7. Monitoring & Auditing
   - Continuous monitoring နှင့် periodic audit

8. Incident Response
   - AI-related incident ဖြစ်ပါက ကိုင်တွယ်ပုံ

9. Training & Awareness
   - ဝန်ထမ်းများအတွက် AI ethics training
```

---

## 5. AI Governance Organizational Structure

### Governance Roles များ

| Role | တာဝန် |
|------|---------|
| **Chief AI Officer (CAIO)** | AI strategy နှင့် governance ကို ဦးဆောင်ခြင်း |
| **AI Ethics Board** | Ethical review နှင့် policy approval |
| **AI Risk Manager** | Risk identification နှင့် mitigation |
| **Data Protection Officer** | Privacy compliance |
| **AI Product Manager** | Responsible AI product development |
| **ML Engineer** | Technical implementation of governance |
| **AI Auditor** | Independent assessment နှင့် validation |

---

## 📝 လေ့ကျင့်ခန်း (Exercises)

1. NIST AI RMF ၏ function ၄ ခုကို သင့် organization တွင် မည်သို့ အသုံးချနိုင်မည်ကို ရေးပါ
2. AI Ethics Board တစ်ခု ဖွဲ့စည်းပါ — member များ၊ တာဝန်များ၊ meeting frequency
3. EU AI Act ၏ risk level ၄ ခုအတွက် သင့် organization ရှိ AI use case များကို ခွဲဝေပါ

---

## 📚 ထပ်မံ လေ့လာရန် (References)

- [NIST AI RMF 2.0](https://www.nist.gov/artificial-intelligence/executive-order-safe-secure-and-trustworthy-artificial-intelligence)
- [EU AI Act Official Text](https://artificialintelligenceact.eu/)
- [OECD AI Policy Observatory](https://oecd.ai/)
- [Singapore Model AI Governance Framework](https://www.pdpc.gov.sg/help-and-resources/2020/01/model-ai-governance-framework)

---

**⬅️ [Batch 03 — Data Strategy](./batch-03-data-strategy.md)** | **➡️ [Batch 05 — AI Risk Management](./batch-05-ai-risk-management.md)**
