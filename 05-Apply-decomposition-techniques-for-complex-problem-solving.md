# Complex Problems ని పరిష్కరించడానికి Decomposition Techniques

## 1. ఈ topic అంటే ఏమిటి?

**Decomposition** అంటే ఒక పెద్ద, క్లిష్టమైన సమస్యను **చిన్న, నిర్వహించదగిన, స్పష్టంగా నిర్వచించిన subproblems** గా విభజించడం. ప్రతి subproblem ని విడిగా పరిష్కరించి, ఫలితాలను మళ్ళీ కలిపి (**recomposition**) పూర్తి పరిష్కారం తయారు చేస్తాం.

```
        ┌──────────────────────────┐
        │  Complex Problem         │
        └────────────┬─────────────┘
                     │  DECOMPOSE
         ┌───────────┼───────────┐
         ↓           ↓           ↓
     [Sub 1]     [Sub 2]     [Sub 3]      ← ప్రతిదాన్ని focused గా పరిష్కరించడం
         ↓           ↓           ↓
     [Result]    [Result]    [Result]
         └───────────┼───────────┘
                     │  RECOMPOSE
        ┌────────────┴─────────────┐
        │  Complete Solution       │
        └──────────────────────────┘
```

Architect కి ఇది **అత్యంత ప్రాథమిక skill**. మనం చూసిన అన్ని patterns (prompt chaining, parallelization, orchestrator–workers, multi-agent) నిజానికి **decomposition యొక్క వేర్వేరు రూపాలే**.

---

# 2. LLM Solutions లో Decomposition ఎందుకు?

| కారణం | వివరణ |
|---|---|
| **Accuracy** | ఒక call కి ఒకే focused పని ఇస్తే model attention మెరుగ్గా ఉంటుంది. అనేక పనులు ఒకేసారి అడిగితే కొన్ని మిస్ అవుతాయి |
| **Context limits** | మొత్తం సమాచారం ఒక context window లో పట్టకపోతే, ముక్కలుగా process చేయాలి |
| **Verifiability** | ప్రతి చిన్న step ని విడిగా validate/test చేయవచ్చు |
| **Debuggability** | తప్పు ఎక్కడ జరిగిందో ఖచ్చితంగా గుర్తించవచ్చు |
| **Parallelism** | స్వతంత్ర subtasks ఒకేసారి నడుస్తాయి, latency తగ్గుతుంది |
| **Cost optimization** | ప్రతి subtask కి సరైన model: సులభమైనవి చిన్న model కి, క్లిష్టమైనవి పెద్ద model కి |
| **Right tool for the job** | కొన్ని subtasks కి LLM అవసరమే లేదు. Code, SQL, rules తో చేయవచ్చు |
| **Reusability** | ఒకసారి build చేసిన subtask (ఉదా: "address extraction") అనేక workflows లో reuse |

---

# 3. ఎప్పుడు Decompose చేయకూడదు? (Over-decomposition)

⚠️ Decomposition కి కూడా **ఖర్చు** ఉంది:

| ఖర్చు | వివరణ |
|---|---|
| **Information loss** | ప్రతి subtask కి పూర్తి context తెలియదు. Subtasks మధ్య సంబంధాలు కోల్పోతాం |
| **Global coherence నష్టం** | వేర్వేరు భాగాలు వేర్వేరుగా రాస్తే tone, terminology, logic అస్థిరంగా ఉంటాయి |
| **Latency** | Sequential steps ఎక్కువైతే మొత్తం సమయం పెరుగుతుంది |
| **Coordination overhead** | Interfaces, contracts, aggregation logic అన్నీ build చేయాలి |
| **Error compounding** | ప్రతి step 95% accurate అయితే, 10 steps chain = 0.95¹⁰ ≈ **60%** మాత్రమే! |

**Decompose చేయకూడని సందర్భాలు:**
- Task **holistic** గా ఉంటే, అంటే మొత్తం చిత్రం ఒకేసారి చూడాల్సి వస్తే (ఉదా: ఒక చిన్న essay రాయడం, ఒక document యొక్క మొత్తం tone అంచనా).
- ఒక్క call లో model ఇప్పటికే **బాగా** చేయగలిగితే. ఆధునిక models పెద్ద, క్లిష్టమైన పనులను ఒకేసారి బాగా handle చేస్తాయి.
- Subtasks మధ్య **చాలా ఎక్కువ dependencies** ఉంటే (విభజన కృత్రిమంగా ఉంటుంది).

👉 **సూత్రం:** *"Monolithic (ఒక్క call) baseline తో మొదలుపెట్టండి. అది నిర్దిష్టంగా ఎక్కడ విఫలమవుతుందో చూసి, **అక్కడ మాత్రమే** decompose చేయండి."*

---

# 4. Decomposition యొక్క అక్షాలు (Dimensions)

ఒక సమస్యను **అనేక విధాలుగా** విభజించవచ్చు. సరైన axis ని ఎంచుకోవడమే architect skill:

| Axis | ఎలా విభజిస్తుంది | ఉదాహరణ |
|---|---|---|
| **Sequential (Temporal)** | దశల వారీగా: ఒకటి తర్వాత ఒకటి | Extract → Validate → Transform → Load |
| **Functional (Capability)** | పని రకం వారీగా: ఒక్కో step కి ఒకే రకమైన cognition | Classify / Extract / Reason / Generate |
| **Data (Partition)** | Data ని ముక్కలుగా: chunks, records, entities | 500-page document → 50 chunks; 10,000 tickets → batches |
| **Aspect (Domain/Perspective)** | వేర్వేరు దృక్కోణాల వారీగా | Contract → Legal risk / Financial risk / Operational risk |
| **Hierarchical (Goal)** | లక్ష్యం → ఉప-లక్ష్యాలు → tasks | "Market entry plan" → Market analysis → Competitor analysis → ... |
| **Abstraction level** | మొదట high-level, తర్వాత details | Outline → Section drafts → Polish |
| **Certainty (Deterministic vs Judgment)** | Code తో చేయగలిగేవి vs LLM judgment అవసరమైనవి | Date validation (code) vs "ఈ expense business-related ఆ?" (LLM) |

👉 **Real systems లో అనేక axes కలుస్తాయి.** ఉదా: మొదట **data partition** (chunks), ప్రతి chunk పై **aspect** analysis (3 risk types), తర్వాత **sequential** synthesis.

---

# 5. Decomposition Techniques

రెండు స్థాయిలు ఉన్నాయి: **(A) ఒకే prompt లోపల** decomposition, **(B) System స్థాయిలో** (అనేక calls) decomposition.

## (A) Prompt-level Techniques (ఒకే call లోపల)

ఇవి చౌకైనవి, వేగవంతమైనవి. **System-level decomposition కంటే ముందు** ప్రయత్నించాలి.

### A1. Chain of Thought / Step-by-step reasoning
Model కి జవాబు ఇచ్చే ముందు ఆలోచించే అవకాశం ఇవ్వడం.
```xml
ముందు <thinking> tags లో సమస్యను దశలవారీగా విశ్లేషించు.
తర్వాత <answer> tags లో final జవాబు ఇవ్వు.
```
- **Extended thinking:** Claude కి ప్రత్యేకంగా reasoning budget ఇవ్వడం. క్లిష్టమైన reasoning కి model తానే సమస్యను అంతర్గతంగా decompose చేసుకుంటుంది.
- 💡 Extended thinking తో, rigid steps కంటే **high-level guidance** ("సమస్యను లోతుగా ఆలోచించు, అనేక approaches పరిశీలించు") తరచుగా మెరుగ్గా పనిచేస్తుంది.

### A2. Explicit Step Structure
Prompt లోనే steps ని నిర్దేశించడం:
```xml
<instructions>
1. Contract లోని అన్ని payment terms ని గుర్తించు
2. ప్రతి term ని మా standard policy తో పోల్చు
3. విచలనాలను (deviations) risk level తో list చేయి
4. ప్రతి విచలనానికి negotiation suggestion ఇవ్వు
</instructions>
```

### A3. Least-to-Most
సులభమైన subproblems ముందు, వాటి జవాబుల ఆధారంగా క్లిష్టమైనవి.
> *"ముందు ఈ సమస్యను పరిష్కరించడానికి ఏ చిన్న ప్రశ్నలకు జవాబులు కావాలో list చేయి. తర్వాత వాటిని సులభమైన దాని నుంచి క్రమంగా పరిష్కరించు."*

### A4. Step-back Prompting
ముందు **సాధారణ సూత్రం/concept** ని గుర్తించి, తర్వాత నిర్దిష్ట సమస్యకు వర్తింపజేయడం.
> *"ఈ ప్రశ్న వెనుక ఉన్న సాధారణ principle ఏమిటి? దాన్ని ముందు వివరించి, తర్వాత ఈ నిర్దిష్ట case కి వర్తింపజేయి."*

### A5. Plan-then-Solve
> *"ముందు ఈ పనిని పరిష్కరించడానికి ఒక plan రాయి. తర్వాత ఆ plan ని దశలవారీగా అమలు చేయి."*

### A6. Structured Output Sections
Output ని sections గా నిర్బంధించడం కూడా ఒక decomposition. ప్రతి section model ని ఒక aspect పై focus చేయిస్తుంది.

---

## (B) System-level Techniques (అనేక calls)

### B1. Prompt Chaining (Sequential Decomposition)
```
[Step 1] → Gate → [Step 2] → Gate → [Step 3]
```
- ప్రతి step ఒకే రకమైన పని. Steps మధ్య **validation gates**.
- **ఎప్పుడు:** స్పష్టమైన దశలు, ప్రతి దశ output తదుపరి దశకు input.

### B2. Map-Reduce (Data Decomposition)
```
                  ┌──→ [Map: Chunk 1 analysis] ──┐
Large input ──────┼──→ [Map: Chunk 2 analysis] ──┼──→ [Reduce: Combine] → Result
 (split)          └──→ [Map: Chunk N analysis] ──┘
```
- **Map:** ప్రతి chunk ని స్వతంత్రంగా process చేయడం (parallel).
- **Reduce:** ఫలితాలను కలపడం.
- **ఎప్పుడు:** Input context window కంటే పెద్దది, లేదా అనేక స్వతంత్ర items.
- **ఉదాహరణ:** 50,000 customer reviews నుంచి themes. Batches లో themes extract (map), తర్వాత themes ని merge, dedupe, rank (reduce).

