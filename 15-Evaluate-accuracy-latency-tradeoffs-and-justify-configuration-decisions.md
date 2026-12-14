# "Evaluate accuracy-latency tradeoffs and justify configuration decisions"
### (Accuracy, latency మధ్య trade-offs ని అంచనా వేసి, configuration నిర్ణయాలను సమర్థించడం)

(ముందులాగే: ఇది సాధారణ architecture పద్ధతుల మీద ఆధారపడిన వివరణ. Official CCARP guide తో నేను పోల్చి చూడలేదు. ఉదాహరణల్లోని సంఖ్యలు అర్థం చేసుకోవడానికి మాత్రమే, నిజమైన benchmarks కావు.)

---

## 1. ప్రాథమికాలు: మూడు axes

ఇది నిజానికి రెండు కాదు, **మూడు** విషయాల మధ్య సమతుల్యం:

```
        Accuracy (నాణ్యత)
           /\
          /  \
         /    \
Latency ────── Cost
(వేగం)        (ఖర్చు)
```

- సాధారణంగా ఒకటి మెరుగుపరిస్తే ఇంకోటి దెబ్బతింటుంది.
- Architect పని "అత్యుత్తమం" ఎంచుకోవడం కాదు. **ఈ use case కి సరిపోయే సమతుల్యం** ఎంచుకుని, దాన్ని **data తో సమర్థించడం**.

---

## 2. Latency ని సరిగ్గా కొలవడం

"Latency" అనేది ఒక్క సంఖ్య కాదు:

| Metric | అర్థం | ఎప్పుడు ముఖ్యం |
|---|---|---|
| **TTFT** (Time To First Token) | మొదటి token రావడానికి పట్టే సమయం | Chat UI: user కి "ఏదో జరుగుతోంది" అనిపించడానికి |
| **Output throughput** (tokens/sec) | Tokens ఎంత వేగంగా వస్తాయి | పొడవైన outputs |
| **End-to-end latency** | Request నుండి పూర్తి సమాధానం వరకు | API integrations, pipelines |
| **Task completion time** (agentic) | మొత్తం agent loop: turns × (model + tool time) | Agents. **ఇదే అసలు కొలవాల్సినది** |
| **p50 / p95 / p99** | Median vs tail latency | SLAs ఎప్పుడూ tail (p95/p99) మీద ఉంటాయి. Average తప్పుదారి పట్టిస్తుంది |

**Perceived vs actual latency:** Streaming వాడితే మొత్తం సమయం మారదు, కానీ user కి వేగంగా **అనిపిస్తుంది**. Interactive use cases లో ఇది చాలా ముఖ్యం.

---

## 3. Accuracy ని సరిగ్గా కొలవడం

- **Task-specific evals:** Generic benchmarks కాదు. **మీ** data, **మీ** tasks తో తయారైన eval set.
- **Metrics:** Task success rate, tool selection accuracy, factual correctness, format compliance, human preference.
- **"Good enough" threshold:** 100% అవసరం లేని చోట 100% కోసం ఖర్చు పెట్టకూడదు. Requirement నుండి threshold రావాలి (ఉదా: "classification accuracy ≥ 95%").
- **Error cost asymmetry:** తప్పు జవాబు ఖర్చు ఎంత? Medical/legal/financial లో తప్పు ఖరీదైనది, అక్కడ latency త్యాగం చేయొచ్చు. ఒక autocomplete suggestion తప్పైతే పెద్ద నష్టం లేదు, అక్కడ వేగం ముఖ్యం.

---

## 4. Configuration levers: ఏ knob ఏం మారుస్తుంది?

| Lever | Accuracy | Latency | Cost | గమనికలు |
|---|---|---|---|---|
| **Model tier** (Opus → Sonnet → Haiku) | ↓ | ↑ వేగం | ↓ | పెద్ద model: క్లిష్టమైన reasoning. చిన్న model: సరళమైన, ఎక్కువ volume ఉన్న పనులు |
| **Extended thinking / effort level** | ↑ (క్లిష్టమైన పనుల్లో) | ↓ నెమ్మది | ↑ | సరళమైన పనుల్లో పెద్దగా లాభం ఉండదు, సమయం మాత్రమే పోతుంది |
| **`max_tokens` / output length** | — / ↓ (మరీ తక్కువైతే truncation) | ↑ వేగం | ↓ | Output tokens latency ని ఎక్కువగా ప్రభావితం చేస్తాయి |
| **Prompt caching** | — | ↑ (TTFT తగ్గుతుంది) | ↓ | స్థిరమైన పొడవైన prefix (system prompt, tools, documents) ఉంటే దాదాపు ఎప్పుడూ లాభమే |
| **Streaming** | — | ↑ perceived | — | Actual latency మారదు |
| **Batch API** | — | ↓↓ (asynchronous) | ↓↓ | Real-time అవసరం లేని పనులకు (nightly reports, bulk classification) |
| **Context size** (ఎక్కువ documents, history) | ↑ / ↓ | ↓ | ↑ | ఎక్కువ context ఎప్పుడూ మంచిది కాదు. అసంబద్ధ context accuracy ని **తగ్గించొచ్చు** |
| **RAG top-k** | ↑ (ఒక స్థాయి వరకు) | ↓ | ↑ | Retrieval + ఎక్కువ tokens. Reranking accuracy పెంచుతుంది కానీ ఒక hop కలుస్తుంది |
| **Tool count** | ↓ (మరీ ఎక్కువైతే) | ↓ | ↑ | మొదటి topic: capability bloat |
| **Self-verification / retries** | ↑ | ↓↓ | ↑↑ | Critic loop ప్రతిసారి ఒక model call కలుపుతుంది |
| **Parallel tool calls / parallel sub-agents** | — | ↑ wall-clock వేగం | ↑ tokens | Independent పనులకు మాత్రమే |
| **Multi-agent vs single agent** | ↑ (విస్తృత పనుల్లో) | ↓ (handoffs) | ↑↑ | ఒక్క agent సరిపోతే అదే మంచిది |
| **Structured outputs** | ↑ (format errors తగ్గుతాయి) | ≈ | ≈ | Parsing failures, retries తగ్గుతాయి |

---

## 5. ఆశ్చర్యపరిచే నిజాలు (Exam లో ఇష్టమైనవి) ⚠️

1. **చిన్న model ఎప్పుడూ వేగం కాదు (end-to-end).** Agentic tasks లో చిన్న model ఎక్కువ turns తీసుకోవచ్చు, తప్పు tools call చేయొచ్చు, retries అవసరమవ్వొచ్చు. ఒక్కో call వేగమే, కానీ **మొత్తం task నెమ్మది**, ఖర్చు కూడా ఎక్కువ కావచ్చు.
2. **ఎక్కువ thinking కొన్నిసార్లు మొత్తం సమయాన్ని తగ్గిస్తుంది.** మొదటిసారే సరిగ్గా చేస్తే retries, correction loops తప్పుతాయి.
3. **Accuracy, latency ఎప్పుడూ వ్యతిరేకం కాదు.** Prompt caching, అనవసర context తీసేయడం, tools తగ్గించడం: ఇవి **రెండింటినీ** మెరుగుపరుస్తాయి. ముందు ఇలాంటి "free wins" తీసుకోండి.
4. **Parallelism tokens ని తగ్గించదు.** Wall-clock time తగ్గుతుంది, cost పెరుగుతుంది.
5. **పొడవైన prompt + caching** తరచుగా **చిన్న prompt + caching లేకపోవడం** కంటే వేగంగా, చౌకగా ఉంటుంది.

