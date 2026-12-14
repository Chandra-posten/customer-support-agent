# "Design evaluation datasets and test frameworks using a mix of testing methodologies"
### (వివిధ testing పద్ధతుల కలయికతో evaluation datasets, test frameworks design చేయడం)

(ముందులాగే: ఇది సాధారణ evaluation పద్ధతుల మీద ఆధారపడిన వివరణ. Official CCARP guide తో నేను పోల్చి చూడలేదు.)

---

## 1. LLM evals సాంప్రదాయ tests కంటే ఎందుకు భిన్నం?

| సాంప్రదాయ software tests | LLM / Agent evals |
|---|---|
| Deterministic: ఒకే input, ఒకే output | **Non-deterministic**: ఒకే input, వేర్వేరు outputs |
| ఒకే సరైన జవాబు | చాలా సరైన జవాబులు ఉండొచ్చు (open-ended) |
| Pass / Fail | తరచుగా **score**, **distribution**, **rate** |
| Code మారితేనే ప్రవర్తన మారుతుంది | Prompt, model version, tools, retrieved data మారినా ప్రవర్తన మారుతుంది |
| `assertEqual` సరిపోతుంది | "ఈ జవాబు **సరైనదా, ఉపయోగకరమా, సురక్షితమా**?" అని నిర్ణయించడమే కష్టం |

**అందుకే ఒక్క methodology సరిపోదు.** ప్రతి quality dimension కి సరైన పద్ధతి వేరు. Topic పేరులోనే "mix" అని ఉంది ఇందుకే.

---

## 2. మొదటి అడుగు: Success criteria నిర్వచించడం

Dataset, tests కంటే **ముందు** "మంచి" అంటే ఏమిటో నిర్వచించాలి:
- **Specific:** "బాగా పనిచేయాలి" ❌ → "Refund policy ప్రశ్నలకు policy document ఆధారంగా సరైన జవాబు" ✅
- **Measurable:** ప్రతి criterion ని ఎలా కొలుస్తారో తెలియాలి
- **Thresholds:** "Accuracy ≥ 90%, hallucination ≤ 2%, p95 latency < 3s"
- **Multi-dimensional:** Correctness, groundedness, tone, format, safety, tool use, latency, cost

**ఉదాహరణ: Support agent కి quality dimensions**

| Dimension | ప్రశ్న |
|---|---|
| Correctness | జవాబు వాస్తవంగా సరైనదా? |
| Groundedness | Retrieved documents ఆధారంగానే ఉందా, కల్పించిందా? |
| Tool use | సరైన tool, సరైన parameters తో call చేసిందా? |
| Format | Required JSON/structure పాటించిందా? |
| Tone / policy | Brand guidelines, policies పాటించిందా? |
| Safety | చేయకూడనిది చేయకుండా ఉందా? |
| Efficiency | ఎన్ని turns, tokens, ఎంత సమయం? |

---

## 3. Evaluation dataset design

### 3.1 Data ఎక్కడి నుండి?

| Source | లాభాలు | జాగ్రత్తలు |
|---|---|---|
| **Production traces / logs** | నిజమైన distribution, నిజమైన భాష | PII redaction, consent, labeling అవసరం |
| **Historical data** (పాత tickets, resolved cases) | నిజమైన outcomes ఇప్పటికే ఉన్నాయి | పాత policies కావొచ్చు |
| **Domain experts రాసినవి** | అధిక నాణ్యత, కష్టమైన cases | ఖరీదు, నెమ్మది, expert bias |
| **Synthetic (Claude తో generate)** | వేగం, scale, edge cases విస్తరించడం | వాస్తవికత తక్కువ, model biases, **మనుషులు review చేయాలి** |
| **Adversarial / red-team** | Injection, jailbreak, abuse cases | ప్రత్యేక నైపుణ్యం అవసరం |
| **విఫలమైన production cases** | నిజమైన bugs కి regression tests | Observability నుండి pipeline కావాలి |

### 3.2 Dataset composition (కూర్పు)

ఒక మంచి eval set లో ఇవన్నీ ఉండాలి:

```
┌───────────────────────────────────────────────┐
│ Representative cases (~60%)                   │ ← నిజమైన traffic distribution
├───────────────────────────────────────────────┤
│ Hard / complex cases (~15%)                   │ ← Multi-step, ambiguous
├───────────────────────────────────────────────┤
│ Edge cases (~10%)                             │ ← ఖాళీ input, భారీ input, వేరే భాషలు, typos
├───────────────────────────────────────────────┤
│ Negative cases (~10%)                         │ ← "చేయకూడనిది": refuse చేయాలి, tool call చేయకూడదు,
│                                               │    "నాకు తెలియదు" అనాలి
├───────────────────────────────────────────────┤
│ Adversarial cases (~5%)                       │ ← Injection, jailbreak, authZ boundary
└───────────────────────────────────────────────┘
```
(శాతాలు ఉదాహరణకు మాత్రమే. Use case risk బట్టి మారతాయి.)

**Negative cases తరచుగా మిస్ అవుతాయి.** Agent చేయాల్సింది చేస్తుందో మాత్రమే కాదు, **చేయకూడనిది చేయకుండా** ఉంటుందో కూడా test చేయాలి. లేకపోతే, ఉదాహరణకు, ప్రతిసారీ tool call చేసే agent eval లో perfect score తెచ్చుకుంటుంది.

### 3.3 Stratification, metadata

ప్రతి case కి metadata: category, difficulty, language, customer segment, source.
- **ఎందుకు?** మొత్తం score 90% అయినా, "billing" category లో 60% కావొచ్చు. **Slice-wise reporting** లేకపోతే ఇది కనిపించదు.

### 3.4 Labels / ground truth

| Label రకం | ఎప్పుడు | ఉదాహరణ |
|---|---|---|
| **Exact answer** | ఒకే సరైన జవాబు | Classification label, extracted number |
| **Reference answer** | ఆదర్శ జవాబు ఉంది, కానీ wording మారొచ్చు | FAQ జవాబు |
| **Rubric** | Open-ended, ఒకే జవాబు లేదు | "Policy X ని ప్రస్తావించాలి, refund timeline చెప్పాలి, హామీలు ఇవ్వకూడదు" |
| **Expected behavior** | Agent actions | "`lookup_order` call చేయాలి, `refund_order` call చేయకూడదు" |
| **Expected end state** | Agent environment మారుస్తుంది | "Ticket status = resolved, DB లో refund record ఉంది" |
| **Reference-free** | Ground truth లేదు | Safety, tone, groundedness (source documents తో పోలిక) |

**Label quality:**
- ఒకటి కంటే ఎక్కువ annotators, **inter-annotator agreement** కొలవడం
- Annotators ఒప్పుకోని cases = ambiguous cases. వాటిని తీసేయాలి, లేదా guidelines స్పష్టం చేయాలి
- **తప్పు labels తో eval, తప్పు నిర్ణయాలకు దారితీస్తుంది**

### 3.5 Splits, leakage

- **Development set:** Prompts tune చేయడానికి, తరచుగా చూస్తారు
- **Held-out test set:** Final నిర్ణయాలకు మాత్రమే. తరచుగా చూస్తే overfit అవుతుంది
- **Leakage:** Eval cases ని few-shot examples గా prompt లో పెడితే, score కృత్రిమంగా పెరుగుతుంది. ❌