**Chunking వ్యూహాలు:**
| Strategy | ఎప్పుడు |
|---|---|
| **Fixed size** (tokens) | సరళమైనది. కానీ వాక్యాలు/సంబంధాలు మధ్యలో తెగిపోవచ్చు |
| **Structural** (sections, chapters, pages) | Document కి సహజ నిర్మాణం ఉంటే, ఇది ఉత్తమం |
| **Semantic** (topic మార్పుల వద్ద) | Unstructured text |
| **Overlap తో** | Chunk సరిహద్దుల వద్ద సమాచారం కోల్పోకుండా |
| **Entity-based** | ఒక్కో customer, ఒక్కో order, ఒక్కో supplier |

### B3. Hierarchical / Recursive Reduce
Reduce step కి కూడా inputs చాలా ఎక్కువైతే:
```
1000 chunks → Map → 1000 summaries
            → Reduce (groups of 20) → 50 summaries
            → Reduce (groups of 10) → 5 summaries
            → Final reduce → 1 result
```
⚠️ ప్రతి reduce level లో వివరాలు కోల్పోతాం. ముఖ్యమైన facts (సంఖ్యలు, quotes, sources) ని **structured data** గా పైకి తీసుకెళ్ళాలి, prose summaries గా మాత్రమే కాదు.

### B4. Recursive Decomposition (Divide & Conquer)
```
Task → "ఇది ఒక్క step లో చేయగలమా?"
          ├─ YES → పరిష్కరించు
          └─ NO  → subtasks గా విభజించు → ప్రతి subtask కి మళ్ళీ అదే ప్రశ్న
```
- **ఎప్పుడు:** సమస్య యొక్క లోతు ముందుగా తెలియనప్పుడు.
- ⚠️ **Max depth limit** తప్పనిసరి, లేకపోతే అనంత విభజన.

### B5. Plan-and-Execute (with Re-planning)
```
[Planner LLM] → Plan: [T1, T2, T3, T4]
                  ↓
[Executor] → T1 ✓ → T2 ✓ → T3 ✗ (అనుకోని ఫలితం)
                  ↓
[Re-planner] → కొత్త plan: [T3', T5, T4]
```
- **Planning, execution ని వేరు చేయడం.** Planner కి పెద్ద model, executor కి చిన్న model వాడవచ్చు.
- **Re-planning:** Execution ఫలితాలు plan ని మార్చగలవు. ఇది dynamic decomposition.
- **Bonus:** Plan ని **execute చేసే ముందు** human లేదా code validate చేయవచ్చు.

### B6. Task Graph / DAG Decomposition
Subtasks మధ్య **dependencies** ని స్పష్టంగా model చేయడం:
```
        [T1: Market data]   [T2: Competitor data]   [T3: Regulations]
               │                    │                      │
               └────────┬───────────┘                      │
                        ↓                                  │
              [T4: Competitive position]                   │
                        │                                  │
                        └──────────────┬───────────────────┘
                                       ↓
                            [T5: Entry strategy]
```
- **స్వతంత్ర tasks** (T1, T2, T3) → **parallel**.
- **Dependent tasks** (T4 కి T1+T2 కావాలి) → వాటి inputs సిద్ధమైన తర్వాత.
- **Critical path:** అత్యంత పొడవైన dependency chain, అదే మొత్తం latency ని నిర్ణయిస్తుంది. Optimize చేయాల్సింది దాన్నే.

### B7. Query Decomposition (Multi-hop RAG)
ఒక క్లిష్టమైన ప్రశ్నకు ఒక్క retrieval సరిపోదు:
```
ప్రశ్న: "గత సంవత్సరం మా అతిపెద్ద customer తో contract renewal terms ఏమిటి,
         అవి ప్రస్తుత pricing policy కి అనుగుణంగా ఉన్నాయా?"
     ↓ Decompose
 Q1: "గత సంవత్సరం అతిపెద్ద customer ఎవరు?"           → Retrieve → "Customer X"
 Q2: "Customer X contract renewal terms ఏమిటి?"     → Retrieve (Q1 జవాబు వాడి)
 Q3: "ప్రస్తుత pricing policy ఏమిటి?"               → Retrieve (స్వతంత్రం, parallel)
     ↓ Synthesize
 Final answer (Q2 vs Q3 పోలిక)
```
- **Sequential hops** (Q2 కి Q1 జవాబు కావాలి) + **parallel hops** (Q3 స్వతంత్రం).

### B8. Branch Exploration (Tree of Thoughts style)
ఒకే subproblem కి **అనేక approaches** ని ప్రయత్నించి, ఉత్తమమైనది ఎంచుకోవడం:
```
                ┌──→ [Approach A] → Evaluate: 6/10
Problem ────────┼──→ [Approach B] → Evaluate: 9/10 ✓ → కొనసాగించు
                └──→ [Approach C] → Evaluate: 4/10
```
- **ఎప్పుడు:** ఒకే "సరైన" మార్గం స్పష్టంగా లేని, exploration విలువైన సమస్యలు (ఉదా: architecture options, optimization).
- ⚠️ Cost ఎక్కువ. ఎక్కువ విలువ ఉన్న నిర్ణయాలకే.

### B9. Dynamic Decomposition (Orchestrator–Workers)
LLM తానే runtime లో సమస్యను విభజిస్తుంది (మునుపటి topics లో వివరంగా చూశాం). **ఎప్పుడు:** Subtasks ముందుగా ఊహించలేనప్పుడు.

---

# 6. మంచి Decomposition యొక్క సూత్రాలు

### 6.1 MECE (Mutually Exclusive, Collectively Exhaustive)
```
Mutually Exclusive    → Subtasks overlap కాకూడదు (duplication, conflicts నివారణ)
Collectively Exhaustive → అన్నీ కలిపి మొత్తం సమస్యను cover చేయాలి (gaps ఉండకూడదు)
```
- ❌ "Market trends" + "Industry developments" → overlap
- ❌ "Pricing" + "Competitors" మాత్రమే → regulations మిస్ (gap)
- ✅ "Demand" + "Supply/Competitors" + "Regulation" + "Pricing" → MECE

### 6.2 Single Responsibility
ప్రతి subtask **ఒకే రకమైన cognitive పని** చేయాలి. "Extract **మరియు** analyze **మరియు** recommend" ఒకే step లో ఉండకూడదు (ఆ step విఫలమైతే ఏ భాగం విఫలమైందో తెలియదు).

### 6.3 Clear Interfaces (Contracts)
ప్రతి subtask యొక్క **input, output schema** స్పష్టంగా నిర్వచించాలి:
```json
// Subtask: "risk_extraction" output contract
{
  "risks": [{
    "id": "R-012",
    "category": "liability | termination | data_protection | ...",
    "clause_ref": "Section 14.2",
    "quote": "...",
    "severity": "high | medium | low",
    "rationale": "..."
  }],
  "coverage": {"sections_reviewed": [...], "skipped": [...]}
}
```

### 6.4 Independent Verifiability
ప్రతి subtask కి **స్వతంత్ర success criterion** రాయగలగాలి. *"ఈ step సరిగ్గా జరిగిందని ఎలా తెలుసుకుంటాం?"* అనే ప్రశ్నకు జవాబు లేకపోతే, decomposition సరైనది కాదు.

### 6.5 Minimal Sufficient Context
ప్రతి subtask కి **అవసరమైనంత context మాత్రమే**, కానీ **సరిపోయేంత**. Global context (లక్ష్యం, style guide, glossary) ని అన్ని subtasks కి అందించాలి. అది లేకపోతే coherence దెబ్బతింటుంది.

### 6.6 Right Tool per Subtask
```
ప్రతి subtask కి ప్రశ్న: "దీనికి LLM అవసరమా?"
   ├─ Calculations, date math, lookups, validation  → Code
   ├─ Structured queries                           → SQL / API
   ├─ Ambiguous text understanding, judgment       → LLM
   └─ Simple classification, high volume           → చిన్న model
```

---

# 7. Granularity: ఎంత చిన్నగా విభజించాలి?

| ❌ చాలా పెద్దది (Too coarse) | ✅ సరైనది | ❌ చాలా చిన్నది (Too fine) |
|---|---|---|
| Model కొన్ని అంశాలు మిస్ చేస్తుంది | ఒక స్పష్టమైన పని, ఒక success criterion | Context కోల్పోవడం, coherence నష్టం |
| తప్పు ఎక్కడో గుర్తించలేం | Context లో సౌకర్యంగా పడుతుంది | Latency, cost పెరుగుదల |
| Context limit దాటుతుంది | విడిగా eval చేయగలిగేది | Error compounding (0.95ⁿ) |
| | ఒకే రకమైన cognition | Coordination overhead |

**Practical heuristics:**
- 🎯 ఒక subtask కి **ఒక స్పష్టమైన eval** రాయగలిగితే, granularity సరైనది.
- 🎯 ఒక **expert మనిషి** ఈ subtask ని ఒక్కసారి కూర్చుని (focused session లో) చేయగలిగితే, అది ఒక LLM call కి సరిపోతుంది.
- 🎯 Monolithic baseline విఫలమైన **నిర్దిష్ట చోట** మాత్రమే విభజించండి.

---

# 8. Recomposition (ఫలితాలను మళ్ళీ కలపడం)

Decomposition లో **తరచుగా నిర్లక్ష్యం చేయబడే** భాగం ఇది. చెడ్డ recomposition మంచి decomposition ని వృథా చేస్తుంది.

| Strategy | ఎప్పుడు | ఉదాహరణ |
|---|---|---|
| **Concatenation** | Sections స్వతంత్రంగా ఉంటే | Report sections ని క్రమంలో కలపడం |
| **Deduplication + Merge** | Overlapping ఫలితాలు | Chunks నుంచి వచ్చిన themes ని merge |
| **Aggregation (code)** | Numerical/structured ఫలితాలు | Counts, sums, averages, code తో (LLM కాదు!) |
| **Voting / Consensus** | ఒకే ప్రశ్నకు అనేక జవాబులు | Majority, confidence-weighted |
| **LLM Synthesis** | ఫలితాల మధ్య సంబంధాలు, narrative అవసరం | Executive summary |
| **Conflict resolution** | విరుద్ధమైన ఫలితాలు | Source quality, recency, confidence ఆధారంగా, లేదా పారదర్శకంగా రెండూ చూపడం |
| **Hierarchical reduce** | చాలా ఎక్కువ ఫలితాలు | Multi-level summarization |