---

## 6. Architectural patterns

### 6.1 Routing (task ని బట్టి model)
```
Request → Classifier (చిన్న, వేగమైన model)
            ├── సరళమైనది   → Haiku-tier
            ├── మధ్యస్థం    → Sonnet-tier
            └── క్లిష్టమైనది → Opus-tier + thinking
```
ఒకే config అన్ని requests కీ వాడటం సాధారణంగా తప్పు. Router కూడా ఒక hop, దాని latency, error rate కూడా లెక్కించాలి.

### 6.2 Cascading / escalation
ముందు చిన్న model ప్రయత్నిస్తుంది. Confidence తక్కువగా ఉంటే, లేదా validation fail అయితే, పెద్ద model కి escalate చేస్తుంది.
- **లాభం:** ఎక్కువ requests చౌకగా, వేగంగా పూర్తవుతాయి
- **Risk:** Escalate అయ్యే requests కి latency **రెట్టింపు**. p95/p99 చెడిపోతుంది. Confidence signal నమ్మదగినదిగా ఉండాలి

### 6.3 Latency budget decomposition
SLA: "p95 < 3 seconds". దాన్ని భాగాలుగా విడగొట్టాలి:

| భాగం | Budget |
|---|---|
| Auth + routing | 100ms |
| Retrieval (RAG) | 400ms |
| Model TTFT | 800ms |
| Generation | 1500ms |
| Post-processing | 200ms |

ఏ భాగం budget దాటుతోందో తెలిస్తేనే సరైన lever ఎంచుకోగలం.

### 6.4 Sync vs async
- User ఎదురుచూస్తున్నాడా? → Sync, streaming, వేగం ముఖ్యం
- User ఎదురుచూడటం లేదా? → Async, batch, ఎక్కువ accuracy కోసం సమయం తీసుకోవచ్చు
- **Hybrid:** వెంటనే ఒక వేగమైన జవాబు ఇచ్చి, background లో లోతైన విశ్లేషణ పూర్తయ్యాక update చేయడం

---

## 7. Evaluate చేసే పద్ధతి

### Step 1: Requirements నిర్వచించడం
- Use case రకం: interactive / batch / autonomous
- Latency SLO (p95), accuracy threshold, cost budget
- Error cost: తప్పు జవాబు ఎంత నష్టం?

### Step 2: Representative eval set
నిజమైన traffic distribution ని ప్రతిబింబించాలి. సులభమైనవి, కష్టమైనవి, edge cases అన్నీ ఉండాలి.

### Step 3: Candidate configurations
ఉదా: (Haiku, no thinking), (Sonnet, no thinking), (Sonnet, thinking), (Opus, thinking), (Router + mix)

### Step 4: కొలవడం
ప్రతి config కీ accuracy, p50/p95 latency, cost per task. **ఒక్కసారి కాదు, చాలాసార్లు** (variance ఉంటుంది).

### Step 5: Pareto frontier
```
Accuracy
  ↑
  │            ● Opus+thinking
  │       ● Sonnet+thinking
  │    ● Sonnet          ✗ (వేరే config కంటే నెమ్మది, తక్కువ accuracy → dominated)
  │ ● Haiku
  └──────────────────────→ Latency
```
Dominated configs (వేరే config కంటే అన్నింటిలోనూ వెనుకబడినవి) ని తీసేయాలి. మిగిలిన వాటిలో requirements ని తీర్చే **చౌకైన / వేగమైన** config ఎంచుకోవాలి.

### Step 6: Production లో monitor
Real traffic eval set కంటే భిన్నంగా ఉండొచ్చు. Drift, కొత్త model versions, traffic మార్పులు.

---

## 8. Configuration నిర్ణయాన్ని "Justify" చేయడం

Topic లో రెండో భాగం ఇదే. "నేను Sonnet ఎంచుకున్నాను" అనేది justification కాదు. Architect Decision Record (ADR) లాంటి రూపంలో ఉండాలి:

| భాగం | ఉదాహరణ |
|---|---|
| **Context / Requirement** | Support chat: p95 TTFT < 1.5s, resolution accuracy ≥ 90% |
| **Options considered** | Haiku, Sonnet, Sonnet+thinking, Router |
| **Evidence** | 500-case eval: Haiku 82% / Sonnet 91% / Sonnet+thinking 93% (p95 TTFT 4s) |
| **Decision** | Sonnet, thinking లేకుండా, prompt caching తో, streaming తో |
| **Trade-off accepted** | 2% accuracy వదులుకున్నాం. TTFT SLA తీరడానికి |
| **Rejected because** | Haiku: threshold తీరలేదు. Sonnet+thinking: latency SLA దాటింది |
| **Mitigation** | క్లిష్టమైన cases కి human handoff |
| **Revisit triggers** | కొత్త model release, accuracy < 88%, p95 > SLA, traffic mix మార్పు |

**మంచి justification లక్షణాలు:**
- Business requirement కి నేరుగా కలుపుతుంది
- సంఖ్యలతో ఉంటుంది, అభిప్రాయాలతో కాదు
- వదులుకున్నది ఏమిటో స్పష్టంగా చెబుతుంది
- ఎప్పుడు మళ్ళీ పరిశీలించాలో చెబుతుంది

---

## 9. ఉదాహరణ scenarios

| Use case | సాధారణ నిర్ణయం | ఎందుకు |
|---|---|---|
| IDE autocomplete | చిన్న, వేగమైన model, చిన్న output | Latency కీలకం, తప్పు ఖర్చు తక్కువ |
| Customer support chat | మధ్యస్థ model, streaming, caching | సమతుల్యం, perceived latency ముఖ్యం |
| Contract risk analysis | పెద్ద model + thinking, async | తప్పు ఖర్చు ఎక్కువ, user ఎదురుచూడగలడు |
| లక్షల tickets classification | చిన్న model, Batch API | Volume ఎక్కువ, real-time అవసరం లేదు, cost ముఖ్యం |
| Autonomous coding agent | Task క్లిష్టతను బట్టి, end-to-end కొలవాలి | Per-call latency కాదు, task completion time ముఖ్యం |

---

## 10. Exam Traps 🪤

1. **"ఎప్పుడూ అత్యుత్తమ model వాడండి"**: Requirements లేకుండా over-engineering, ఖర్చు, latency
2. **"చిన్న model = వేగం"**: Agentic tasks లో end-to-end నెమ్మది కావొచ్చు
3. **"Average latency చూడండి"**: SLAs p95/p99 మీద ఉంటాయి
4. **"Public benchmark లో గెలిచింది కాబట్టి"**: మీ task మీద మీ eval కావాలి
5. **"Streaming latency తగ్గిస్తుంది"**: Perceived latency మాత్రమే. Total time మారదు
6. **"Batch API తో వేగం పెరుగుతుంది"**: Cost తగ్గుతుంది, latency **పెరుగుతుంది** (asynchronous)
7. **"Thinking ఎప్పుడూ accuracy పెంచుతుంది"**: సరళమైన పనుల్లో సమయం, ఖర్చు మాత్రమే పెరుగుతాయి
8. **"Parallel sub-agents ఖర్చు తగ్గిస్తాయి"**: Wall-clock తగ్గుతుంది, tokens పెరుగుతాయి
9. **"ఒకే config అందరికీ"**: Routing / per-use-case config సాధారణంగా మంచిది
10. **"ఒకసారి నిర్ణయించాం, అయిపోయింది"**: Revisit triggers లేని నిర్ణయం అసంపూర్ణం

