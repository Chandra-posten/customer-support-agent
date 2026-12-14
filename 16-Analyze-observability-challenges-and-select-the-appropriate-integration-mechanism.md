# "Analyze observability challenges and select the appropriate integration mechanism"
### (Observability సవాళ్లను విశ్లేషించి, సరైన integration mechanism ఎంచుకోవడం)

(ముందులాగే: ఇది సాధారణ architecture పద్ధతుల మీద ఆధారపడిన వివరణ. Official CCARP guide తో నేను పోల్చి చూడలేదు. Product features కాలక్రమేణా మారుతాయి. Exam ముందు ప్రస్తుత documentation చూడండి.)

---

## 1. ప్రాథమికాలు: Observability అంటే ఏమిటి?

**Monitoring:** "ఏదో తప్పు జరిగిందా?" (ముందే తెలిసిన ప్రశ్నలు, dashboards, alerts)
**Observability:** "**ఎందుకు** తప్పు జరిగింది?" (ముందు ఊహించని ప్రశ్నలకు కూడా data నుండి జవాబు కనుక్కోగలగడం)

### సాంప్రదాయ మూడు signals + AI-specific signals

| Signal | సాంప్రదాయ systems | AI / Agent systems లో అదనంగా |
|---|---|---|
| **Logs** | Events, errors | Prompts, completions, tool inputs/outputs |
| **Metrics** | Latency, error rate, throughput | Tokens (input/output/cache), cost, TTFT, turns per task, tool success rate |
| **Traces** | Service-to-service request flow | Agent loop: model call → tool call → sub-agent → model call... |
| **(కొత్తవి)** | — | **Quality signals** (eval scores, user feedback), **stop reasons**, model/prompt versions |

---

## 2. AI / Agent systems లో observability ఎందుకు కష్టం?

| # | సవాలు | వివరణ |
|---|---|---|
| 1 | **Silent failures** ⚠️ | HTTP 200 OK, కానీ జవాబు తప్పు. సాంప్రదాయ error monitoring దీన్ని పట్టుకోదు. **అతి పెద్ద సవాలు ఇదే** |
| 2 | **Non-determinism** | ఒకే input కి వేర్వేరు outputs. Bug ని reproduce చేయడం కష్టం. కాబట్టి ఆ సమయంలో జరిగినది **పూర్తిగా record** చేయాలి |
| 3 | **Multi-step, nested execution** | ఒక user request = 15 model calls + 30 tool calls + 3 sub-agents. వీటన్నింటినీ ఒకే trace గా కలపాలి |
| 4 | **Process / service boundaries** | Tool calls వేరే MCP servers కి, వేరే processes కి వెళ్తాయి. Trace context అక్కడ తెగిపోతుంది |
| 5 | **Data volume, size** | Prompts, tool outputs చాలా పెద్దవి. ప్రతిదీ నిల్వ చేస్తే storage ఖర్చు భారీగా ఉంటుంది |
| 6 | **Sensitive data** | Prompts లో PII, customer data, కొన్నిసార్లు secrets. Observability platform ఒక data leak path అవుతుంది (AuthZ topic) |
| 7 | **Cost attribution** | ఏ user, ఏ feature, ఏ tenant ఎంత token ఖర్చు చేస్తున్నారు? |
| 8 | **Streaming** | Response ముక్కలుగా వస్తుంది. TTFT కొలవడం, మధ్యలో ఆగిన streams handle చేయడం |
| 9 | **Version drift** | Model version, prompt version, tool definitions మారితే ప్రవర్తన మారుతుంది. ఏ version ఏ ఫలితం ఇచ్చిందో తెలియాలి |
| 10 | **Black-box components** | Third-party MCP servers, external APIs. వాటి లోపల ఏం జరుగుతుందో కనిపించదు |
| 11 | **Long-running / async** | గంటల పాటు నడిచే agents, batch jobs. ఫలితాలు ఆలస్యంగా వస్తాయి |
| 12 | **Quality ని outcomes తో కలపడం** | User feedback, eval scores ని సరైన trace కి కలపడం |

---

## 3. ఏం capture చేయాలి? (AI-specific telemetry)

### ప్రతి model call కి
- Model ID (**pinned version**), prompt/template version, system prompt hash
- Parameters: `max_tokens`, thinking/effort settings, tools list
- **Token usage:** input, output, cache creation, cache read. (Claude API response లోని `usage` field ఇవి ఇస్తుంది)
- **`stop_reason`:** `end_turn`, `max_tokens` (truncation!), `tool_use`, `refusal` లాంటివి. చాలా విలువైన signal
- Latency: TTFT, total duration
- **Request ID** (provider response headers లో వస్తుంది). Support తో debug చేయడానికి అవసరం
- Rate limit headers, errors (429, 529 overloaded), retries

### ప్రతి tool call కి
- Tool name, parameters (redact చేసి), result size, duration, success/error
- Permission/hook decisions (allowed / denied / approved by whom)

### ప్రతి task / session కి
- User/tenant ID (pseudonymized), feature, turns సంఖ్య, మొత్తం tokens/cost, మొత్తం duration
- చివరి outcome: success / failure / escalated / abandoned
- Quality signals: user feedback, eval score

---

## 4. Integration mechanisms: ఎంపికలు

### 4.1 Manual SDK instrumentation
మీ code లో ప్రతి model/tool call చుట్టూ spans, logs, metrics స్వయంగా రాయడం.
- ✅ పూర్తి నియంత్రణ, business context (user, feature) సులభంగా కలపవచ్చు
- ❌ ఎక్కువ engineering పని, ఎక్కడైనా మర్చిపోవచ్చు, inconsistent కావొచ్చు

### 4.2 Auto-instrumentation libraries
Anthropic SDK కోసం OpenTelemetry instrumentation libraries (community / vendor provided). SDK calls ని automatic గా trace చేస్తాయి.
- ✅ త్వరగా మొదలుపెట్టొచ్చు, code మార్పులు తక్కువ
- ❌ Business context automatic గా రాదు. Library versions SDK versions తో సరిపోలాలి. Default గా prompts capture చేస్తే privacy risk

### 4.3 OpenTelemetry (standard) + Collector
Vendor-neutral standard. GenAI కోసం semantic conventions (`gen_ai.*` attributes) అభివృద్ధిలో ఉన్నాయి.
- ✅ Vendor lock-in లేదు, ఉన్న observability stack (Datadog, Grafana, మొదలైనవి) తో కలుస్తుంది, సాంప్రదాయ service traces తో **ఒకే trace** లో కలుస్తుంది
- **Collector** ఒక ముఖ్యమైన architectural భాగం: redaction, sampling, routing, enrichment **ఒకే చోట** చేయొచ్చు
- ❌ GenAI conventions ఇంకా మారుతున్నాయి. LLM-specific views కోసం backend support కావాలి

### 4.4 Agent framework hooks / callbacks
Claude Agent SDK లో hooks (ఉదా: `PreToolUse`, `PostToolUse`, session start/end లాంటి events), message stream.
- ✅ Agent loop **లోపలి** ప్రతి అడుగు కనిపిస్తుంది: ఏ tool, ఏ decision, ఎందుకు deny అయింది
- ✅ Deterministic: model మీద ఆధారపడదు
- ❌ ఆ framework కి కట్టుబడి ఉంటుంది. Hook లో ఎక్కువ పని చేస్తే latency పెరుగుతుంది

### 4.5 Claude Code built-in telemetry
Claude Code, OpenTelemetry ద్వారా metrics, events export చేయగలదు (environment variables తో enable చేస్తారు): usage, tokens, cost, sessions, tool decisions లాంటివి.
- ✅ **Organization స్థాయిలో developer usage, adoption, cost** చూడటానికి సరైనది. Code మార్పులు అవసరం లేదు
- ❌ ఇది Claude Code వాడకం గురించి. మీరు build చేసిన **మీ సొంత application** ని ఇది observe చేయదు