### Recomposition తర్వాత: Global Consistency Check
```
[Recomposed output] → [Consistency check]
   - Terminology అంతటా ఒకేలా ఉందా?
   - Sections మధ్య విరుద్ధాలు ఉన్నాయా?
   - అన్ని subtasks ఫలితాలు చేర్చబడ్డాయా? (completeness)
   - Final claims అన్నీ subtask outputs లో ఆధారపడి ఉన్నాయా? (no hallucinated additions)
```

---

# 9. Decomposition ఎవరు చేస్తారు?

| Approach | ఎవరు | ప్రయోజనం | నష్టం | ఎప్పుడు |
|---|---|---|---|---|
| **Static (Design-time)** | Architect / developer, code లో | Predictable, auditable, test చేయవచ్చు | Flexibility లేదు | Repeatable processes |
| **Dynamic (Runtime)** | LLM planner | Flexible, కొత్త cases handle చేస్తుంది | Unpredictable, తప్పు విభజన సాధ్యం | Open-ended problems |
| **Hybrid** | LLM propose చేస్తుంది, code/human validate చేస్తుంది | Flexibility + control | కొంచెం ఎక్కువ complexity | High-stakes, variable problems |

**Hybrid ఉదాహరణ:**
```
[LLM Planner] → Plan (JSON: tasks + dependencies)
       ↓
[Code Validator]: Schema సరైనదా? Max tasks లోపలా? అనుమతించిన task types మాత్రమేనా?
                  Dependency graph లో cycles లేవా?
       ↓
[Optional: Human approval] (high-cost tasks కి)
       ↓
[Execution engine]
```

---

# 10. Error Handling in Decomposed Systems

| సమస్య | Mitigation |
|---|---|
| **Error propagation** | ప్రతి subtask తర్వాత validation gate |
| **Subtask విఫలం** | Retry → వేరే approach → మరింత విభజన (re-decompose) → human |
| **Partial results** | ప్రతి subtask `status` ఇవ్వాలి. Recomposition లో gaps ని పారదర్శకంగా చూపడం |
| **తప్పు decomposition** (gaps/overlaps) | Plan validation. Recomposition లో completeness check |
| **Compounding accuracy loss** | Steps సంఖ్య తగ్గించడం. కీలక steps కి ఎక్కువ verification |

---

# 11. Decomposition ని Evaluate చేయడం

```
Level 1: ప్రతి subtask విడిగా    → Component accuracy (ఉదా: extraction 97%)
Level 2: Interfaces              → Contract compliance (schema errors %)
Level 3: Recomposition           → Completeness, consistency, no added claims
Level 4: End-to-end              → Final output quality
Level 5: Baseline పోలిక          → Monolithic (ఒక్క call) తో పోలిస్తే నిజంగా మెరుగా?
                                    Cost, latency trade-off సమర్థనీయమా?
```
👉 **Level 5 ని ఎప్పుడూ వదలకండి.** కొత్త model వచ్చినప్పుడు monolithic approach మళ్ళీ సరిపోవచ్చు. అప్పుడు decomposition ని సరళీకరించవచ్చు.

---

# 12. Claude Platform Features for Decomposition

| Feature | Decomposition లో ఉపయోగం |
|---|---|
| **Extended thinking** | Prompt-level decomposition: model అంతర్గతంగా సమస్యను విభజించి reasoning చేస్తుంది |
| **XML tags** | Prompt లో steps, inputs, outputs ని స్పష్టంగా వేరు చేయడం |
| **Structured outputs / tool schemas** | Subtasks మధ్య **contracts** ని enforce చేయడం |
| **Prompt caching** | అన్ని subtasks పంచుకునే global context (పెద్ద document, style guide) ని cache. ఒకే document పై అనేక aspect calls చౌకగా అవుతాయి |
| **Message Batches** | Map step కి: వేల స్వతంత్ర chunks ని తక్కువ ఖర్చుతో |
| **Token counting** | Chunk sizes ని ముందే లెక్కించి context limits లోపల ఉంచడం |
| **Parallel tool calls** | ఒకే turn లో అనేక స్వతంత్ర lookups |
| **Subagents** | Dynamic decomposition. ప్రతి subtask కి isolated context |
| **Model selection** | Planner/synthesizer కి సామర్థ్యమున్న model, map workers కి వేగవంతమైన model |

---

# 13. పూర్తి ఉదాహరణ: Public Tender (RFP) Response

**సమస్య:** ఒక logistics company ఒక ప్రభుత్వ tender కి response రాయాలి. Tender document 180 pages, **240 requirements**. Response deadline 10 రోజులు. ప్రతి requirement కి compliance statement + evidence కావాలి. Response ఒకే స్వరంతో, consistent గా ఉండాలి.

### Monolithic approach ఎందుకు విఫలమవుతుంది?
- 240 requirements ని ఒక్క call లో → అనేకం మిస్ అవుతాయి, ఉపరితల జవాబులు వస్తాయి.
- Evidence కోసం company knowledge base వెతకాలి (వందలాది documents).
- Pricing లెక్కలు ఖచ్చితంగా ఉండాలి.

### Decomposition design

```
PHASE 1: UNDERSTAND (Data + Functional decomposition)
  [Structural chunking: tender ని sections గా]
       ↓ (Map, parallel, cached tender context)
  [Requirement extraction: ప్రతి section నుంచి requirements → structured list]
       ↓ (Reduce: dedupe, ID assign)
  [Classification: ప్రతి requirement → category (technical/legal/pricing/SLA)
                    + type (mandatory/optional) + evaluation weight]
       ↓
  ✋ Gate: Code check: అన్ని sections cover అయ్యాయా? (Collectively exhaustive)
       ↓ Human: Bid manager requirement list ని approve చేస్తారు

PHASE 2: PLAN (Hierarchical + DAG)
  [Category వారీగా grouping → response sections]
  [Dependencies గుర్తింపు: Pricing కి SLA commitments కావాలి;
                           Executive summary కి అన్నీ కావాలి]

PHASE 3: SOLVE (Aspect + Data decomposition, parallel)
  For each requirement (parallel):
     [Query decomposition → Knowledge base retrieval (evidence, case studies, certifications)]
     [Draft compliance response: requirement + evidence + global style guide]
     [Self-check: requirement పూర్తిగా address అయిందా? Evidence cited ఆ?]
  Pricing section:
     [LLM: requirements నుంచి cost drivers గుర్తించడం]
     [CODE: ఖచ్చితమైన pricing calculation] ← LLM కాదు!
     [Human: Finance approval]

PHASE 4: RECOMPOSE
  [Concatenate sections, tender structure ప్రకారం]
  [LLM synthesis: Executive summary, అన్ని sections ఆధారంగా]
  [Consistency check: terminology, commitments (ఒక చోట "24h SLA", ఇంకో చోట "48h" ఉండకూడదు)]
  [Compliance matrix (code): 240 requirements → response section mapping. Gaps flag]

PHASE 5: VERIFY
  [Evaluator: Tender evaluation criteria ఆధారంగా ప్రతి section score]
  [Human: Bid team final review]
```

### Design నిర్ణయాల విశ్లేషణ
| నిర్ణయం | కారణం |
|---|---|
| Structural chunking | Tender కి సహజ sections ఉన్నాయి |
| Requirement-level decomposition | ప్రతి requirement ఒక స్వతంత్ర, verifiable unit |
| Tender ని prompt cache లో | అనేక parallel calls ఒకే document ని reference చేస్తాయి |
| Pricing calculation code లో | ఖచ్చితత్వం తప్పనిసరి. LLM arithmetic పై ఆధారపడకూడదు |
| Global style guide అన్ని drafts కి | Coherence: ఒకే స్వరం |
| Consistency check | Parallel drafting వల్ల వచ్చే విరుద్ధాలను పట్టుకోవడం |
| Compliance matrix (code) | **Collectively exhaustive** ని నిర్ధారించడం: ఏ requirement మిస్ కాకూడదు |
| Human gates | Requirement list (scope), pricing (financial risk), final (quality) |

---

# 14. Anti-Patterns

| ❌ Anti-pattern | ✅ సరైన విధానం |
|---|---|
| Baseline లేకుండానే decompose చేయడం | ముందు monolithic ప్రయత్నించి, విఫలమైన చోట విభజించండి |
| Overlapping subtasks | MECE |
| Gaps (కొన్ని అంశాలు ఎవరికీ కేటాయించబడలేదు) | Completeness check, coverage tracking |
| ఒక step లో అనేక రకాల పనులు | Single responsibility |
| Contracts లేని interfaces (free text) | Structured schemas |
| Subtasks కి global context ఇవ్వకపోవడం | Shared context (goal, style, glossary): cache చేయండి |
| LLM తో calculations/aggregations | Code |
| Recomposition ని నిర్లక్ష్యం చేయడం | Consistency + completeness checks |
| అతి సూక్ష్మ విభజన (20 steps chain) | Error compounding లెక్కించండి, steps తగ్గించండి |
| Dynamic plans ని validate చేయకపోవడం | Code validation (schema, limits, cycles) |
| Model upgrade తర్వాత decomposition ని పునఃపరిశీలించకపోవడం | Baseline మళ్ళీ పరీక్షించండి |

---

# 15. Architect Checklist

**Decompose చేయాలా?**
- [ ] Monolithic baseline ప్రయత్నించామా? అది ఎక్కడ విఫలమైంది?
- [ ] Task holistic గా ఉందా (విభజన coherence ని దెబ్బతీస్తుందా)?

**ఎలా విభజించాలి?**
- [ ] సరైన axis/axes ఏవి (sequential, data, aspect, hierarchical, certainty)?
- [ ] Subtasks MECE గా ఉన్నాయా?
- [ ] ప్రతి subtask కి single responsibility, స్వతంత్ర success criterion ఉందా?
- [ ] ప్రతి subtask కి సరైన tool (code / SQL / small model / large model)?
- [ ] Dependencies (DAG), critical path గుర్తించామా? ఏవి parallel?

**Interfaces & Context**
- [ ] Input/output contracts (schemas)?
- [ ] Global context (goal, style, glossary) అన్ని subtasks కి అందుతుందా?
- [ ] Shared context cache అవుతుందా?

**Recomposition**
- [ ] Merge strategy (concat / dedupe / code aggregation / synthesis)?
- [ ] Consistency, completeness, no-added-claims checks?

**Reliability & Evaluation**
- [ ] Gates, partial failure handling, re-decomposition strategy?
- [ ] Per-subtask + end-to-end + baseline evals?
- [ ] Error compounding లెక్కించామా?