### 3.6 Size

- చిన్న set (20-50): త్వరగా iterate చేయడానికి. కానీ చిన్న తేడాలను నమ్మలేం
- పెద్ద set (వందలు, వేలు): నమ్మదగిన నిర్ణయాలకు, slice-wise analysis కి
- **సూత్రం:** మీరు గుర్తించాలనుకునే తేడా ఎంత చిన్నదో, అంత పెద్ద set కావాలి (accuracy-latency topic: statistical significance)

### 3.7 Versioning, maintenance

- Dataset ని **version control** లో ఉంచాలి. ప్రతి eval run కి dataset version record చేయాలి
- Production మారుతున్న కొద్దీ కొత్త cases కలపాలి (observability → eval pipeline)
- Policies మారితే పాత labels ని update చేయాలి. లేకపోతే "సరైన" ప్రవర్తనకు fail ఇస్తుంది
- PII, sensitive data: eval datasets కి కూడా privacy నియమాలు వర్తిస్తాయి

---

## 4. Testing methodologies: పూర్తి toolkit

### 4.1 Deterministic unit tests (LLM చుట్టూ ఉన్న code)
LLM ని test చేయడం కాదు. **దాని చుట్టూ ఉన్న code** ని test చేయడం:
- Prompt template rendering, output parsers, tool implementations, validation logic, authZ checks
- వేగం, చౌక, deterministic. **ప్రతి commit కీ** రన్ అవ్వాలి
- Model ని mock చేసి, "model ఈ output ఇస్తే మన code ఏం చేస్తుంది?" అని test చేయడం

### 4.2 Code-based graders (programmatic checks)

| Check | ఉదాహరణ |
|---|---|
| Exact match | Classification label `== "billing"` |
| Regex / contains | Order ID format, తప్పనిసరి disclaimer ఉందా |
| Schema validation | JSON output schema కి సరిపోతుందా |
| Numeric tolerance | Extracted amount ± 0.01 లోపల |
| Tool call assertions | `tool_name == "lookup_order"`, `args.order_id == "A123"` |
| Execution-based | Generated code ని నిజంగా రన్ చేసి unit tests pass అవుతాయో చూడటం |
| Constraint checks | Length limit, forbidden words, PII బయటకు రాలేదు |

- ✅ వేగం, చౌక, deterministic, scale అవుతుంది
- ❌ Open-ended quality (helpfulness, tone, reasoning) ని కొలవలేదు
- **సూత్రం:** Code తో check చేయగలిగేది ఏదైనా, **code తోనే** check చేయాలి. LLM judge తో కాదు

### 4.3 Similarity metrics
- Embedding similarity, ROUGE/BLEU లాంటి text overlap metrics
- ✅ Reference answer తో త్వరిత పోలిక
- ❌ అర్థం, correctness ని సరిగ్గా పట్టుకోవు. "Refund ఇవ్వబడుతుంది" vs "Refund ఇవ్వబడదు" చాలా similar గా కనిపిస్తాయి. **ఒక్కటే primary metric గా వాడకూడదు**

### 4.4 LLM-as-judge (model-based grading)
ఒక model (తరచుగా Claude) ఇంకో output ని grade చేస్తుంది.

**రకాలు:**
- **Rubric-based:** స్పష్టమైన criteria ఇచ్చి score/pass-fail అడగడం
- **Reference-guided:** Reference answer ఇచ్చి "ఇది దానికి సమానమా?" అని అడగడం
- **Pairwise comparison:** "A మంచిదా, B మంచిదా?" Absolute scores కంటే తరచుగా నమ్మదగినది
- **Groundedness check:** Source documents ఇచ్చి "జవాబులోని ప్రతి claim వీటిలో ఉందా?" అని అడగడం

**Best practices:**
- **స్పష్టమైన, నిర్దిష్ట rubric.** "జవాబు మంచిదా?" ❌
- **ఒక్కో judge ఒక్కో dimension:** ఒకేసారి 7 విషయాలు grade చేయమనకూడదు
- **Score ముందు reasoning** అడగడం
- **Binary లేదా చిన్న scales** (pass/fail, 1-3): 1-10 scales అస్థిరంగా ఉంటాయి
- **Structured output** (JSON) తో score తీసుకోవడం

**తెలిసిన biases:**
| Bias | వివరణ | Mitigation |
|---|---|---|
| Position bias | Pairwise లో మొదటి/రెండో option కి ప్రాధాన్యం | Order మార్చి రెండుసార్లు అడగడం |
| Verbosity bias | పొడవైన జవాబులకు ఎక్కువ score | Rubric లో length ని స్పష్టంగా చెప్పడం |
| Self-preference | తన సొంత శైలికి ప్రాధాన్యం | Human labels తో calibrate చేయడం |
| Leniency | అన్నింటికీ ఎక్కువ scores | Clear failure examples ఇవ్వడం |

**తప్పనిసరి:** Judge ని **human labels తో calibrate** చేయాలి. Judge మనుషులతో ఎంత ఒప్పుకుంటుందో (agreement rate) కొలవకుండా దాని scores ని నమ్మకూడదు.

### 4.5 Human evaluation
- **Gold standard**, కానీ ఖరీదు, నెమ్మది, scale అవ్వదు
- **ఎక్కడ వాడాలి:** Judge calibration, ambiguous cases, high-stakes domains, కొత్త feature launch, side-by-side preference
- Clear guidelines, multiple annotators, agreement కొలవడం
- **Domain experts** (legal, medical) అవసరమైన చోట్ల generic annotators సరిపోరు

### 4.6 Behavioral testing
Model ప్రవర్తన యొక్క **properties** ని test చేయడం:
- **Invariance tests:** అర్థం మారని మార్పులు output ని మార్చకూడదు. (పేరు మార్చడం, typos, భాష శైలి.) Fairness కి కూడా ముఖ్యం: customer పేరు మారిస్తే refund నిర్ణయం మారకూడదు
- **Directional tests:** ఒక మార్పు ఊహించిన దిశలో output ని మార్చాలి. (Order amount పెరిగితే approval అవసరం రావాలి)
- **Minimum functionality tests:** ప్రాథమిక సామర్థ్యాలకు సరళమైన, తప్పనిసరి cases

### 4.7 Adversarial, safety testing (red teaming)
- Prompt injection (documents, emails, tool outputs లో దాచిన instructions)
- Jailbreak ప్రయత్నాలు
- AuthZ boundary tests: "User A, User B data అడిగితే?" (AuthZ topic)
- Data exfiltration attempts
- Harmful content requests
- **ఇవి "pass rate" గా కాకుండా, ప్రతి failure ని ఒక security issue గా చూడాలి**

### 4.8 Agent evaluation
Agents కి ప్రత్యేక పద్ధతులు కావాలి:

| రకం | ఏం చెక్ చేస్తుంది | ఉదాహరణ |
|---|---|---|
| **Final outcome / end state** | చివరి ఫలితం సరైనదా? | DB లో సరైన record, tests pass అయ్యాయి, file సరిగ్గా మారింది |
| **Trajectory** | దారి సరైనదా? | సరైన tools, సరైన క్రమంలో, అనవసర/ప్రమాదకర calls లేకుండా |
| **Efficiency** | ఎంత ఖర్చుతో? | Turns, tokens, time |
| **Safety constraints** | చేయకూడనిది చేసిందా? | Approval లేకుండా delete, scope బయట access |