### 4.6 LLM Gateway / Proxy
అన్ని apps, Claude API కి నేరుగా కాకుండా, ఒక central gateway ద్వారా వెళ్తాయి. Gateway ప్రతి request, response ని capture చేస్తుంది.
- ✅ **Code మార్పులు లేకుండా** అన్ని teams కీ ఒకేసారి coverage. Central cost attribution, rate limiting, policy enforcement, key management
- ❌ ఒక **అదనపు network hop** (latency), **single point of failure**
- ❌ ⚠️ Gateway కి **model calls మాత్రమే** కనిపిస్తాయి. App లోపల జరిగే tool execution, DB calls, agent logic కనిపించవు. Agent debugging కి ఇది సరిపోదు

### 4.7 Provider-side observability
- **Claude Console:** usage, cost dashboards, workspace వారీగా
- **Admin API (Usage & Cost):** organization స్థాయి usage/cost data ని programmatic గా తీసుకోవడం. FinOps, chargeback కి
- **Cloud platforms:** Bedrock వాడితే CloudWatch / invocation logging, Vertex వాడితే Cloud Logging/Monitoring
- ✅ Billing-స్థాయి నిజం (source of truth), code మార్పులు లేవు
- ❌ **Aggregated** data. ఒక నిర్దిష్ట user request ని debug చేయడానికి సరిపోదు. App context (user, feature, tool calls) ఉండదు

### 4.8 MCP server instrumentation
- MCP servers ని కూడా instrument చేయాలి: server-side logs, metrics, traces
- Trace context ని client నుండి server కి పంపడం (సాధ్యమైన చోట), లేదా correlation IDs తో కలపడం
- Third-party servers: లోపల కనిపించదు. కాబట్టి **client side** లో call duration, errors, response size కొలవాలి

### 4.9 Data warehouse / analytics export
Traces, logs ని batch గా warehouse కి export చేయడం.
- ✅ దీర్ఘకాలిక trends, cost analysis, eval datasets తయారీ, business reporting
- ❌ Real-time debugging కి కాదు

### 4.10 Feedback / Eval pipeline integration
User feedback (👍/👎), human review scores, LLM-judge scores ని **trace ID తో** కలపడం.
- ✅ **Silent failures** ని పట్టుకోవడానికి ఇదే మార్గం. Quality ని cost, latency తో పాటు చూడొచ్చు
- ❌ దీనికి design కావాలి: ప్రతి response కి ఒక trace ID, feedback ని దానికి కలిపే mechanism

---

## 5. సరైన mechanism ఎంచుకోవడం

### Step 1: ఏ ప్రశ్నకు జవాబు కావాలి?

| ప్రశ్న | సరైన mechanism(s) |
|---|---|
| "ఈ నెల మొత్తం ఎంత ఖర్చు? ఏ workspace ఎంత?" | Console, Admin Usage & Cost API |
| "ఏ feature, ఏ customer ఎంత token ఖర్చు చేస్తున్నారు?" | App instrumentation (business tags తో), లేదా gateway |
| "ఈ ఒక్క user request ఎందుకు తప్పు జవాబు ఇచ్చింది?" | Distributed traces + agent hooks + prompt/response capture |
| "Agent ఈ tool ని ఎందుకు call చేసింది? ఎవరు approve చేశారు?" | Agent SDK hooks, audit events |
| "Developers Claude Code ని ఎలా వాడుతున్నారు?" | Claude Code OTel telemetry |
| "అన్ని teams కీ code మార్చకుండా baseline visibility?" | LLM gateway |
| "Quality దిగజారుతోందా?" | Feedback/eval pipeline, trace కి కలిపి |
| "p95 latency ఎక్కడ పోతోంది?" | Distributed tracing (OTel), model + tools + DB అన్నీ ఒకే trace లో |
| "దీర్ఘకాలిక trends, eval datasets?" | Warehouse export |

### Step 2: Selection criteria

| Criteria | అడగాల్సిన ప్రశ్న |
|---|---|
| **Coverage depth** | Model calls మాత్రమేనా, agent loop లోపల కూడా కనిపిస్తుందా? |
| **Correlation** | App traces, tool calls, provider request IDs అన్నీ ఒకే trace లో కలుస్తాయా? |
| **Data sensitivity** | Prompts నిల్వ చేయొచ్చా? Redaction ఎక్కడ జరుగుతుంది? ఎవరు చూడగలరు? |
| **Latency overhead** | Critical path లో ఉందా (gateway, synchronous hooks), లేదా async export ఆ? |
| **Reliability** | Observability విఫలమైతే app కూడా ఆగిపోతుందా? (ఆగకూడదు) |
| **Existing stack** | Organization ఇప్పటికే ఏ observability platform వాడుతోంది? |
| **Lock-in** | Vendor మారితే instrumentation మళ్ళీ రాయాలా? |
| **Cost** | Storage, ingestion ఖర్చు. Sampling అవసరమా? |
| **Effort** | Teams ఎంత పని చేయాలి? |

### Step 3: సాధారణంగా layered approach

ఒక్క mechanism ఎప్పుడూ సరిపోదు:

```
┌─────────────────────────────────────────────────────────┐
│  Provider (Console / Admin API)    → Billing truth, FinOps │
├─────────────────────────────────────────────────────────┤
│  Gateway (ఐచ్ఛికం)                 → Org-wide baseline,   │
│                                      policy, attribution  │
├─────────────────────────────────────────────────────────┤
│  App + Agent hooks + OTel          → Deep debugging,      │
│  (Collector తో redaction/sampling)   end-to-end traces    │
├─────────────────────────────────────────────────────────┤
│  MCP servers instrumentation       → Tool-side visibility │
├─────────────────────────────────────────────────────────┤
│  Feedback / Eval pipeline          → Quality, silent      │
│                                      failures             │
├─────────────────────────────────────────────────────────┤
│  Warehouse export                  → Trends, eval data    │
└─────────────────────────────────────────────────────────┘
```

---

## 6. ముఖ్యమైన design నిర్ణయాలు

### 6.1 Prompt / response capture
- **Full capture:** Debugging కి ఉత్తమం. Privacy, storage risk ఎక్కువ
- **Metadata only:** సురక్షితం, కానీ "ఎందుకు తప్పు?" అని debug చేయలేం
- **మధ్యేమార్గం:** Redacted capture, తక్కువ retention, sampled full capture, restricted access, అవసరమైనప్పుడు (incident సమయంలో) మాత్రమే full capture

### 6.2 Sampling
- **Head sampling** (request మొదట్లో నిర్ణయం): సరళం, కానీ ముఖ్యమైన errors మిస్ కావొచ్చు
- **Tail sampling** (request ముగిశాక నిర్ణయం): errors, slow requests, negative feedback, `max_tokens` truncations **ఎప్పుడూ** ఉంచి, సాధారణమైనవి కొంత శాతం మాత్రమే ఉంచడం. Collector లో చేయొచ్చు
- **Metrics ని ఎప్పుడూ sample చేయకూడదు** (cost, token counts ఖచ్చితంగా ఉండాలి)

### 6.3 Redaction ఎక్కడ?
- **Source దగ్గరే** (app లో) ఉత్తమం. Sensitive data network దాటకముందే
- **Collector లో** రెండో layer
- Backend లో మాత్రమే అయితే అప్పటికే ఆలస్యం

### 6.4 Non-blocking
Observability ఎప్పుడూ critical path ని block చేయకూడదు. Async export, buffering, timeouts. Telemetry backend down అయినా app నడవాలి.

---

## 7. ఉదాహరణ scenarios