---

### సారాంశం 🎯

> **"Accuracy-latency నిర్ణయం ఒక అభిప్రాయం కాదు, ఒక కొలత. Requirements తో మొదలుపెట్టండి, మీ eval తో కొలవండి, free wins ముందు తీసుకోండి, end-to-end గా చూడండి, వదులుకున్నది స్పష్టంగా రాయండి, ఎప్పుడు మళ్ళీ చూడాలో నిర్ణయించండి."**

**మునుపటి topics తో సంబంధం:**
- **Capability bloat:** ఎక్కువ tools → latency, cost పెరుగుతాయి, accuracy తగ్గుతుంది
- **AuthN/AuthZ:** Security checks (PDP calls, approvals) కూడా latency budget లో భాగం. కానీ security ని latency కోసం త్యాగం చేయకూడదు (fail-open trap గుర్తుందా?)

దీనికి కూడా trap options తో practice questions కావాలంటే చెప్పండి.

మొదటి వివరణలో ఇవి లేవు, లేదా చాలా పైపైన మాత్రమే చెప్పాను:

---

## 1. Bottleneck ఎక్కడ ఉంది? ముందు profile చేయండి ⚠️

నేను దాదాపు అన్ని levers **model** గురించే చెప్పాను. కానీ agentic systems లో latency తరచుగా model లో ఉండదు:
- నెమ్మదిగా ఉన్న DB queries, external APIs, tool execution
- Vector search, reranking
- Sequential tool calls (parallel చేయగలిగినవి కూడా)
- Network hops, auth checks

**సూత్రం:** ఏ lever ముట్టుకునే ముందూ **trace ఆధారంగా profile** చేయండి. Model ని Opus నుండి Haiku కి మార్చి 300ms ఆదా చేయడం కంటే, 2 seconds తీసుకునే ఒక DB query ని సరిచేయడం ఎక్కువ లాభం, అది కూడా accuracy నష్టం లేకుండా.

---

## 2. Input tokens vs output tokens: latency కి వేర్వేరు ప్రభావం

- **Input tokens** ఎక్కువగా **TTFT** ని ప్రభావితం చేస్తాయి (prompt processing). Caching దీన్ని తగ్గిస్తుంది.
- **Output tokens** ఎక్కువగా **total generation time** ని ప్రభావితం చేస్తాయి. ఒక్కో token వరుసగా తయారవుతుంది కాబట్టి.
- **Thinking tokens కూడా output tokens.** Thinking ఎక్కువైతే generation time పెరుగుతుంది.
- **ఆచరణాత్మక levers:** సంక్షిప్త output అడగడం, అనవసర వివరణలు ఆపడం, stop sequences, verbose prose బదులు compact structured output.

**Trap:** "Prompt చిన్నది చేశాం, latency పెద్దగా తగ్గలేదు." ఎందుకంటే అసలు సమయం output generation లో పోతోంది.

---

## 3. Load, concurrency, rate limits

ఒక్క request latency ని కొలవడం ఒకటి. **Production load లో** latency ఇంకొకటి:
- **Rate limits** (requests/min, tokens/min): limit దాటితే 429 errors, retries, backoff. ఇవి **tail latency** ని బాగా పెంచుతాయి.
- **Concurrency, queueing:** Peak traffic లో requests queue లో ఎదురుచూస్తాయి.
- **Capacity planning:** అంచనా వేసిన peak load కి సరిపడా limits/throughput ఉందా? Cloud providers లో provisioned / reserved throughput options ఉంటాయి.
- **Load testing:** Eval set accuracy చెబుతుంది. Load test production latency చెబుతుంది. రెండూ కావాలి.

---

## 4. Region, deployment platform

- Claude API direct, Amazon Bedrock, Google Vertex AI: ఏ platform, ఏ region అనేది network latency, availability, data residency ని ప్రభావితం చేస్తుంది.
- Application servers, model endpoint ఒకే region లో లేకపోతే ప్రతి call కీ network latency కలుస్తుంది. Agent loop లో ఇది **turns సంఖ్యతో గుణించబడుతుంది**.
- Data residency requirement (AuthZ topic) ఒక region ని తప్పనిసరి చేస్తే, అది latency మీద ఒక constraint.

---

## 5. Timeouts, fallbacks, graceful degradation

నేను "ఆదర్శ పరిస్థితి" config గురించే చెప్పాను. **విఫలమైనప్పుడు** ఏం జరుగుతుంది?
- **Timeouts:** ప్రతి model call కీ, ప్రతి tool call కీ, మొత్తం task కీ timeouts ఉండాలి.
- **Fallback model:** Primary model timeout అయితే, లేదా overloaded అయితే, చిన్న model కి fallback. Accuracy తగ్గుతుంది, కానీ service కొనసాగుతుంది. ఇది **స్పష్టంగా document చేసిన** trade-off కావాలి.
- **Circuit breakers:** ఒక dependency నిరంతరం fail అవుతుంటే, దాన్ని కొంతసేపు దాటేయడం.
- **Hedged requests:** రెండు requests పంపి, ముందు వచ్చిన దాన్ని వాడటం. Tail latency తగ్గుతుంది, cost రెట్టింపు.
- **జాగ్రత్త:** Fallback, security checks ని దాటకూడదు (AuthZ topic: fail-open trap).

---

## 6. Response caching (application level)

Prompt caching గురించి చెప్పాను. కానీ **పూర్తి responses** cache చేయడం ఇంకో lever:
- **Exact-match cache:** ఒకే ప్రశ్న మళ్ళీ వస్తే, model call లేకుండా వెంటనే జవాబు.
- **Semantic cache:** అర్థంలో దగ్గరగా ఉన్న ప్రశ్నలకు cached జవాబు.
- **Risks:**
  - **Staleness:** Data మారినా పాత జవాబు
  - **Accuracy:** Semantic match తప్పుగా జరిగితే, వేరే ప్రశ్నకు జవాబు
  - **Authorization ⚠️:** User A కోసం తయారైన జవాబు User B కి cache నుండి వెళ్తే అది **data leak**. Cache key లో user/tenant/permission context ఉండాలి.

---

## 7. Context growth: పొడవైన agent sessions

- Agent loop లో ప్రతి turn తో context పెరుగుతుంది: tool outputs, history. కాబట్టి **ప్రతి తదుపరి turn నెమ్మదిగా, ఖరీదుగా** అవుతుంది.
- చాలా పొడవైన context లో accuracy కూడా తగ్గొచ్చు (ముఖ్యమైన సమాచారం మధ్యలో మునిగిపోతుంది).
- **Levers:** Context compaction/summarization, పాత tool outputs తీసేయడం, పెద్ద పనులను sub-agents కి ఇచ్చి summary మాత్రమే తీసుకోవడం.
- **Trade-off:** Compaction వేగం పెంచుతుంది, కానీ అవసరమైన వివరాలు పోవచ్చు.

---

## 8. Cost per successful task (సరైన metric)

నేను cost ని "per call" గా చూపించాను. అది తప్పుదారి పట్టిస్తుంది:

```
Cost per successful task = (ఒక్కో attempt ఖర్చు × attempts సంఖ్య) / success rate
                           + (విఫలమైనప్పుడు human handling ఖర్చు)
```

**ఉదాహరణ (illustrative):**
- చిన్న model: call కి చౌక, కానీ 70% success. మిగతా 30% human కి వెళ్తాయి.
- పెద్ద model: call కి 5x ఖరీదు, కానీ 95% success.
- Human handling ఖరీదైనది అయితే, **పెద్ద model మొత్తంగా చౌక** కావొచ్చు.

Latency కి కూడా ఇదే: **time to successful outcome**. Per-call latency కాదు.

---

## 9. Accuracy ఒక్క సంఖ్య కాదు

- **Error types వేర్వేరు:** False positive vs false negative. Fraud detection లో fraud ని మిస్ అవ్వడం (FN), తప్పుగా flag చేయడం (FP) కంటే చాలా ఖరీదైనది. కాబట్టి "accuracy 95%" సరిపోదు, **precision/recall** విడిగా చూడాలి.
- **Segment వారీగా accuracy:** మొత్తంగా 92% కానీ ఒక ముఖ్యమైన customer segment లో 70%. Average దాచేస్తుంది.
- **Thresholds tune చేయడం:** Confidence threshold మారిస్తే escalation rate మారుతుంది, latency మారుతుంది, accuracy మారుతుంది. ఇది కూడా ఒక configuration lever.

---

## 10. Eval rigor: సంఖ్యలు నమ్మదగినవా?

Justification "evidence" మీద ఆధారపడితే, ఆ evidence బలంగా ఉండాలి:
- **Sample size, confidence intervals:** 50 cases మీద 91% vs 89% అనేది అర్థవంతమైన తేడా కాకపోవచ్చు.
- **Non-determinism:** ఒకే config ని చాలాసార్లు రన్ చేసి variance చూడాలి.
- **LLM-as-judge bias:** Model తో grade చేయిస్తే, ఆ judge పొడవైన జవాబులను, తన సొంత శైలిని ఇష్టపడొచ్చు. Judge ని human labels తో calibrate చేయాలి.
- **Eval overfitting:** ఒకే eval set మీద పదే పదే tune చేస్తే, అది production ని ప్రతిబింబించదు. Held-out set ఉంచాలి.
- **Eval set freshness:** Production traffic మారుతుంది. Eval set ని నిజమైన (anonymized) cases తో update చేయాలి.

---

## 11. Online validation: Shadow, canary, A/B

Offline eval తర్వాత నేరుగా 100% traffic కి మార్చకూడదు:
- **Shadow mode:** కొత్త config నిజమైన traffic మీద రన్ అవుతుంది, కానీ దాని జవాబు user కి వెళ్ళదు. పోల్చడానికి మాత్రమే.
- **Canary:** 1-5% traffic కి మార్చి, metrics చూడటం.
- **A/B test:** Business metrics (resolution rate, user satisfaction, abandonment) తో పోల్చడం.
- **Rollback plan:** Metrics దిగజారితే వెంటనే వెనక్కి వెళ్ళే మార్గం.

---

## 12. Latency ని business value లోకి మార్చడం

"Latency ముఖ్యం" అనేది justification కాదు. **ఎంత ముఖ్యం?**
- Latency పెరిగితే abandonment ఎంత పెరుగుతుంది? Conversion ఎంత తగ్గుతుంది?
- ఒక support agent ఒక్కో ticket కి ఎన్ని సెకన్లు ఎదురుచూస్తాడు, దాని ఖర్చు ఎంత?
- **Latency ని, accuracy ని రెండింటినీ ఒకే currency లోకి (డబ్బు, user outcomes) మార్చినప్పుడే నిజమైన trade-off నిర్ణయం సాధ్యం.**

---

## 13. Model versioning, lifecycle

- **Pinned snapshot vs alias:** Alias వాడితే model అకస్మాత్తుగా మారి, accuracy/latency మారొచ్చు. Production లో సాధారణంగా pinned version వాడాలి.
- **కొత్త model వచ్చినప్పుడు:** అదే eval suite తో మళ్ళీ evaluate చేయాలి. కొత్త model తరచుగా Pareto frontier ని మార్చేస్తుంది. పాత నిర్ణయం ఇక సరైనది కాకపోవచ్చు. (ADR లోని "revisit triggers" ఇందుకే.)
- **Deprecation timelines:** పాత models retire అవుతాయి. Migration కి ముందే plan చేయాలి.
- **Prompt portability:** ఒక model కి tune చేసిన prompt, ఇంకో model లో అదే విధంగా పనిచేయకపోవచ్చు. Model మార్చినప్పుడు prompts కూడా re-tune చేయాల్సి రావొచ్చు.

---

## 14. Prompt engineering కూడా ఒక lever

- **Few-shot examples:** Accuracy పెంచుతాయి, input tokens పెంచుతాయి. Caching తో ఈ ఖర్చు తగ్గుతుంది.
- **స్పష్టమైన instructions:** తరచుగా model upgrade కంటే చౌకగా accuracy పెంచుతాయి.
- **Task decomposition (prompt chaining):** ఒక పెద్ద prompt బదులు చిన్న దశలు. Accuracy పెరగొచ్చు, కానీ ప్రతి దశ ఒక hop. Independent దశలను parallel చేయాలి.
- **సూత్రం:** పెద్ద model కి మారే **ముందు**, prompt, context మెరుగుపరచడం ప్రయత్నించండి. ఇవి తరచుగా "free wins".

---

### నవీకరించిన Exam Traps (కొత్తవి మాత్రమే) 🪤

| # | Trap | నిజం |
|---|---|---|
| 11 | "Latency తగ్గించాలంటే model మార్చండి" | ముందు profile చేయండి. Bottleneck tools/DB లో ఉండొచ్చు |
| 12 | "Prompt చిన్నది చేస్తే latency తగ్గుతుంది" | Output tokens తరచుగా పెద్ద కారణం |
| 13 | "Single-request test లో వేగంగా ఉంది" | Load, rate limits లో tail latency వేరు |
| 14 | "Response cache పెట్టండి" | Cache key లో user/permission లేకపోతే data leak |
| 15 | "Cost per call తక్కువ" | Cost per **successful task** చూడాలి |
| 16 | "Overall accuracy 95%" | Error types, segments విడిగా చూడాలి |
| 17 | "50 cases లో 2% మెరుగు" | Statistical significance లేకపోవచ్చు |
| 18 | "Offline eval pass, నేరుగా deploy" | Shadow, canary, rollback plan కావాలి |
| 19 | "Fallback model పెట్టాం, safe" | Fallback, security, accuracy requirements ని దాటకూడదు |
| 20 | "Model alias వాడండి, ఎప్పుడూ latest" | Production లో pinned version వాడి, upgrade ముందు re-eval చేయాలి |

---

### సారాంశం 🎯

| స్థాయి | దృష్టి |
|---|---|
| మొదటి వివరణ | 3 axes, metrics, levers, patterns (routing/cascading), Pareto, ADR justification |
| **ఈ వివరణ** | **Profiling, input vs output tokens, load/rate limits, region, failure handling, response caching risks, context growth, cost per success, accuracy dimensions, eval rigor, online validation, business value, model lifecycle, prompt levers** |

