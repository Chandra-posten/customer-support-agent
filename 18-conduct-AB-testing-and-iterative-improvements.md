# "Conduct A/B testing and iterative improvements"
### (A/B testing నిర్వహించడం, దశలవారీగా మెరుగుపరచడం)

(ముందులాగే: ఇది సాధారణ experimentation పద్ధతుల మీద ఆధారపడిన వివరణ. Official CCARP guide తో నేను పోల్చి చూడలేదు. ఉదాహరణల్లోని సంఖ్యలు అర్థం చేసుకోవడానికి మాత్రమే.)

మీరు సాధారణంగా తర్వాత Senior architect pass అడుగుతారు కాబట్టి, ఈసారి మొదటి వివరణలోనే practical, architect-స్థాయి అంశాలు రెండూ కలిపాను.

---

## 1. A/B testing అంటే ఏమిటి, offline evals ఉన్నా ఎందుకు అవసరం?

**A/B test:** నిజమైన users ని random గా రెండు (లేదా ఎక్కువ) groups గా విడగొట్టి, ఒక group కి ప్రస్తుత version (**Control, A**), ఇంకో group కి కొత్త version (**Treatment, B**) ఇచ్చి, outcomes ని పోల్చడం.

| | Offline evals | A/B test |
|---|---|---|
| Data | Curated dataset | నిజమైన users, నిజమైన traffic |
| కొలిచేది | Proxy metrics (accuracy, judge scores) | **Business outcomes** (resolution, retention, CSAT, cost) |
| వేగం | నిమిషాలు, గంటలు | రోజులు, వారాలు |
| Risk | Users కి ఏమీ కాదు | నిజమైన users ప్రభావితమవుతారు |
| Causality | "Dataset మీద మెరుగైంది" | "**ఈ మార్పే** ఈ outcome కి కారణం" |

**ముఖ్యం:** A/B test, offline evals కి **ప్రత్యామ్నాయం కాదు**. Offline evals pass అయిన candidates మాత్రమే A/B కి వెళ్ళాలి. Safety, quality ని **users మీద test చేయకూడదు**.

---

## 2. Lifecycle లో A/B ఎక్కడ ఉంటుంది?

```
Error analysis → Hypothesis → Offline eval → Shadow → Canary → A/B test → Rollout → Monitor
      ↑                                                                              │
      └──────────────────── Learnings, కొత్త eval cases ←──────────────────────────────┘
```

| దశ | ప్రశ్న | User exposure |
|---|---|---|
| **Offline eval** | Dataset మీద మెరుగైందా? Safety gates pass అయ్యాయా? | లేదు |
| **Shadow** | నిజమైన traffic మీద ఎలా ప్రవర్తిస్తుంది? (Output users కి వెళ్ళదు) | లేదు |
| **Canary** | ఏదైనా విరిగిపోయిందా? (Errors, latency, crashes) | చాలా తక్కువ (1-5%) |
| **A/B test** | Business outcomes మెరుగయ్యాయా? **ఎంత**? | నియంత్రిత (ఉదా: 50/50) |
| **Rollout** | అందరికీ | 100% |

**Canary ≠ A/B:** Canary **stability** చెక్ చేస్తుంది ("విరిగిపోలేదు కదా?"). A/B **causal effect** కొలుస్తుంది ("మెరుగైందా, ఎంత?"). Canary sample చాలా చిన్నది, statistical conclusions కి సరిపోదు.

---

## 3. Experiment design

### 3.1 Hypothesis
Specific, కొలవగలిగే, తప్పని నిరూపించగలిగేదిగా ఉండాలి:
- ❌ "కొత్త prompt మంచిది"
- ✅ "Retrieval లో reranking కలిపితే **resolution rate కనీసం 2 percentage points** పెరుగుతుంది, **p95 latency 3s లోపల**, **cost per conversation 10% కంటే ఎక్కువ పెరగకుండా**"

### 3.2 Metrics: మూడు రకాలు

| రకం | ఉద్దేశ్యం | ఉదాహరణ |
|---|---|---|
| **Primary metric** (ఒక్కటే, ముందే నిర్ణయించాలి) | Ship/no-ship నిర్ణయం దీని మీద | Resolution rate, task success, conversion |
| **Secondary metrics** | అర్థం చేసుకోవడానికి | Turns per conversation, CSAT, feedback rate |
| **Guardrail metrics** | దిగజారకూడనివి. Breach అయితే experiment ఆపాలి | p95 latency, cost per task, escalation rate, safety violations, complaint rate, error rate |

**ఎందుకు ఒక్క primary metric?** 20 metrics చూసి, ఏదో ఒకటి మెరుగైందని "విజయం" ప్రకటించడం (cherry-picking) ఒక anti-pattern.

### 3.3 Randomization unit ⚠️

LLM/chat systems లో ఇది చాలా ముఖ్యం:

| Unit | సమస్య / సరైన ఉపయోగం |
|---|---|
| **Request-level** | ❌ Conversation మధ్యలో version మారుతుంది. Turn 1 లో prompt A, turn 2 లో prompt B: అస్థిరమైన అనుభవం, ఫలితాలు కలుషితం |
| **Session/conversation-level** | ✅ ఒక conversation అంతా ఒకే variant. కానీ ఒకే user వేర్వేరు sessions లో వేర్వేరు variants చూడొచ్చు |
| **User-level** | ✅ సాధారణంగా ఉత్తమం. Consistent అనుభవం, retention లాంటి దీర్ఘకాలిక metrics కొలవొచ్చు |
| **Tenant/organization-level** (B2B) | ✅ ఒక company users అందరూ ఒకే variant. కానీ units తక్కువ, statistical power తక్కువ |

**Sticky assignment:** ఒకసారి ఒక variant కి assign అయిన user, experiment అంతా అదే variant లో ఉండాలి (సాధారణంగా user ID hash తో).

### 3.4 Sample size, duration
- **Power analysis ముందే చేయాలి:** "2pp మెరుగుదల ని గుర్తించాలంటే ఎంత మంది users కావాలి?" (Minimum Detectable Effect, MDE)
- చిన్న effect కోసం పెద్ద sample కావాలి
- LLM non-determinism variance ని పెంచుతుంది, కాబట్టి సాధారణ software experiments కంటే ఎక్కువ sample కావొచ్చు
- **Duration:** కనీసం ఒకటి లేదా రెండు పూర్తి వారాలు (weekday/weekend patterns). Sample size చేరినా, ఒక cycle పూర్తి కావాలి
- **ముందే నిర్ణయించిన duration వరకు ఆపకూడదు** (peeking problem, కింద చూడండి)

### 3.5 ఒకేసారి ఒక్క మార్పు
- Prompt, model, tools, retrieval అన్నీ ఒకేసారి మార్చితే, ఏ మార్పు ఏ effect ఇచ్చిందో తెలియదు
- ఒకే variable ని మార్చాలి. లేదా అన్ని combinations తో **factorial design** (ఎక్కువ traffic కావాలి)
- కొన్నిసార్లు "bundle" ని test చేయడం సరైనదే (ఉదా: కొత్త model + దానికి tune చేసిన prompt). అప్పుడు conclusion కూడా "bundle" గురించే అని స్పష్టంగా ఉండాలి