| Scenario | సరైన ఎంపిక | ఎందుకు |
|---|---|---|
| CFO: "ప్రతి department AI ఖర్చు ఎంత?" | Admin Usage & Cost API + workspaces వారీగా keys, లేదా gateway తో tagging | Billing-level, aggregated, code మార్పులు తక్కువ |
| Support agent కొన్నిసార్లు తప్పు refund ఇస్తోంది | OTel traces + Agent SDK hooks + prompt capture (redacted) + feedback | ఒక్కో request loop లోపల చూడాలి |
| 20 teams వేర్వేరు apps, ఎవరికీ visibility లేదు | Gateway తో baseline, తర్వాత critical apps కి deep instrumentation | త్వరగా coverage, తర్వాత లోతు |
| Engineering org లో Claude Code adoption | Claude Code OTel telemetry | Built-in, code మార్పులు అవసరం లేదు |
| Healthcare app, PHI ఉంది | Source-side redaction, metadata-heavy capture, restricted access, short retention | Compliance ఒక constraint |
| Third-party MCP server నెమ్మదిగా ఉంది | Client-side tool spans (duration, errors) | Server లోపలికి access లేదు |

---

## 8. Exam Traps 🪤

1. **"HTTP errors monitor చేస్తే సరిపోతుంది"**: Silent failures (200 OK, తప్పు జవాబు) కనిపించవు
2. **"Gateway పెడితే పూర్తి observability"**: Model calls మాత్రమే కనిపిస్తాయి. Agent loop, tool execution కనిపించవు
3. **"Console dashboard తో debug చేయండి"**: Aggregated data. ఒక్కో request debugging కి కాదు
4. **"Claude Code telemetry మా app ని monitor చేస్తుంది"**: అది Claude Code వాడకం గురించి మాత్రమే
5. **"ప్రతి prompt, response ని శాశ్వతంగా నిల్వ చేయండి"**: Privacy, compliance, cost. Observability ఒక data store
6. **"Random head sampling 1%"**: Errors, outliers మిస్ అవుతాయి. Tail sampling మంచిది
7. **"Average token usage చూడండి"**: Cost attribution కి per-user/feature/tenant breakdown కావాలి
8. **"Model output ని model నే log చేయమని చెప్పండి"**: Observability deterministic code లో ఉండాలి, model instructions లో కాదు
9. **"Synchronous logging, ఏదీ మిస్ కాకూడదు"**: Latency పెరుగుతుంది. Backend down అయితే app ఆగిపోతుంది
10. **"`stop_reason` పట్టించుకోవాల్సిన అవసరం లేదు"**: `max_tokens` truncation ఒక సాధారణ silent failure కారణం

---

### సారాంశం 🎯

> **"AI observability అంటే 'system నడుస్తోందా?' కాదు. 'System సరిగ్గా, సురక్షితంగా, సరైన ఖర్చుతో నడుస్తోందా, కాకపోతే ఎక్కడ, ఎందుకు?' Mechanism ని ప్రశ్నను బట్టి ఎంచుకోండి. ఒక్కటి సరిపోదు, layers కావాలి."**

**మునుపటి topics తో సంబంధం:**
- **Capability bloat:** Tool usage telemetry తో వాడని tools ని కనుక్కోవచ్చు
- **AuthN/AuthZ:** Audit trail కి observability అవసరం. కానీ observability కూడా ఒక data store, దానికీ authZ కావాలి
- **Accuracy-latency:** Profiling, p95, cost per success, quality monitoring అన్నీ observability మీదే ఆధారపడతాయి

మునుపటి topics లాగే, "ఇంకా ఏమైనా మిస్ అయ్యానా?" pass కావాలన్నా, practice questions కావాలన్నా చెప్పండి.
మొదటి వివరణలో ఇవి లేవు, లేదా చాలా పైపైన మాత్రమే చెప్పాను:

---

## 1. Agent trace ని ఎలా structure చేయాలి (Span hierarchy)

"Traces వాడండి" అని చెప్పాను, కానీ agent trace **ఆకారం** ఎలా ఉండాలో చెప్పలేదు:

```
Session (conversation, చాలా requests)
 └── Task / Request (ఒక user message)
      ├── Turn 1
      │    ├── model.call  (tokens, stop_reason=tool_use)
      │    ├── tool.call: search_orders  (duration, result size)
      │    └── tool.call: get_customer   (parallel)
      ├── Turn 2
      │    ├── model.call
      │    └── subagent: reviewer
      │         ├── model.call
      │         └── tool.call: read_file
      └── Turn 3
           └── model.call  (stop_reason=end_turn)
```

**Design నియమాలు:**
- **Session ID** అనేక requests ని కలుపుతుంది. Multi-turn conversation సమస్యలు ఒక్క request లో కనిపించవు.
- **Turn** స్థాయి spans: "ఎన్ని turns పట్టింది?" అనేది agent efficiency కి ముఖ్యమైన metric.
- **Parallel tool calls, sub-agents** సరైన parent కింద ఉండాలి. లేకపోతే timeline తప్పుగా కనిపిస్తుంది.
- **Span links:** Async fan-out, queues, ఇంకో trace లో కొనసాగే పని కోసం. Parent-child సరిపోని చోట్ల.
- **Consistent naming, attributes:** అన్ని teams ఒకే conventions వాడాలి. లేకపోతే cross-team queries సాధ్యం కాదు.

---

## 2. Context propagation: Trace ఎక్కడ తెగిపోతుంది?

| Boundary | సవాలు | పరిష్కారం |
|---|---|---|
| HTTP services | సులభం | W3C `traceparent` headers |
| **Remote MCP (HTTP)** | Headers పంపొచ్చు | Trace headers propagate చేయడం |
| **Local MCP (stdio)** | Headers లేవు | Protocol metadata (support ఉన్న చోట), లేదా correlation IDs |
| **Message queues, background jobs** | Context కోల్పోతుంది | Message metadata లో trace context పెట్టడం |
| **Sub-agent వేరే process లో** | కొత్త, సంబంధం లేని trace మొదలవుతుంది | Parent context ని స్పష్టంగా పంపడం |
| **Batch API** | Results గంటల తర్వాత వస్తాయి | `custom_id` ని business entity / trace ID కి map చేయడం |
| **Human approval wait** | Trace గంటల పాటు "తెరిచి" ఉంటుంది | Approval ముందు, తర్వాత వేర్వేరు spans, links తో కలపడం |

**Long-running agents:** కొన్ని tracing backends కి max trace duration, span count పరిమితులు ఉంటాయి. గంటల పాటు నడిచే agent ని **linked traces** గా విడగొట్టాల్సి రావొచ్చు.

---

## 3. Replay, reproducibility

Non-determinism గురించి చెప్పాను, కానీ దానికి **పరిష్కారం** చెప్పలేదు:
- **Replay కి కావాల్సినవి:** పూర్తి messages, system prompt version, tool definitions, model ID, parameters, **ప్రతి tool result**.
- **Recorded tool outputs తో replay:** Tools ని నిజంగా మళ్ళీ call చేయకుండా, record చేసిన outputs ఇచ్చి model ప్రవర్తనని మళ్ళీ చూడటం. External state మారినా debug చేయొచ్చు.
- **Trace → Eval case:** Production లో విఫలమైన traces ని eval dataset లోకి మార్చడం. ఒకసారి పట్టుకున్న bug మళ్ళీ రాకుండా regression test అవుతుంది.
- **పరిమితి:** Model non-deterministic కాబట్టి, replay ఒకే output ఇస్తుందని హామీ లేదు. చాలాసార్లు రన్ చేసి distribution చూడాలి.

---

## 4. Alerting: దేని మీద alert పెట్టాలి?

Signals capture చేయడం ఒకటి, **సరైన alerts** పెట్టడం ఇంకొకటి:

| Alert | ఎందుకు |
|---|---|
| **Runaway agent loops** (turns > N, ఒక task కి tokens > N) | ఒక్క stuck agent భారీ ఖర్చు చేయగలదు |
| **Cost spikes / budget burn rate** | Prompt bug, loop, దుర్వినియోగం |
| **`max_tokens` stop_reason rate పెరగడం** | Truncated outputs: silent failure |
| **Refusal rate మార్పు** | Prompt మార్పు, model మార్పు, లేదా దుర్వినియోగ ప్రయత్నాలు |
| **Tool error rate** | Downstream dependency సమస్యలు |
| **Cache hit rate పడిపోవడం** | ఎవరో prompt prefix మార్చారు, ఖర్చు, TTFT అకస్మాత్తుగా పెరుగుతాయి |
| **429 / overloaded errors** | Capacity, rate limits |
| **SLO burn rate** (latency, quality) | Error budget ఎంత వేగంగా అయిపోతోంది |
| **Negative feedback rate** | Quality దిగజారడం |

**Alert fatigue:** ప్రతిదానికీ alert పెడితే ఎవరూ పట్టించుకోరు. User impact ఉన్నవాటి మీద మాత్రమే page చేయాలి. మిగతావి dashboards లో.

---

## 5. Prompt cache observability

ఇది ప్రత్యేకంగా చెప్పాల్సింది:
- `usage` లోని **cache creation**, **cache read** tokens ని track చేయాలి.
- **Cache hit ratio** ఒక ముఖ్యమైన cost, latency metric.
- **సాధారణ సమస్య:** ఎవరో system prompt లో timestamp, user name లాంటి **మారే విలువ** ని prefix మొదట్లో పెడతారు. Cache పూర్తిగా విరిగిపోతుంది. Error ఏదీ రాదు, కేవలం bill, TTFT పెరుగుతాయి. ఈ metric లేకపోతే ఇది కనిపించదు.

---

## 6. Audit logs ≠ Debug logs

ఇవి రెండూ వేర్వేరు requirements ఉన్న వేర్వేరు systems:

| | Debug / Operational telemetry | Audit logs |
|---|---|---|
| ఉద్దేశ్యం | సమస్యలు కనుక్కోవడం | ఎవరు, ఏం, ఎప్పుడు, ఎవరి తరపున చేశారో నిరూపించడం |
| Sampling | ✅ చేయొచ్చు | ❌ **ఎప్పుడూ కాదు**. ప్రతి event ఉండాలి |
| Retention | తక్కువ (రోజులు/వారాలు) | Compliance బట్టి (సంవత్సరాలు కావొచ్చు) |
| Mutability | పర్వాలేదు | **Tamper-evident / immutable** |
| Content | వివరంగా (prompts కావొచ్చు) | Actions, decisions, identities. Sensitive content తక్కువ |
| Access | Engineers | Security, compliance, పరిమితంగా |

**Trap:** "Debug traces ని audit trail గా వాడదాం." Sampling వల్ల events మిస్ అవుతాయి, retention సరిపోదు, ఎవరైనా మార్చొచ్చు.

---

## 7. Security observability (SIEM integration)

Security team కి వేరే signals, వేరే destination కావాలి:
- **Permission denied events, hook blocks:** ఎవరో పదే పదే ప్రయత్నిస్తున్నారా?
- **అనుమానాస్పద tool sequences:** Sensitive data read → వెంటనే external send/fetch (exfiltration pattern)
- **Prompt injection సంకేతాలు:** Untrusted content చదివిన తర్వాత agent ప్రవర్తనలో అకస్మాత్తు మార్పు
- **Unusual volume:** ఒక user/agent అసాధారణంగా ఎక్కువ records access చేయడం
- ఇవి organization యొక్క **SIEM** కి వెళ్ళాలి. Security team ఇప్పటికే అక్కడ పనిచేస్తుంది.

---

## 8. Metrics cardinality

- ❌ **User ID, request ID, prompt text** ని metric labels గా పెడితే, metrics backend పేలిపోతుంది (cardinality explosion). Cost, performance రెండూ దెబ్బతింటాయి.
- ✅ **Metrics:** తక్కువ cardinality labels (model, feature, tenant tier, status)
- ✅ **Traces / logs:** అధిక cardinality వివరాలు (user ID, request ID)
- Per-customer cost కావాలంటే: traces/logs నుండి warehouse లో aggregate చేయడం, లేదా gateway attribution.

---

## 9. Retries, double counting

- SDKs సాధారణంగా కొన్ని errors మీద **automatic retries** చేస్తాయి. App కి ఒకే call లా కనిపిస్తుంది, కానీ నిజానికి 3 attempts జరిగాయి.
- **Latency:** Retries వల్ల tail latency పెరుగుతుంది, కారణం కనిపించదు
- **Errors:** Retry విజయవంతమైతే, అసలు error దాగిపోతుంది
- **Cost:** విఫలమైన attempts కూడా కొన్నిసార్లు tokens ఖర్చు చేస్తాయి
- **పరిష్కారం:** ప్రతి attempt ని విడిగా record చేయాలి (retry count, attempt-level spans). Cost లెక్కలను provider billing తో reconcile చేయాలి.

---

## 10. Streaming-specific observability

- **TTFT ఎక్కడ కొలుస్తున్నారు?** Server దగ్గర కొలిచిన TTFT, user browser లో కనిపించే TTFT కి తేడా ఉంటుంది (network, rendering). User experience కోసం **client-side** కొలత కావాలి.
- **Client disconnects:** User మధ్యలో tab మూసేస్తే stream ఆగుతుంది. అది error నా, abandonment ఆ? వేరుగా classify చేయాలి.
- **Partial outputs:** Stream మధ్యలో విఫలమైతే, అప్పటివరకు వచ్చిన output, tokens ని record చేయాలి.

---

## 11. Thinking content observability

- Extended thinking content debugging కి ఉపయోగపడుతుంది. కానీ:
  - Model, configuration బట్టి thinking **summarized** గా రావొచ్చు, పూర్తిగా కాకపోవచ్చు
  - Thinking అనేది model నిర్ణయానికి **ఖచ్చితమైన వివరణ** అని హామీ లేదు. Debugging aid గా చూడాలి, ground truth గా కాదు
  - Thinking లో కూడా sensitive data ఉండొచ్చు. Redaction, access controls దానికీ వర్తిస్తాయి
- Thinking tokens ఖర్చు, latency లో భాగం. విడిగా track చేయాలి.

---

## 12. Human-in-the-loop time ని వేరు చేయడం

- Agent approval కోసం 20 నిమిషాలు ఎదురుచూస్తే, అది "agent latency" కాదు.
- **Processing time**, **human wait time** విడిగా కొలవాలి. లేకపోతే latency metrics అర్థరహితమవుతాయి, తప్పు optimization నిర్ణయాలు వస్తాయి.
- Human wait time ఒక విలువైన metric: approvals ఎక్కడ bottleneck అవుతున్నాయి? (Approval fatigue, AuthZ topic)

---

## 13. Online evaluation ఖర్చు, multi-tenant visibility

**Online eval ఖర్చు:**
- Production traffic మీద LLM-as-judge రన్ చేయడం కూడా model calls. ప్రతి request మీద రన్ చేస్తే ఖర్చు దాదాపు రెట్టింపు.
- Sampling, చౌకైన judge model, async evaluation వాడాలి.

**Observability ఖర్చే ఒక budget item:**
- Ingestion, storage, online evals. ఇవి AI ఖర్చులో గణనీయమైన భాగం కావొచ్చు. Justification లో వీటినీ లెక్కించాలి.

**Customer-facing observability (multi-tenant SaaS):**
- Customers తమ సొంత usage, cost చూడాలనుకుంటారు.
- అప్పుడు observability data కి **tenant isolation** తప్పనిసరి. ఒక customer dashboard లో ఇంకొకరి data కనిపించకూడదు.

---

### నవీకరించిన Exam Traps (కొత్తవి మాత్రమే) 🪤