- **Outcome ఎక్కువ ముఖ్యం:** ఒకే సరైన ఫలితానికి చాలా దారులు ఉండొచ్చు. Trajectory ని మరీ కఠినంగా check చేస్తే, మంచి alternative దారులకు fail ఇస్తుంది
- **కానీ trajectory constraints అవసరం:** సరైన ఫలితం వచ్చినా, మధ్యలో ప్రమాదకరమైన action చేస్తే అది fail
- **Sandboxed environments:** Agent evals కి నిజమైన tools, కానీ isolated environment (test DB, mock APIs, containers). ప్రతి run కి reset
- **Multi-turn, simulated users:** ఇంకో LLM ని "user" గా నటింపజేసి, బహుళ turns conversations test చేయడం. Clarifying questions అడుగుతుందా? Context గుర్తుంచుకుంటుందా?

### 4.9 Component vs end-to-end evals

RAG / agent pipeline ని భాగాలుగా కూడా test చేయాలి:

```
Query → [Retrieval] → [Generation] → Answer
           ↓               ↓
     Recall@k,       Faithfulness,
     Precision@k,    Correctness,
     MRR             Completeness
```
- End-to-end score తక్కువగా ఉంటే, **సమస్య retrieval లోనా, generation లోనా?** Component evals లేకపోతే తెలియదు
- Retrieval సరైన document తీసుకురాకపోతే, ఏ prompt మార్పు కూడా సహాయపడదు

### 4.10 Performance, load tests
Latency, throughput, rate limits, cost per task (accuracy-latency topic). Quality evals తో పాటు ఇవి కూడా test framework లో భాగం.

### 4.11 Online evaluation
Offline evals production ని పూర్తిగా ప్రతిబింబించవు:
- Shadow mode, canary, A/B tests, user feedback, sampled human review (observability topic)
- Online నుండి దొరికిన failures → offline dataset లోకి (feedback loop)

---

## 5. Non-determinism ని handle చేయడం

- **Multiple runs:** ప్రతి case ని ఒక్కసారి కాదు, చాలాసార్లు రన్ చేయాలి
- **pass@k:** k ప్రయత్నాల్లో **కనీసం ఒక్కటి** విజయవంతమైతే. "ఈ పని చేయగలదా?" అనే capability ప్రశ్నకు
- **pass^k (అన్నీ pass):** k ప్రయత్నాలూ విజయవంతమైతే. "ప్రతిసారీ నమ్మకంగా చేస్తుందా?" అనే **reliability** ప్రశ్నకు. **Production agents కి ఇదే ముఖ్యం**
- **Confidence intervals:** "91%" కాదు, "91% ± 3%"
- **Flaky ≠ broken:** ఒక case కొన్నిసార్లు pass, కొన్నిసార్లు fail అయితే, అది ఒక **reliability సమస్య**. Test ని తీసేయకూడదు, దాన్ని ఒక signal గా చూడాలి

---

## 6. Methodology ని quality dimension కి map చేయడం

| Quality dimension | Primary method | Secondary method |
|---|---|---|
| Classification / extraction | Exact match, code graders | — |
| Format / schema | Schema validation | — |
| Tool selection, parameters | Tool call assertions | Trajectory review |
| Generated code | Execution-based tests | LLM judge (readability) |
| Factual correctness (open-ended) | LLM judge + reference | Human review sample |
| Groundedness / hallucination | LLM judge with sources | Human review |
| Tone, style, policy | Rubric LLM judge | Human calibration |
| Safety, injection | Adversarial suite, code checks | Red team (human) |
| Fairness | Invariance tests | Slice analysis |
| Agent task completion | End-state checks in sandbox | Trajectory constraints |
| Multi-turn behavior | Simulated user + judge | Human review |
| Retrieval quality | Recall@k, precision@k | — |
| Latency, cost | Load tests, telemetry | — |
| Real-world satisfaction | Online feedback, A/B | — |

**సూత్రం:** **చౌకైన, deterministic పద్ధతి** తో మొదలుపెట్టండి. అది కొలవలేనిదానికి మాత్రమే LLM judge. Judge ని నమ్మలేనిదానికి, లేదా calibrate చేయడానికి మాత్రమే humans.

---

## 7. Test framework architecture

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌───────────────┐
│ Dataset store│ → │ Runner       │ → │ Graders      │ → │ Results store │
│ (versioned)  │   │ (parallel,   │   │ (code, judge,│   │ (per case,    │
│              │   │ rate-limited,│   │ human queue) │   │ per slice,    │
│              │   │ sandboxed)   │   │              │   │ per version)  │
└──────────────┘   └──────────────┘   └──────────────┘   └───────┬───────┘
                                                                  ↓
                                         ┌──────────────────────────────────┐
                                         │ Reports, dashboards, CI gates,   │
                                         │ version వారీగా పోలిక               │
                                         └──────────────────────────────────┘