---

## 4. LLM / Agent systems లో ప్రత్యేక సవాళ్లు

| # | సవాలు | వివరణ | Mitigation |
|---|---|---|---|
| 1 | **Delayed outcomes** | "Issue నిజంగా resolve అయిందా?" అనేది రోజుల తర్వాత తెలుస్తుంది (customer మళ్ళీ contact చేశాడా?) | ముందే నిర్ణయించిన observation window, leading indicators |
| 2 | **Noisy, biased feedback** | 👍/👎 చాలా తక్కువ మంది ఇస్తారు. చాలా సంతోషంగా, చాలా కోపంగా ఉన్నవారే ఇస్తారు (selection bias) | Feedback ని ఒంటరిగా primary metric గా వాడకూడదు. Behavioral metrics (re-contact, escalation, task completion) కలపాలి |
| 3 | **Non-determinism** | ఒకే variant లో కూడా ఎక్కువ variance | ఎక్కువ sample, variance reduction techniques |
| 4 | **Novelty effect** | కొత్త ప్రవర్తన మొదట్లో ఆసక్తి కలిగిస్తుంది, తర్వాత తగ్గుతుంది | ఎక్కువ duration, కాలక్రమేణా effect ఎలా మారుతుందో చూడటం |
| 5 | **Cold cache** ⚠️ | కొత్త prompt variant కి prompt cache మొదట్లో ఖాళీగా ఉంటుంది. మొదట్లో latency, cost కృత్రిమంగా ఎక్కువ | Warm-up period, ప్రారంభ data ని విడిగా విశ్లేషించడం |
| 6 | **Interference / contamination** | Variants shared resources వాడితే: shared response cache, shared memory, agent మార్చే shared data, ఇద్దరి outputs చూసే human support staff | Resources ని variant వారీగా isolate చేయడం, cache keys లో variant ID |
| 7 | **Shared rate limits** | ఒక variant ఎక్కువ tokens వాడితే, ఇంకో variant కి throttling | Capacity planning, rate limit metrics ని guardrail గా |
| 8 | **Cost తేడాలు** | B 3% మెరుగు, కానీ 2x ఖరీదు | Cost per successful outcome ని guardrail/secondary గా |
| 9 | **Safety** | ఒక variant లో safety సమస్య, నిజమైన users మీద | Offline safety gates ముందే pass కావాలి. Safety guardrails తో auto-stop |
| 10 | **Logging** | Variant ID లేకుండా traces ని విశ్లేషించలేం | ప్రతి trace, event లో variant ID, prompt/model version (observability topic) |

---

## 5. Analysis: ఫలితాలను సరిగ్గా చదవడం

### 5.1 ముందు validity checks

**Sample Ratio Mismatch (SRM):** 50/50 split plan చేశారు, కానీ data లో 52/48 వచ్చింది. ఇది సాధారణంగా **ఒక bug** సంకేతం (ఒక variant లో crashes, logging miss, assignment error). SRM ఉంటే ఫలితాలను **నమ్మకూడదు**, ముందు కారణం కనుక్కోవాలి.

**ఇతర checks:** Variant IDs అన్ని events లో ఉన్నాయా? Pre-experiment period లో రెండు groups ఒకేలా ఉన్నాయా (A/A test)?

### 5.2 Statistical vs practical significance

| ఫలితం | అర్థం |
|---|---|
| Statistically significant, practically **చిన్నది** | నిజమైన effect, కానీ deploy ఖర్చుకు తగదు (ఉదా: +0.1pp, cost +30%) |
| Statistically significant, practically **పెద్దది** | ✅ Ship candidate |
| Not significant | "Effect లేదు" అని కాదు. "**గుర్తించలేకపోయాం**" అని. Sample చిన్నది కావొచ్చు |

**Confidence intervals** చూపించాలి: "Resolution +2.1pp (95% CI: +0.8 to +3.4)". ఒక్క p-value కాదు.

### 5.3 సాధారణ statistical తప్పులు

- **Peeking:** రోజూ ఫలితాలు చూసి, significant కాగానే ఆపేయడం. **False positives** భారీగా పెరుగుతాయి. ముందే నిర్ణయించిన duration వరకు ఆగాలి. తరచుగా చూడాల్సి వస్తే **sequential testing** పద్ధతులు వాడాలి
- **Multiple comparisons:** 20 metrics, 5 variants, 10 segments. ఏదో ఒకటి యాదృచ్ఛికంగా "significant" వస్తుంది. Primary metric ని ముందే నిర్ణయించడం, corrections వాడటం
- **Post-hoc segment fishing:** "Overall లో effect లేదు, కానీ Android, Telugu users, మంగళవారం మెరుగైంది!" ముందే plan చేయని segments ని hypothesis గా మాత్రమే చూడాలి, కొత్త experiment తో నిర్ధారించాలి

### 5.4 Qualitative review

Numbers తో పాటు, రెండు variants నుండి **conversations sample ని చదవాలి**:
- B ఎందుకు మెరుగైంది? (Hypothesis నిజమేనా, లేక వేరే కారణమా?)
- B లో కొత్త రకం failures వచ్చాయా, metrics లో కనిపించనివి?

---

## 6. A/B కి ప్రత్యామ్నాయాలు, పూరకాలు

| పద్ధతి | ఎప్పుడు | Trade-off |
|---|---|---|
| **Shadow testing** | User risk లేకుండా నిజమైన traffic మీద outputs పోల్చడం (judges/humans తో) | User outcomes కొలవలేం |
| **Canary** | Stability, errors | Causal effect కొలవదు |
| **Multi-armed bandits** | చాలా variants, త్వరగా మంచిదానికి ఎక్కువ traffic, స్పష్టమైన తక్షణ reward | Clean causal inference కష్టం. **Delayed metrics** కి సరిపోదు |
| **Pairwise / side-by-side preference** | Internal raters రెండు outputs చూసి మంచిదాన్ని ఎంచుకోవడం | User behavior కాదు, rater preference |
| **Interleaving** | Search/ranking results లో రెండు variants కలిపి చూపించడం | Chat లాంటి single-response systems కి సాధారణంగా సరిపోదు |
| **Long-term holdout** | ఒక చిన్న group కి నెలల పాటు పాత version. అన్ని మార్పుల **cumulative effect** కొలవడానికి | ఆ users కి మెరుగుదలలు ఆలస్యం |
| **Quasi-experiments** | Randomize చేయలేనప్పుడు (కొద్ది B2B customers, regulatory కారణాలు): staged rollout, switchback, difference-in-differences | బలహీనమైన causal evidence. Assumptions జాగ్రత్తగా చూడాలి |

---

## 7. Iterative improvement loop

### 7.1 Loop