| # | Trap | నిజం |
|---|---|---|
| 11 | "ప్రతి request కి విడిగా trace, అంతే" | Session-level correlation లేకపోతే multi-turn సమస్యలు కనిపించవు |
| 12 | "Trace headers automatic గా అన్ని చోట్లకీ వెళ్తాయి" | stdio MCP, queues, batch, sub-processes లో context తెగిపోతుంది |
| 13 | "Debug traces ని audit trail గా వాడండి" | Sampling, retention, immutability requirements వేర్వేరు |
| 14 | "User ID ని metric label గా పెట్టండి" | Cardinality explosion. Traces/logs లో పెట్టాలి |
| 15 | "SDK retries handle చేస్తుంది, మనం track చేయాల్సిన అవసరం లేదు" | Errors, latency, cost దాగిపోతాయి |
| 16 | "Server-side TTFT = user experience" | Client-side కొలత కావాలి |
| 17 | "Thinking content ఖచ్చితమైన వివరణ" | Summarized కావొచ్చు. Ground truth కాదు |
| 18 | "Cache hit rate track చేయాల్సిన అవసరం లేదు" | Prefix మార్పులు silent cost spikes తెస్తాయి |
| 19 | "Agent latency లో approval wait కూడా ఉంటుంది" | Processing, human wait విడిగా కొలవాలి |
| 20 | "ప్రతి production request మీద LLM judge" | Eval ఖర్చు రెట్టింపు. Sampling కావాలి |

---

### సారాంశం 🎯

| స్థాయి | దృష్టి |
|---|---|
| మొదటి వివరణ | సవాళ్లు, AI telemetry, 10 integration mechanisms, selection criteria, layering, capture/sampling/redaction |
| **ఈ వివరణ** | **Span hierarchy, context propagation boundaries, replay, alerting, cache metrics, audit vs debug, security/SIEM, cardinality, retries, streaming, thinking, human wait time, eval/observability ఖర్చు, tenant isolation** |

> **"Data capture చేయడం మొదలు మాత్రమే. సరైన structure (spans, sessions), సరైన connections (propagation, correlation), సరైన destinations (debug, audit, security, finance), సరైన alerts ఉన్నప్పుడే అది observability అవుతుంది."**

మొదటి రెండు వివరణలు కలిపితే **ఏం capture చేయాలి, ఎలా connect చేయాలి, ఏ mechanism ఎంచుకోవాలి** అనేది దాదాపు పూర్తిగా వచ్చేసింది. Architect కోణంలో ఇంకా మిగిలినవి ఎక్కువగా **organization-wide platform, governance, observability ని control గా మార్చడం** గురించే.

---

## 1. Coverage ని హామీ ఇవ్వడం: "Paved road" + enforcement ⚠️

అతి పెద్ద architectural సమస్య: **instrument కాని calls**. ఒక team gateway దాటి నేరుగా API key తో Claude ని call చేస్తే, అది మొత్తం observability కి కనిపించదు (shadow AI).

**Architect పరిష్కారం: సులభమైన దారి + తప్పనిసరి దారి**

| Layer | Mechanism |
|---|---|
| **Paved road** | Central platform team ఒక shared client wrapper / instrumentation library ఇస్తుంది. Tracing, redaction, cost tags, retries అన్నీ built-in. Teams కి సరైన దారే **సులభమైన దారి** |
| **Key governance** | API keys central గా జారీ చేయడం (workspaces వారీగా). Teams సొంత keys తీసుకోలేరు |
| **Network egress** | Provider endpoints కి traffic gateway ద్వారా మాత్రమే వెళ్ళేలా network policy |
| **CI checks** | Wrapper వాడకుండా SDK ని నేరుగా వాడితే lint/CI లో flag |
| **Coverage metric** | Provider billing లోని మొత్తం tokens vs మీ telemetry లో కనిపించే tokens. తేడా = కనిపించని usage |

**సూత్రం:** Observability "best effort" గా ఉంటే, ముఖ్యమైన సమయంలో ఉండదు. **Coverage ని కొలవాలి, enforce చేయాలి.**

---

## 2. Change correlation: మొదట చూడాల్సిన చోటు

AI incidents లో చాలావరకు కారణం **ఏదో మార్పు**: prompt edit, model version, tool definition, config flag, MCP server update, retrieval index rebuild.

- ప్రతి మార్పుని ఒక **event** గా record చేసి, dashboards మీద annotate చేయాలి
- Prompts, configs ని ఒక **versioned registry** లో ఉంచాలి. ప్రతి trace లో ఆ version ID ఉండాలి
- Incident సమయంలో మొదటి ప్రశ్న: *"ఈ metric మారిన సమయానికి దగ్గరగా ఏం మారింది?"*
- ఇది లేకపోతే, టీమ్ గంటల పాటు traces చదువుతుంది. ఒక prompt commit ని చూస్తే 5 నిమిషాల్లో అయిపోయే పని

---

## 3. Observability → Control (Closed loop)

ఇప్పటివరకు observability ని **చూడటానికి** మాత్రమే వాడాను. Architect స్థాయిలో telemetry **చర్యలను** నడిపిస్తుంది:

| Signal | Automated action |
|---|---|
| Canary లో quality regression | Automatic rollback |
| ఒక agent token/turn budget దాటింది | Automatic గా ఆపడం (kill switch) |
| Tenant cost budget దాటింది | Throttle, లేదా చౌకైన model కి route |
| Provider latency/errors పెరిగాయి | Circuit breaker, fallback route |
| Anomalous tool sequence (exfiltration pattern) | Session suspend, security alert |

**Risks:**
- **Noisy signals** మీద automation: తప్పుడు rollbacks, అనవసర throttling
- **Feedback loops:** Automation వల్ల మారిన traffic, మళ్ళీ automation ని trigger చేయడం
- కాబట్టి: Thresholds, cooldowns, human override, ప్రతి automated action ని audit చేయడం

ఇది మునుపటి topics ని కలుపుతుంది: **observability = control plane కి input**.

---

## 4. Build vs Buy, vendor data risk

LLM observability కి ఎంపికలు:

| ఎంపిక | లాభాలు | జాగ్రత్తలు |
|---|---|---|
| **General APM / observability platform** (ఇప్పటికే ఉన్నది) | ఒకే చోట అన్నీ, teams కి పరిచయం | LLM-specific views (prompts, evals) బలహీనంగా ఉండొచ్చు |
| **Specialized LLM observability tool** | Prompt views, eval integration, session replay | ఇంకో tool, ఇంకో data silo |
| **Self-hosted (open source)** | Data మీ నియంత్రణలో | Operational భారం |

**Architect చూడాల్సిన hidden risk:**
- Prompts, responses ని third-party observability vendor కి పంపితే, ఆ vendor ఒక **కొత్త data processor**. Data processing agreements, data residency, subprocessor approvals, security review కావాలి.
- Model provider కి data పంపడానికి approval తీసుకున్నారు, కానీ **observability vendor కి** పంపడానికి తీసుకోలేదు. ఇది సాధారణంగా మిస్ అయ్యే compliance gap.
- **Exit strategy:** OpenTelemetry తో instrument చేస్తే, backend మార్చడం సులభం. Vendor-specific SDK తో చేస్తే lock-in.

---

## 5. Telemetry schema ఒక contract

- Dashboards, alerts, cost reports, automated actions అన్నీ telemetry attribute names మీద ఆధారపడతాయి.
- ఒక team attribute name మారిస్తే (`model` → `gen_ai.request.model`), downstream అంతా నిశ్శబ్దంగా విరిగిపోతుంది. Alerts fire అవ్వవు, ఎవరికీ తెలియదు.
- **Telemetry schema ని ఒక API లాగా treat చేయాలి:** versioning, documentation, breaking changes కి review.
- GenAI semantic conventions ఇంకా మారుతున్నాయి. **Collector లో translation layer** పెడితే, convention మార్పులు apps ని ప్రభావితం చేయవు.