---

## సారాంశం

> 1. **Decomposition అన్ని patterns కి పునాది.** Chaining, parallelization, orchestration అన్నీ దాని రూపాలే.
> 2. **Monolithic baseline తో మొదలుపెట్టండి.** అవసరమైన చోట మాత్రమే విభజించండి. Over-decomposition కి నిజమైన ఖర్చు ఉంది.
> 3. **సరైన axis ఎంచుకోండి:** sequential, data, aspect, hierarchical, certainty. తరచుగా కలయిక.
> 4. **Prompt-level techniques** (thinking, steps, plan-then-solve) ని system-level కంటే ముందు ప్రయత్నించండి.
> 5. **MECE, single responsibility, clear contracts, independent verifiability**: మంచి decomposition యొక్క నాలుగు స్తంభాలు.
> 6. **Recomposition ని నిర్లక్ష్యం చేయకండి.** Consistency, completeness checks తప్పనిసరి.
> 7. **ప్రతి subtask కి సరైన tool.** LLM అవసరం లేని చోట code.

**Architect golden rule:** *"మంచి decomposition అంటే ఎక్కువ ముక్కలు కాదు. **సరైన చోట్ల** విభజించడం: ప్రతి ముక్క స్వతంత్రంగా పరిష్కరించగలిగేది, ధృవీకరించగలిగేది, మళ్ళీ కలపగలిగేది అయి ఉండాలి."* 🧩
**ముందుగా నిజాయితీగా:** మునుపటి topics లో "ఏం మిస్సయింది?" review **రెండుసార్లు** జరిగింది. ఈ topic కి నేరుగా senior review కి వచ్చాం, కాబట్టి ఈసారి gaps **కొంచెం ఎక్కువగా** ఉన్నాయి. Core techniques (axes, prompt-level, system-level, MECE, granularity, recomposition, example) అన్నీ ఉన్నాయి. కానీ senior architect స్థాయిలో ఈ **10 అంశాలు** మిస్సయ్యాయి.

---

# 1. Problem Decomposition vs Solution Decomposition (అత్యంత ముఖ్యమైన gap)

మునుపటి explanation అంతా **solution** (LLM pipeline) ని ఎలా విభజించాలో చెప్పింది. కానీ దానికంటే **ముందు** జరగాల్సింది **సమస్యను** (business question) విభజించడం.

```
❌ తప్పు క్రమం:  "LLM pipeline ని ఎలా విభజించాలి?"
✅ సరైన క్రమం:  "అసలు ప్రశ్న ఏమిటి?" → "దానికి జవాబివ్వడానికి ఏ sub-questions?" → "ప్రతి sub-question కి ఏ solution component?"
```

### Issue Tree / Hypothesis Tree
Consulting లో వాడే ప్రామాణిక technique. Architect కి చాలా విలువైనది:
```
"Region X లో customer churn ఎందుకు పెరిగింది?"
 ├─ Service quality తగ్గిందా?
 │    ├─ Delivery times పెరిగాయా?          → Data: tracking DB (SQL)
 │    └─ Damage rate పెరిగిందా?            → Data: claims DB (SQL)
 ├─ Competitors ఆకర్షిస్తున్నారా?
 │    ├─ కొత్త competitor ప్రవేశించారా?    → Web research (LLM agent)
 │    └─ Pricing gap ఉందా?                 → Pricing data (code)
 └─ Customer experience సమస్యలా?
      └─ Complaints లో ఏ themes?           → Tickets (LLM map-reduce)
```
- ప్రతి **leaf** ఒక **verifiable sub-question**, దానికి సహజంగా సరైన tool (SQL / code / LLM) తెలుస్తుంది.
- **Hypothesis-driven:** అన్ని branches ని సమానంగా అన్వేషించకుండా, ఎక్కువ అవకాశం ఉన్న hypotheses ని ముందు పరీక్షించడం. ఇది cost, latency ఆదా చేస్తుంది.

### Ambiguity: మొదటి subtask "clarification"
- సమస్య అస్పష్టంగా ఉంటే, **మొదటి subtask = స్పష్టీకరణ**: user ని అడగడం, లేదా assumptions ని స్పష్టంగా రాసి వాటిపై ముందుకు వెళ్ళడం.
- అస్పష్టమైన సమస్యను విభజిస్తే, **ప్రతి subtask అస్పష్టతను వారసత్వంగా** తీసుకుంటుంది, ప్రతిదీ వేరే విధంగా అర్థం చేసుకుంటుంది.

---

# 2. Boundaries దాటే సమాచారం: Lossy Interfaces

Contracts (schemas) గురించి చెప్పాను. కానీ **ఏం** దాటాలి అనేది లోతుగా చెప్పలేదు.

### 2.1 Conclusions కాదు, Evidence పంపండి
```
❌ Subtask output: "ఈ contract high risk."
✅ Subtask output: { "risk": "high", "evidence": "Clause 14.2: 'unlimited liability...'",
                     "reasoning": "...", "confidence": 0.7 }
```
- తదుపరి step కేవలం conclusion చూస్తే, దాన్ని **ధృవీకరించలేదు, ప్రశ్నించలేదు**. Evidence ఉంటే downstream steps, humans రెండూ verify చేయగలరు.

### 2.2 Uncertainty ని Propagate చేయండి
- ప్రతి step **confidence** ని పైకి పంపాలి. తక్కువ confidence ఉన్న inputs పై తీసుకున్న final నిర్ణయం కూడా తక్కువ confidence తో ఉండాలి.
- ❌ సాధారణ తప్పు: Step 1 "బహుశా X" అంటుంది → Step 3 కి వచ్చేసరికి అది "ఖచ్చితంగా X" అవుతుంది (**certainty inflation**).

### 2.3 "Unknown" ని స్పష్టంగా represent చేయడం
- Schema లో `null`/`"not_found"`/`"ambiguous"` అనే విలువలకు అవకాశం ఉండాలి. లేకపోతే model ఏదో ఒక విలువతో **ఖాళీని నింపేస్తుంది** (hallucination).

---

# 3. Error Compounding: లోతైన గణితం

"0.95¹⁰ ≈ 60%" అని చెప్పాను. Senior architect కి ఇంకా మూడు విషయాలు తెలియాలి:

### 3.1 Verification compounding ని ఎదుర్కొంటుంది
```
Step accuracy 95%, verification తప్పులలో 80% పట్టుకుని retry చేస్తే:
   Effective step accuracy ≈ 95% + (5% × 80%) = 99%
   10 steps: 0.99¹⁰ ≈ 90%   (60% నుంచి 90% కి!)
```
👉 **Steps తగ్గించడం** ఒక్కటే మార్గం కాదు. **ప్రతి step ని verify చేయడం** కూడా అంతే శక్తివంతం.

### 3.2 Correlated errors
- Compounding లెక్క errors **స్వతంత్రం** అని అనుకుంటుంది. కానీ ఒకే model, ఒకే prompt style వాడితే errors **correlated** గా ఉంటాయి: అన్ని steps ఒకే blind spot ని పంచుకుంటాయి.
- **Voting** కూడా correlated errors పై పనిచేయదు. ఒకే model 3 సార్లు అదే తప్పు చేస్తుంది.
- **Mitigation:** Verification కి **వేరే method** (code checks, వేరే prompt framing, వేరే data source), ఒకే model ని మళ్ళీ అడగడం కాదు.

### 3.3 Weakest link
- End-to-end accuracy ని **అత్యంత బలహీనమైన step** ఎక్కువగా నిర్ణయిస్తుంది. Per-step evals తో దాన్ని గుర్తించి, **అక్కడే** investment పెట్టాలి.

---

# 4. Invariants & Conservation Checks

Decomposed systems లో **చౌకైన, శక్తివంతమైన** verification technique ఇది. పూర్తిగా మిస్సయింది.

| Invariant | Check | ఏం పట్టుకుంటుంది |
|---|---|---|
| **Count conservation** | Map లోకి 1,000 items → బయటికి 1,000 results | Silently dropped chunks/items |
| **Coverage** | అన్ని sections/pages కనీసం ఒక subtask లో process అయ్యాయా | Gaps (collectively exhaustive ఉల్లంఘన) |
| **Sum reconciliation** | Line items మొత్తం = invoice total | Extraction errors |
| **ID integrity** | Final output లోని ప్రతి reference ఒక నిజమైన subtask output కి map అవుతుందా | Hallucinated additions |
| **Uniqueness** | ఒక item రెండుసార్లు count కాలేదా | Overlap (mutually exclusive ఉల్లంఘన) |

👉 ఇవన్నీ **code** తో, **LLM లేకుండా**, మిల్లీసెకన్లలో. MECE ని **runtime లో enforce** చేయడానికి ఇదే మార్గం.

---

# 5. Incremental Recomputation & Memoization

Production systems లో inputs **మారుతూ** ఉంటాయి. Decomposition వల్ల ఒక పెద్ద ప్రయోజనం ఉంది, కానీ దాన్ని ప్రస్తావించలేదు:

```
Tender v1 (180 pages) → పూర్తిగా process అయింది
Tender v2 (addendum: 3 sections మారాయి)
   ❌ మొత్తం మళ్ళీ process → 240 requirements, పూర్తి cost
   ✅ మారిన sections యొక్క subtasks + వాటిపై ఆధారపడిన downstream tasks మాత్రమే
```
- **Memoization:** Subtask input యొక్క **content hash** → output. అదే input మళ్ళీ వస్తే cached result.
- **Dependency tracking (DAG):** ఏ subtask మారితే ఏ downstream tasks invalidate అవుతాయో తెలుసుకోవడం.
- ⚠️ Prompt లేదా model version మారితే cache invalidate చేయాలి. **Cache key లో prompt version + model version** ఉండాలి.

---

# 6. Security & Compliance-Driven Decomposition

Decomposition boundaries ని **పని** ఆధారంగా మాత్రమే కాదు, **trust, data sensitivity** ఆధారంగా కూడా గీయాలి:

| Driver | Decomposition |
|---|---|
| **PII isolation** | PII redaction ఒక **ప్రత్యేక ముందు step**. తర్వాతి subtasks (ఉదా: theme analysis) కి PII అసలు చేరదు |
| **Untrusted content** | Untrusted input ని process చేసే subtask కి **tools/actions లేవు**. Structured data మాత్రమే బయటికి వస్తుంది (quarantine pattern) |
| **Regulated decisions** | Regulated నిర్ణయం (ఉదా: credit approval) ఒక **ప్రత్యేక, auditable step**. Explainability, human oversight అక్కడ కేంద్రీకృతం |
| **Data residency** | కొన్ని subtasks నిర్దిష్ట region లో మాత్రమే నడవాలి |