```
1. Observe     → Telemetry, feedback, escalations, A/B learnings
2. Analyze     → Error analysis: failure taxonomy, ఏ category అతి పెద్దది?
3. Prioritize  → Impact × Confidence × Effort
4. Hypothesize → "X మార్చితే Y failure తగ్గుతుంది"
5. Build       → చిన్న, reversible మార్పు
6. Offline eval→ Regression + targeted cases. Safety gates
7. Online test → Shadow → Canary → A/B
8. Decide      → Ship / Iterate / Kill
9. Learn       → Experiment log, కొత్త eval cases, offline-online correlation update
   └─→ 1 కి తిరిగి
```

### 7.2 Prioritization
- **Failure taxonomy ఆధారంగా:** "Billing ప్రశ్నల్లో తప్పు policy quote: 35% failures" → ఇక్కడ మొదలుపెట్టాలి
- **అత్యంత "ఆసక్తికరమైన" సమస్య కాదు, అత్యంత ప్రభావవంతమైనది**
- **చౌకైన levers ముందు:** Prompt clarification, retrieval fix, tool description మెరుగుదల → తర్వాత model మార్పు, architecture మార్పు

### 7.3 Small, reversible changes
- ఒక్కో iteration లో చిన్న మార్పు → effect ని attribute చేయొచ్చు, rollback సులభం
- **Feature flags / config registry:** Prompts, model IDs, parameters ని code deploy లేకుండా మార్చగలగాలి. Versioned, audited
- **Rollback plan** ప్రతి experiment కీ ముందే ఉండాలి

### 7.4 నిర్ణయం: Ship / Iterate / Kill

| ఫలితం | నిర్ణయం |
|---|---|
| Primary ✅ significant, practical; Guardrails ✅ | **Ship** |
| Primary ✅, ఒక guardrail ❌ (ఉదా: cost +40%) | **Iterate**: guardrail సమస్యని సరిచేసి మళ్ళీ test |
| Primary neutral, guardrails ✅, వేరే లాభం (సరళమైన code, తక్కువ cost) | సందర్భాన్ని బట్టి ship. **ముందే నిర్ణయించిన criteria** ప్రకారం |
| Primary ❌, లేదా safety guardrail ❌ | **Kill**. Learnings record చేయాలి |
| SRM, data quality సమస్యలు | **ఫలితం invalid**. సరిచేసి మళ్ళీ రన్ |

### 7.5 Experiment log (institutional memory)
ప్రతి experiment కి: hypothesis, design, metrics, ఫలితాలు, నిర్ణయం, learnings.
- **Negative results కూడా record చేయాలి.** "ఇది పనిచేయలేదు" అనేది విలువైన జ్ఞానం. లేకపోతే ఇంకో team అదే మళ్ళీ ప్రయత్నిస్తుంది
- **Offline-online correlation track చేయడం:** Offline eval లో +5% వచ్చిన మార్పులు, online లో ఎంత ఇచ్చాయి? ఇది మీ offline evals ఎంత నమ్మదగినవో చెబుతుంది (eval topic: metric validity)

### 7.6 ఎప్పుడు ఆపాలి?
- Diminishing returns: ప్రతి iteration చిన్న లాభం, ఎక్కువ ఖర్చు
- Target thresholds తీరాయి, ఇంకా ముఖ్యమైన సమస్యలు వేరే చోట ఉన్నాయి
- Architecture limits: prompt tweaks తో ఇంకా మెరుగుపడదు. పెద్ద మార్పు (retrieval redesign, workflow మార్పు) అవసరం

---

## 8. Architect-స్థాయి అంశాలు

### 8.1 Experimentation platform
ప్రతి team సొంత A/B system build చేయకూడదు:
- **Assignment service:** Consistent, sticky, hash-based assignment. Mutually exclusive experiments కి layers
- **Config / prompt registry + feature flags:** Variants ని deploy లేకుండా నియంత్రించడం
- **Metrics pipeline:** Standard metric definitions (అందరికీ ఒకే "resolution rate" అర్థం)
- **Automated analysis:** SRM checks, CIs, guardrail monitoring, standard reports
- **Auto-stop:** Safety/guardrail breach అయితే experiment ఆటోమేటిక్ గా ఆగడం (observability topic: closed loop)

### 8.2 Concurrent experiments
- ఒకే సమయంలో చాలా teams experiments రన్ చేస్తే, అవి ఒకదానితో ఒకటి **interact** అవ్వొచ్చు (ఉదా: ఒకటి prompt మారుస్తుంది, ఇంకోటి retrieval)
- Overlapping experiments ని **layers** గా ఏర్పాటు చేయడం, లేదా mutually exclusive traffic ఇవ్వడం

### 8.3 Governance
- **Risk review:** High-risk domains (health, finance, legal) లో experiments కి ముందు approval
- **Consent, transparency:** కొన్ని domains, regions లో users మీద experiments కి legal/ethical requirements ఉండొచ్చు
- **B2B contracts:** కొంతమంది enterprise customers తమ users మీద experiments ని ఒప్పుకోకపోవచ్చు, లేదా ప్రవర్తనలో consistency కోరవచ్చు. Assignment లో ఈ exclusions ఉండాలి
- **Fairness:** Variant కొన్ని user groups కి మెరుగ్గా, ఇంకొన్నింటికి చెడ్డగా పనిచేస్తుందా? Pre-registered fairness segments చూడాలి

### 8.4 Experiment ని ఒక ADR లాగా document చేయడం
Accuracy-latency topic లోని ADR పద్ధతిలోనే: hypothesis, design, results, trade-offs accepted, decision owner, revisit triggers.

---

## 9. ఉదాహరణ: పూర్తి experiment

| అంశం | విలువ |
|---|---|
| **Problem** | Error analysis: billing ప్రశ్నల్లో 35% failures, పాత policy documents retrieve అవుతున్నాయి |
| **Hypothesis** | Retrieval లో recency filter + reranker కలిపితే resolution rate ≥ 2pp పెరుగుతుంది |
| **Offline** | Billing slice 72% → 84%. ఇతర slices లో regressions లేవు. Safety suite pass |
| **Shadow** | 3 రోజులు. Judge ప్రకారం 18% conversations లో B మెరుగ్గా, 4% లో A మెరుగ్గా |
| **Canary** | 2% traffic, 2 రోజులు. Errors లేవు. p95 latency +250ms |
| **A/B design** | User-level, 50/50, 14 రోజులు, power analysis ప్రకారం ~X users |
| **Primary** | 7-రోజుల re-contact లేకుండా resolution rate |
| **Guardrails** | p95 < 3s, cost/conversation ≤ +10%, escalation rate, safety flags |
| **Result** | Resolution +2.4pp (95% CI +1.1 to +3.7). p95 2.6s. Cost +6%. SRM లేదు |
| **Qualitative** | 100 conversations review: మెరుగుదల నిజంగా billing లోనే, కొత్త failure రకాలు లేవు |
| **Decision** | Ship. Billing failures ని కొత్త eval cases గా కలిపాం. Offline +12pp → online +2.4pp, correlation log update |

---

## 10. Exam Traps 🪤