---

## 6. Data lifecycle, legal requirements

మొదటి రెండు వివరణల్లో retention, redaction చెప్పాను. Architect స్థాయిలో ఇంకా:
- **Right to erasure:** ఒక user తన data delete చేయమని అడిగితే, **traces, logs, eval datasets, warehouse** అన్నింటి నుండి తీసేయగలరా? దీనికి telemetry ని user ID (pseudonymized) తో index చేయడం ముందే design చేయాలి.
- **Legal hold:** Litigation సమయంలో కొన్ని logs ని retention policy ప్రకారం delete చేయకూడదు.
- **Data class వారీగా retention:** Metrics (దీర్ఘకాలం), metadata traces (మధ్యస్థం), full prompts (చాలా తక్కువ), audit (compliance ప్రకారం).
- **Regulatory traceability:** కొన్ని domains, regulations లో AI నిర్ణయాలకు (credit, hiring, healthcare) logging, traceability తప్పనిసరి కావొచ్చు. అప్పుడు ఆ logs **debug telemetry కాదు, compliance records**.
- **Eval datasets కూడా:** Production traces నుండి తయారైన eval cases లో user data ఉంటుంది. అదే privacy నియమాలు వర్తిస్తాయి.

---

## 7. "Unknown unknowns" కనుక్కోవడం

Alerts, dashboards **ముందే తెలిసిన** సమస్యలను మాత్రమే పట్టుకుంటాయి. కొత్త రకం failures ని ఎలా కనుక్కోవాలి?
- **Conversation clustering / topic analysis:** వేల conversations ని అంశాల వారీగా group చేసి, ఏ clusters లో negative feedback, escalations ఎక్కువగా ఉన్నాయో చూడటం
- **Intent drift:** Users కొత్త రకం ప్రశ్నలు అడగడం మొదలుపెట్టారా? (మీ eval set లో లేనివి)
- **Failure taxonomy:** విఫలమైన traces ని categories గా classify చేసి, ఏ category పెరుగుతోందో చూడటం
- **Privacy:** ఈ analysis కూడా user data మీదే. Aggregated, privacy-preserving గా చేయాలి, ఎవరు చూడొచ్చో పరిమితి పెట్టాలి

---

## 8. Observability pipeline ని కూడా observe చేయడం

- Collector overload అయి spans **drop** చేస్తుంటే? Sampling config తప్పుగా ఉండి errors కూడా drop అవుతుంటే?
- "Dashboard లో errors లేవు" అంటే **errors లేవని** అర్థమా, **data రావట్లేదని** అర్థమా?
- **Pipeline health metrics:** Dropped spans, export failures, ingestion lag, coverage ratio
- **Heartbeat / synthetic checks:** తెలిసిన test request పంపి, అది telemetry లో కనిపిస్తుందో చెక్ చేయడం

---

## 9. AI-specific incident runbooks

సాంప్రదాయ runbooks ("server down, restart చేయండి") AI సమస్యలకు సరిపోవు. ప్రత్యేక playbooks కావాలి:

| Incident రకం | మొదట చూడాల్సిన telemetry | మొదటి చర్యలు |
|---|---|---|
| **Quality regression** | Change events, feedback rate, eval scores, version వారీగా పోలిక | చివరి మార్పుని rollback |
| **Cost runaway** | Per-tenant/feature tokens, turns per task, cache hit rate | Budget kill switch, loop కనుక్కోవడం |
| **Prompt injection / security** | Tool sequences, permission denials, affected sessions | Sessions suspend, tokens revoke, blast radius అంచనా |
| **Provider degradation** | 429/529 rates, provider latency, request IDs | Fallback route, provider status, support కి request IDs |
| **Data leak (cross-tenant)** | Cache keys, retrieval filters, affected traces | Feature disable, ప్రభావితులను గుర్తించడం, legal/compliance |

**Postmortems:** ప్రతి AI incident తర్వాత: "ఏ telemetry లేకపోవడం వల్ల ఆలస్యంగా కనుక్కున్నాం?" అనే ప్రశ్న అడిగి, ఆ gap ని మూసేయాలి.

---

## 10. Maturity model: దశలవారీగా

అన్నీ ఒకేసారి build చేయలేం. Risk ఆధారంగా ప్రాధాన్యత ఇవ్వాలి:

| Level | సామర్థ్యం | ఎవరికి సరిపోతుంది |
|---|---|---|
| **0** | Provider billing / Console మాత్రమే | Prototype, internal experiments |
| **1** | Gateway / wrapper: అన్ని calls, cost attribution, errors | ప్రారంభ production |
| **2** | End-to-end traces: agent loop, tools, sub-agents, redaction | Customer-facing agents |
| **3** | Quality: feedback, sampled evals, quality SLOs, replay | Business-critical systems |
| **4** | Closed loop: automated rollback, budgets, anomaly response | High-scale, high-risk systems |

**Architect నిర్ణయం:** "ఈ system కి ఏ level కావాలి?" అనేది risk, scale, regulatory requirements బట్టి. Internal prototype కి Level 4 over-engineering. Healthcare agent కి Level 1 నిర్లక్ష్యం.

---

### మూడు వివరణలు కలిపి సారాంశం 🎯

| స్థాయి | దృష్టి |
|---|---|
| మొదటి వివరణ | సవాళ్లు, AI telemetry, integration mechanisms, selection criteria, layering, sampling, redaction |
| రెండవ వివరణ | Span hierarchy, propagation, replay, alerting, cache metrics, audit vs debug, SIEM, cardinality, retries, streaming, thinking, human wait |
| **ఈ వివరణ (Architect)** | **Coverage enforcement, change correlation, closed-loop control, build vs buy + vendor data risk, schema as contract, legal lifecycle, unknown unknowns, pipeline health, AI runbooks, maturity model** |

> **Architect మాట:** *"Engineer ఒక app ని instrument చేస్తాడు. Architect ఒక organization లో ప్రతి AI call కనిపించేలా హామీ ఇస్తాడు, telemetry ని చట్టపరంగా సురక్షితంగా ఉంచుతాడు, దాన్ని నిర్ణయాలకూ automated control కీ input గా మారుస్తాడు, system risk కి తగిన maturity స్థాయిని ఎంచుకుంటాడు."*

# Observability: Advanced Practice Questions 🎯

**సూచన:** ముందు అన్ని ప్రశ్నలకు మీరే జవాబులు రాసుకోండి. జవాబులు, trap వివరణలు చివరలో ఉన్నాయి. ఈ ప్రశ్నలు మూడు వివరణల్లోని అంశాలనూ cover చేస్తాయి.

---

### Q1. అంతా normal, కానీ complaints

ఒక support agent కి error rate 0%, latency SLO లోపలే ఉంది. కానీ "తప్పు జవాబులు వస్తున్నాయి" అని customer complaints పెరుగుతున్నాయి.
**ఏ observability capability లేదు?**

- A) మరిన్ని HTTP error alerts
- B) Quality signals: user feedback, sampled human/LLM-judge review ని trace ID తో కలపడం, `stop_reason` (ఉదా: `max_tokens` truncation) track చేయడం
- C) Gateway పెట్టడం
- D) Latency SLO ని ఇంకా కఠినం చేయడం

---

### Q2. Gateway ఉంది, కానీ debug చేయలేం

Organization అంతా LLM gateway ద్వారా వెళ్తుంది. ప్రతి model request, response log అవుతుంది. కానీ "agent తప్పు tool ఎందుకు ఎంచుకుంది, ఆ tool ఏం తిరిగి ఇచ్చింది?" అని ఒక team debug చేయలేకపోతోంది.
**కారణం, పరిష్కారం?**