👉 **Quarantine pattern:** Untrusted text చదివే LLM కి ఏ privileges ఉండవు. దాని output ని **strict schema** తో validate చేసి మాత్రమే privileged steps కి పంపుతారు. Free text కాదు. ఇది prompt injection కి బలమైన architectural defense.

---

# 7. Human–AI Decomposition

Decomposition లో ఒక ప్రశ్న మిస్సయింది: **ప్రతి subtask ని ఎవరు చేయాలి: AI, human, లేదా code?**

```
ప్రతి subtask కి:
   ├─ ఎక్కువ volume, స్పష్టమైన criteria, తక్కువ risk     → AI (auto)
   ├─ Judgment, accountability, ఎక్కువ risk               → Human (AI సహాయంతో)
   ├─ Deterministic, ఖచ్చితత్వం తప్పనిసరి                 → Code
   └─ AI సాధ్యమే కానీ నమ్మకం ఇంకా లేదు                    → AI + human review (dial)
```
- Tender example లో: requirement extraction (AI), pricing (code), pricing approval (human), win strategy (human, AI research సహాయంతో).
- **Human attention ఒక పరిమిత వనరు.** Decomposition, human review ని **అత్యధిక విలువ ఉన్న subtasks** పై కేంద్రీకరించాలి, అన్నింటిపై సమానంగా కాదు.

---

# 8. Over-Prescription vs Model-Led Decomposition

Prompt-level techniques లో explicit steps ఇవ్వమని చెప్పాను. కానీ దానికి ఒక **ముఖ్యమైన caveat** ఉంది:

- **సామర్థ్యమున్న models** (ముఖ్యంగా extended thinking తో) కి **అతి వివరమైన steps** ఇస్తే, అది కొన్నిసార్లు **ఫలితాన్ని దెబ్బతీస్తుంది**. Model తన సొంత, మెరుగైన విభజనను ఉపయోగించలేదు.
- **సిఫార్సు:**
  - **Outcome + constraints + quality criteria** స్పష్టంగా చెప్పండి.
  - Steps ని **guidance** గా ఇవ్వండి, rigid script గా కాదు.
  - Model యొక్క thinking/plan ని చదవండి. అది మంచి విభజన చేస్తుంటే prescription తగ్గించండి.
- **Agents కి:** Agent తానే **task list (to-do)** maintain చేయడం (ఉదా: Claude Code plan mode, todo lists). ఇది model-led decomposition ని **visible, trackable** చేస్తుంది.

| Model / Task | Decomposition style |
|---|---|
| చిన్న/వేగవంతమైన model, సరళమైన పని | Explicit steps |
| సామర్థ్యమున్న model + thinking, క్లిష్టమైన reasoning | High-level guidance, model-led |
| Long-horizon agent | Model-led + visible task list + checkpoints |

---

# 9. Recomposition: Positional & Ordering Effects

Recomposition strategies చెప్పాను. కానీ **LLM synthesis** లో ఒక సూక్ష్మ సమస్య మిస్సయింది:

- చాలా subtask results ని ఒకేసారి synthesis కి ఇస్తే, **మధ్యలో ఉన్నవాటికి తక్కువ ప్రాధాన్యత** లభించే అవకాశం ఉంది. **Order bias** కూడా ఉండవచ్చు (మొదట/చివర వచ్చినవి ఎక్కువ ప్రభావం చూపడం).
- **Mitigations:**
  - Inputs ని **ప్రాధాన్యత/relevance** ప్రకారం క్రమబద్ధీకరించడం.
  - **Structured inputs** (IDs, categories తో). Synthesis "అన్ని IDs ని cover చేయి" అని నిర్దేశించి, **ID integrity check** (section 4) తో ధృవీకరించడం.
  - చాలా ఎక్కువ inputs ఉంటే **hierarchical reduce**.
  - Voting/ranking లో order bias తగ్గించడానికి order ని **shuffle** చేసి అనేకసార్లు.

---

# 10. Evaluation ని కూడా Decompose చేయడం

Decomposition ని **evaluate** చేయడం గురించి చెప్పాను. కానీ **evaluation ని decompose** చేయడం మిస్సయింది. ఇది LLM-as-judge నాణ్యతను గణనీయంగా పెంచుతుంది:

```
❌ Monolithic judge: "ఈ tender response quality 1–10?"
   → Vague, inconsistent, ఎందుకో తెలియదు

✅ Decomposed judge (ప్రతి criterion కి వేరే focused check):
   [Completeness]  : ప్రతి requirement address అయిందా? (code + LLM)
   [Accuracy]      : Claims evidence తో support అవుతున్నాయా?
   [Compliance]    : Mandatory requirements అన్నీ "Yes" అయ్యాయా?
   [Consistency]   : Commitments మధ్య విరుద్ధాలు లేవా?
   [Tone]          : Style guide కి అనుగుణంగా ఉందా?
   → ప్రతి criterion కి pass/fail + evidence → Aggregate (code)
```
- ప్రతి criterion **binary లేదా narrow scale** తో ఉంటే judge **ఎక్కువ నమ్మదగినది**, human labels తో **calibrate చేయడం సులభం**.
- **Debugging:** ఏ criterion లో విఫలమైందో ఖచ్చితంగా తెలుస్తుంది.

---

## Senior Architect Self-Assessment

| Level | Cover అయిందా? |
|---|---|
| Axes, prompt-level & system-level techniques, MECE, granularity, recomposition, DAG, example | ✅ మొదటి answer |
| Problem vs solution decomposition, issue trees, ambiguity | ✅ ఇప్పుడు |
| Lossy interfaces, evidence & uncertainty propagation | ✅ ఇప్పుడు |
| Compounding లోతు (verification, correlated errors, weakest link) | ✅ ఇప్పుడు |
| Invariants, incremental recomputation, memoization | ✅ ఇప్పుడు |
| Security/compliance-driven boundaries, quarantine pattern | ✅ ఇప్పుడు |
| Human–AI decomposition, over-prescription, positional effects, decomposed evaluation | ✅ ఇప్పుడు |

> **ముగింపు మాట:** మొదటి explanation **"ఎలా విభజించాలి"** అని చెప్పింది. ఈ review **"సరైన సమస్యను విభజిస్తున్నామా, boundaries దాటే సమాచారం నమ్మదగినదా, విభజన production లో ఎలా నిలుస్తుంది"** అనే వాటిని చేర్చింది.

> **Senior సూత్రం:** *"Decomposition యొక్క నాణ్యత ముక్కల్లో కాదు, **boundaries** లో ఉంటుంది: వాటిని ఎక్కడ గీశారు, వాటిని ఏ సమాచారం దాటుతుంది, వాటి వద్ద ఏం verify చేస్తారు."*

# Advanced Practice Questions: Decomposition Techniques

**నియమాలు:**
- ప్రతి ప్రశ్నలో **2–3 options సరైనవిగా అనిపిస్తాయి**. **BEST** option ని ఎంచుకోండి, అంటే root cause ని పరిష్కరించి **అన్ని constraints** ని తీర్చేది.
- ✌️ గుర్తు ఉన్న ప్రశ్నలో **రెండు జవాబులు** ఎంచుకోవాలి.
- 🧮 లెక్క ప్రశ్నల్లో **ముందు లెక్కించండి**, తర్వాత జవాబు ఎంచుకోండి.

---

## ప్రశ్నలు

### Q1. Error Compounding 🧮
ఒక claims-processing pipeline లో **8 sequential steps** ఉన్నాయి. ప్రతి step accuracy **96%**. Errors స్వతంత్రమైనవి అనుకోండి. Business requirement: **end-to-end accuracy ≥ 90%**.

ఏ option requirement ని తీరుస్తుంది?
- **A.** 8 steps ని 3 steps గా కలపడం. ప్రతి step పని పెద్దదవుతుంది కాబట్టి step accuracy **93%** కి తగ్గుతుంది.
- **B.** ప్రతి step తర్వాత **code-based validation** (schema, business rules, invariants). ఇది ఆ step errors లో **75%** ని పట్టుకుంటుంది. పట్టుకున్నవి retry లో సరిదిద్దబడతాయి.
- **C.** ప్రతి step తర్వాత **అదే model** ని "నీ జవాబు సరైనదేనా? మళ్ళీ చెక్ చేయి" అని అడగడం. ఇది errors లో **20%** ని పట్టుకుంటుంది.
- **D.** అన్ని 8 steps ని పెద్ద model కి మార్చడం. Step accuracy **97.5%** అవుతుంది.

---

### Q2. Executive Question
ఒక COO అడిగారు: *"Q3 లో on-time delivery rate 94% నుంచి 87% కి ఎందుకు పడిపోయింది?"*

Team వెంటనే ఒక LLM pipeline build చేసింది: Q3 యొక్క **40,000 delay tickets** ని map-reduce తో process చేసి "top 10 delay themes" report తయారు చేసింది. COO feedback: *"ఈ themes ఆసక్తికరంగా ఉన్నాయి. కానీ నా ప్రశ్నకు జవాబు లేదు. 7% తగ్గుదలకు ఏది ఎంత కారణం?"*

ఉత్తమ redesign ఏది?
- **A.** Reduce step ని పెద్ద model కి మార్చి, "themes యొక్క ప్రభావాన్ని శాతాలలో అంచనా వేయి" అని అడగడం
- **B.** **Issue tree** తో సమస్యను decompose చేయడం: 7% తగ్గుదలను quantitative sub-questions గా విభజించడం (ఏ regions/hubs/routes/carriers, ఏ వారాలు, volume మార్పు vs capacity). వీటిని **SQL/code** తో కొలవడం. ఆ తర్వాత అత్యధిక ప్రభావం ఉన్న segments లోని tickets పై మాత్రమే LLM తో qualitative "ఎందుకు" analysis.
- **C.** Chunks మధ్య overlap పెంచి, themes extraction ని మరింత ఖచ్చితం చేయడం
- **D.** ఒక autonomous agent కి అన్ని databases access ఇచ్చి, స్వేచ్ఛగా explore చేయనివ్వడం

---