1. **"Offline evals pass అయ్యాయి, A/B అవసరం లేదు"**: Offline metrics proxies మాత్రమే. Business impact ని A/B నిరూపిస్తుంది
2. **"A/B తో safety test చేద్దాం"**: Safety offline లోనే నిరూపించాలి. Users మీద కాదు
3. **"Request-level randomization"**: Chat లో conversation మధ్యలో variant మారుతుంది
4. **"Significant అయిన వెంటనే ఆపండి"**: Peeking, false positives
5. **"20 metrics లో ఏదో ఒకటి మెరుగైంది, ship!"**: Multiple comparisons, cherry-picking
6. **"Not significant = effect లేదు"**: Underpowered కావొచ్చు
7. **"Canary 2% లో బాగుంది, అదే A/B"**: Canary stability కి, causal effect కి కాదు
8. **"Thumbs up rate ని primary metric గా"**: Selection bias, తక్కువ response rate
9. **"Prompt, model, retrieval అన్నీ ఒకేసారి మార్చండి"**: ఏది పనిచేసిందో తెలియదు
10. **"SRM చిన్నది, పట్టించుకోవద్దు"**: SRM ఒక bug సంకేతం. ఫలితాలు invalid
11. **"మొదటి రోజు B నెమ్మదిగా ఉంది, B చెడ్డది"**: Cold cache, novelty effects
12. **"Negative results record చేయాల్సిన అవసరం లేదు"**: Institutional memory పోతుంది
13. **"Bandit ఎప్పుడూ A/B కంటే మంచిది"**: Delayed metrics, causal learning కి సరిపోదు
14. **"Primary metric మెరుగైంది, ship"**: Guardrails (cost, latency, safety) చూడకుండా కాదు

---

### సారాంశం 🎯

> **"A/B testing అనేది 'ఏది మంచిది?' అని అడగడం కాదు. 'ఈ నిర్దిష్ట మార్పు, నిజమైన users కి, ఈ నిర్దిష్ట outcome ని, ఈ ఖర్చుతో, ఎంత మార్చింది?' అని నిరూపించడం. Iterative improvement అంటే ఈ ప్రశ్నను ఒక loop గా మార్చడం: data చూడటం, చిన్న hypothesis, offline gate, online నిరూపణ, నేర్చుకున్నదాన్ని record చేయడం, మళ్ళీ."**

**మునుపటి topics తో సంబంధం:**
- **Evals:** Offline gate, failure taxonomy, offline-online correlation
- **Observability:** Variant IDs in traces, guardrail monitoring, auto-stop
- **Accuracy-latency:** Guardrails, cost per success, ADR decisions
- **AuthZ:** Variant వారీగా cache isolation (data leak నివారణ), high-risk experiments కి governance
- **Capability bloat:** Tool మార్పులను కూడా ఈ loop తో validate చేయాలి

మొదటి వివరణలోనే practical, architect అంశాలు కలిపాను కాబట్టి ప్రధానమైనవి వచ్చేశాయి. కానీ నిశితంగా చూస్తే ఇంకా ముఖ్యమైన gaps ఉన్నాయి. రెండు భాగాలుగా: **Part A** లో analysis లోతులు (exam లో తరచుగా trap అయ్యేవి), **Part B** లో architect-స్థాయి అంశాలు.

---

# Part A: Analysis లోతులు

## A1. Randomization unit ≠ Analysis unit ⚠️

ఇది చాలా సాధారణమైన, చాలా ప్రమాదకరమైన తప్పు:
- **User-level** గా randomize చేశారు (సరైనదే)
- కానీ **conversation-level** metric ("resolution rate per conversation") ని, ప్రతి conversation ని స్వతంత్రంగా భావించి విశ్లేషించారు
- ఒకే user యొక్క 20 conversations ఒకదానికొకటి సంబంధం ఉన్నవి (correlated). వాటిని స్వతంత్రంగా లెక్కిస్తే **variance తక్కువగా అంచనా** అవుతుంది, అంటే **false positives**
- **పరిష్కారం:** Randomization unit (user) స్థాయిలోనే analyze చేయాలి, లేదా ratio metrics కి సరైన variance పద్ధతులు (delta method, cluster-robust errors, bootstrap by user) వాడాలి

## A2. Dilution, triggered analysis

- మార్పు **billing ప్రశ్నలకు** మాత్రమే వర్తిస్తుంది. కానీ billing ప్రశ్నలు మొత్తం traffic లో 15% మాత్రమే
- అందరు users మీద analyze చేస్తే, మిగతా 85% "మార్పు లేని" data effect ని **పలుచన** చేస్తుంది. నిజమైన effect ఉన్నా కనిపించదు
- **Triggered analysis:** మార్పు **వర్తించే** users/conversations మీదే analyze చేయడం
- **⚠️ జాగ్రత్త:** Trigger condition ని **రెండు arms లోనూ** ఒకేలా log చేయాలి (counterfactual logging). Control లో "ఈ conversation treatment లో ఉంటే మార్పు వర్తించేదా?" అని record చేయాలి. Treatment లో మాత్రమే trigger log చేస్తే, groups పోల్చలేనివి అవుతాయి

## A3. Heavy-tailed metrics

LLM systems లో cost, tokens, latency, turns చాలా **heavy-tailed** గా ఉంటాయి:
- ఒక్క runaway agent loop లక్ష tokens ఖర్చు చేస్తే, ఆ arm యొక్క **average cost** అంతా మారిపోతుంది
- **పరిష్కారాలు:** Winsorization/capping (ముందే నిర్ణయించిన పద్ధతిలో), medians, quantile comparisons (p95 కి bootstrap), outliers ని విడిగా విశ్లేషించడం
- **కానీ:** Outliers ని పూర్తిగా తీసేయకూడదు. ఒక variant ఎక్కువ runaway loops కి కారణమైతే, అది ఒక **ముఖ్యమైన finding**

## A4. Variance reduction

ఎక్కువ traffic లేకుండా చిన్న effects ని గుర్తించడానికి:
- **Pre-experiment covariates (CUPED లాంటి పద్ధతులు):** ప్రతి user యొక్క గత ప్రవర్తనను ఉపయోగించి noise తగ్గించడం
- **Stratified randomization:** ముఖ్యమైన segments (tier, region, language) లో balance హామీ ఇవ్వడం
- **ఎందుకు ముఖ్యం:** B2B లాంటి తక్కువ traffic ఉన్న systems లో, ఇవి లేకుండా experiment కి నెలలు పట్టొచ్చు

## A5. Short-term metrics vs long-term outcomes

- **ఉదాహరణ:** కొత్త variant మరింత **confident** గా జవాబిస్తుంది. Short-term లో CSAT పెరుగుతుంది. కానీ కొన్ని జవాబులు తప్పు. నెలల తర్వాత trust తగ్గి, churn పెరుగుతుంది
- 2-వారాల A/B ఈ దీర్ఘకాలిక నష్టాన్ని చూపించదు
- **Mitigations:**
  - Long-term **holdout groups**
  - Short-term metrics దీర్ఘకాలిక outcomes ని ఎంత బాగా predict చేస్తాయో validate చేయడం (surrogate metrics)
  - Correctness ని sampled human review తో విడిగా కొలవడం (CSAT మీద ఆధారపడకుండా)