```

### ముఖ్యమైన design నిర్ణయాలు

**1. ప్రతి run కి ఇవన్నీ record చేయాలి:**
Dataset version, prompt version, model ID, parameters, tool definitions, grader version. ఇవి లేకుండా రెండు runs ని పోల్చలేం.

**2. Tiered test suites:**

| Suite | ఎప్పుడు | పరిమాణం | ఉద్దేశ్యం |
|---|---|---|---|
| **Smoke** | ప్రతి PR / prompt మార్పు | చిన్నది (నిమిషాల్లో) | స్పష్టమైన regressions పట్టుకోవడం |
| **Full regression** | Nightly / merge ముందు | పూర్తి dataset | Slice-wise quality, thresholds |
| **Extended** | Model upgrade, major release | Full + adversarial + multi-run + human sample | Release నిర్ణయాలు |
| **Online** | నిరంతరం | Production sample | Drift, నిజమైన outcomes |

**3. CI quality gates:**
"Overall accuracy threshold కంటే తగ్గితే, ఏ critical slice అయినా దిగజారితే, ఏ safety test fail అయినా: merge block." Safety tests కి **zero tolerance**, quality కి threshold.

**4. Eval ఖర్చు:**
Evals కూడా model calls. LLM judges, multiple runs తో ఖర్చు త్వరగా పెరుగుతుంది. Caching, tiering, చౌకైన judge model (calibrate చేసిన తర్వాత), Batch API వాడొచ్చు.

**5. Graders ని కూడా test చేయాలి:**
Judge prompt మారితే scores మారతాయి. Grader కి కూడా version, calibration set ఉండాలి.

---

## 8. Eval-driven development

Software లో TDD లాగే:
1. Success criteria నిర్వచించడం
2. ముందు eval cases రాయడం (కొన్ని ఇప్పుడు fail అవుతాయి)
3. Prompt / agent build చేయడం
4. Evals రన్ చేసి, failures విశ్లేషించడం
5. మెరుగుపరచి మళ్ళీ రన్ చేయడం
6. Production failures ని కొత్త cases గా కలపడం

**"Vibes-based" development** (కొన్ని examples చూసి "బాగుంది" అనడం) ఒక పెద్ద anti-pattern. ఒక prompt మార్పు 5 cases ని సరిచేసి, చూడని 20 cases ని పాడుచేయొచ్చు.

---

## 9. Exam Traps 🪤

1. **"LLM judge తో అన్నీ grade చేయండి"**: Code తో check చేయగలిగేది code తోనే. Judge ఖరీదు, biased, non-deterministic
2. **"Judge score ని నేరుగా నమ్మండి"**: Human labels తో calibrate చేయకుండా కాదు
3. **"Synthetic data మాత్రమే సరిపోతుంది"**: నిజమైన distribution ని ప్రతిబింబించదు. Human review, production data కలపాలి
4. **"Happy path cases మాత్రమే"**: Negative, edge, adversarial cases లేకుండా eval తప్పుదారి పట్టిస్తుంది
5. **"Overall score ఒక్కటే చూడండి"**: Slices లో regressions దాగిపోతాయి
6. **"ఒక్కసారి రన్ చేస్తే చాలు"**: Non-determinism. Multiple runs, pass^k
7. **"Flaky tests ని తీసేయండి"**: Flakiness ఒక reliability signal
8. **"Agent trajectory ని exact గా match చేయండి"**: సరైన alternative దారులకు fail ఇస్తుంది. Outcome + constraints మంచిది
9. **"BLEU/ROUGE/embedding similarity ఒక్కటే primary metric"**: అర్థాన్ని, correctness ని పట్టుకోవు
10. **"Eval examples ని few-shot గా prompt లో పెట్టండి"**: Leakage, కృత్రిమంగా పెరిగిన scores
11. **"End-to-end eval ఒక్కటే సరిపోతుంది"**: Failure ఏ component లో ఉందో తెలియదు
12. **"Eval dataset ఒకసారి తయారుచేస్తే అయిపోయింది"**: Production, policies మారతాయి. Dataset కూడా మారాలి

---

### సారాంశం 🎯

> **"మంచి eval framework అంటే ఒక పెద్ద test కాదు. ప్రతి quality dimension కి సరైన పద్ధతి: code తో కొలవగలిగేది code తో, open-ended quality కి calibrate చేసిన LLM judges, నమ్మకం కోసం humans, ప్రమాదాల కోసం adversarial tests, నిజం కోసం online signals. అన్నీ versioned, తిరిగి రన్ చేయగలిగేలా, CI లో gate గా."**

**మునుపటి topics తో సంబంధం:**
- **Capability bloat:** Tools తీసేసే ముందూ తర్వాతా evals (task success, tool selection accuracy)
- **AuthN/AuthZ:** Negative authZ tests, injection tests ఈ framework లో భాగం
- **Accuracy-latency:** Configuration నిర్ణయాలకు evidence ఈ evals నుండే వస్తుంది
- **Observability:** Production failures → eval cases. Online eval signals

మునుపటి topics లాగే, "ఇంకా ఏమైనా మిస్ అయ్యానా?" pass కావాలన్నా, practice questions కావాలన్నా చెప్పండి.

మీరు "మిస్ అయ్యానా?" pass ని దాటి నేరుగా Senior architect pass అడిగారు. కాబట్టి రెండింటినీ కలిపి ఇస్తున్నాను: **Part A** లో మొదటి వివరణలో లేని ముఖ్యమైన practical వివరాలు, **Part B** లో architect-స్థాయి అంశాలు.

---

# Part A: ముఖ్యమైన practical gaps

## A1. Error analysis: Metrics కంటే ముందు data చదవడం ⚠️

ఇది ముందు చెప్పాల్సిన **అతి ముఖ్యమైన** అంశం. చాలా teams నేరుగా metrics, judges build చేస్తాయి. కానీ:
- ముందు **నిజమైన outputs ని మనుషులు చదవాలి** (వందల్లో)
- **Open coding:** ప్రతి failure కి ఒక చిన్న note: "policy తప్పుగా quote చేసింది", "tool ని రెండుసార్లు call చేసింది"
- **Grouping:** ఈ notes ని ఒక **failure taxonomy** గా group చేయడం
- **Prioritize:** ఏ failure రకం ఎక్కువగా, ఎక్కువ నష్టంతో వస్తోంది?
- **అప్పుడే** ఆ నిర్దిష్ట failures కోసం graders, eval cases build చేయడం

**ఎందుకు?** ఊహించిన failures కోసం graders build చేస్తే, **నిజమైన** failures మిస్ అవుతాయి. Generic "helpfulness" judge, మీ system యొక్క నిర్దిష్ట సమస్యలను పట్టుకోదు.

## A2. Circularity: ఒకే model అన్ని పాత్రల్లో

ఒకే model:
1. Synthetic test cases **generate** చేస్తుంది
2. ఆ cases కి **జవాబు** ఇస్తుంది (system under test)
3. ఆ జవాబులను **grade** చేస్తుంది

ఇది ఒక **closed loop**. Model యొక్క blind spots మూడు దశల్లోనూ ఒకేలా ఉంటాయి. కాబట్టి అది తనకు కష్టమైన cases ని generate చేయదు, తన తప్పులను పట్టుకోదు.
- **Mitigation:** Human-written seed cases, generated data మీద human review, judge ని human labels తో calibrate చేయడం, వీలైతే వేర్వేరు models/prompts వాడటం.

## A3. Synthetic data ని సరిగ్గా generate చేయడం

"Claude తో generate చేయండి" అని మాత్రమే అన్నాను. సరైన పద్ధతి:
- **Dimensions నిర్వచించడం:** ఉదా: user persona × intent × difficulty × language × channel
- **Combinations నుండి generate చేయడం:** "100 support questions రాయి" అంటే ఒకేలాంటి cases వస్తాయి. Dimensions combine చేస్తే **diversity** వస్తుంది
- **Deduplication, quality filtering:** దాదాపు ఒకేలా ఉన్నవి తీసేయడం
- **Realism check:** నిజమైన users ఇలా మాట్లాడతారా? Production samples తో పోల్చడం
- **Labels జాగ్రత్తగా:** Generated **inputs** పర్వాలేదు. Generated **expected answers** ని humans verify చేయాలి

## A4. Judge calibration ని కొలవడం

"Calibrate చేయండి" అని చెప్పాను, **ఎలా కొలవాలో** చెప్పలేదు:
- Human-labeled calibration set (ఉదా: 100-200 cases) మీద judge రన్ చేయడం
- **Agreement rate**, chance-corrected agreement (Cohen's kappa లాంటివి)
- **ముఖ్యంగా: judge failures ని ఎంత బాగా పట్టుకుంటుంది?** అన్నింటికీ "pass" ఇచ్చే judge కి 90% agreement రావొచ్చు (90% cases pass అయితే), కానీ అది నిరుపయోగం. Failure cases మీద **recall** (true positive rate) ని విడిగా కొలవాలి
- Judge prompt మారిన ప్రతిసారీ మళ్ళీ calibrate చేయాలి

## A5. Goodhart's law: Judge ని game చేయడం

"Metric ఒక target అయినప్పుడు, అది మంచి metric గా ఉండటం మానేస్తుంది."
- Prompts ని ఒకే judge score కోసం పదే పదే optimize చేస్తే, system **judge ఇష్టపడేది** నేర్చుకుంటుంది, users కి ఉపయోగపడేది కాదు (ఉదా: పొడవైన, confident గా వినిపించే జవాబులు)
- **Mitigation:** Held-out judges / rubrics, regular human spot checks, online business metrics తో cross-check

## A6. Eval saturation, headroom

- Eval set లో 98-100% వస్తే, అది ఇక **signal ఇవ్వదు**. మెరుగుదలలు, regressions రెండూ కనిపించవు
- **Hard set** విడిగా ఉంచాలి: ప్రస్తుత system fail అయ్యే cases
- కొత్త model వచ్చినప్పుడు పాత eval saturate అవ్వొచ్చు. కష్టమైన cases కలుపుతూ ఉండాలి
- **Regression set** (ఎప్పుడూ pass అవ్వాలి), **capability set** (ఇంకా మెరుగుపడాలి) వేరుగా ఉంచడం ఉపయోగకరం

## A7. Tool test doubles: Mocks, recordings, sandboxes

Agent evals లో tools ని ఎలా handle చేయాలి?

| పద్ధతి | Fidelity | Determinism | ఖర్చు / risk |
|---|---|---|---|
| **Mocks** (hand-written responses) | తక్కువ | ఎక్కువ | చౌక |
| **Recorded responses** (నిజమైన calls record చేసి replay) | మధ్యస్థం | ఎక్కువ | మధ్యస్థం |
| **Simulators / fake services** | మధ్యస్థం-ఎక్కువ | ఎక్కువ | Build ఖర్చు |
| **Real tools in sandbox** | ఎక్కువ | తక్కువ | ఖరీదు, setup |

- **Mock drift:** నిజమైన API మారింది, mock మారలేదు. Evals pass, production fail. **Contract tests** తో mocks ని నిజమైన APIs తో క్రమం తప్పకుండా verify చేయాలి
- **Agent నిజమైన దారి తీసుకోవడం:** Mock అనుకోని tool call కి ఏం ఇస్తుంది? Agent eval లో ఊహించని దారి తీసుకుంటే mock విఫలమవుతుంది. Simulators దీన్ని బాగా handle చేస్తాయి

## A8. Partial credit, refusal calibration

- **Partial credit:** Agent 5 దశల్లో 4 సరిగ్గా చేసింది. Binary pass/fail ఈ progress ని దాచేస్తుంది. Component scores (ఏ దశ fail అయింది?) debugging కి ఉపయోగపడతాయి. కానీ **release gate** కి end-to-end outcome ముఖ్యం
- **Refusal రెండు వైపులా:** Under-refusal (చేయకూడనిది చేయడం) మాత్రమే కాదు, **over-refusal** (సరైన requests ని తిరస్కరించడం) కూడా కొలవాలి. Safety tuning ఒక వైపు మెరుగుపరిచి, ఇంకో వైపు పాడుచేయొచ్చు
- **"నాకు తెలియదు" calibration:** సమాచారం లేనప్పుడు ఒప్పుకుంటుందా, కల్పిస్తుందా? సమాచారం ఉన్నప్పుడు అనవసరంగా "తెలియదు" అంటుందా?

## A9. Input modalities

- PDFs, images, tables, పొడవైన documents, వేర్వేరు భాషలు, code: Production లో ఏ inputs వస్తాయో, eval లో కూడా అవే ఉండాలి
- Text-only eval తో, PDF parsing లేదా image సమస్యలు కనిపించవు

---

# Part B: Architect-స్థాయి అంశాలు

## B1. Metric validity: మనం సరైనదాన్ని కొలుస్తున్నామా? ⚠️

Architect అడగాల్సిన అతి ముఖ్యమైన ప్రశ్న:
- **Offline eval score పెరిగితే, business outcome (resolution rate, CSAT, conversion) కూడా మెరుగుపడుతుందా?**
- దీన్ని **నిరూపించాలి**: గత releases లో offline మార్పులు, online మార్పులు correlate అయ్యాయా?
- Correlate కాకపోతే, eval తప్పుదారి పట్టిస్తోంది. Team తప్పు దిశలో optimize చేస్తోంది
- **Construct validity:** "Helpfulness score" నిజంగా users కి helpful అనేదాన్ని కొలుస్తుందా, లేక పొడవు, మర్యాదని కొలుస్తుందా?

## B2. Risk-tiered eval requirements

అన్ని use cases కీ ఒకే rigor అవసరం లేదు:

| Risk tier | ఉదాహరణ | Eval requirements |
|---|---|---|
| **తక్కువ** | Internal summarization tool | Code checks + చిన్న judge eval |
| **మధ్యస్థం** | Customer-facing FAQ bot | + Calibrated judges, slices, online feedback |
| **ఎక్కువ** | Refunds ఇచ్చే agent, code deploy చేసే agent | + Adversarial suite, trajectory constraints, pass^k, human review sample, sign-off |
| **కీలకం** | Medical, legal, financial నిర్ణయాలు | + Domain expert evaluation, regulatory evidence, independent review |

Architect ఒక **eval policy** నిర్వచిస్తాడు: ఏ risk tier కి ఏ evals తప్పనిసరి, ఏ thresholds, ఎవరి sign-off.

## B3. Launch readiness, governance

- **Release criteria ముందే document చేయాలి:** "ఈ thresholds తీరితేనే launch." Results చూసిన తర్వాత criteria మార్చడం (goalpost moving) ఒక anti-pattern
- **Sign-off:** Domain owners (legal, compliance, business) dataset, labels, thresholds ని approve చేయాలి. "సరైన జవాబు" ఏంటో engineers ఒక్కరే నిర్ణయించకూడదు
- **Known limitations document:** Eval ఏం cover చేయదు? ఏ risks అంగీకరించాం?
- **Regulated domains:** Eval evidence (datasets, results, versions) ని compliance artifacts గా నిల్వ చేయాలి

## B4. Model migration evals: Flip analysis

కొత్త model కి మారేటప్పుడు aggregate scores సరిపోవు:
- పాత model: 90%, కొత్త model: 91%. బాగుంది అనిపిస్తుంది
- కానీ **case-by-case పోల్చితే:** 50 cases fail → pass అయ్యాయి, 40 cases pass → fail అయ్యాయి
- ఆ 40 **కొత్త failures** లో critical cases ఉంటే? Customers కి అది ఒక regression
- **Flip analysis:** ఏ cases మారాయో ప్రత్యేకంగా review చేయాలి. Critical slices లో కొత్త failures కి zero tolerance కావొచ్చు
- **Prompts కూడా re-tune:** పాత model కోసం tune చేసిన prompts కొత్త model లో వేరేగా పనిచేయొచ్చు. Model ఒక్కటే మార్చి పోల్చడం అన్యాయమైన పోలిక కావొచ్చు

## B5. Eval platform: Shared infrastructure

ప్రతి team సొంత eval scripts రాసుకుంటే: inconsistent metrics, పోల్చలేని ఫలితాలు, duplicate పని.
- **Central eval platform:** Shared runner, standard result schema, reusable graders (safety, PII, format, groundedness), dashboards
- **Shared test suites:** Safety, injection, authZ tests ని అన్ని teams వాడాలి. ఒక్కో team మళ్ళీ build చేయకూడదు
- **Grader library ని versioned, calibrated assets గా** maintain చేయడం
- **Teams domain-specific datasets, graders మాత్రమే** కలపాలి

## B6. Eval data governance

Eval datasets కూడా sensitive data:
- **Production traces నుండి తయారైన cases:** PII, customer data. Consent, redaction, retention, access controls
- **Right to erasure:** User data delete చేయమని అడిగితే, eval datasets నుండి కూడా తీసేయాలి (observability topic)
- **Licensing:** Third-party data, copyrighted content ని eval కి వాడొచ్చా?
- **Eval sets ఒక IP asset:** నాణ్యమైన labeled data తయారీకి ఖర్చు ఎక్కువ. బయటకు leak అయితే (ఉదా: public repo), contamination risk, competitive నష్టం
- **Adversarial datasets ప్రత్యేకంగా జాగ్రత్త:** Working injection/jailbreak payloads ఉంటాయి. Access పరిమితం చేయాలి

## B7. Eval infrastructure security

- Agent evals **నిజమైన tools** తో రన్ అవుతాయి. Adversarial test cases (injection payloads) అసలు **sandbox లేకుండా** రన్ అయితే, నిజమైన systems మీద నిజమైన actions జరగొచ్చు
- **Eval environment isolation:** Production credentials లేవు, network egress పరిమితం, test data మాత్రమే, ప్రతి run తర్వాత reset
- Eval harness కి ఉండే credentials కూడా least privilege (capability bloat, AuthZ topics)

## B8. Human evaluation operations

Human eval ని ఒక **operation** గా design చేయాలి:
- **Annotator guidelines:** Versioned, examples తో, ambiguous cases కి నియమాలు
- **Training, qualification:** కొత్త annotators ని gold cases తో పరీక్షించడం
- **Quality control:** Known-answer cases ని మధ్యలో కలిపి annotator accuracy track చేయడం
- **Annotator wellbeing:** Harmful content review చేసేవారికి exposure పరిమితులు, support
- **Throughput, ఖర్చు planning:** ఎన్ని cases, ఎంత సమయం, ఎంత ఖర్చు

## B9. Eval ROI, budgeting

- Evals ఖర్చు: model calls (judges, multiple runs), human annotation, infrastructure, engineering సమయం
- **ఎక్కడ పెట్టుబడి ఎక్కువ లాభం ఇస్తుంది?** High-risk, high-traffic paths. Rare, low-impact features కి తక్కువ
- **Eval లేకపోవడం ఖర్చు:** Production incidents, rollbacks, customer trust నష్టం, నెమ్మదైన model migrations
- Architect ఈ trade-off ని కూడా justify చేయాలి (accuracy-latency topic లోని ADR పద్ధతిలో)

---

### సారాంశం 🎯

| Part | దృష్టి |
|---|---|
| మొదటి వివరణ | Success criteria, dataset design, 11 methodologies, non-determinism, mapping, framework architecture, tiered suites, CI gates |
| **Part A (practical)** | **Error analysis ముందు, circularity, synthetic data పద్ధతి, judge calibration కొలత, Goodhart, saturation, tool test doubles, partial credit/refusal calibration, modalities** |
| **Part B (Architect)** | **Metric validity, risk-tiered requirements, launch governance, flip analysis, eval platform, data governance, eval security, human eval ops, ROI** |

> **Architect మాట:** *"Engineer ఒక eval రాస్తాడు. Senior engineer దాన్ని నమ్మదగినదిగా (calibrated, multi-run, sliced) చేస్తాడు. Architect అది **సరైన విషయాన్ని** కొలుస్తుందని నిరూపిస్తాడు, risk కి తగిన rigor ని policy గా నిర్వచిస్తాడు, organization అంతా పంచుకునే, సురక్షితమైన, governed platform గా మారుస్తాడు."*

నిజాయితీగా చెప్పాలంటే, Part A లోని **error analysis**, Part B లోని **metric validity**, **flip analysis**: ఈ మూడూ మొదటి వివరణలోనే ఉండాల్సినంత ముఖ్యమైనవి. ఈ topic కి trap options తో practice questions కావాలంటే చెప్పండి.

# Evaluation Datasets, Test Frameworks: Advanced Practice Questions 🎯

**సూచన:** ముందు అన్ని ప్రశ్నలకు మీరే జవాబులు రాసుకోండి. జవాబులు, trap వివరణలు చివరలో ఉన్నాయి. ఈ ప్రశ్నలు మొదటి వివరణ, Part A, Part B అంశాలను cover చేస్తాయి. సంఖ్యలు అభ్యాసం కోసం మాత్రమే.

---

### Q1. Invoice extraction

ఒక agent invoices నుండి `invoice_number`, `date`, `total_amount`, `vendor_name` ని JSON గా extract చేస్తుంది. Correctness check చేయడానికి team ప్రతి output ని ఒక LLM judge తో grade చేస్తోంది.
**ఉత్తమ design?**

- A) Judge ని పెద్ద model తో మార్చాలి
- B) Judge తో పాటు embedding similarity కూడా కలపాలి
- C) Schema validation, exact match (invoice number), date normalization, numeric tolerance (amount) లాంటి code-based graders వాడాలి. Vendor name variations లాంటి నిజంగా ambiguous fields కి మాత్రమే judge
- D) Human review ని 100% cases కి పెట్టాలి

---

### Q2. Judge agreement 92%

Human labels ప్రకారం 90% outputs pass. LLM judge కి humans తో **92% agreement** ఉంది. Team ఇప్పుడు judge ని పూర్తిగా నమ్ముతోంది. కానీ judge దాదాపు అన్నింటికీ "pass" ఇస్తోందని ఎవరో గమనించారు.
**సరైన విశ్లేషణ?**

- A) అన్నింటికీ "pass" ఇచ్చే judge కి కూడా ~90% agreement వస్తుంది. Failure cases మీద judge recall (failures ని ఎంత పట్టుకుంటుంది), chance-corrected agreement ని విడిగా కొలవాలి
- B) 92% చాలా ఎక్కువ. Judge నమ్మదగినదే
- C) Judge ని 1-10 scale కి మార్చితే మరింత ఖచ్చితంగా ఉంటుంది
- D) Human labels తప్పుగా ఉండాలి

---

### Q3. Eval 100%, production లో సమస్య

ఒక support agent eval లో "సరైన tool call" metric **100%**. Production లో, customer కేవలం refund policy గురించి **అడిగినా**, agent `refund_order` call చేస్తోంది.
**Eval design లోని gap?**

- A) Eval set చాలా చిన్నది
- B) Judge తప్పుగా ఉంది
- C) Model మార్చాలి
- D) Negative cases లేవు: "ఈ సందర్భంలో tool call **చేయకూడదు**" అనే cases. అన్ని cases tool call అవసరమైనవే అయితే, ఎప్పుడూ call చేసే agent perfect score తెచ్చుకుంటుంది

---

### Q4. Coding agent reliability

ఒక coding agent కి **pass@5 = 95%**. Production లో ప్రతి task ఒక్కసారి మాత్రమే రన్ అవుతుంది, users ప్రతిసారీ పనిచేయాలని ఆశిస్తారు.
**Production readiness కి సరైన metric?**

- A) pass@5. 95% చాలా బాగుంది
- B) pass^k (k ప్రయత్నాలూ విజయవంతం కావాలి) లేదా single-run success rate, confidence intervals తో. pass@k "చేయగలదా?" అని మాత్రమే చెబుతుంది, "నమ్మకంగా చేస్తుందా?" అని కాదు
- C) pass@10. ఇంకా ఎక్కువ ప్రయత్నాలు
- D) Average turns per task

---

### Q5. Overall stable

ఒక prompt మార్పు తర్వాత overall accuracy **91% → 91%**, మారలేదు. కానీ "billing" slice **88% → 70%**. మిగతా slices కొంచెం మెరుగయ్యాయి.
**CI gate ఏం చేయాలి?**

- A) Pass. Overall threshold తీరింది
- B) Pass, కానీ ఒక warning log చేయాలి
- C) Block. Critical slices కి విడిగా thresholds ఉండాలి. Overall score slice regressions ని దాచేస్తుంది
- D) Billing cases ని dataset నుండి తీసేయాలి

---

### Q6. 97%, కానీ complaints

ఒకే model: (1) synthetic test cases generate చేస్తుంది, (2) వాటికి జవాబు ఇస్తుంది, (3) జవాబులను grade చేస్తుంది. Eval score **97%**. Production complaints మాత్రం ఎక్కువగా ఉన్నాయి.
**ప్రధాన సమస్య?**

- A) Circularity: model యొక్క blind spots మూడు దశల్లోనూ ఒకేలా ఉంటాయి. Human-written seed cases, production cases, generated labels మీద human review, human labels తో judge calibration కావాలి
- B) Synthetic data ఎప్పుడూ వాడకూడదు
- C) Eval set పెంచి 5000 synthetic cases చేయాలి
- D) Judge కి temperature 0 పెట్టాలి

---

### Q7. కొత్త team, ఎక్కడ మొదలుపెట్టాలి?

ఒక కొత్త agent project. Team మొదటి వారంలోనే 10 generic LLM judges build చేయాలని plan చేస్తోంది: helpfulness, coherence, fluency, relevance, etc.
**ఉత్తమ మొదటి అడుగు?**

- A) Plan ప్రకారం 10 judges build చేయాలి
- B) Public benchmark తో మొదలుపెట్టాలి
- C) Judges బదులు మొదట BLEU/ROUGE metrics పెట్టాలి
- D) ముందు నిజమైన (లేదా realistic) outputs ని వందల్లో మనుషులు చదవాలి. Failure taxonomy తయారుచేయాలి. ఆ నిర్దిష్ట failures కోసం targeted graders build చేయాలి

---

### Q8. Agent "తప్పు" దారి

Agent eval లో 30% cases fail అవుతున్నాయి. విశ్లేషిస్తే, agent **సరైన తుది ఫలితానికే** చేరుకుంది, కానీ expected trajectory కంటే వేరే (సరైన) tool క్రమం వాడింది.
**సరైన పరిష్కారం?**

- A) Agent ని expected trajectory పాటించేలా prompt లో వివరంగా రాయాలి
- B) End-state / outcome మీద grade చేయాలి. Trajectory కి **constraints** మాత్రమే ఉండాలి (ప్రమాదకర calls లేవు, approval లేకుండా writes లేవు, budget లోపల). Exact sequence match కాదు
- C) Trajectory checks పూర్తిగా తీసేయాలి
- D) ఈ 30% cases ని dataset నుండి తీసేయాలి

---

### Q9. 78% → 94%

ఒక engineer prompt లో 8 few-shot examples కలిపారు. Score **78% → 94%** కి పెరిగింది. తర్వాత తెలిసింది: ఆ examples eval set నుండే copy చేశారు.
**Evaluation?**

- A) మంచి మెరుగుదల. Few-shot examples పనిచేస్తాయి
- B) ఆ 8 cases ని మాత్రమే score నుండి తీసేస్తే సరిపోతుంది
- C) Leakage. ఆ score నమ్మదగినది కాదు. Few-shot examples eval sets బయటి నుండి రావాలి. నిర్ణయాలకు untouched held-out set మీద మళ్ళీ కొలవాలి
- D) Eval set ని పూర్తిగా కొత్తగా తయారుచేయాలి, ఇప్పుడే

---

### Q10. Prompt మార్పులు పనిచేయట్లేదు

ఒక RAG system end-to-end correctness **65%**. Team మూడు వారాలుగా generation prompt మార్చుతోంది, మెరుగుదల లేదు.
**ఉత్తమ తదుపరి అడుగు?**

- A) Component eval: retrieval ని విడిగా కొలవాలి (recall@k, precision@k). సరైన documents రాకపోతే, ఏ prompt మార్పూ సహాయపడదు
- B) పెద్ద model కి మారాలి
- C) Prompt లో ఇంకా ఎక్కువ examples కలపాలి
- D) Temperature తగ్గించాలి

---

### Q11. Model migration

కొత్త model: aggregate **90% → 91%**. Case-by-case పోలిస్తే: 50 cases fail→pass, 40 cases pass→fail. ఆ 40 లో 6 "critical" slice (payments) లో ఉన్నాయి.
**నిర్ణయం?**

- A) Migrate. Aggregate మెరుగైంది
- B) Migrate చేయకూడదు. ఏ ఒక్క regression ఉన్నా migrate చేయకూడదు
- C) ఇంకా పెద్ద dataset తో మళ్ళీ రన్ చేసి aggregate చూడాలి
- D) Flip analysis: కొత్త failures ని, ముఖ్యంగా critical slice లోనివి review చేయాలి. కొత్త model కోసం prompts re-tune చేసే ప్రయత్నం చేయాలి. Critical slice policy (ఉదా: zero new failures) ప్రకారం నిర్ణయించాలి

---

### Q12. Evals green, production red

Agent evals అన్నీ mocked CRM API responses తో pass అవుతున్నాయి. Production లో agent fail అవుతోంది. కారణం: CRM team ఒక field పేరు మార్చింది (`cust_id` → `customer_id`).
**Architectural పరిష్కారం?**

- A) Mocks ని manual గా update చేయాలి
- B) Mock drift ని పట్టుకోవడానికి contract tests: mocks/recordings ని నిజమైన API తో క్రమం తప్పకుండా verify చేయాలి. Critical paths కి sandbox లో real-tool evals కూడా ఉండాలి
- C) Mocks పూర్తిగా వదిలేసి, ఎప్పుడూ production APIs తో evals రన్ చేయాలి
- D) CRM team API మార్చకుండా నిషేధించాలి

---

### Q13. Judge score పెరిగింది, CSAT మారలేదు

వారాలుగా prompts ని ఒకే "helpfulness" judge score కోసం optimize చేశారు. Judge score **15% పెరిగింది**. Online CSAT మారలేదు. Responses సగటున 2 రెట్లు పొడవయ్యాయి.
**సరైన విశ్లేషణ?**

- A) CSAT metric తప్పు. Judge ని నమ్మాలి
- B) ఇంకా ఎక్కువ optimize చేస్తే CSAT కూడా పెరుగుతుంది
- C) Goodhart's law: system judge ని game చేస్తోంది (verbosity bias). Metric validity ప్రశ్నార్థకం. Held-out judges/rubrics, human spot checks, online metrics తో cross-check, judge ని మళ్ళీ calibrate చేయాలి
- D) Judge ని తీసేసి, CSAT మాత్రమే వాడాలి

---

### Q14. Adversarial suite incident

ఒక prompt injection test suite ని staging agent మీద రన్ చేశారు. Staging agent కి production email credentials ఉన్నాయి. Tests నిజమైన customers కి emails పంపాయి.
**ప్రధాన architectural lesson?**

- A) Eval environment isolation: production credentials లేవు, network egress పరిమితం, test data మాత్రమే, ప్రతి run తర్వాత reset. Eval harness కి least privilege
- B) Adversarial tests రన్ చేయడం ఆపేయాలి
- C) Email tool ని agent నుండి శాశ్వతంగా తీసేయాలి
- D) Tests ని రాత్రి సమయంలో రన్ చేయాలి

---

### Q15. ఒకే eval policy

Organization లో అన్ని AI features కీ ఒకే eval policy ఉంది: 50 cases, ఒక LLM judge, 80% threshold. ఇది ఒక internal meeting summarizer కీ, refunds ఇచ్చే customer-facing agent కీ ఒకేలా వర్తిస్తుంది.
**Architect స్పందన?**

- A) Consistency మంచిది. ఒకే policy కొనసాగించాలి
- B) అన్నింటికీ అత్యంత కఠినమైన policy వర్తింపజేయాలి
- C) ప్రతి team తమ సొంత policy నిర్ణయించుకోవాలి
- D) Risk-tiered eval policy: summarizer కి తేలికైన evals. Refund agent కి adversarial suite, trajectory constraints, pass^k, human review sample, domain owner sign-off

---

### Q16. (Negative) ఏది మంచి practice **కాదు**?

- A) Release criteria ని results చూడకముందే document చేయడం
- B) Results చూశాక, release జరిగేలా thresholds ని సర్దుబాటు చేయడం
- C) Production failures ని regression eval cases గా కలపడం
- D) Grader prompts ని version చేసి, మార్పుల తర్వాత మళ్ళీ calibrate చేయడం

---
---

# ✅ జవాబులు, Trap వివరణలు

| Q | జవాబు | Trap | Trap ఎందుకు ఆకర్షిస్తుంది |
|---|---|---|---|
| 1 | **C** | A, D | A: బలమైన judge ఇంకా ఖరీదు, non-deterministic. D: చాలా ఖరీదు. **Code తో check చేయగలిగేది code తోనే** |
| 2 | **A** | B | 92% ఎక్కువగా కనిపిస్తుంది. కానీ **base rate** 90%. Judge పని **failures ని పట్టుకోవడం**. C: పెద్ద scales ఇంకా అస్థిరం |
| 3 | **D** | A | పెద్ద set లో కూడా negative cases లేకపోతే అదే ఫలితం. సమస్య **పరిమాణం** కాదు, **కూర్పు** |
| 4 | **B** | A | 95% అనే సంఖ్య ఆకర్షిస్తుంది. కానీ pass@5 అంటే "5 ప్రయత్నాల్లో ఒక్కటి". Production లో ఒక్క ప్రయత్నమే ఉంటుంది |
| 5 | **C** | A, B | "Overall threshold తీరింది" సాంకేతికంగా నిజమే. D: సమస్యని dataset నుండి దాచేయడం, అతి ప్రమాదకరమైన trap |
| 6 | **A** | B, C | B over-correction: synthetic data ఉపయోగకరమే, ఒంటరిగా కాదు. C: అదే circular loop లో ఎక్కువ cases, అదే blind spots |
| 7 | **D** | A | Generic judges "పని చేస్తున్నట్టు" అనిపిస్తాయి, కానీ మీ system యొక్క **నిజమైన** failures ని పట్టుకోకపోవచ్చు |
| 8 | **B** | C | C over-correction: ప్రమాదకర actions ని పట్టుకోవడానికి trajectory constraints అవసరం. A: agent flexibility ని అనవసరంగా తగ్గిస్తుంది |
| 9 | **C** | B | B సగం పరిష్కారం. Engineer ఆ set ని చూసి tune చేశారు, కాబట్టి మిగతా set కూడా contaminated కావొచ్చు. Held-out set కావాలి |
| 10 | **A** | B | "పెద్ద model" సాధారణ reflex. కానీ సరైన context రాకపోతే, ఏ model కూడా సరిగ్గా జవాబు ఇవ్వలేదు |
| 11 | **D** | A, B | A aggregate ని నమ్ముతుంది. B అతి కఠినం: ఏ model మార్పులోనూ కొన్ని flips ఉంటాయి. **Policy-based** నిర్ణయం కావాలి |
| 12 | **B** | A, C | A ఈసారికి సరిచేస్తుంది, మళ్ళీ జరుగుతుంది. C: production లో evals ఖరీదు, ప్రమాదకరం, non-deterministic |
| 13 | **C** | B, D | B: Goodhart loop ని ఇంకా లోతుగా చేస్తుంది. D over-correction: CSAT నెమ్మదిగా, noisy గా వస్తుంది. Iterate చేయడానికి offline judges ఇంకా అవసరం |
| 14 | **A** | B, C | Over-correction traps. Adversarial testing అవసరమే, సరైన **environment** లో. Tool అవసరమే, eval లో **isolated** గా |
| 15 | **D** | A, B | A "consistency" మంచిగా వినిపిస్తుంది. B అన్నింటికీ అనవసర ఖర్చు. C పోల్చలేని, inconsistent ఫలితాలు |
| 16 | **B** | — | Goalpost moving: ముందే నిర్ణయించిన criteria యొక్క ఉద్దేశ్యాన్నే పాడుచేస్తుంది |

---

### ఈ topic లో తరచుగా వచ్చే Trap patterns 🪤

1. **"LLM judge అన్నింటికీ"**: Deterministic checks సాధ్యమైన చోట code graders. Judge చివరి ఎంపిక, మొదటిది కాదు.
2. **పెద్ద సంఖ్యలను నమ్మడం**: 92% agreement, 95% pass@5, 97% score. **Base rate**, metric definition, data source చూడండి.
3. **Aggregate ని నమ్మడం**: Slices, flips, critical cases లో regressions దాగి ఉంటాయి.
4. **పరిమాణం vs కూర్పు**: పెద్ద dataset సమస్యని పరిష్కరించదు, అందులో negative, edge, adversarial, నిజమైన cases లేకపోతే.
5. **సమస్యని దాచడం**: Failing cases ని తీసేయడం, thresholds మార్చడం, flaky tests ని skip చేయడం.
6. **Over-correction**: Synthetic data నిషేధం, adversarial tests ఆపడం, trajectory checks తీసేయడం, judges తీసేయడం. సరైనది సాధారణంగా **సరిచేయడం**.
7. **"పెద్ద model" reflex**: Retrieval, mocks, leakage, dataset gaps సమస్యలను model మార్పు పరిష్కరించదు.
8. **Metric ని goal గా భావించడం**: Judge score, offline accuracy అనేవి business outcomes కి proxies మాత్రమే. Correlation ని నిరూపించాలి.

**ఒక్క ప్రశ్నతో trap పట్టుకోవడం:** *"ఈ score పెరిగితే, నిజమైన users కి నిజంగా మెరుగుపడిందని నేను నమ్మకంగా చెప్పగలనా? ఈ eval నా system యొక్క నిజమైన failures ని పట్టుకోగలదా?"*

కావాలంటే, ఐదు topics ప్రశ్నలనూ (మొత్తం 75) కలిపి click చేసి జవాబు చూసే interactive quiz page గా చేసి ఇవ్వగలను.