### Q3. Supplier Payment Blocks
ఒక 3-step pipeline:
1. **Screening LLM:** Supplier పేరును sanctions lists తో పోలుస్తుంది. Output: `sanctioned: true/false`
2. **Risk scoring:** Step 1 output ఆధారంగా risk score
3. **Action:** High risk అయితే **payment ని automatic గా block** చేస్తుంది

**30% blocks తప్పు** అని తేలింది. Investigation: Step 1 యొక్క thinking లో *"పేరు దాదాపు సరిపోతోంది, బహుశా అదే entity కావచ్చు, ఖచ్చితంగా చెప్పలేను"* అని ఉంది. కానీ output మాత్రం `sanctioned: true`.

ఉత్తమ fix ఏది?
- **A.** Step 1 ని అతిపెద్ద model కి మార్చడం
- **B.** Step 3 prompt లో "Block చేసే ముందు జాగ్రత్తగా ఆలోచించు" అని జోడించడం
- **C.** Step 1 output schema ని మార్చడం: `match_status: confirmed | possible | no_match`, `confidence`, `evidence` (ఏ list entry, ఏ fields సరిపోయాయి). `possible` లేదా తక్కువ confidence → **human compliance review**. `confirmed` మాత్రమే auto-block.
- **D.** Step 1 ని తీసేసి, Step 2 నే నేరుగా sanctions lists చూడనివ్వడం

---

### Q4. Monthly Invoice Totals ✌️ (రెండు ఎంచుకోండి)
ప్రతి నెలా **12,000 invoices** ని map-reduce pipeline process చేసి spend report తయారు చేస్తుంది. Finance team గమనించింది: report total, ERP total తో సరిపోవడం లేదు. Investigation:
- కొన్ని batches **silently fail** అవుతున్నాయి (errors log అవుతున్నాయి కానీ pipeline కొనసాగుతుంది). సుమారు 0.5% invoices మిస్.
- Chunk overlap వల్ల కొన్ని invoices **రెండుసార్లు** count అవుతున్నాయి.

ఈ సమస్యలను **నమ్మకంగా** పట్టుకునే **రెండు** measures ఏవి?
- **A.** **Count conservation + ID uniqueness checks** (code): input invoice IDs set = output invoice IDs set, duplicates లేవు. సరిపోకపోతే pipeline fail అయి alert ఇస్తుంది.
- **B.** **Sum reconciliation** (code): Report total ని ERP control total తో పోల్చడం. Tolerance దాటితే publish ఆపడం.
- **C.** Reduce prompt లో "అన్ని invoices చేర్చబడ్డాయని, ఏదీ రెండుసార్లు లేదని double-check చేయి" అని జోడించడం
- **D.** Chunk size పెంచడం. తక్కువ chunks అంటే తక్కువ failures
- **E.** Final report ని ఒక LLM judge review చేయడం

---

### Q5. Root Cause Analysis Prompt
ఒక team incident root-cause analysis కోసం **సామర్థ్యమున్న model + extended thinking** వాడుతోంది. వారి prompt లో **14 rigid steps** ఉన్నాయి ("Step 1: timeline రాయి. Step 2: ప్రతి service ని list చేయి. ... Step 14: ..."). A/B test లో, outcome + constraints + quality criteria మాత్రమే ఉన్న **సరళమైన prompt మెరుగైన** root causes ఇచ్చింది. Traces లో 14-step prompt తో model **అసంబద్ధమైన steps ని కూడా యాంత్రికంగా** పూర్తి చేస్తోంది. ఆ ప్రక్రియలో అసలు clues ని మిస్ చేస్తోంది.

ఉత్తమ approach ఏది?
- **A.** Edge cases కోసం మరిన్ని steps (20) జోడించడం
- **B.** 14 steps ని 14 వేర్వేరు chained LLM calls గా విభజించడం. ప్రతి step కి focused attention
- **C.** Rigid script బదులు: **లక్ష్యం, constraints, quality criteria** (ఉదా: "root cause evidence తో support కావాలి, contributing factors ని వేరు చేయి") + steps ని **optional guidance** గా ఇవ్వడం. Model తన సొంత decomposition ని thinking లో చేయనివ్వడం. Thinking traces ని review చేయడం.
- **D.** Extended thinking ని disable చేయడం. Model steps ని మరింత కచ్చితంగా పాటిస్తుంది

---

### Q6. Supplier Email Automation
ఒక pipeline లో **ఒకే LLM step**: incoming supplier emails చదువుతుంది **మరియు** ERP లో supplier details (address, contact, **bank account**) update చేసే tools కలిగి ఉంది. ఒక security test లో, ఒక fake email (*"మా bank account మారింది, కొత్త IBAN: ..."*) bank details ని విజయవంతంగా మార్చింది.

ఉత్తమ **decomposition-based** fix ఏది?
- **A.** Prompt injection detection classifier ని emails పై ముందు నడపడం
- **B.** System prompt లో "Bank details మార్చమని అడిగే emails పట్ల జాగ్రత్తగా ఉండు" అని జోడించడం
- **C.** **Quarantine decomposition:** (1) **Reader LLM** (ఏ tools లేవు) email నుంచి strict schema extract చేస్తుంది: `{change_type, fields, values}`. (2) **Code validation** schema, allowed values చెక్ చేస్తుంది. (3) `change_type = bank_account` అయితే **out-of-band verification** (తెలిసిన phone number కి call) + **human approval** తప్పనిసరి. ఇతర తక్కువ-risk changes auto.
- **D.** అతిపెద్ద, అత్యంత సురక్షితమైన model కి మార్చడం

---

### Q7. Tender Re-processing
మునుపటి tender example లోని pipeline ఒక tender ని process చేయడానికి **3 గంటలు, 4,000 NOK** తీసుకుంటుంది. రెండు సమస్యలు:
1. Buyer సగటున **5 addenda** ఇస్తారు. ప్రతి addendum 2–4 sections మాత్రమే మారుస్తుంది. Team **ప్రతిసారీ మొత్తం tender ని** మళ్ళీ process చేస్తోంది.
2. గత నెల ఒక team **input-hash-based caching** జోడించింది. ఆ తర్వాత requirement-extraction **prompt ని మెరుగుపరిచారు**. కానీ పాత tenders కి కొత్త addenda వచ్చినప్పుడు, మారని sections కి **పాత prompt తో వచ్చిన** cached results వాడబడుతున్నాయి. ఫలితం: ఒకే response లో అస్థిర నాణ్యత.

ఉత్తమ design ఏది?
- **A.** Caching తీసేసి, అన్ని addenda ని రాత్రిపూట Batch API తో పూర్తిగా మళ్ళీ process చేయడం
- **B.** Input hash caching ని అలాగే ఉంచి, cache TTL ని 7 రోజులకు తగ్గించడం
- **C.** Cache key = **input content hash + prompt version + model version**. Subtasks మధ్య **DAG dependency tracking**: మారిన sections యొక్క subtasks, వాటిపై ఆధారపడిన downstream subtasks (consistency check, executive summary, compliance matrix) మాత్రమే మళ్ళీ నడుస్తాయి.
- **D.** Addenda ని ఒక autonomous agent కి ఇచ్చి, ఏం మళ్ళీ process చేయాలో అది నిర్ణయించనివ్వడం

---

### Q8. Voting Doesn't Help
ఒక contract clause extraction step accuracy **91%**. Team **3-way voting** జోడించింది (అదే model, అదే prompt, 3 సార్లు). Accuracy **92%** కి మాత్రమే పెరిగింది, cost 3× అయింది. Error analysis: తప్పులు దాదాపు అన్నీ **nested exceptions ఉన్న clauses** ("Section 9 వర్తిస్తుంది, 9.3(b) లో పేర్కొన్న సందర్భాలు తప్ప, 12.1 కి లోబడి...") లోనే ఉన్నాయి. మూడు votes **ఒకే తప్పు** చేస్తున్నాయి.

ఉత్తమ fix ఏది?
- **A.** 5-way voting కి పెంచడం
- **B.** Temperature పెంచి votes మధ్య diversity తేవడం
- **C.** Errors **correlated** గా ఉన్నాయి (ఒకే blind spot). **Weakest link** ని లక్ష్యంగా చేసుకోవాలి: nested-exception clauses కోసం **ప్రత్యేక decomposition** (ముందు clause cross-references ని code/structural parsing తో resolve చేయడం, తర్వాత exceptions ని విడిగా విశ్లేషించే focused step). Verification కి **వేరే method**. Voting తీసేయడం.
- **D.** అన్ని clauses కోసం అతిపెద్ద model కి మార్చడం

---

### Q9. Synthesis Omissions
ఒక research system లో **60 subagent findings** ఒకేసారి synthesis step కి వెళ్తాయి. Final reports **క్రమం తప్పకుండా** కొన్ని findings ని మిస్ చేస్తున్నాయి. Analysis లో తేలింది: మిస్సయ్యేవి ఎక్కువగా input list **మధ్యలో** ఉన్న findings. ఒకే findings ని వేరే క్రమంలో ఇస్తే వేరే findings మిస్ అవుతున్నాయి.

ఉత్తమ fix ఏది?
- **A.** Synthesis ని అతిపెద్ద context window ఉన్న model కి మార్చడం
- **B.** Findings కి **IDs**, relevance ప్రకారం క్రమబద్ధీకరణ, **hierarchical reduce** (ఉదా: 6 groups of 10 → group syntheses → final synthesis), తర్వాత **ID coverage check (code)**: ప్రతి finding ID final report లో ఉందా లేదా ఉద్దేశపూర్వకంగా తొలగించబడిందా (కారణంతో)?
- **C.** Synthesis prompt లో "అన్ని findings ని జాగ్రత్తగా చదివి, ఏదీ మిస్ చేయవద్దు" అని బలంగా జోడించడం
- **D.** Subagents సంఖ్యను 10 కి తగ్గించడం. తక్కువ findings అంటే తక్కువ omissions

---

### Q10. Disjointed Article
Brand team కి **1,500 పదాల thought-leadership article** కావాలి. ప్రస్తుత pipeline: ఒక outline step, తర్వాత **12 parallel calls**, ప్రతిదీ ఒక paragraph రాస్తుంది. తర్వాత concatenation. Reader feedback: *"విడిపోయినట్లుగా ఉంది. Ideas పునరావృతం అవుతున్నాయి. Paragraphs మధ్య flow లేదు. Tone మారుతూ ఉంటుంది."*