## A6. Two-sided / capacity interference

- Treatment variant ఎక్కువ cases ని human agents కి escalate చేస్తుంది
- Human support queue **రెండు arms కీ shared**. Queue నెమ్మదైతే, **control users కూడా** ఎక్కువ సేపు ఎదురుచూస్తారు
- ఫలితంగా, తేడా తక్కువగా కనిపిస్తుంది, నిజమైన rollout ప్రభావం మాత్రం భిన్నంగా ఉంటుంది
- **పరిష్కారాలు:** Shared resource ని arm వారీగా విభజించడం, cluster/switchback designs, rollout తర్వాత capacity metrics గమనించడం

## A7. Confounding: Experiment సమయంలో బయటి మార్పులు

- Arms వేర్వేరు models/providers వాడితే, ఒక **provider incident** ఒక arm ని మాత్రమే ప్రభావితం చేస్తుంది
- Model alias వాడితే, experiment మధ్యలో model version మారొచ్చు
- Retrieval index rebuild, policy document update experiment మధ్యలో జరగొచ్చు
- **పరిష్కారం:** Pinned model versions, arm వారీగా provider health monitoring, experiment సమయంలో change freeze లేదా change events ని annotate చేయడం (observability: change correlation)

---

# Part B: Architect-స్థాయి అంశాలు

## B1. Metric ఎంపికలోని నైతిక ప్రమాదం: Sycophancy ⚠️

LLM-specific గా చాలా ముఖ్యమైనది:
- **👍 rate, engagement, session length** లాంటి metrics కోసం optimize చేస్తే, system **users వినాలనుకునేది** చెప్పడం నేర్చుకుంటుంది (sycophancy), సరైనది కాదు
- Agents engagement కోసం optimize అయితే: conversations ని అనవసరంగా పొడిగించడం, dependency పెంచడం
- **Architect బాధ్యత:** Primary metrics **user యొక్క నిజమైన లక్ష్యాన్ని** ప్రతిబింబించాలి (task నిజంగా పూర్తయిందా, సరైన సమాచారం వచ్చిందా). Correctness, honesty ని guardrails గా పెట్టాలి

## B2. Real-world actions ఉన్న agents తో experiments

Chat response ని test చేయడం ఒకటి. **నిజమైన actions** తీసుకునే agents ని test చేయడం ఇంకొకటి:
- Treatment agent ఎక్కువ refunds ఇస్తే, అది **నిజమైన డబ్బు**. ఎక్కువ emails పంపితే, అవి నిజమైన customers కి వెళ్తాయి
- ఈ effects **తిరిగి తీసుకోలేనివి** (irreversible)
- **Mitigations:**
  - Arm వారీగా **budget caps** (ఉదా: treatment లో రోజుకి గరిష్ట refund మొత్తం)
  - Action-level guardrails తో auto-stop
  - **చిన్న traffic, నెమ్మదైన ramp**
  - High-impact actions కి treatment లో కూడా human approval
  - **Blast radius** ని ముందే అంచనా వేసి document చేయడం

## B3. Iteration hazards: Prompt patching, whack-a-mole

Iterative improvement కి ఒక చీకటి వైపు ఉంది:
- ప్రతి failure కి prompt లో ఒక కొత్త వాక్యం: "Billing అయితే ఇది చేయి", "ఈ case లో అది చేయకు"...
- 6 నెలల తర్వాత: 4000-token prompt, **పరస్పర విరుద్ధమైన instructions**, ప్రతి కొత్త patch ఇంకో చోట regression
- ఇది **instruction bloat** (capability bloat topic)
- **పరిష్కారాలు:**
  - ప్రతి patch కి regression eval తప్పనిసరి
  - **Periodic consolidation:** Prompt ని క్రమం తప్పకుండా refactor చేయడం, అనవసరమైనవి తీసేయడం
  - **Root cause fix:** Prompt patch బదులు, retrieval, tool design, workflow మార్పు అవసరమా?
  - Patches సంఖ్య పెరుగుతుంటే, అది **architecture సమస్య** సంకేతం

## B4. Decision framework: Asymmetric risk, ముందే నిర్ణయించిన policy

- **"Ship on neutral" policy:** Primary metric మారలేదు, కానీ కొత్త version చౌక/సరళం. Ship చేయాలా? ఈ policy ని **ముందే** నిర్ణయించాలి, results చూశాక కాదు
- **Asymmetric risk:** కొన్ని metrics లో చిన్న నష్టం కూడా ఆమోదయోగ్యం కాదు (safety, compliance). మరికొన్నింటిలో చిన్న నష్టం పర్వాలేదు (latency +50ms). **Non-inferiority margins** ముందే నిర్ణయించాలి: "Cost 5% కంటే ఎక్కువ పెరగకూడదు"
- **Bayesian / expected-loss framing:** "B మంచిదని 92% సంభావ్యత, B తప్పైతే expected నష్టం చిన్నది" అనే విధంగా business కి అర్థమయ్యే భాషలో నిర్ణయం

## B5. Rollout ని కూడా ఒక experiment గా చూడటం

A/B "విజయం" తర్వాత కూడా:
- **Ramp plan:** 50% → 100% ఒకేసారి కాదు. Capacity, rate limits, cache behavior ని scale లో గమనించాలి
- **Post-launch monitoring:** Effect కాలక్రమేణా తగ్గుతుందా (novelty)? కొత్త segments లో వేరేగా ప్రవర్తిస్తుందా?
- **Rollback readiness:** 100% అయిన తర్వాత కూడా పాత version కి తిరిగి వెళ్ళే మార్గం కొంతకాలం ఉండాలి

## B6. Experiment hygiene, tech debt

- **Stale flags, variants:** ముగిసిన experiments యొక్క feature flags, prompt variants code లో మిగిలిపోతాయి. Complexity, bugs పెరుగుతాయి. Experiment ముగిశాక **cleanup** ఒక తప్పనిసరి దశ
- **Reproducibility:** ఒక experiment ని 6 నెలల తర్వాత అర్థం చేసుకోవడానికి: ఏ prompt version, ఏ model, ఏ dataset, ఏ analysis code? అన్నీ versioned, linked

## B7. Organizational experimentation velocity

- Organization స్థాయి metrics: నెలకు ఎన్ని experiments? Hypothesis నుండి నిర్ణయానికి ఎంత సమయం? ఎంత శాతం experiments విజయవంతమవుతాయి?
- **ఎక్కువ శాతం experiments విఫలమవ్వడం సాధారణమే.** "ప్రతి experiment విజయవంతం" అంటే, teams సురక్షితమైన, చిన్న ideas మాత్రమే test చేస్తున్నాయని, లేదా analysis biased గా ఉందని సంకేతం కావొచ్చు
- Platform పెట్టుబడి velocity ని పెంచుతుంది. అదే దాని ROI justification

## B8. Results ని సరిగ్గా communicate చేయడం