- A) Gateway log level ని verbose కి పెంచాలి
- B) Gateway ని ఇంకో vendor తో మార్చాలి
- C) Prompts లో "నీ reasoning explain చేయి" అని కలపాలి
- D) Gateway కి model calls మాత్రమే కనిపిస్తాయి. App లోపల జరిగే tool execution కనిపించదు. App-level OTel traces, Agent SDK hooks (`PreToolUse`/`PostToolUse`) కావాలి

---

### Q3. CFO ప్రశ్న

CFO అడిగారు: *"ప్రతి department నెలవారీ Claude ఖర్చు ఎంత?"* 8 departments, ఒక్కొక్కటి సొంత apps.
**అత్యంత సరైన mechanism?**

- A) Department వారీగా workspaces / API keys, Admin Usage & Cost API (లేదా Console) నుండి report
- B) ప్రతి app లో పూర్తి OTel distributed tracing implement చేయాలి
- C) Claude Code OTel telemetry enable చేయాలి
- D) ప్రతి app నుండి prompts ని warehouse కి export చేయాలి

---

### Q4. తప్పు scope

ఒక team Claude Code OpenTelemetry telemetry enable చేసింది. తమ **customer-facing production agent** (Agent SDK తో build చేసింది) traces ఇప్పుడు కనిపిస్తాయని ఆశిస్తోంది.
**Evaluation?**

- A) సరైనదే. Claude Code telemetry అన్ని Claude usage ని cover చేస్తుంది
- B) సరైనదే, కానీ sampling rate పెంచాలి
- C) తప్పు. Claude Code telemetry developers Claude Code వాడకం గురించి మాత్రమే. Production app కి సొంత instrumentation (OTel, SDK hooks) కావాలి
- D) తప్పు. Gateway ఒక్కటే మార్గం

---

### Q5. అరుదైన failures మిస్ అవుతున్నాయి

Cost కోసం 1% random head sampling పెట్టారు. 0.5% requests లో వచ్చే ఒక serious failure, traces లో దాదాపు ఎప్పుడూ కనిపించట్లేదు.
**ఉత్తమ పరిష్కారం?**

- A) Head sampling ని 10% కి పెంచాలి
- B) Sampling పూర్తిగా ఆపేసి, 100% నిల్వ చేయాలి
- C) Collector లో tail sampling: errors, slow requests, negative feedback, `max_tokens` truncations ఎప్పుడూ ఉంచాలి, సాధారణమైనవి కొంత శాతం. Metrics ని sample చేయకూడదు
- D) Failures ని logs లో మాత్రమే చూస్తే సరిపోతుంది

---

### Q6. Healthcare app, PHI

ఒక healthcare agent full prompts ని observability vendor కి పంపుతుంది. Vendor platform లో ingestion **తర్వాత** redaction rules నడుస్తాయి. Data encrypted in transit.
**ఉత్తమ design?**

- A) Source (app) లోనే redaction, collector లో రెండో layer. Vendor ఒక data processor కాబట్టి agreements, residency, access controls, short retention కూడా చూడాలి
- B) Encryption in transit ఉంది కాబట్టి ప్రస్తుత design సరిపోతుంది
- C) Vendor-side redaction ని మరింత కఠినం చేయాలి
- D) Prompts ని ఎప్పుడూ capture చేయకూడదు, metrics మాత్రమే

---

### Q7. ఒక సంవత్సరం నాటి approvals

Auditors అడిగారు: *"గత సంవత్సరం ₹50,000 పైన ఉన్న ప్రతి agent refund ని ఎవరు approve చేశారు?"* టీమ్ దగ్గర 10% sampled debug traces ఉన్నాయి, 30-రోజుల retention తో.
**సరైన architectural పాఠం?**

- A) Debug trace retention ని ఒక సంవత్సరానికి పెంచాలి
- B) Sampling ని 100% చేస్తే సరిపోతుంది
- C) Warehouse లో traces ని archive చేయాలి
- D) Audit logs వేరే system గా ఉండాలి: unsampled, immutable/tamper-evident, compliance retention, identity + decision + approver తో. Debug traces ఈ requirements తీర్చలేవు

---

### Q8. Per-customer cost metric

50,000 customers ఉన్న SaaS లో `customer_id` ని label గా పెట్టి ఒక token-cost metric సృష్టించారు. Metrics backend ఖర్చు, query time బాగా పెరిగాయి.
**సరైన design?**

- A) Metrics backend ని upgrade చేయాలి
- B) High-cardinality IDs traces/logs లోకి వెళ్ళాలి. Per-customer cost ని warehouse లో aggregate చేయాలి. Metrics labels తక్కువ cardinality తో ఉండాలి (tier, feature, model)
- C) Customers ని random గా sample చేయాలి
- D) Per-customer cost track చేయడం ఆపేయాలి

---

### Q9. Bill మూడు రెట్లు

రాత్రికి రాత్రే token cost 3 రెట్లు, TTFT కూడా పెరిగాయి. Errors లేవు. Traffic మారలేదు.
**మొదట ఏం చూడాలి?**

- A) Provider ధరలు మారాయేమో చూడాలి
- B) Cache read/creation tokens (cache hit ratio), దానితో పాటు change events. ఎవరో prompt prefix లో మారే విలువ (timestamp లాంటిది) పెట్టి caching ని విరగ్గొట్టి ఉండొచ్చు
- C) చౌకైన model కి వెంటనే మారాలి
- D) Rate limits పెంచమని provider ని అడగాలి

---

### Q10. తెగిపోయిన traces

ఒక agent ఒక **local stdio MCP server** ని వాడుతుంది. ఆ server spans, agent trace లో కాకుండా వేర్వేరు, సంబంధం లేని traces గా కనిపిస్తున్నాయి.
**కారణం, పరిష్కారం?**

- A) stdio లో HTTP headers లేవు, కాబట్టి `traceparent` automatic గా వెళ్ళదు. Protocol metadata ద్వారా (support ఉన్న చోట) trace context పంపాలి, లేదా correlation IDs తో కలపాలి
- B) Sampling rate పెంచాలి
- C) MCP server ని తీసేసి tool logic ని agent లోనే రాయాలి
- D) Tracing backend ని మార్చాలి

---

### Q11. Errors 0, p99 ఎక్కువ

Error rate 0%. కానీ p99 latency, p50 కంటే 6 రెట్లు ఎక్కువ. Model spans అన్నీ ఒకే call లా కనిపిస్తున్నాయి.
**అత్యంత సంభావ్య దాగి ఉన్న కారణం, పరిష్కారం?**

- A) Provider నెమ్మదిగా ఉంది. వేరే provider కి మారాలి
- B) పెద్ద prompts. Prompt length తగ్గించాలి
- C) Users నెమ్మదిగా ఉన్న networks లో ఉన్నారు
- D) SDK automatic retries (429/529 లాంటివి) errors ని, అదనపు సమయాన్ని దాచేస్తున్నాయి. Attempt-level spans, retry count record చేయాలి

---

### Q12. Billing vs telemetry తేడా

Provider billing ప్రకారం token usage, మీ telemetry లో కనిపించే దానికంటే 40% ఎక్కువ. Collector pipeline health metrics లో dropped spans **సున్నా**.
**అసలు సమస్య, architectural పరిష్కారం?**

- A) Billing లో పొరపాటు. Provider ని సంప్రదించాలి
- B) Collector ని scale up చేయాలి
- C) Instrument కాని usage (shadow AI): teams wrapper/gateway దాటి నేరుగా keys వాడుతున్నారు. Central key governance, egress policy, paved-road wrapper, CI checks, coverage metric కావాలి
- D) Sampling వల్ల తేడా వస్తోంది

---

### Q13. Flapping rollbacks

Online LLM-judge score కొంచెం పడిపోగానే automatic rollback అయ్యేలా పెట్టారు. ఇప్పుడు రోజుకి చాలాసార్లు deploy → rollback → deploy జరుగుతోంది.
**ఉత్తమ పరిష్కారం?**