ఉత్తమ redesign ఏది?
- **A.** ప్రతి 12 calls కి brand style guide జోడించడం
- **B.** Concatenation తర్వాత ఒక "smoothing" LLM pass జోడించి transitions మెరుగుపరచడం
- **C.** ఇది **holistic task**. Parallel paragraph decomposition తప్పు axis. **Abstraction-level decomposition**: outline (+ human approval) → **ఒకే call** లో పూర్తి draft (outline + style guide తో) → evaluator–optimizer (స్పష్టమైన criteria తో) → final.
- **D.** Paragraphs ని 24 కి పెంచడం. ప్రతి call కి ఇంకా తక్కువ పని, ఇంకా ఎక్కువ focus

---
---

## జవాబులు & వివరణలు

### Q1 → ✅ B. Code-based validation per step

**లెక్క:**
```
Baseline:  0.96⁸                                    = 0.721  (72%)  ❌

A. 3 steps @ 93%:      0.93³                        = 0.804  (80%)  ❌
B. Effective step = 0.96 + (0.04 × 0.75) = 0.99
                       0.99⁸                        = 0.923  (92%)  ✅
C. Effective step = 0.96 + (0.04 × 0.20) = 0.968
                       0.968⁸                       = 0.771  (77%)  ❌
D. 8 steps @ 97.5%:    0.975⁸                       = 0.817  (82%)  ❌ (పైగా ఖరీదైనది)
```

**Trap analysis:**
- **A (ప్రధాన trap):** "తక్కువ steps = తక్కువ compounding" అనేది సరైన సూత్రమే. కానీ steps కలిపితే **ప్రతి step accuracy తగ్గుతుంది**. ఫలితం ఇంకా 80%. **సూత్రాన్ని లెక్క లేకుండా వర్తింపజేయడం** ఇక్కడ trap.
- **C:** Same-model self-check తక్కువ errors పట్టుకుంటుంది (**correlated blind spots**). అందుకే 20% మాత్రమే.
- **D:** Capability తో సమస్యను పరిష్కరించే ప్రయత్నం. 97.5% కూడా 8 steps లో 82% కి పడిపోతుంది.

> 💡 **పాఠం:** Compounding కి రెండు మందులు ఉన్నాయి: **steps తగ్గించడం**, **ప్రతి step ని verify చేయడం**. తరచుగా verification యే బలమైనది. **Verification ఒక వేరే method తో** (code) ఉండాలి.

---

### Q2 → ✅ B. Issue tree + quantitative first + targeted LLM

**Root cause:** Team **solution** ని decompose చేసింది (tickets ని chunks గా), **problem** ని కాదు. COO ప్రశ్న **quantitative attribution** ("ఏది ఎంత కారణం"). Themes ఆ ప్రశ్నకు జవాబు ఇవ్వలేవు.

**సరైన decomposition:**
```
"7% తగ్గుదల ఎందుకు?"
 ├─ ఎక్కడ? (region/hub/route/carrier వారీగా contribution)        → SQL
 ├─ ఎప్పుడు? (వారాల వారీగా: ఒక్కసారిగా? క్రమంగా?)                  → SQL
 ├─ Volume vs Capacity? (volume పెరిగిందా? capacity తగ్గిందా?)    → SQL/code
 └─ అత్యధిక contribution ఉన్న 2–3 segments లో "ఎందుకు?"          → LLM (ఆ tickets పై మాత్రమే)
```
- **Bonus:** LLM 40,000 tickets బదులు ఉదా: 3,000 relevant tickets పై మాత్రమే పనిచేస్తుంది. Cost తగ్గుతుంది, నాణ్యత పెరుగుతుంది.

**Trap analysis:**
- **A (ప్రధాన trap):** LLM ని qualitative themes నుంచి **శాతాలను "అంచనా" వేయమనడం** = hallucinated numbers. Quantitative attribution కి data, code అవసరం.
- **C:** తప్పు సమస్యను మరింత బాగా పరిష్కరించడం.
- **D:** Decomposition లేకుండా exploration. ఖరీదైనది, unpredictable, executive question కి నిర్మాణాత్మక జవాబు హామీ లేదు.

> 💡 **పాఠం:** **ముందు problem ని decompose చేయండి, తర్వాత solution ని.** Quantitative sub-questions → SQL/code. Qualitative "ఎందుకు" → LLM.

---

### Q3 → ✅ C. Evidence + confidence + "possible" state + human routing

**Root cause:** **Lossy interface + certainty inflation.** Step 1 కి అనిశ్చితి **తెలుసు** (thinking లో ఉంది), కానీ binary schema (`true/false`) దాన్ని **వ్యక్తపరచడానికి అవకాశం ఇవ్వలేదు**. "బహుశా" అనేది "ఖచ్చితంగా" గా మారిపోయింది.

**C ఏం చేస్తుంది:**
- Schema లో **"possible"** అనే మూడవ state, అంటే అనిశ్చితికి ఒక స్థానం.
- **Evidence:** Compliance team ఎందుకో వెంటనే చూడగలదు.
- **Human-AI decomposition:** అనిశ్చిత, ఎక్కువ-risk నిర్ణయాలు → human. స్పష్టమైనవి → auto.

**Trap analysis:**
- **A (ప్రధాన trap):** పెద్ద model మెరుగ్గా match చేయవచ్చు. కానీ పేర్లు **నిజంగా అస్పష్టంగా** ఉన్నప్పుడు ఏ model అయినా అనిశ్చితంగానే ఉంటుంది. Binary schema సమస్య **అలాగే** ఉంటుంది.
- **B:** Step 3 కి అనిశ్చితి గురించి **సమాచారమే లేదు**. అది కేవలం `true` చూస్తుంది. "జాగ్రత్త" దేని ఆధారంగా?
- **D:** Decomposition ని తీసేయడం సమస్యను దాచేస్తుంది, అంతే.

> 💡 **పాఠం:** Schema లో **"తెలియదు/అనిశ్చితం"** కి స్థానం లేకపోతే, model ఖాళీని నింపేస్తుంది. **Conclusions కాదు, evidence + confidence పంపండి.**

---

### Q4 → ✅ A మరియు B

| సమస్య | పట్టుకునే invariant |
|---|---|
| Silently dropped invoices | **A**: Count/ID set conservation + **B**: sum తక్కువ |
| Double counting | **A**: ID uniqueness + **B**: sum ఎక్కువ |

- **A** ఖచ్చితంగా **ఏ** invoices సమస్యాత్మకమో చెప్తుంది (debugging).
- **B** ఒక **స్వతంత్ర బయటి source** (ERP) తో పోలుస్తుంది. A మిస్ చేసే extraction errors (తప్పు amounts) ని కూడా పట్టుకుంటుంది.
- రెండూ **code**, **deterministic**, **మిల్లీసెకన్లలో**, దాదాపు **ఉచితం**.

**Trap analysis:**
- **C (ప్రధాన trap):** Reducer LLM కి **fail అయిన batches గురించి తెలియదు**. అవి దానికి అసలు చేరలేదు! లేనిదాన్ని అది "double-check" చేయలేదు. పైగా 12,000 IDs ని LLM ఖచ్చితంగా count చేయడం నమ్మదగినది కాదు.
- **D:** Failures సంఖ్య తగ్గవచ్చు, కానీ **silent** failures అలాగే ఉంటాయి. Overlap సమస్య కూడా.
- **E:** **LLM తో arithmetic/completeness verification** అనేది తప్పు tool. Judge కి కూడా మిస్సయిన data కనిపించదు.

> 💡 **పాఠం:** Counts, sums, IDs, coverage = **invariants → code**. LLM ని ఎప్పుడూ accounting కి వాడకూడదు.

---

### Q5 → ✅ C. Outcome + constraints + criteria. Model-led decomposition.

**Root cause:** **Over-prescription.** సామర్థ్యమున్న model + thinking కి rigid 14-step script ఇవ్వడం వల్ల దాని **సొంత, సందర్భానుసార decomposition** అణచివేయబడింది. Root-cause analysis స్వభావరీత్యా **adaptive**: clues ని అనుసరించాలి, ఒక checklist ని కాదు.

**Trap analysis:**
- **A:** సమస్యను ఇంకా తీవ్రం చేస్తుంది. ఇంకా rigid.
- **B (ప్రధాన trap):** "Decomposition = మంచిది" అనే reflex. కానీ 14 chained calls: (1) adaptive reasoning ని **ఇంకా ఎక్కువ** అణచివేస్తాయి, (2) clues ఒక step నుంచి ఇంకో step కి **lossy interfaces** ద్వారా వెళ్తాయి, (3) error compounding, latency. Holistic reasoning ని ముక్కలు చేయడం.
- **D:** సమస్య "steps పాటించకపోవడం" కాదు, **అతిగా పాటించడం**. Thinking తీసేస్తే reasoning నాణ్యత మరింత పడిపోతుంది.

> 💡 **పాఠం:** Capable model + thinking + adaptive task → **"ఏం సాధించాలి" చెప్పండి, "ఎలా" అని script చేయకండి.** A/B data మీ నిర్ణయానికి ఆధారం కావాలి.

---

### Q6 → ✅ C. Quarantine decomposition + out-of-band verification

**Root cause:** **Untrusted input చదివే అదే component కి privileged tools** ఉన్నాయి. Decomposition boundary **trust boundary** వద్ద లేదు.

**C యొక్క layers:**
```
Untrusted email → [Reader LLM: NO tools] → strict schema
                                               ↓
                            [Code: schema + allowed values validation]
                                               ↓
             ┌─────────────────────────────────┴──────────────────────┐
     change_type = bank_account                              address/contact
             ↓                                                         ↓
  [Out-of-band verification + Human approval]                 [Auto-update]
```
- Injection విజయవంతమైనా, reader LLM చేయగలిగేది **ఒక schema నింపడం** మాత్రమే. ఏ action తీసుకోలేదు.
- **Bank account change** = అత్యధిక fraud risk → **out-of-band** (email channel బయట) verification. ఇది AI కాకపోయినా ఒక ప్రామాణిక finance control (Business Email Compromise defense).

**Trap analysis:**
- **A (ప్రధాన trap):** ఉపయోగకరమైన **అదనపు layer**. కానీ classifiers **probabilistic**, కొత్త attacks ని మిస్ చేస్తాయి. పైగా ఈ attack లో "injection" కూడా అవసరం లేదు: ఇది ఒక సాధారణ fraud email! Classifier దాన్ని పట్టుకోకపోవచ్చు.
- **B:** Prompt-level defense. సులభంగా దాటవేయబడుతుంది.
- **D:** ఏ model అయినా ఒక **నమ్మదగినట్లు కనిపించే** fraud email ని legitimate request నుంచి వేరు చేయలేకపోవచ్చు. సమస్య model లో కాదు, **architecture** లో.