- **Overclaiming నివారించడం:** "Resolution 2.4% పెరిగింది" కాదు. "2.4pp (95% CI: 1.1 నుండి 3.7), billing-heavy traffic లో, 14 రోజుల్లో"
- **Business భాషలోకి:** "నెలకు సుమారు X తక్కువ escalations" (illustrative)
- **పరిమితులు స్పష్టంగా:** ఏ segments test కాలేదు, ఏ దీర్ఘకాలిక effects తెలియవు
- **Readout ఒక decision document:** Accuracy-latency topic లోని ADR పద్ధతిలో

## B9. Offline policy evaluation పరిమితులు

- "Logged data తో కొత్త prompt ని online test లేకుండానే అంచనా వేద్దాం" అనే ఆలోచన
- Recommendation systems లో ఇది కొంతవరకు పనిచేస్తుంది. కానీ LLM generation లో, కొత్త variant **వేరే జవాబు** ఇస్తుంది, దానికి user ఎలా స్పందించేవాడో logged data లో లేదు
- **కాబట్టి:** Shadow + judges తో output quality అంచనా వేయొచ్చు. కానీ **user behavior, business outcomes** కి నిజమైన online experiment కావాలి

---

### సారాంశం 🎯

| Part | దృష్టి |
|---|---|
| మొదటి వివరణ | Offline vs online, lifecycle, design, LLM సవాళ్లు, analysis, ప్రత్యామ్నాయాలు, iteration loop, platform, governance |
| **Part A (Analysis)** | **Unit mismatch, triggered analysis, heavy tails, variance reduction, short vs long term, capacity interference, confounding** |
| **Part B (Architect)** | **Sycophancy risk, real-action agents, prompt patching hazard, asymmetric decision policy, rollout as experiment, hygiene, org velocity, communication, offline policy eval పరిమితులు** |

> **Architect మాట:** *"సరైన statistics తో తప్పు metric ని optimize చేయడం, తప్పు statistics తో సరైన metric ని optimize చేయడం: రెండూ విఫలమే. Architect రెండింటినీ కాపాడుతాడు. Metrics user యొక్క నిజమైన లక్ష్యాన్ని ప్రతిబింబించేలా, analysis randomization ని గౌరవించేలా, iterations architecture ని పాడుచేయకుండా, నిజమైన actions యొక్క blast radius పరిమితంగా ఉండేలా చూస్తాడు."*

# A/B Testing, Iterative Improvements: Advanced Practice Questions 🎯

**సూచన:** ముందు అన్ని ప్రశ్నలకు మీరే జవాబులు రాసుకోండి. జవాబులు, trap వివరణలు చివరలో ఉన్నాయి. ఈ ప్రశ్నలు రెండు వివరణల్లోని అంశాలనూ cover చేస్తాయి. సంఖ్యలు అభ్యాసం కోసం మాత్రమే.

---

### Q1. Chat support randomization

ఒక chat support agent కోసం కొత్త prompt ని test చేస్తున్నారు. ప్రతి **request** ని (ప్రతి user message ని) 50/50 గా A లేదా B కి random గా పంపుతున్నారు.
**Evaluation?**

- A) మంచి design. ఎక్కువ randomization units అంటే ఎక్కువ statistical power
- B) తప్పు. Conversation మధ్యలో variant మారుతుంది: అస్థిరమైన అనుభవం, కలుషితమైన ఫలితాలు. User-level (లేదా కనీసం conversation-level) sticky assignment కావాలి
- C) రోజు మార్చి రోజు A, B మార్చితే మంచిది
- D) Design సరైనదే, sample size మాత్రమే పెంచాలి

---

### Q2. మూడో రోజు significant

14-రోజుల experiment plan చేశారు. మూడో రోజే primary metric లో p < 0.05 వచ్చింది. PM వెంటనే ship చేయాలంటున్నారు.
**సరైన స్పందన?**

- A) Ship. Statistically significant కదా
- B) ఇప్పుడు ship చేయాలి. తర్వాత significance పోతే అప్పుడు చూద్దాం
- C) రోజూ చూస్తూ, p < 0.01 వచ్చినప్పుడు ship చేయాలి
- D) Peeking వల్ల false positive risk ఎక్కువ. ముందే నిర్ణయించిన duration వరకు ఆగాలి (weekly cycles కూడా పూర్తవుతాయి). ముందుగా ఆపాల్సిన అవసరం ఉంటే, sequential testing ని **ముందే** design లో పెట్టాలి

---

### Q3. 53/47

50/50 split plan చేశారు. Data లో **53% control, 47% treatment** వచ్చింది (పెద్ద sample). Treatment metrics మెరుగ్గా కనిపిస్తున్నాయి.
**మొదటి అడుగు?**

- A) Sample Ratio Mismatch: సాధారణంగా ఒక bug సంకేతం (ఉదా: treatment లో crashes వల్ల users drop అవ్వడం, logging miss). కారణం కనుక్కునే వరకు ఫలితాలను నమ్మకూడదు
- B) 3% తేడా చిన్నది, పట్టించుకోవాల్సిన అవసరం లేదు
- C) Data ని 50/50 కి reweight చేసి analyze చేయాలి
- D) Treatment మెరుగ్గా ఉంది కాబట్టి ship చేయాలి

---

### Q4. p = 0.01

**User-level** గా randomize చేశారు. Analysis లో ప్రతి **conversation** ని స్వతంత్ర observation గా తీసుకుని "resolution rate" పోల్చారు (కొంతమంది users కి 30+ conversations ఉన్నాయి). ఫలితం: **p = 0.01**.
**Evaluation?**

- A) p = 0.01 బలమైన evidence. Ship చేయాలి
- B) ఇంకా ఎక్కువ conversations సేకరించాలి
- C) Randomization unit (user), analysis unit (conversation) వేరు. ఒకే user conversations correlated, కాబట్టి variance తక్కువగా అంచనా అయింది. User-level analysis, లేదా cluster-robust / delta-method / user-level bootstrap వాడాలి
- D) Request-level randomization కి మారితే ఈ సమస్య పోతుంది

---

### Q5. Billing మార్పు, overall neutral

మార్పు **billing ప్రశ్నలకు** మాత్రమే వర్తిస్తుంది (మొత్తం traffic లో ~15%). అన్ని users మీద analysis లో primary metric **not significant**.
**ఉత్తమ తదుపరి అడుగు?**

- A) Not significant, కాబట్టి kill చేయాలి
- B) Triggered analysis: మార్పు వర్తించే conversations మీదే analyze చేయాలి. Trigger condition ని **రెండు arms లోనూ** ఒకేలా log చేయాలి (control లో counterfactual trigger)
- C) Billing path ని నిజంగా hit చేసిన treatment users ని, **అన్ని** control users తో పోల్చాలి
- D) Traffic ని 100% కి పెంచాలి

---

### Q6. 👍 పెరిగింది

Primary metric = 👍 rate. Treatment లో 👍 rate **+8%**. కానీ sampled expert review ప్రకారం treatment లో **factual correctness తగ్గింది**. Responses ఎక్కువగా user అభిప్రాయంతో ఏకీభవిస్తున్నాయి.
**సరైన విశ్లేషణ?**