> **"సరైన configuration ని ఒక lab లో కాదు, production పరిస్థితుల్లో నిరూపించాలి: load లో, failures లో, నిజమైన traffic తో, నమ్మదగిన statistics తో. Model ని మార్చే ముందు bottleneck ని కనుక్కోండి."**

మొదటి రెండు వివరణలు కలిపితే **ఏ levers ఉన్నాయి, ఎలా కొలవాలి** అనేది దాదాపు పూర్తిగా వచ్చేసింది. Architect కోణంలో ఇంకా మిగిలినవి ఎక్కువగా **నిర్ణయ ప్రక్రియ, production లో quality, దీర్ఘకాలిక design** గురించే.

---

## 1. Constraints vs Objectives: నిర్ణయం యొక్క నిర్మాణం ⚠️

ఇది ముందు స్పష్టంగా చెప్పాల్సింది. అన్ని requirements ఒకే రకం కాదు:

| రకం | అర్థం | ఉదాహరణలు |
|---|---|---|
| **Hard constraints** | తప్పనిసరి. ఎలాంటి trade-off ఉండదు | Security, compliance, data residency, safety, "p99 < 5s" contractual SLA |
| **Objectives** | మెరుగుపరచాలనుకునేవి, త్యాగం చేయొచ్చు | ఇంకా ఎక్కువ accuracy, ఇంకా తక్కువ latency, ఇంకా తక్కువ cost |

**సరైన ప్రక్రియ:**
1. Constraints తీర్చని configs ని **ముందే తీసేయాలి**
2. మిగిలిన వాటిలో మాత్రమే objectives మధ్య trade-off చేయాలి

**Trap:** "Latency కోసం authorization check ని cache చేద్దాం / skip చేద్దాం." Security ఒక constraint. అది trade-off చేసే విషయం కాదు. మిగతా మూడు topics ఇక్కడ కలుస్తాయి.

---

## 2. Ground truth లేని production లో accuracy కొలవడం

"Production లో monitor చేయండి" అని చెప్పాను, కానీ **ఎలా** అనేది చెప్పలేదు. Production లో సరైన జవాబు (label) సాధారణంగా తెలియదు:

- **Proxy signals:** Escalation rate, user మళ్ళీ అదే ప్రశ్న అడగడం, user agent output ని edit చేయడం, thumbs down, task abandonment
- **Sampled human review:** ఒక చిన్న random sample ని నిపుణులు grade చేయడం
- **Delayed labels:** కొన్ని outcomes తర్వాతే తెలుస్తాయి (ఉదా: refund నిర్ణయం సరైనదా అని వారాల తర్వాత)
- **Automated checks:** Format validation, tool call success, policy violations
- **Calibrated LLM judge:** Human labels తో calibrate చేసిన judge తో పెద్ద sample ని grade చేయడం

**ఇవి లేకపోతే:** Latency dashboards లో కనిపిస్తుంది, accuracy కనిపించదు. కాబట్టి టీమ్ తెలియకుండానే accuracy ని త్యాగం చేస్తూ latency ని optimize చేస్తుంది. ఇది ఒక సాధారణ architectural blind spot.

---

## 3. SLOs, error budgets

SRE నుండి వచ్చిన ఆలోచన, AI systems కి కూడా వర్తిస్తుంది:
- **Latency SLO:** "p95 < 2s, 99.5% సమయం"
- **Quality SLO:** "Sampled accuracy ≥ 90%, escalation rate ≤ 8%"
- **Error budget:** SLO కంటే ఎంత దిగజారడానికి అవకాశం ఉంది
- **ఉపయోగం:** Budget మిగిలి ఉంటే కొత్త, వేగమైన config తో ప్రయోగాలు చేయొచ్చు. Budget అయిపోతే ప్రయోగాలు ఆపి, stability మీద దృష్టి పెట్టాలి.

దీనితో trade-off నిర్ణయాలు **ఒకసారి చేసేవి కాకుండా, నిరంతర, data-driven** అవుతాయి.

---

## 4. Curve మీద ఒక point ఎంచుకోవడం కాదు, curve ని మార్చడం

ఇప్పటివరకు నేను ఉన్న options లో ఒకటి **ఎంచుకోవడం** గురించే చెప్పాను. Senior architect **architecture మార్చి** Pareto frontier నే ముందుకు జరుపుతాడు:

| Technique | ఎలా సహాయపడుతుంది |
|---|---|
| **Precomputation** | Documents ని ముందే summarize, classify, index చేయడం. Request సమయంలో పని తగ్గుతుంది |
| **Critical path నుండి పని తీసేయడం** | Logging, enrichment, secondary analysis ని async గా, జవాబు తర్వాత చేయడం |
| **Speculative execution** | Model ఆలోచిస్తున్నప్పుడే, ఎక్కువగా అవసరమయ్యే retrieval/tool calls ని parallel గా మొదలుపెట్టడం. Cost కొంచెం పెరుగుతుంది, latency తగ్గుతుంది |
| **Progressive / anytime responses** | వెంటనే ఒక ప్రాథమిక జవాబు, తర్వాత మెరుగైనది. Deadline వచ్చినప్పుడు "ఇప్పటివరకు ఉన్న ఉత్తమ జవాబు" ఇవ్వడం |
| **Async + notification** | "Report సిద్ధమైనప్పుడు తెలియజేస్తాం": latency requirement నే మార్చేయడం |
| **Task redesign** | User కి నిజంగా ఏం కావాలి? 10 పేజీల analysis బదులు 3 key findings సరిపోతే, output, latency రెండూ తగ్గుతాయి |

---

## 5. Adaptive / budget-aware agents

Static config బదులు, **request ని బట్టి మారే** behavior:
- **Difficulty-based effort:** సులభమైన requests కి తక్కువ thinking, కష్టమైనవాటికి ఎక్కువ. Routing కంటే సూక్ష్మంగా, ఒకే model లోనే.
- **Budget-aware execution:** Agent కి time/token budget ఇవ్వడం. Budget దగ్గర పడితే, మరింత explore చేయకుండా ఉన్నదానితో ముగించడం.
- **Stopping criteria:** Max turns, max tool calls, "ఇంకో turn వల్ల accuracy మెరుగుపడుతుందా?" అనే నిర్ణయం. ఇవి లేకపోతే agent loops అనవసరంగా పొడవవుతాయి, tail latency పేలుతుంది.

---

## 6. Robustness, reversibility

**Optimal config vs robust config:**
- ఈ రోజు traffic mix కి optimal అయిన config, రేపు traffic మారితే (ఎక్కువ క్లిష్టమైన requests) విఫలం కావొచ్చు.
- **Sensitivity analysis:** "కష్టమైన requests 20% నుండి 40% కి పెరిగితే, ఈ config ఇంకా SLOs తీరుస్తుందా?"
- కొంచెం తక్కువ optimal, కానీ **ఎక్కువ robust** config తరచుగా మంచి architectural ఎంపిక.

**Reversibility (one-way vs two-way doors):**
- Model tier మార్చడం, thinking on/off: **సులభంగా వెనక్కి తీసుకోవచ్చు**. వేగంగా నిర్ణయించి, కొలిచి, సరిచేయొచ్చు.
- Fine-tuned model, ప్రత్యేక infrastructure, provisioned throughput commitment, ఒక platform కి lock-in: **వెనక్కి తీసుకోవడం కష్టం**. ఇక్కడ ఎక్కువ evidence, ఎక్కువ rigor కావాలి.
- **Justification లోతు, నిర్ణయం reversibility కి అనుపాతంగా ఉండాలి.**