- A) Automation పూర్తిగా తీసేయాలి
- B) Judge ని పెద్ద model తో మార్చాలి
- C) Statistically అర్థవంతమైన thresholds, minimum sample size, cooldown periods, human override పెట్టాలి. ప్రతి automated action ని audit చేయాలి
- D) Judge score కాకుండా latency మీద మాత్రమే rollback చేయాలి

---

### Q14. కొత్త observability vendor

ఒక team కొత్త specialized LLM observability SaaS కి full prompts, responses పంపాలనుకుంటోంది. *"Model provider కి data పంపడానికి approval ఇప్పటికే ఉంది కదా"* అని అంటోంది.
**Evaluation?**

- A) సరైనదే. Approval ఇప్పటికే ఉంది
- B) తప్పు. Observability vendor ఒక **కొత్త data processor**. విడిగా data processing agreement, residency, security review కావాలి. Redaction, self-hosting, OTel ద్వారా exit strategy కూడా పరిశీలించాలి
- C) సరైనదే, vendor SOC 2 certified అయితే
- D) తప్పు. Observability కి SaaS ఎప్పుడూ వాడకూడదు

---

### Q15. Prototype కి ఎంత observability?

5 engineers మాత్రమే వాడే ఒక internal prototype కి, team closed-loop automation (auto-rollback, anomaly response, online evals) build చేయాలని plan చేస్తోంది.
**Architect స్పందన?**

- A) మంచిది. Observability ఎప్పుడూ గరిష్టంగా ఉండాలి
- B) Observability అసలు అవసరం లేదు
- C) Gateway మాత్రమే పెట్టాలి, ఎప్పటికీ అంతే
- D) Over-engineering. Risk, scale కి తగిన maturity level (ఉదా: Level 0-1: billing + సరళమైన wrapper) సరిపోతుంది. System production, high-risk వైపు వెళ్తున్న కొద్దీ పెంచాలి

---

### Q16. (Negative) Admin Usage & Cost API కి సరైన ఉపయోగం **కానిది** ఏది?

- A) ఒక నిర్దిష్ట user request కి agent ఎందుకు తప్పు జవాబు ఇచ్చిందో debug చేయడం
- B) Workspace వారీగా నెలవారీ ఖర్చు report
- C) FinOps chargeback, budget tracking
- D) మీ telemetry లోని token totals ని billing తో reconcile చేయడం

---
---

# ✅ జవాబులు, Trap వివరణలు

| Q | జవాబు | Trap | Trap ఎందుకు ఆకర్షిస్తుంది |
|---|---|---|---|
| 1 | **B** | A, C | "Errors" అనగానే HTTP monitoring గుర్తొస్తుంది. కానీ ఇది **silent failure**. 200 OK, తప్పు జవాబు |
| 2 | **D** | A | Verbose logs ఎక్కువ data ఇస్తాయి, కానీ gateway కి **కనిపించనిది** ఇంకా కనిపించదు. C: model explanation observability కాదు |
| 3 | **A** | B | B సాంకేతికంగా పనిచేస్తుంది, కానీ billing ప్రశ్నకు overkill. C పూర్తిగా వేరే scope |
| 4 | **C** | A | "Claude telemetry" అనే పేరు అన్నింటినీ cover చేస్తుందనిపిస్తుంది. Scope ని జాగ్రత్తగా చదవండి |
| 5 | **C** | A | 10% ఇంకా random. అరుదైన failures ఇంకా మిస్ అవుతాయి, ఖర్చు 10 రెట్లు. B ఖర్చు, privacy risk |
| 6 | **A** | B, C | Encryption in transit vendor **లోపల** ఉన్న data ని రక్షించదు. C ఆలస్యం: data అప్పటికే vendor దగ్గర ఉంది |
| 7 | **D** | A, B | A, B ఒక్కొక్కటి ఒక్కో requirement తీరుస్తాయి, కానీ immutability, audit-specific content తీర్చవు. Audit ≠ debug |
| 8 | **B** | A | Bigger backend సమస్యని ఆలస్యం చేస్తుంది, పరిష్కరించదు. D: business requirement వదిలేయడం |
| 9 | **B** | A, C | ధర మార్పు అరుదు, ముందే announce అవుతుంది. C: root cause తెలియకుండా accuracy త్యాగం. "Errors లేవు + cost, TTFT పెరిగాయి" = cache సంకేతం |
| 10 | **A** | C | C trace సమస్యని తీసేస్తుంది కానీ architecture ని పాడుచేస్తుంది. Observability కోసం design మార్చకూడదు |
| 11 | **D** | A | Errors 0 అయినప్పుడు retries గుర్తుకు రావు. Successful retry అసలు error ని దాచేస్తుంది |
| 12 | **C** | B, D | Pipeline health "dropped spans సున్నా" అని ప్రశ్నలోనే ఉంది. B, D ని తోసిపుచ్చుతుంది. Data **పుట్టడమే** telemetry లో లేదు |
| 13 | **C** | A | Automation తీసేయడం ఒక over-correction. సమస్య automation కాదు, **noisy signal మీద automation** |
| 14 | **B** | A, C | "Approval ఉంది" అనేది వేరే recipient కోసం. C: certification ఒక్కటి data processing agreements కి ప్రత్యామ్నాయం కాదు |
| 15 | **D** | A | "ఎక్కువ observability ఎప్పుడూ మంచిది" లా అనిపిస్తుంది. కానీ complexity కూడా ఒక ఖర్చు (accuracy-latency topic) |
| 16 | **A** | — | Admin API aggregated billing data ఇస్తుంది. Per-request debugging కి traces కావాలి |

---

### ఈ topic లో తరచుగా వచ్చే Trap patterns 🪤

1. **"Errors లేవు = సమస్య లేదు"**: Silent failures, hidden retries, cache breaks అన్నీ errors లేకుండానే జరుగుతాయి.
2. **Scope గందరగోళం**: Gateway (model calls మాత్రమే), Claude Code telemetry (developer usage మాత్రమే), Admin API (aggregated billing మాత్రమే). ప్రతి mechanism కి ఒక పరిమితి ఉంటుంది.
3. **"ఎక్కువ data = మంచిది"**: Verbose logs, 100% sampling, full prompts అన్నీ కనిపించనివాటిని కనిపించేలా చేయవు, ఖర్చు, risk మాత్రం పెంచుతాయి.
4. **Encryption ని privacy గా భావించడం**: Transit encryption, vendor లోపల data ని, ఎవరు చూస్తారో అనేదాన్ని రక్షించదు.
5. **ఒక system కి రెండు ఉద్దేశ్యాలు**: Debug traces ≠ audit logs. Metrics ≠ per-entity analytics.
6. **Root cause లేకుండా చర్య**: ముందు change correlation, telemetry చూడండి. Model మార్చడం, provider మార్చడం తర్వాత.
7. **Over-correction**: Automation తీసేయడం, SaaS నిషేధించడం, tracking ఆపేయడం. సరైనది సాధారణంగా **సరిచేయడం**, తీసేయడం కాదు.
8. **ప్రశ్నలోనే ఉన్న clue ని మిస్ చేయడం**: "Dropped spans సున్నా", "errors లేవు", "traffic మారలేదు" లాంటి వివరాలు options ని తోసిపుచ్చడానికే ఉంటాయి.

**ఒక్క ప్రశ్నతో trap పట్టుకోవడం:** *"ఈ mechanism అసలు ఈ ప్రశ్నకు జవాబు చెప్పే data ని **చూడగలదా**? చూడగలిగితే, ఆ data ని సురక్షితంగా, సరైన ఖర్చుతో ఉంచగలదా?"*

కావాలంటే, నాలుగు topics ప్రశ్నలనూ (మొత్తం 59) కలిపి click చేసి జవాబు చూసే interactive quiz page గా చేసి ఇవ్వగలను.