- A) Ship. Primary metric మెరుగైంది
- B) Sample పెంచి మళ్ళీ రన్ చేయాలి
- C) 👍 rate బదులు session length ని primary గా వాడాలి
- D) Sycophancy: system users వినాలనుకునేది చెప్పడం నేర్చుకుంటోంది. 👍 rate selection-biased proxy కూడా. Primary metric user యొక్క నిజమైన లక్ష్యాన్ని (task నిజంగా పరిష్కారమైందా) ప్రతిబింబించాలి. Correctness ని guardrail గా పెట్టాలి

---

### Q7. మొదటి రెండు రోజులు

కొత్త prompt variant కి మొదటి 2 రోజులు **cost +40%, TTFT ఎక్కువ**. మూడో రోజు నుండి రెండు arms దాదాపు సమానం.
**అత్యంత సంభావ్య కారణం, సరైన handling?**

- A) కొత్త prompt prefix కి cache మొదట్లో ఖాళీగా ఉంది (cold cache). ముందే plan చేసిన warm-up period ని analysis నుండి మినహాయించాలి, లేదా రెండు విధాలుగా (warm-up తో, లేకుండా) పారదర్శకంగా report చేయాలి
- B) B ఖరీదైనది. Kill చేయాలి
- C) మొదటి 2 రోజుల data ని ఎవరికీ చెప్పకుండా తీసేసి, మిగతాది report చేయాలి
- D) Model మార్చాలి

---

### Q8. Average cost +35%

Treatment లో **average cost per conversation +35%**. Investigate చేస్తే: మొత్తం తేడా 3 conversations వల్లే. ఆ మూడింటిలో agent runaway loop లో పడి ఒక్కొక్కటి ~500k tokens ఖర్చు చేసింది. Control లో ఇలాంటివి లేవు.
**సరైన handling?**

- A) 3 outliers ని తీసేసి, cost సమానం అని report చేయాలి
- B) Treatment ఖరీదైనది. వెంటనే kill చేయాలి
- C) Heavy-tailed metric కి ముందే నిర్ణయించిన పద్ధతి (capping/medians/quantiles) వాడాలి. **అదే సమయంలో** runaway loops ఒక ముఖ్యమైన finding: treatment వాటికి కారణమవుతోందా అని investigate చేయాలి, turn/token-budget guardrail కలపాలి
- D) Mean మాత్రమే ఉపయోగించాలి. అదే సరైన metric

---

### Q9. Canary లో +5%

2% canary, 2 రోజులు. Errors లేవు. Resolution rate **+5%** కనిపిస్తోంది. "A/B అవసరం లేదు, ship చేద్దాం" అని team అంటోంది.
**Evaluation?**

- A) Ship. Canary positive
- B) Canary stability కోసం, causal effect కోసం కాదు. 2%, 2 రోజుల sample చాలా చిన్నది, noisy, weekly cycle లేదు. సరైన power ఉన్న A/B కావాలి
- C) Canary ని 5% కి పెంచి, ఇంకో రోజు చూసి ship చేయాలి
- D) Shadow test చేస్తే సరిపోతుంది

---

### Q10. మూడు మార్పులు ఒకేసారి

ఒకే treatment లో prompt, model, retrieval మూడూ మార్చారు. Result: **+3pp**, guardrails అన్నీ OK.
**ఏ conclusion సరైనది?**

- A) "ఈ **bundle** మొత్తంగా +3pp ఇచ్చింది." ఏ component ఎంత ఇచ్చిందో చెప్పలేం. Attribution అవసరమైతే factorial design లేదా ablation experiments కావాలి
- B) Model మార్పే కారణం. అదే అతి పెద్ద మార్పు
- C) Retrieval మార్పే కారణం
- D) మూడూ విడివిడిగా ప్రయోజనకరమే. ఇతర products లో ఒక్కొక్కటిగా ship చేయొచ్చు

---

### Q11. Shared human queue

Treatment ఎక్కువ cases ని human agents కి escalate చేస్తుంది. Human queue **రెండు arms కీ shared**. Experiment సమయంలో control users wait time కూడా పెరిగింది. Arms మధ్య తేడా చిన్నగా కనిపిస్తోంది.
**సరైన విశ్లేషణ?**

- A) Treatment కి effect లేదు
- B) Control మెరుగైనది
- C) Sample పెంచితే స్పష్టమవుతుంది
- D) Capacity interference: shared resource ద్వారా treatment, control ని ప్రభావితం చేస్తోంది. Experiment effect నిజమైన rollout effect ని ప్రతిబింబించదు. Arm వారీగా queue విభజన, switchback/cluster designs, capacity metrics గమనించడం కావాలి

---

### Q12. Refund agent experiment

ఒక refund agent కోసం కొత్త policy-reasoning prompt. Treatment మరింత **ఉదారంగా** refunds approve చేయొచ్చు.
**ఉత్తమ experiment design?**

- A) సాధారణ 50/50 A/B, 2 వారాలు
- B) Refund agents మీద experiments ఎప్పుడూ చేయకూడదు
- C) Arm వారీగా refund budget caps, చిన్న traffic తో నెమ్మదైన ramp, action-level guardrails తో auto-stop, ఎక్కువ విలువ ఉన్న refunds కి human approval, blast radius ముందే document చేయడం
- D) Offline eval మాత్రమే చేయాలి

---

### Q13. 30 iterations తర్వాత

30 iterations తర్వాత: prompt **5000 tokens**, కొన్ని instructions పరస్పర విరుద్ధం. ప్రతి కొత్త fix ఇంకో చోట regression తెస్తోంది.
**Architect స్పందన?**

- A) Patching కొనసాగించాలి. ప్రతి fix ఒక మెరుగుదల
- B) Prompt patching hazard / instruction bloat: prompt ని consolidate, refactor చేయాలి, ప్రతి మార్పుకి regression evals, పదే పదే వచ్చే failures కి root cause (retrieval, tool design, workflow) సరిచేయాలి
- C) పెద్ద model కి మారితే contradictions ని handle చేస్తుంది
- D) Prompt ని శాశ్వతంగా freeze చేయాలి

---

### Q14. Bandit ప్రతిపాదన

Primary metric: **7-రోజుల re-contact లేకుండా resolution**. 4 prompt variants ఉన్నాయి. "Bandit వాడదాం, మంచి variant కి త్వరగా traffic వెళ్తుంది" అని team అంటోంది.
**Evaluation?**

- A) Bandit కి reward త్వరగా రావాలి. 7-రోజుల delayed metric కి సరిపోదు, clean causal inference కూడా కష్టం. Pre-registered duration తో fixed-allocation A/B/n (multiple comparisons correction తో) మంచిది
- B) Bandits ఎప్పుడూ A/B కంటే efficient. వాడాలి
- C) 👍 rate ని reward గా పెట్టి bandit వాడాలి
- D) Bandit, A/B రెండూ ఒకే users మీద ఒకేసారి రన్ చేయాలి

---

### Q15. Neutral, కానీ చౌక