---

## 7. Complexity కూడా ఒక ఖర్చు (Total cost of ownership)

Routing, cascading, semantic caching, multi-model setups: ప్రతిదీ కొంచెం latency/cost ఆదా చేస్తుంది. కానీ:
- ప్రతి model కీ **విడిగా evals**, విడిగా monitoring, విడిగా prompt tuning
- ఎక్కువ **failure modes** (router తప్పు route చేస్తే?)
- Model upgrade వచ్చినప్పుడు **ఎక్కువ migration పని**
- Debugging కష్టం: "ఈ తప్పు జవాబు ఏ path నుండి వచ్చింది?"

**సూత్రం:** సరళమైన config తో మొదలుపెట్టండి. Complexity ని **data నిరూపించినప్పుడు మాత్రమే** కలపండి. Justification లో "ఈ complexity ని maintain చేసే ఖర్చు" కూడా ఉండాలి.

---

## 8. Continuous evaluation pipeline

ఒకసారి eval చేయడం కాదు, **ఒక వ్యవస్థ**:

```
Production traffic → Sampling + labeling → Eval set update
        ↑                                        ↓
   Deploy (canary) ← CI regression gates ← Prompt / config / model మార్పు
```

- **ప్రతి prompt మార్పుకీ** regression eval (code కి unit tests లాగే)
- **Quality gates:** Accuracy threshold కంటే తగ్గితే, latency threshold దాటితే, deploy block
- **Latency regressions** కూడా CI లో పట్టుకోవాలి: ఒక prompt మార్పు output ని రెట్టింపు పొడవు చేస్తే, అది latency regression

---

## 9. Human time ని లెక్కలోకి తీసుకోవడం

Agentic systems లో రెండు రకాల human ఖర్చులు ఉంటాయి:
- **Waiting cost:** Interactive mode లో user ఎదురుచూసే సమయం. ఇక్కడ latency కీలకం.
- **Review/correction cost:** Agent తప్పు చేస్తే, మనిషి సరిచేయడానికి పట్టే సమయం. ఇక్కడ accuracy కీలకం.

**Autonomy స్థాయి ఏ ఖర్చు ముఖ్యమో మారుస్తుంది:**
- User పక్కనే కూర్చుని చూస్తే: latency ఖరీదైనది
- Agent 30 నిమిషాలు స్వతంత్రంగా పనిచేస్తే: ఆ 30 నిమిషాల్లో user వేరే పని చేస్తాడు. కాబట్టి latency తక్కువ ముఖ్యం, **చివర్లో review చేసే సమయం (accuracy)** ఎక్కువ ముఖ్యం

ఒకే task కి, interactive vs autonomous mode లో వేర్వేరు configs సరైనవి కావొచ్చు.

---

## 10. Stakeholders కి trade-off ని ప్రదర్శించడం

Architect ఒక్కడే నిర్ణయించకూడదు. **Business value** మీద నిర్ణయం product/business తీసుకోవాలి:
- ఒక్క recommendation మాత్రమే కాదు. **Options + Pareto chart + ప్రతి option లో ఏం వదులుకుంటాం** అనేది చూపించాలి.
- Technical metrics ని business భాషలోకి మార్చాలి: "2% accuracy = నెలకు దాదాపు X escalations ఎక్కువ" (illustrative).
- **Decision owner** ఎవరో స్పష్టంగా ఉండాలి. ADR లో "ఎవరు approve చేశారు" ఉండాలి.
- Architect పని: trade-off ని **కనిపించేలా** చేయడం, ఒక recommendation ఇవ్వడం, తుది నిర్ణయాన్ని document చేయడం.

---

### మూడు వివరణలు కలిపి సారాంశం 🎯

| స్థాయి | దృష్టి |
|---|---|
| మొదటి వివరణ | 3 axes, metrics, levers, routing/cascading, Pareto, ADR |
| రెండవ వివరణ | Profiling, tokens, load, region, failures, caching, context growth, cost per success, eval rigor, online validation, lifecycle |
| **ఈ వివరణ (Architect)** | **Constraints vs objectives, label-less quality monitoring, SLOs/error budgets, frontier ని మార్చడం, adaptive agents, robustness/reversibility, complexity cost, continuous eval, human time, stakeholder communication** |

> **Architect మాట:** *"Junior engineer curve మీద ఒక point ఎంచుకుంటాడు. Senior engineer దాన్ని కొలిచి సమర్థిస్తాడు. Architect constraints ని ముందు వేరుచేసి, curve నే మార్చడానికి ప్రయత్నిస్తాడు, నిర్ణయాన్ని ఒక నిరంతర ప్రక్రియగా మారుస్తాడు, తుది trade-off ని business కి కనిపించేలా చేస్తాడు."*

# Accuracy-Latency Trade-offs: Advanced Practice Questions 🎯

**సూచన:** ముందు అన్ని ప్రశ్నలకు మీరే జవాబులు రాసుకోండి. జవాబులు, trap వివరణలు చివరలో ఉన్నాయి. ప్రశ్నల్లోని సంఖ్యలు అభ్యాసం కోసం మాత్రమే, నిజమైన benchmarks కావు.

---

### Q1. చిన్న model, నెమ్మదైన agent

ఒక coding agent ని Opus-tier నుండి Haiku-tier కి మార్చారు. ఒక్కో model call వేగంగా అయింది. కానీ మొత్తం **task completion time పెరిగింది**.
**సరైన విశ్లేషణ?**

- A) Haiku ఒక్కో call లో వేగం కాబట్టి, సమస్య network లేదా region లో ఉండాలి
- B) Agents కి Haiku పనికిరాదు. Opus కి తిరిగి మారాలి
- C) చిన్న model ఎక్కువ turns, తప్పు tool calls, retries తీసుకుంటూ ఉండొచ్చు. Per-call latency కాదు, end-to-end task time, turns సంఖ్య, cost per successful task కొలవాలి
- D) Haiku కి `max_tokens` తగ్గించాలి

---

### Q2. SLA తీరిందా?

SLA: **p95 < 2s**. Dashboard లో **average latency 1.2s**. "SLA తీరింది" అని టీమ్ అంటోంది.
**Evaluation?**

- A) తీరింది. Average SLA కంటే చాలా తక్కువ
- B) p50 కొలిస్తే సరిపోతుంది
- C) Average తో పాటు standard deviation చూస్తే సరిపోతుంది
- D) నిర్ణయించలేం. p95 ని నేరుగా కొలవాలి, production load లో కూడా. Average tail latency ని దాచేస్తుంది

---

### Q3. 6 seconds latency

ఒక agent request కి 6s పడుతోంది. "Opus నుండి Sonnet కి మారదాం" అని టీమ్ ప్రతిపాదించింది. Trace ప్రకారం: model మొత్తం 1.5s, మూడు **sequential** CRM API calls మొత్తం 3.8s.
**మొదటి అడుగు?**

- A) Sonnet కి మారాలి. Model ఏ ప్రధాన lever
- B) CRM calls ని parallel చేయడం, cache చేయడం, optimize చేయడం. Model మార్పు చిన్న భాగాన్ని మాత్రమే తగ్గిస్తుంది, accuracy risk కూడా తెస్తుంది
- C) Streaming enable చేయాలి
- D) ఇంకా వేగం కోసం నేరుగా Haiku కి మారాలి