> 💡 **పాఠం:** Decomposition boundaries ని **trust boundaries** వద్ద గీయండి. Untrusted input చదివేది ఏమీ చేయకూడదు. ఏదైనా చేసేది untrusted input ని నేరుగా చూడకూడదు.

---

### Q7 → ✅ C. Versioned cache key + DAG invalidation

**రెండు సమస్యలు, ఒక design:**
| సమస్య | C యొక్క పరిష్కారం |
|---|---|
| ప్రతి addendum కి పూర్తి reprocessing | **DAG**: మారిన sections + downstream dependents మాత్రమే |
| పాత prompt results వాడబడటం | **Cache key లో prompt version + model version** → prompt మారితే cache automatic గా invalidate |

- **Downstream dependents ముఖ్యం:** ఒక section మారితే, consistency check, executive summary, compliance matrix (ఇవి **అన్ని sections** పై ఆధారపడతాయి) కూడా మళ్ళీ నడవాలి.

**Trap analysis:**
- **A:** సమస్య 2 పరిష్కారమవుతుంది (అన్నీ కొత్తగా). కానీ సమస్య 1 ఇంకా తీవ్రమవుతుంది: 5 addenda × పూర్తి cost. Batch ఖర్చు తగ్గిస్తుంది కానీ **వృథా పని** అలాగే ఉంటుంది. "రాత్రిపూట" వల్ల tender deadlines దగ్గర ఆలస్యం.
- **B (ప్రధాన trap):** TTL కి **prompt version** సమస్యతో సంబంధం లేదు. Prompt నిన్న మారితే, 7-రోజుల TTL లోపల పాత results ఇంకా వాడబడతాయి. **Time-based invalidation, version-based correctness ని హామీ ఇవ్వదు.**
- **D:** Deterministic dependency tracking పనిని LLM judgment కి అప్పగించడం. Unpredictable, auditable కాదు.

> 💡 **పాఠం:** Cache key = **"ఈ output ని ఏది నిర్ణయిస్తుంది?"**: input + prompt + model (+ config). వీటిలో ఏది మారినా cache చెల్లదు.

---

### Q8 → ✅ C. Correlated errors → weakest link కి targeted decomposition

**Root cause విశ్లేషణ:**
- 91% → 92% మాత్రమే అంటే votes **స్వతంత్రం కావు**. ఒకే model, ఒకే prompt, ఒకే blind spot.
- Errors **ఒక నిర్దిష్ట category** (nested exceptions) లో కేంద్రీకృతమై ఉన్నాయి. ఇదే **weakest link**.

**C యొక్క targeted decomposition:**
```
Clause → [Code: cross-references (9.3(b), 12.1) ని resolve చేసి referenced text జోడించడం]
       → [LLM: main rule extract]
       → [LLM: exceptions ని ఒక్కొక్కటిగా విడిగా extract]
       → [Code: structure validation: అన్ని references resolve అయ్యాయా?]
```

**Trap analysis:**
- **A:** Correlated errors పై voting ఎన్ని votes అయినా పనిచేయదు. **Cost 5×**, ప్రయోజనం దాదాపు సున్నా.
- **B (ప్రధాన trap):** సూత్రం సరైనదే (diversity కావాలి). కానీ temperature **ఉపరితల** diversity మాత్రమే ఇస్తుంది. Model యొక్క **అవగాహన లోపం** (nested logic) మారదు. Diversity **method** లో రావాలి, randomness లో కాదు.
- **D:** అన్ని clauses కి cost పెరుగుతుంది, 91% బాగా పనిచేస్తున్న simple clauses కి కూడా. Weakest link ని లక్ష్యంగా చేసుకోదు.

> 💡 **పాఠం:** Voting **independent** errors కి మాత్రమే పనిచేస్తుంది. **Per-category error analysis** తో weakest link ని కనుగొని, **అక్కడ** decompose చేయండి.

---

### Q9 → ✅ B. IDs + ordering + hierarchical reduce + coverage check

**Root cause:** **Positional effects.** ఒకేసారి 60 inputs ఇస్తే మధ్యలో ఉన్నవాటికి తక్కువ attention. క్రమం మార్చితే వేరేవి మిస్ అవడం ఇది **position-dependent** అని నిర్ధారిస్తుంది.

**B ఏం చేస్తుంది:**
- **Hierarchical reduce:** ప్రతి synthesis call కి 10 inputs మాత్రమే. Positional effect బలహీనపడుతుంది.
- **Relevance ordering:** అత్యంత ముఖ్యమైనవి సురక్షిత స్థానాల్లో.
- **ID coverage check (code):** Omissions ని **deterministic** గా పట్టుకుంటుంది. ఉద్దేశపూర్వక తొలగింపులు (duplicates, irrelevant) **కారణంతో** record అవుతాయి.

**Trap analysis:**
- **A (ప్రధాన trap):** 60 findings ఇప్పటికే context లో **పడుతున్నాయి**. సమస్య capacity కాదు, **attention distribution**. పెద్ద window దీన్ని పరిష్కరించదు.
- **C:** Prompt-only. Positional bias ఒక instruction తో పోదు, verification కూడా లేదు.
- **D:** **Coverage ని త్యాగం** చేసి symptom ని దాచడం. Research quality పడిపోతుంది.

> 💡 **పాఠం:** "Context లో పడుతుంది" ≠ "సమానంగా attend అవుతుంది". Many-to-one synthesis కి **hierarchy + IDs + code coverage check**.

---

### Q10 → ✅ C. Holistic task → abstraction-level decomposition, single-call draft

**Root cause:** **తప్పు decomposition axis.** ఒక article యొక్క విలువ **flow, argument, coherence** లో ఉంటుంది. ఇవి **paragraphs మధ్య సంబంధాలు**. Parallel calls కి ఇతర paragraphs తెలియవు. Repetition, disjointedness **అనివార్యం**.

**సరైన axis: Abstraction level (outline → draft → refine)**
```
[Outline] → ✋ Human approval (direction)
    ↓
[ఒకే call: పూర్తి 1,500-పదాల draft] ← model మొత్తం argument ని ఒకేసారి చూస్తుంది
    ↓
[Evaluator–Optimizer: criteria = flow, no repetition, tone, key messages] (max 2–3 iterations)
    ↓
Final
```
- 1,500 పదాలు ఆధునిక model కి **ఒక్క call లో సౌకర్యంగా** సాధ్యం. Decomposition అవసరమే లేదు (monolithic baseline!).

**Trap analysis:**
- **A:** **Tone** సమస్యకు మాత్రమే సహాయపడుతుంది. Flow, repetition సమస్యలు అలాగే ఉంటాయి (ప్రతి call కి ఇతర paragraphs తెలియదు).
- **B (ప్రధాన trap):** ఆకర్షణీయమైన **patch**. Transitions మెరుగుపడవచ్చు, కానీ **structural** సమస్యలు (repeated ideas, argument progression లేకపోవడం) ని smoothing pass తొలగించడానికి ప్రాథమికంగా **మళ్ళీ రాయాల్సి వస్తుంది**. అప్పుడు 12 parallel calls వృథా. **Root cause (తప్పు axis) ని పరిష్కరించదు.**
- **D:** Over-decomposition ని ఇంకా తీవ్రం చేయడం.

> 💡 **పాఠం:** **Holistic tasks** (coherent writing, overall judgment) ని parallel ముక్కలుగా విభజించకూడదు. విభజించాల్సి వస్తే **abstraction level** ద్వారా (outline → draft), **parts** ద్వారా కాదు.

---

## Score అంచనా

| Score | స్థాయి |
|---|---|
| 9–10 | 🏆 Senior Architect: boundaries, invariants, axes స్పష్టం |
| 7–8 | ✅ బలమైనది. Trap analysis మళ్ళీ చదవండి |
| 5–6 | ⚠️ "Decompose more" reflex, "prompt vs code" పై దృష్టి పెట్టండి |
| < 5 | 📚 Decomposition explanations మళ్ళీ చదవండి |

---

## Decomposition Questions లో కనిపించే Trap Patterns

| Trap | ప్రశ్నలు | గుర్తించే విధానం |
|---|---|---|
| **సూత్రాన్ని లెక్క లేకుండా వర్తింపజేయడం** | Q1-A | "తక్కువ steps" ఎప్పుడూ గెలవదు. **లెక్కించండి** |
| **Same-model self-verification** | Q1-C, Q8-A/B | Correlated errors → **వేరే method** తో verify |
| **Solution ని decompose, problem ని కాదు** | Q2 | ముందు "అసలు ప్రశ్న ఏమిటి?" → issue tree |
| **LLM తో quantitative attribution/accounting** | Q2-A, Q4-C/E | Numbers, counts, sums → SQL/code |
| **Binary schema, అనిశ్చితికి స్థానం లేదు** | Q3 | "possible/unknown" states + evidence + confidence |
| **Information లేని downstream కి instruction** | Q3-B | Downstream కి తెలియనిదాన్ని "జాగ్రత్త"గా handle చేయలేదు |
| **"Decompose more" reflex** | Q5-B, Q10-D | Holistic/adaptive tasks ని ముక్కలు చేయకండి |
| **Over-prescription** | Q5-A | Capable model + thinking → outcome-based guidance |
| **Trust boundary లేని decomposition** | Q6 | Untrusted reader కి tools ఉండకూడదు (quarantine) |
| **Probabilistic defense ని guarantee గా భావించడం** | Q6-A | Classifiers = అదనపు layer, ప్రధాన control కాదు |
| **Time-based cache for version correctness** | Q7-B | Cache key = input + prompt + model version |
| **Randomness = diversity** | Q8-B | Diversity **method** లో రావాలి |
| **Capacity vs attention** | Q9-A | Context లో పడటం ≠ సమానంగా attend అవడం |
| **Coverage ని త్యాగం చేసి symptom దాచడం** | Q9-D | Quality requirement ని తగ్గించడం పరిష్కారం కాదు |
| **Patch vs root cause** | Q10-B | తప్పు axis ని post-processing సరిచేయదు |

---

మీ జవాబులు (ఉదా: `1-B, 2-B, 3-C, 4-AB, ...`) పంపితే, నేను evaluate చేసి **మీ thinking gaps** ని విశ్లేషిస్తాను. 🎯