కొత్త version **30% చౌక**. Primary metric లో తేడా **not significant**. Pre-registered policy: *"Cost తక్కువైతే, primary metric non-inferiority margin (−1pp) లోపల ఉంటే ship."*
**సరైన నిర్ణయ ప్రక్రియ?**

- A) Not significant అంటే తేడా లేదు. Ship చేయాలి
- B) Not significant అంటే మెరుగుదల లేదు. Kill చేయాలి
- C) Significant అయ్యే వరకు experiment కొనసాగించాలి
- D) Confidence interval యొక్క lower bound −1pp margin కంటే పైన ఉందో చూడాలి (non-inferiority). ఉంటే, pre-registered policy ప్రకారం ship. లేకపోతే, "దిగజారలేదు" అని చెప్పలేం

---

### Q16. (Negative) ఏది మంచి practice **కాదు**?

- A) Primary metric, guardrails ని experiment ముందే pre-register చేయడం
- B) Negative results ని experiment log లో record చేయడం
- C) Overall effect neutral, కానీ ముందు plan చేయని ఒక segment లో significant మెరుగుదల కనిపించింది. ఆ segment కి నేరుగా ship చేయడం
- D) Experiment ముగిశాక stale feature flags, prompt variants ని cleanup చేయడం

---
---

# ✅ జవాబులు, Trap వివరణలు

| Q | జవాబు | Trap | Trap ఎందుకు ఆకర్షిస్తుంది |
|---|---|---|---|
| 1 | **B** | A | "ఎక్కువ units = ఎక్కువ power" సాధారణంగా నిజమే. కానీ chat లో conversation consistency, contamination ముఖ్యం |
| 2 | **D** | C | C కఠినంగా, జాగ్రత్తగా కనిపిస్తుంది. కానీ రోజూ చూడటమే సమస్య. Threshold మార్చినా peeking **peeking** యే |
| 3 | **A** | C | Reweighting సమస్యని "సరిచేస్తున్నట్టు" కనిపిస్తుంది. కానీ SRM కి కారణమైన bug ఫలితాలను పక్షపాతం చేసి ఉండొచ్చు. Reweight దాన్ని సరిచేయదు |
| 4 | **C** | A | p = 0.01 చాలా నమ్మకంగా కనిపిస్తుంది. కానీ తప్పు variance తో లెక్కించిన p-value అర్థరహితం |
| 5 | **B** | C | C "triggered analysis" లాగే కనిపిస్తుంది. కానీ treatment లో మాత్రమే filter చేస్తే, groups పోల్చలేనివి అవుతాయి (selection bias) |
| 6 | **D** | C | Session length కూడా engagement metric. ఇంకా తీవ్రమైన misalignment కావొచ్చు (conversations ని అనవసరంగా పొడిగించడం) |
| 7 | **A** | C | C సరైన దిశలోనే ఉంది, కానీ **పారదర్శకత లేదు**. Post-hoc గా data తీసేయడం, అది కూడా చెప్పకుండా, analysis integrity ని దెబ్బతీస్తుంది |
| 8 | **C** | A, B | A ముఖ్యమైన finding ని దాచేస్తుంది. B: మొత్తం variant ని ఒక fix చేయగల సమస్య కోసం kill చేయడం. సరైనది: **రెండు పనులూ** |
| 9 | **B** | C | 5%, 3 రోజులు కూడా ఇంకా underpowered. Canary, A/B ల ఉద్దేశ్యాలే వేరు |
| 10 | **A** | B, D | "అతి పెద్ద మార్పే కారణం" సహజ ఊహ. D ఇంకా ప్రమాదకరం: components కలిసి పనిచేసి ఉండొచ్చు (interaction effects) |
| 11 | **D** | A, C | చిన్న తేడా "effect లేదు" అనిపిస్తుంది. కానీ interference రెండు arms నీ కలిపేసింది. Sample పెంచినా interference పోదు |
| 12 | **C** | A, B | A: irreversible ఆర్థిక actions కి సాధారణ design సరిపోదు. B, D over-correction: నిజమైన outcomes కొలవాలంటే online test కావాలి, **పరిమితులతో** |
| 13 | **B** | C | పెద్ద model contradictions ని కొంత handle చేయొచ్చు, కానీ సమస్య architecture లో ఉంది. ఖర్చు పెరుగుతుంది, సమస్య అలాగే ఉంటుంది |
| 14 | **A** | C | C reward ని "త్వరగా" చేస్తుంది, కానీ తప్పు metric తో (sycophancy, selection bias). సమస్యని ఇంకా పెద్దది చేస్తుంది |
| 15 | **D** | A | **"Not significant = సమానం" అనేది అతి సాధారణ statistical trap.** "తేడా గుర్తించలేకపోయాం" ≠ "తేడా లేదు". Non-inferiority ని CI తో నిరూపించాలి |
| 16 | **C** | — | Post-hoc segment fishing. ఆ segment finding ఒక **hypothesis** మాత్రమే. కొత్త experiment తో నిర్ధారించాలి |

---

### ఈ topic లో తరచుగా వచ్చే Trap patterns 🪤

1. **"Significant = నిజం"**: Peeking, unit mismatch, SRM, multiple comparisons ఉంటే significant ఫలితం కూడా తప్పు కావొచ్చు.
2. **"Not significant = effect లేదు"**: Underpowered, diluted, interference వల్ల కూడా కావొచ్చు. Non-inferiority ని విడిగా నిరూపించాలి.
3. **"సరిచేస్తున్నట్టు కనిపించే" options**: Reweighting (Q3), one-sided triggering (Q5), చెప్పకుండా data తీసేయడం (Q7). ఇవి సమస్యని దాచేస్తాయి.
4. **Proxy metrics ని నమ్మడం**: 👍 rate, session length, engagement. Sycophancy, selection bias కి దారితీస్తాయి.
5. **Canary / shadow / offline ని A/B గా భావించడం**: ప్రతి దశకూ వేరే ఉద్దేశ్యం.
6. **Attribution ఊహలు**: Bundle results ని ఒక్క component కి ఆపాదించడం.
7. **Outliers ని తీసేయడం లేదా అతిగా స్పందించడం**: Heavy tails ని సరైన పద్ధతితో handle చేస్తూనే, వాటిని **findings** గా investigate చేయాలి.
8. **Over-correction**: Experiments నిషేధించడం, prompt ని freeze చేయడం, variant ని kill చేయడం. సాధారణంగా సరైనది **పరిమితులతో కొనసాగించడం**.
9. **Pre-registration ని దాటవేయడం**: Results చూశాక metrics, segments, thresholds, policies మార్చడం.

**ఒక్క ప్రశ్నతో trap పట్టుకోవడం:** *"ఈ conclusion కి ఉపయోగించిన data, randomization ని గౌరవిస్తుందా? ఈ metric user యొక్క నిజమైన లక్ష్యాన్ని కొలుస్తుందా? ఈ నిర్ణయ నియమం ఫలితాలు చూడకముందే నిర్ణయించబడిందా?"*

కావాలంటే, ఆరు topics ప్రశ్నలనూ (మొత్తం 91) కలిపి click చేసి జవాబు చూసే interactive quiz page గా చేసి ఇవ్వగలను.