---

### Q4. Chat UI లో ఎదురుచూపు

Chat users ఎదురుచూపు గురించి ఫిర్యాదు చేస్తున్నారు. Total 8s, **TTFT 6s**. ప్రతి request లో ఒకే 40k-token system prompt, tool definitions ఉన్నాయి.
**ఉత్తమ కలయిక?**

- A) స్థిరమైన prefix కి prompt caching (TTFT తగ్గుతుంది), దానితో పాటు streaming (perceived latency)
- B) Streaming మాత్రమే
- C) చిన్న model కి మారాలి
- D) System prompt నుండి few-shot examples తీసేయాలి

---

### Q5. 20 లక్షల tickets

ప్రతి రాత్రి 20 లక్షల support tickets classify చేయాలి. ఫలితాలు ఉదయానికి కావాలి. ప్రస్తుతం real-time API తో Opus-tier వాడుతున్నారు.
**ఉత్తమ నిర్ణయం?**

- A) Real-time calls ని భారీ concurrency తో పంపాలి
- B) Eval లేకుండానే Haiku-tier real-time కి మారాలి
- C) Batch API (asynchronous, చౌక) వాడాలి. మార్చే ముందు చిన్న model ని eval set మీద పరీక్షించాలి
- D) Streaming enable చేయాలి

---

### Q6. Semantic cache

ఒక multi-tenant HR bot కి semantic response cache కలిపారు. Cache key = ప్రశ్న text embedding మాత్రమే.
**ప్రధాన సమస్య?**

- A) Hit rate తక్కువగా ఉంటుంది. Similarity threshold తగ్గించాలి
- B) Cache key లో user/tenant/permission context లేదు. ఒకరి జవాబు ఇంకొకరికి వెళ్ళొచ్చు (data leak). TTL/staleness కూడా నిర్ణయించాలి
- C) సమస్య లేదు. ఒకే ప్రశ్నకు ఒకే జవాబు
- D) Exact-match cache కి మారితే సరిపోతుంది

---

### Q7. Cost per successful task

- **Model S:** ఒక call = 1 unit, success 70%
- **Model L:** ఒక call = 5 units, success 95%
- విఫలమైన ప్రతి ticket human కి వెళ్తుంది: **20 units**. (ఒక్క attempt, తర్వాత human.)

**ఏది చౌక, ఎందుకు?**

- A) S. ఒక call కి 5 రెట్లు చౌక
- B) రెండూ సమానం
- C) S. వేగమైనది, latency ఏ ముఖ్యం
- D) L. Expected cost: S = 1 + 0.3×20 = **7**, L = 5 + 0.05×20 = **6**

---

### Q8. Eval evidence

60-case eval:
- **Config X:** 88%, p95 1.8s, cost 1x
- **Config Y:** 91%, p95 2.5s, cost 2x

SLA p95 < 3s. రెండూ SLA తీరుస్తాయి.
**ఉత్తమ నిర్ణయం?**

- A) Y. Accuracy ఎప్పుడూ ఎక్కువ ముఖ్యం
- B) X. వేగమైనది ఎప్పుడూ మంచిది
- C) 60 cases మీద 3% అంటే దాదాపు 2 cases మాత్రమే. Statistically అర్థవంతం కాకపోవచ్చు. Eval పెంచి, చాలాసార్లు రన్ చేసి, తర్వాత 2x cost తో పోల్చి నిర్ణయించాలి
- D) Y. రెండూ SLA తీరుస్తాయి కాబట్టి ఎక్కువ accuracy ఉన్నది తీసుకోవాలి

---

### Q9. Latency కోసం ప్రతిపాదన

Latency SLA దాటుతోంది. టీమ్ రెండు ప్రతిపాదనలు చేసింది: (1) Authorization decisions ని 24 గంటలు cache చేయడం, (2) వేగం కోసం PII redaction step తీసేయడం.
**Architect గా మీ స్పందన?**

- A) రెండూ తిరస్కరించాలి. Security, compliance అనేవి constraints, trade-off చేసే objectives కాదు. Latency ని profiling, prompt caching లాంటి వేరే levers తో తగ్గించాలి
- B) రెండూ అంగీకరించాలి. SLA ఒక contractual obligation
- C) (1) అంగీకరించి, (2) తిరస్కరించాలి
- D) Log చేస్తే రెండూ అంగీకరించొచ్చు

---

### Q10. Thinking అవసరమా?

ఒక సరళమైన FAQ classification కి high-effort extended thinking వాడుతున్నారు. 500-case eval:
- Thinking తో: 94.1%, latency 3x
- Thinking లేకుండా: 93.8%

**నిర్ణయం?**

- A) Thinking ఉంచాలి. Accuracy ఎక్కువ
- B) Thinking తీసేయాలి, లేదా తగ్గించాలి. తేడా అతి స్వల్పం, latency, cost 3 రెట్లు. నిర్ణయాన్ని document చేయాలి
- C) పెద్ద model + thinking కి మారాలి
- D) Thinking ఉంచి streaming కలపాలి

---

### Q11. Cascading తర్వాత p95

Cascade: Haiku-tier ముందు ప్రయత్నిస్తుంది. Confidence తక్కువైతే Opus-tier కి escalate. **p50 మెరుగైంది, కానీ p95 SLA దాటింది.**
**కారణం, పరిష్కారం?**

- A) Cascading ఎప్పుడూ latency తగ్గిస్తుంది. Measurement లో తప్పు ఉండాలి
- B) Confidence threshold పెంచి, ఎక్కువ requests escalate చేయాలి
- C) Haiku stage కి thinking కలపాలి
- D) Escalate అయ్యే requests రెండు models latency చెల్లిస్తాయి, అందుకే tail పెరిగింది. కష్టమైన requests ని ముందే గుర్తించి నేరుగా route చేయాలి, p95 దృష్టిలో threshold tune చేయాలి, లేదా సరిహద్దు cases కి parallel/hedged calls (cost పెరుగుతుంది)

---

### Q12. "అంతా green"

వేగమైన config కి మారారు. రెండు వారాలుగా latency dashboards అన్నీ green. Production లో labels లేవు. ఇప్పుడు customer complaints పెరుగుతున్నాయి.
**అసలు architectural gap?**

- A) Production quality monitoring లేదు: proxy signals (escalations, re-asks, edits), sampled human review, quality SLO
- B) ఇంకా ఎక్కువ latency alerts కావాలి
- C) Offline eval మళ్ళీ రన్ చేస్తే సరిపోతుంది
- D) Users మార్పుని ఇష్టపడట్లేదు. కొంతకాలం ఎదురుచూడాలి

---

### Q13. రెండు నిర్ణయాలు

(1) ఒక route ని Sonnet-tier నుండి Haiku-tier కి మార్చడం. (2) ఒక సంవత్సరం provisioned throughput commitment.
**Evidence ఎంత కావాలి?**

- A) రెండింటికీ ఒకే స్థాయి rigor
- B) రెండూ త్వరగా: canary చేసి, తర్వాత సరిచేయొచ్చు
- C) (1) two-way door: canary, కొలవడం, rollback. (2) one-way door: load forecasts, sensitivity analysis, robustness, stakeholder approval. ఎక్కువ rigor కావాలి
- D) (2) infrastructure మాత్రమే, model కాదు. కాబట్టి తక్కువ evaluation సరిపోతుంది

---

### Q14. 4-model router

4-model router పెడితే దాదాపు 8% cost ఆదా అవుతుందని టీమ్ ప్రతిపాదించింది. ప్రస్తుత single-Sonnet setup అన్ని SLOs తీరుస్తోంది.
**Architect స్పందన?**

- A) అమలు చేయాలి. Cost ఆదా ఎప్పుడూ మంచిదే
- B) Total cost of ownership పోల్చాలి: ప్రతి model కీ evals, router failure modes, migration, debugging. ముందు free wins (caching, output length) ప్రయత్నించాలి. Net savings complexity ఖర్చు కంటే ఎక్కువైతేనే ముందుకు వెళ్ళాలి
- C) 2 models తో మాత్రమే అమలు చేయాలి
- D) తిరస్కరించాలి. Routing ఎప్పుడూ చెడ్డది

---

### Q15. ఒకే task, రెండు modes

ఒకే coding agent రెండు modes లో పనిచేస్తుంది: interactive (user పక్కనే చూస్తుంటాడు), autonomous overnight (ఉదయం user review చేస్తాడు).
**సరైన configuration logic?**

- A) Interactive: latency ప్రాధాన్యం (వేగమైన model, streaming, చిన్న దశలు). Autonomous: accuracy ప్రాధాన్యం (thinking, verification, tests), ఎందుకంటే review/correction ఖర్చు ఎక్కువ
- B) Consistency కోసం రెండింటికీ ఒకే config
- C) Autonomous: ఎవరూ ఎదురుచూడటం లేదు కాబట్టి అత్యంత వేగమైన model తో త్వరగా ముగించాలి
- D) Interactive: ఎప్పుడూ అతి పెద్ద model + గరిష్ట thinking

---

### Q16. (Negative) ఏది బలమైన justification element **కాదు**?

- A) Task-specific eval ఫలితాలు, confidence intervals తో
- B) వదులుకున్న trade-off స్పష్టంగా రాయడం
- C) Revisit triggers, decision owner
- D) "Public leaderboard లో top లో ఉంది, కాబట్టి మనకీ ఉత్తమం"

---
---

# ✅ జవాబులు, Trap వివరణలు

| Q | జవాబు | Trap | Trap ఎందుకు ఆకర్షిస్తుంది |
|---|---|---|---|
| 1 | **C** | A, B | A per-call వేగాన్ని మాత్రమే నమ్ముతుంది. B ఒక సందర్భం నుండి సాధారణీకరిస్తుంది. Routing తో Haiku ఇంకా సరైన చోట్ల పనికొస్తుంది |
| 2 | **D** | A, C | Average ఒక పరిచయమైన metric. కానీ SLA **p95** మీద ఉంది. Standard deviation కూడా skewed distributions లో tail ని చూపించదు |
| 3 | **B** | A | "Model మార్చండి" అనేది సహజ reflex. Trace లో 63% సమయం CRM లో ఉంది. **ముందు profile** |
| 4 | **A** | B, D | B: streaming TTFT ని తగ్గించదు, మొదటి token కి ఇంకా 6s. D: accuracy నష్టం. Caching అదే లాభాన్ని ఉచితంగా ఇస్తుంది |
| 5 | **C** | A | A rate limits ని, cost ని పట్టించుకోదు. Real-time అవసరం లేని పనికి real-time ఖర్చు |
| 6 | **B** | D | Exact-match cache కూడా user context లేకపోతే అదే leak. సమస్య matching రకం కాదు, **key** |
| 7 | **D** | A | "5 రెట్లు చౌక" చాలా బలంగా ఆకర్షిస్తుంది. Failure ఖర్చు కలిపితే లెక్క తిరగబడుతుంది. C లో latency data అసలు లేదు |
| 8 | **C** | D | D చాలా తార్కికంగా కనిపిస్తుంది. కానీ evidence statistically బలహీనం, 2x cost ని పట్టించుకోలేదు |
| 9 | **A** | C | C "సగం సరైనది" లా కనిపిస్తుంది. కానీ 24h authZ cache అంటే revoke చేసిన access 24h కొనసాగుతుంది. అది కూడా constraint ఉల్లంఘనే |
| 10 | **B** | A | "Accuracy ఎక్కువ" నిజమే, కానీ 0.3% తేడా noise లో ఉంది. 3x latency కి సమర్థన లేదు |
| 11 | **D** | B | ఎక్కువ escalations అంటే ఎక్కువ requests రెండుసార్లు latency చెల్లిస్తాయి. p95 ఇంకా దిగజారుతుంది |
| 12 | **A** | C | Offline eval production drift ని, నిజమైన traffic ని చూపించదు. Latency కనిపిస్తుంది, quality కనిపించదు. అదే blind spot |
| 13 | **C** | A, D | A: two-way doors మీద over-analysis వల్ల వేగం పోతుంది. D: lock-in commitment ఎక్కువ rigor కోరుతుంది, తక్కువ కాదు |
| 14 | **B** | A, D | A complexity ఖర్చుని విస్మరిస్తుంది. D కూడా అతి-సాధారణీకరణ. సరైనది: **evidence తో** నిర్ణయం |
| 15 | **A** | C | "ఎవరూ ఎదురుచూడటం లేదు" అంటే latency **తక్కువ** ముఖ్యం. వేగం కోసం accuracy త్యాగం చేయడానికి కారణం కాదు |
| 16 | **D** | — | Generic benchmarks మీ task, మీ data, మీ constraints ని ప్రతిబింబించవు |

---

### ఈ topic లో తరచుగా వచ్చే Trap patterns 🪤

1. **"Model మార్చండి"**: ముందు profile చేయండి. Bottleneck ఎక్కడైనా ఉండొచ్చు.
2. **Per-call metrics**: Agentic systems లో end-to-end, per **successful** task చూడాలి.
3. **Average**: SLAs tail (p95/p99) మీద ఉంటాయి.
4. **"ఎక్కువ accuracy = మంచిది"**: Statistical significance, cost, latency తో కలిపి చూడాలి.
5. **"వేగం = మంచిది"**: Error cost, human review cost తో కలిపి చూడాలి.
6. **Streaming / Batch గందరగోళం**: Streaming perceived latency ని మాత్రమే తగ్గిస్తుంది, TTFT ని కాదు. Batch cost తగ్గిస్తుంది, latency పెంచుతుంది.
7. **Security ని trade-off చేయడం**: Constraints ఎప్పుడూ objectives కాదు.
8. **"సగం సరైన" options**: ఒక భాగం సరైనదే, ఇంకో భాగం constraint ని ఉల్లంఘిస్తుంది (Q9-C).
9. **Complexity ని ఉచితంగా భావించడం**: ప్రతి కొత్త model, router, cache కి maintenance ఖర్చు ఉంటుంది.
10. **Generic evidence**: Leaderboards, vendor claims మీ eval కి ప్రత్యామ్నాయం కాదు.

**ఒక్క ప్రశ్నతో trap పట్టుకోవడం:** *"ఈ option నిజమైన bottleneck ని, end-to-end outcome ని, అన్ని constraints ని పరిగణిస్తుందా? లేక ఒక్క metric ని మాత్రమే optimize చేస్తుందా?"*
