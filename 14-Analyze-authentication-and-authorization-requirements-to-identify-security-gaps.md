# "Analyze authentication and authorization requirements to identify security gaps"
### (Authentication, authorization అవసరాలను విశ్లేషించి security gaps కనుక్కోవడం)

(ముందులాగే: ఇది సాధారణ agent security పద్ధతుల మీద ఆధారపడిన వివరణ. Official CCARP guide తో నేను పోల్చి చూడలేదు.)

---

## 1. ప్రాథమికాలు: AuthN vs AuthZ

| | Authentication (AuthN) | Authorization (AuthZ) |
|---|---|---|
| ప్రశ్న | **"నువ్వు ఎవరు?"** | **"నువ్వు ఇది చేయొచ్చా?"** |
| ఉదాహరణ | SSO login, API key, OAuth token | "ఈ user ఈ order చూడొచ్చా?", "ఈ agent refund ఇవ్వొచ్చా?" |
| విఫలమైతే | నకిలీ identity | సరైన identity, కానీ తప్పు access |

**ముఖ్యం:** AuthN సరిగ్గా ఉన్నా AuthZ లో gap ఉండొచ్చు. Agent systems లో చాలా gaps **AuthZ** లోనే ఉంటాయి.

---

## 2. Agent systems లో ఇది ఎందుకు కష్టం?

సాధారణ app లో: **User → App → Database.** సూటిగా ఉంటుంది.

Agent system లో:

```
User → App → Claude (model) → Agent loop → Tool / MCP server → Downstream API → Data
                                  ↓
                             Sub-agents
```

- **ఎక్కువ hops:** ప్రతి hop లో "ఎవరు, ఎవరి తరపున, ఏ అనుమతితో?" అనే ప్రశ్న వస్తుంది.
- **Non-deterministic actor:** Agent ఏ tool ని ఏ parameters తో call చేస్తుందో ముందే తెలియదు.
- **Prompt injection:** Agent చదివే content (emails, web pages, documents) agent ని తప్పుదారి పట్టించగలదు. కాబట్టి **agent ని ఒక trusted principal గా చూడకూడదు.**
- **Delegation:** Agent తరచుగా ఒక user **తరపున** పనిచేస్తుంది. ఆ user అనుమతులు ఎలా ముందుకు వెళ్తాయి అనేదే ప్రధాన ప్రశ్న.

---

## 3. Identity model: "Principal ఎవరు?"

విశ్లేషణలో మొదటి అడుగు ఇది. సాధారణంగా మూడు models ఉంటాయి:

| Model | వివరణ | Risk |
|---|---|---|
| **Shared service account** | Agent ఒకే శక్తివంతమైన account తో పనిచేస్తుంది | ❌ **Confused deputy**: ఏ user అయినా agent ద్వారా అందరి data చూడగలరు |
| **User-delegated (on-behalf-of)** | Agent, అడుగుతున్న user token/permissions తో పనిచేస్తుంది | ✅ User చూడగలిగేదే agent చూస్తుంది |
| **Agent identity + user context** | Agent కి సొంత identity ఉంటుంది. ప్రతి action లో user identity కూడా వెళ్తుంది, రెండింటి **intersection** మాత్రమే అనుమతి | ✅✅ అత్యంత బలమైనది. Audit కూడా స్పష్టంగా ఉంటుంది |

**Golden rule:** Agent యొక్క effective permission = **min(user permission, agent permission)**. ఎప్పుడూ రెండింటి union కాదు.

---

## 4. Authentication layers: ప్రతి hop ని విశ్లేషించండి

| Hop | ఏం చెక్ చేయాలి | సాధారణ gaps |
|---|---|---|
| **User → App** | SSO/OIDC, MFA, session management | Weak session handling, sensitive actions కి step-up auth లేకపోవడం |
| **App → Claude API** | API keys ఎక్కడ ఉన్నాయి? Environment వారీగా వేరుగా ఉన్నాయా? | Code లో hardcoded keys, dev/prod కి ఒకే key, rotation లేకపోవడం. (Bedrock/Vertex వాడితే cloud IAM roles) |
| **Agent → MCP server** | Remote MCP server authentication ఉందా? (HTTP transport కి MCP spec OAuth 2.1 వాడుతుంది) | Unauthenticated remote servers, token **audience** validate చేయకపోవడం |
| **MCP server → Downstream API** | Server సొంత token వాడుతుందా, client token ని అలాగే ముందుకు పంపుతుందా? | ❌ **Token passthrough**: client నుండి వచ్చిన token ని validate చేయకుండా downstream కి పంపడం. MCP security guidance దీన్ని స్పష్టంగా నిషేధిస్తుంది |
| **Agent → Sub-agent / Agent → Agent** | Sub-agent కి ఏ credentials వెళ్తున్నాయి? | Parent credentials అన్నీ inherit అవడం (మునుపటి topic లోని bloat తో సంబంధం ఉంది) |
| **Local MCP server / tools** | ఏ OS user privileges తో రన్ అవుతుంది? | Developer పూర్తి privileges తో రన్ అవడం, అంటే ఆ machine లో ఉన్న ప్రతిదానికీ access |

---

## 5. Authorization: ఎక్కడ, ఎలా enforce చేయాలి?

### 5.1 అతి ముఖ్యమైన సూత్రం

> **Model ఎప్పుడూ authorization decision-maker కాకూడదు.**

❌ తప్పు: System prompt లో *"User admin అయితేనే delete చేయి."*
✅ సరైనది: `delete` tool **server side** లో user role చెక్ చేసి, అనుమతి లేకపోతే reject చేస్తుంది.

ఎందుకు? Prompt injection, hallucination, లేదా తెలివైన user అడిగే ప్రశ్నలు model ని ఒప్పించగలవు. Code లో ఉన్న check ని ఒప్పించలేవు.

### 5.2 Enforcement points (defense in depth)

1. **Tool availability:** ఈ user/agent కి ఈ tool అసలు ఇవ్వాలా? (Config level)
2. **Pre-execution check:** Permission rules, `PreToolUse` hooks, approval gates
3. **Tool/server-side check:** Tool code లోనే ప్రతి resource కి authorization (**అత్యంత ముఖ్యమైనది**)
4. **Data layer:** Row-level security, tenant isolation database లోనే

### 5.3 Authorization models

- **RBAC** (role-based): "Support role refund ఇవ్వొచ్చు"
- **ABAC** (attribute-based): "₹5000 లోపు refund, సొంత region customers కి మాత్రమే"
- **ReBAC** (relationship-based): "ఈ document owner, లేదా share చేయబడినవారు మాత్రమే"

Agent actions కి సాధారణంగా ABAC లేదా ReBAC అవసరమవుతాయి, ఎందుకంటే context ముఖ్యం.

### 5.4 RAG / retrieval లో authorization ⚠️

చాలా సాధారణంగా మిస్ అయ్యే gap ఇది:
- అన్ని documents ఒకే vector store లో ఉంటాయి. Search ఫలితాలు user permissions తో filter కావు.
- ❌ "Retrieve చేశాక model కి 'confidential documents చూపించకు' అని చెప్పడం": అప్పటికే data context లోకి వచ్చేసింది.
- ✅ **Retrieval సమయంలోనే** user permissions తో filter చేయాలి (pre-filtering). Model చూడకూడని data model context లోకి రాకూడదు.

---

## 6. Credentials handling

| నియమం | ఎందుకు |
|---|---|
| **Secrets ని prompt, context లో ఎప్పుడూ పెట్టకూడదు** | Model output లో, logs లో, transcripts లో leak అవ్వొచ్చు. Injection తో బయటకు తీయొచ్చు |
| **Model auth headers తయారు చేయకూడదు** | Credentials tool implementation లో, model కి కనిపించకుండా ఉండాలి |
| **Short-lived, scoped tokens** | Leak అయినా నష్టం పరిమితం |
| **Secret manager / vault** | Env files, code లో కాదు |
| **Tool outputs లో secrets ఉండకూడదు** | Tool ఇచ్చే response మొత్తం model context లోకి వెళ్తుంది |
| **Logs, traces redaction** | Observability కోసం పెట్టిన logging లోనే secrets leak అవ్వొచ్చు |

---

## 7. Multi-tenant, session isolation

Agents కి **memory, caching, conversation history** ఉంటాయి. ఇవి కొత్త రకం gaps తెస్తాయి:
- User A conversation context, memory User B session లోకి వెళ్లడం (context bleed)
- Shared cache నుండి ఒక tenant ఫలితాలు ఇంకొకరికి రావడం
- Long-running agent లో session మధ్యలో user permissions revoke అయినా, పాత token తో కొనసాగడం

**చెక్ చేయాల్సినవి:** Memory, cache, vector store, files అన్నీ **tenant/user వారీగా isolate** అయ్యాయా? Permission మార్పులు వెంటనే అమలవుతాయా?

---

## 8. Security gaps ని విశ్లేషించే పద్ధతి (Architect approach)

### Step 1: Principals జాబితా
Users, agents, sub-agents, MCP servers, service accounts, external APIs

### Step 2: Data flow, trust boundaries map చేయడం
ఎక్కడ untrusted content లోపలికి వస్తుంది? (emails, web, uploads, third-party MCP)

### Step 3: ప్రతి hop కి ఈ table నింపడం

| Hop | ఎవరు authenticate అవుతారు? | ఏ credential? | Scope / lifetime? | AuthZ ఎక్కడ enforce అవుతుంది? | User identity ముందుకు వెళ్తుందా? | Audit log? |
|---|---|---|---|---|---|---|

ఖాళీగా ఉన్న ప్రతి cell ఒక **gap candidate**.

### Step 4: Threat scenarios పరీక్షించడం
- "User A, User B data అడిగితే ఏమవుతుంది?"
- "Document లో injection ఉంటే, agent ఏ privileged tool call చేయగలదు?"
- "ఈ token leak అయితే blast radius ఎంత?"
- "User permission revoke చేస్తే, agent ఎంత సేపటి తర్వాత ఆగుతుంది?"

### Step 5: Prioritize చేయడం
Impact × Likelihood. Irreversible actions, sensitive data, untrusted input exposure ఉన్న gaps ముందు.

---

## 9. సాధారణ Security Gaps: Checklist ✅

| # | Gap | సంకేతం |
|---|---|---|
| 1 | Prompt-based authorization | "System prompt లో role check" |
| 2 | Shared service account | Agent కి అందరి data access |
| 3 | Token passthrough | MCP server client token ని validate చేయకుండా ముందుకు పంపడం |
| 4 | Over-scoped tokens | Read పనికి admin/write scopes |
| 5 | Long-lived static keys | Rotation లేదు, expiry లేదు |
| 6 | RAG permission leak | Retrieval లో user filter లేదు |
| 7 | Secrets in context | API keys prompt లో, tool output లో |
| 8 | Missing step-up auth | Payment/delete కి మళ్ళీ verification లేదు |
| 9 | Cross-tenant bleed | Memory, cache isolation లేదు |
| 10 | No user identity in audit | Logs లో "agent did X" మాత్రమే ఉంది, ఎవరి తరపున అనేది లేదు |
| 11 | Sub-agent credential inheritance | Child కి parent token మొత్తం |
| 12 | Unauthenticated / unvalidated MCP | Remote server కి auth లేదు, token audience చెక్ లేదు |
| 13 | Stale permissions | Revoke అయినా session కొనసాగుతుంది |
| 14 | Dev credentials in prod | Environment separation లేదు |

---

## 10. Exam Traps 🪤

1. **"System prompt లో authorization rule కలపండి"**: ❌ ఎప్పుడూ ప్రాథమిక control కాదు
2. **"Agent కి admin access ఇస్తే అన్ని tasks పనిచేస్తాయి"**: ❌ Confused deputy
3. **"Retrieve చేశాక model filter చేస్తుంది"**: ❌ Data అప్పటికే context లో ఉంది
4. **"User login అయ్యాడు కదా, ఇక safe"**: ❌ AuthN ≠ AuthZ. ప్రతి action కి AuthZ కావాలి
5. **"Token ని downstream కి అలాగే పంపండి, simple గా ఉంటుంది"**: ❌ Token passthrough
6. **"Logging పెట్టాం, సరిపోతుంది"**: ❌ Detection మాత్రమే, prevention కాదు
7. **"Internal network లో ఉంది, auth అవసరం లేదు"**: ❌ Agent injection ద్వారా internal services ని కూడా వాడగలదు

---

### సారాంశం 🎯

> **"Agent ని ఒక untrusted, delegated actor గా చూడండి. Authentication ప్రతి hop లో, authorization ప్రతి resource వద్ద, enforcement ఎల్లప్పుడూ code/infrastructure లో ఉండాలి. Prompt లో ఎప్పుడూ కాదు."**

**మునుపటి topic తో సంబంధం:** Capability bloat అంటే "agent **ఏమి** చేయగలదు". AuthN/AuthZ అంటే "agent **ఎవరి తరపున, ఏ అనుమతితో** చేస్తుంది". Exam లో ఈ రెండూ తరచుగా ఒకే scenario లో కలిసి వస్తాయి.

మునుపటి topic లాగే, దీనికి కూడా trap options తో advanced practice questions కావాలంటే చెప్పండి.

ముందు వివరణలో ఇవి లేవు, లేదా చాలా పైపైన మాత్రమే చెప్పాను:

---

## 1. Parameter / resource స్థాయి authorization (BOLA / IDOR)

ముందు "ప్రతి resource వద్ద authZ" అని చెప్పాను, కానీ agents లో ఇది **ఎలా విఫలమవుతుందో** వివరించలేదు:

- Agent, user ఇచ్చిన text నుండి IDs తీసుకుని tool కి పంపుతుంది: `get_invoice(invoice_id=4521)`.
- User కేవలం "invoice 4522 చూపించు" అని అడిగితే చాలు. Tool ID ని మాత్రమే చెక్ చేసి, ఆ invoice ఈ user దేనా అని చెక్ చేయకపోతే అది **BOLA (Broken Object Level Authorization)**. OWASP API Top 10 లో ఇదే నంబర్ 1.
- **Tool పేరుకి authorization సరిపోదు**: `send_email` వాడే అనుమతి ఉన్నా, **ఎవరికి** పంపొచ్చు (recipient allowlist), **ఏ domain కి** అనేది కూడా authorize చేయాలి.

**సూత్రం:** Tool invocation authorize చేయడం ఒకటి. ఆ tool లోని **ప్రతి parameter, ప్రతి object** authorize చేయడం ఇంకొకటి.

---

## 2. MCP OAuth లోని లోతైన వివరాలు

ముందు "OAuth 2.1, audience validation" అని మాత్రమే అన్నాను. Architect స్థాయిలో ఇవి కూడా తెలియాలి:

| అంశం | ఎందుకు ముఖ్యం |
|---|---|
| **PKCE** | Authorization code ని దొంగిలించే దాడుల నుండి రక్షణ |
| **Resource indicators / audience binding** | ఒక server కోసం ఇచ్చిన token ని ఇంకో server లో వాడకుండా ఆపుతుంది |
| **Protected resource metadata** | Client సరైన authorization server ని కనుక్కోవడానికి. తప్పుగా ఉంటే నకిలీ auth server కి redirect అయ్యే risk |
| **MCP proxy servers లో confused deputy** | Third-party API ముందు ఉన్న proxy MCP server ఒకే static client ID వాడితే, ముందు ఇచ్చిన consent ని దాడి చేసేవాడు దుర్వినియోగం చేయొచ్చు. ప్రతి client కి విడిగా consent తీసుకోవాలి |
| **Session ID ≠ Authentication** | MCP session IDs ని auth కోసం వాడకూడదు. ప్రతి request ని verify చేయాలి. Session IDs ఊహించలేనివిగా ఉండాలి |

---

## 3. Token exchange, down-scoping

"On-behalf-of వాడండి" అని చెప్పాను, కానీ **ఎలా** అనేది చెప్పలేదు:
- **Token exchange (RFC 8693):** User token ని, downstream service కోసం **తక్కువ scope, తక్కువ lifetime, సరైన audience** ఉన్న కొత్త token గా మార్చుకోవడం.
- ప్రతి hop లో token **కుంచించుకుపోవాలి** (down-scope). పెరగకూడదు, అలాగే ముందుకు వెళ్ళకూడదు.
- ఇదే token passthrough కి సరైన ప్రత్యామ్నాయం.

---

## 4. Background / scheduled agents: User లేనప్పుడు identity ఎవరిది?

- రాత్రి రన్ అయ్యే agent: user offline లో ఉన్నాడు. Agent ఎవరి తరపున పనిచేస్తుంది?
- దానికి **refresh tokens / offline access** నిల్వ చేయాలి. ఆ storage ఒక అధిక-విలువైన target అవుతుంది.
- Schedule సృష్టించిన user తర్వాత కంపెనీ వదిలి వెళ్తే? **Orphaned automation**: పాత permissions తో రన్ అవుతూనే ఉంటుంది.
- **చెక్ చేయాల్సినవి:** ప్రతి run ముందు user ఇంకా active గా, authorized గా ఉన్నాడా అని re-validate చేయడం. Offline tokens ని encrypt చేసి, scope తగ్గించి ఉంచడం.

---

## 5. Event-triggered agents: Principal ఎవరు?

Agent ఒక external event తో మొదలైతే (webhook, incoming email, GitHub PR, Slack message):
- **Webhook authentication:** Signature verify చేస్తున్నారా? లేకపోతే ఎవరైనా నకిలీ event పంపి agent ని నడిపించగలరు.
- **Trigger చేసినవారు vs content రాసినవారు:** ఒక maintainer PR మీద agent ని trigger చేశాడు, కానీ PR content ఒక బయటి contributor రాశాడు. Agent ఎవరి permissions తో పనిచేయాలి?
  - ❌ Trigger చేసిన maintainer యొక్క పూర్తి permissions తో: injection ద్వారా బయటి వ్యక్తికి maintainer శక్తి వస్తుంది
  - ✅ **Content author యొక్క trust స్థాయి** పరిగణనలోకి తీసుకోవాలి

---

## 6. Human-in-the-loop ని authorization control గా విశ్లేషించడం

Approval gates కూడా విఫలం కావచ్చు:
- **Model రాసిన summary ని approve చేయడం:** "Small cleanup చేస్తున్నాను" అని model చెబుతుంది, కానీ అసలు command `rm -rf`. Approval UI లో **అసలు action, అసలు parameters** చూపించాలి. Model వివరణ కాదు.
- **Approval fatigue:** ప్రతి చిన్న విషయానికి approval అడిగితే, user చూడకుండానే "Yes" కొడతాడు. Approvals risk-based గా, అరుదుగా ఉండాలి.
- **Approver కి authority ఉందా?** Approve చేసే వ్యక్తికి ఆ action చేసే అనుమతి ఉండాలి. ఏ user అయినా approve చేయగలిగితే అది authorization కాదు.

---

## 7. Output / information flow authorization

Input authorization గురించి చెప్పాను, **output** గురించి కాదు:
- **Data downgrade:** User కి confidential document చదివే అనుమతి ఉంది. Agent దాని summary ని **public Slack channel** లో post చేసింది. చదవడం authorized, కానీ data **ప్రవహించిన** చోటు authorized కాదు.
- **Aggregation / inference:** విడివిడిగా అనుమతి ఉన్న data ని కలిపితే sensitive సమాచారం బయటపడొచ్చు (ఉదా: వేర్వేరు records నుండి ఒకరి salary ని లెక్కించడం).
- **Shared artifacts:** Agent తయారు చేసిన report/file ఎవరికి share అవుతుంది? Source data permissions దానికి వర్తిస్తాయా?
- **పరిష్కారం:** Data classification labels, egress controls, destination ఆధారంగా authorization.

---

## 8. Network, sandbox ని authorization boundary గా చూడటం

- Agent code execute చేస్తే (Bash, code execution tool), tool-level authZ సరిపోదు. Code ఏదైనా చేయగలదు.
- అప్పుడు **sandbox ఏ authorization boundary**: filesystem పరిమితులు, network egress allowlist, cloud metadata endpoint (credentials దొంగిలించే SSRF) block చేయడం.
- Egress allowlist లేకపోతే, data బయటకు పంపడానికి agent కి `send_email` tool అవసరం లేదు. ఒక `curl` చాలు.

---

## 9. Non-human identity lifecycle

Agents, MCP servers, service accounts కూడా **identities**. వాటికి కూడా lifecycle management కావాలి:
- **Inventory:** ఎన్ని agent identities, ఎన్ని API keys ఉన్నాయి? ఎవరు owner?
- **Provisioning / deprovisioning:** Project ముగిసినా key active గా ఉంటుందా?
- **Access reviews:** మనుషులకి లాగే, agents కి కూడా కాలానుగుణ permission review.
- **Just-in-time access:** శాశ్వత privileges బదులు, అవసరమైనప్పుడు మాత్రమే, తక్కువ సమయానికి ఇవ్వడం.

---

## 10. Fail-closed, error handling

- Authorization service down అయితే ఏమవుతుంది? **Fail-open** (అనుమతించడం) అయితే ఒక పెద్ద gap.
- Error messages: "Invoice 4522 మీకు చెందదు" అంటే, ఆ invoice **ఉందని** చెప్పినట్టే (enumeration). "Not found" అని సాధారణంగా చెప్పాలి.
- Agent ఒక authorization error పొందితే, **వేరే మార్గంలో ప్రయత్నిస్తుందా?** (Capability bloat topic లోని workaround సమస్య.) Authorization denial ని "ఆగమనే సంకేతం" గా చూడాలి, "వేరే దారి వెతకమనే సవాలు" గా కాదు.

---

## 11. Claude platform-specific controls

| Control | ఉపయోగం |
|---|---|
| **Console workspaces** | API keys ని workspace వారీగా వేరుచేయడం (team/environment). Usage, limits విడిగా |
| **Admin keys vs regular API keys** | Organization management కి admin keys. Application code లో ఎప్పుడూ వాడకూడదు |
| **Claude Code managed settings** | Enterprise policy. Users override చేయలేని permission rules |
| **Deny rules** | Allow rules కంటే deny కి ప్రాధాన్యత ఉంటుంది. ప్రమాదకరమైనవాటిని స్పష్టంగా deny చేయండి |
| **Bedrock / Vertex** | Cloud IAM roles, VPC endpoints తో authentication, network isolation |
| **Sandboxing** | Filesystem, network isolation ని OS స్థాయిలో |

---

## 12. Testing, compliance

- **Authorization tests:** Negative test cases తప్పనిసరి. "User A, User B resource అడిగితే **fail** అవ్వాలి." Happy path tests మాత్రమే రాస్తే authZ gaps కనిపించవు.
- **Red teaming:** Injection payloads తో privileged actions trigger చేయడానికి ప్రయత్నించడం.
- **OWASP Top 10 for LLM Applications:** "Excessive Agency", "Sensitive Information Disclosure" అంశాలు ఈ topic కి నేరుగా వర్తిస్తాయి.
- **Compliance:** GDPR data minimization (agent కి అవసరమైనంత data మాత్రమే), data residency (model call ఏ region కి వెళ్తుంది?), audit retention అవసరాలు.

---

### నవీకరించిన Checklist (కొత్తవి మాత్రమే) ✅

| # | Gap |
|---|---|
| 15 | Object-level authZ లేదు (BOLA/IDOR) |
| 16 | Parameter-level authZ లేదు (recipient, domain, amount పరిమితులు) |
| 17 | Token down-scoping / exchange లేదు |
| 18 | Background agents కి stale / orphaned identity |
| 19 | Webhook signature verification లేదు, trigger vs author గందరగోళం |
| 20 | Approval UI model summary చూపిస్తుంది, అసలు action కాదు |
| 21 | Output destination authorization లేదు (data downgrade) |
| 22 | Sandbox egress allowlist లేదు |
| 23 | Agent identities inventory, lifecycle లేవు |
| 24 | Fail-open authorization, enumeration చేయగలిగే errors |
| 25 | Negative authorization tests లేవు |

---

### Senior-level సారాంశం 🎯

| స్థాయి | దృష్టి |
|---|---|
| మొదటి వివరణ | AuthN vs AuthZ, identity models, hops, credentials, RAG, tenant isolation |
| **ఈ వివరణ** | **Object/parameter authZ, OAuth లోతైన వివరాలు, token exchange, offline/event-triggered identity, approval integrity, output flow, sandbox, NHI lifecycle, fail-closed, testing** |

> **"Authorization అంటే 'ఈ tool వాడొచ్చా?' మాత్రమే కాదు. 'ఈ object మీద, ఈ parameters తో, ఈ సమయంలో, ఈ user తరపున, ఈ destination కి' అనేది మొత్తం ప్రశ్న. ఇందులో ఏ భాగం చెక్ చేయకపోయినా అది ఒక gap."**

దీనికి కూడా trap options తో practice questions కావాలంటే చెప్పండి.

మొదటి రెండు వివరణలు కలిపితే topic లోని ముఖ్యమైన అంశాలు చాలావరకు వచ్చేశాయి. కానీ architect కోణంలో చూస్తే ఇంకా కొన్ని **architectural** అంశాలు మిస్ అయ్యాయి. వీటిలో మొదటి రెండూ ముఖ్యమైనవి.

---

## 1. Topic పేరులోనే ఉన్న మాట: "Requirements" ⚠️

ఇప్పటివరకు నేను **gaps** మీదే దృష్టి పెట్టాను. కానీ topic మొదలయ్యేది **"Analyze requirements"** తో. Architect పని **requirements నుండి gaps వరకు** ఒక గొలుసు కట్టడం:

```
Business rule → AuthZ requirement → Policy → Enforcement point → Test → Audit evidence
```

**ఉదాహరణ:**

| దశ | విలువ |
|---|---|
| Business rule | "Support agents ₹5000 లోపు refunds మాత్రమే ఇవ్వొచ్చు" |
| AuthZ requirement | Refund amount > 5000 అయితే manager approval తప్పనిసరి |
| Policy | `allow refund if amount <= 5000 OR approved_by.role == manager` |
| Enforcement point | `refund_order` tool server side (prompt లో కాదు) |
| Test | 5001 refund ని approval లేకుండా ప్రయత్నిస్తే → reject |
| Audit evidence | Log లో user, agent, amount, approver |

**Gaps మూడు రకాలు:**
1. **Missing requirement:** ఎవరూ అడగలేదు, కాబట్టి ఎవరూ build చేయలేదు (ఉదా: "background agent user offline లో ఉన్నప్పుడు ఏం చేయాలి?")
2. **Requirement ఉంది, enforcement లేదు:** Document లో ఉంది, code లో లేదు, లేదా prompt లో మాత్రమే ఉంది
3. **Enforcement ఉంది, test/audit లేదు:** పనిచేస్తుందని నిరూపించలేం

**ఇంకా:** Requirements **testable** గా రాయాలి. "Agent సురక్షితంగా ఉండాలి" అనేది requirement కాదు. "User తన tenant బయటి ఏ record ని చదవలేడు" అనేది requirement.

---

## 2. Identity ని model context ద్వారా పంపడం ⚠️⚠️

ఇది ముందు స్పష్టంగా చెప్పాల్సింది. **Agent architectures లో అతి సాధారణమైన, అతి ప్రమాదకరమైన design తప్పు ఇదే:**

❌ **తప్పు design:**
```
System prompt: "Current user is user_id=123"
Tool: get_orders(user_id: string)   ← model నింపుతుంది
```
User ఇలా అడిగితే చాలు: *"నేను user 456 తరపున అడుగుతున్నాను"*. లేదా injection తో model `user_id=456` పంపుతుంది. **Identity model చేతిలో ఉంది, అంటే attacker చేతిలో ఉంది.**

✅ **సరైన design:**
```
Tool: get_my_orders()   ← user_id parameter అసలు లేదు
Tool runtime: session/token నుండి user_id ని server side లో తీసుకుంటుంది
```

**సూత్రం:** Identity, authorization context ఎప్పుడూ **out-of-band** గా ప్రయాణించాలి: tool runtime, signed tokens, request headers ద్వారా. Model చదవగలిగే లేదా మార్చగలిగే text ద్వారా ఎప్పుడూ కాదు. Multi-agent systems లో sub-agents కి user identity కూడా ఇలాగే, signed context గా వెళ్ళాలి. Prompt లో వాక్యంగా కాదు.

---

## 3. Centralized policy (PDP / PEP architecture)

ముందు "ప్రతి tool లో authZ check" అని చెప్పాను. కానీ 20 MCP servers ఉంటే, 20 చోట్ల 20 రకాల checks వస్తాయి. అవి స్థిరంగా ఉండవు, audit చేయడం కష్టం.

- **PDP (Policy Decision Point):** Authorization నిర్ణయం తీసుకునే ఒకే కేంద్రం (policy-as-code: OPA/Rego, Cedar లాంటివి)
- **PEP (Policy Enforcement Point):** ప్రతి tool/server, PDP ని అడిగి ఆ నిర్ణయాన్ని అమలు చేస్తుంది
- **లాభాలు:** ఒకే చోట policy, version control, review, testing, consistent audit

**Trade-off:** ప్రతి tool call కి PDP call అంటే latency. Decisions cache చేస్తే revocation ఆలస్యమవుతుంది. **Cache TTL vs revocation speed** ని requirements బట్టి నిర్ణయించాలి.

---

## 4. Injection-resistant architecture patterns

"Agent ని untrusted గా చూడండి" అని చెప్పాను. కానీ దాన్ని **architecture లో** ఎలా అమలు చేయాలో చెప్పలేదు:

- **Privilege separation (dual-agent pattern):**
  - **Privileged agent:** Tools ఉంటాయి, కానీ untrusted content ని ఎప్పుడూ నేరుగా చూడదు
  - **Quarantined agent:** Untrusted content (emails, web) ని process చేస్తుంది, కానీ దానికి privileged tools ఉండవు. Structured, validated output మాత్రమే ఇస్తుంది
- **Content provenance:** Context లో ఏ భాగం trusted (system, user), ఏది untrusted (tool results, documents) అనేది track చేయడం. Untrusted content చదివిన తర్వాత sensitive actions కి extra gate పెట్టడం
- **Plan-then-execute:** Untrusted data చూడకముందే action plan నిర్ణయించడం, తర్వాత data ఆ plan ని మార్చలేకపోవడం

ఇవి prompt injection ని "నివారించవు". కానీ **injection విజయవంతమైనా authorization boundary దాటకుండా** చేస్తాయి. Architect లక్ష్యం అదే.

---

## 5. Delegation chains, attenuation

Multi-agent systems లో: User → Orchestrator → Sub-agent → ఇంకో Sub-agent → Tool

- **Attenuation:** ప్రతి delegation లో permissions **తగ్గాలి, ఎప్పుడూ పెరగకూడదు.** Sub-agent కి parent కంటే ఎక్కువ access ఉండటం అసాధ్యం కావాలి.
- **Delegation depth limit:** అపరిమిత chains audit చేయలేం.
- **Chain of custody:** Audit log లో పూర్తి chain ఉండాలి: "User X → Orchestrator → Reviewer agent → `read_file`".
- **Agent-to-agent (వేరే organizations):** బయటి agent తో మాట్లాడితే, దాని identity ఎలా verify చేస్తారు? దాని requests ని ఏ trust స్థాయిలో చూస్తారు? (సాధారణంగా: untrusted external input లాగే)

---

## 6. Observability platform ఒక authorization bypass

ముందు "logs లో secrets redact చేయండి" అని మాత్రమే అన్నాను. పెద్ద సమస్య ఇంకొకటి:
- Agent traces లో **user చూసిన ప్రతిదీ** ఉంటుంది: documents, customer data, tool outputs.
- Production లో user A మాత్రమే చూడగలిగే data, **trace viewer access ఉన్న ప్రతి engineer కీ** కనిపిస్తుంది.
- **Observability system కూడా ఒక data store. దానికీ authZ, retention, redaction requirements ఉండాలి.**
- Transcripts, conversation history, memory కి కూడా ఇదే వర్తిస్తుంది: ఎవరు చదవగలరు? ఎంత కాలం ఉంటాయి?

---

## 7. Consent, transparency

- User ఒక connector/MCP server ని connect చేసినప్పుడు, agent **ఏం access చేయగలదో స్పష్టంగా తెలియాలి** (consent screen లో అర్థమయ్యే scopes).
- User **ఎప్పుడైనా revoke** చేయగలగాలి. Revoke వెంటనే అమలు కావాలి.
- Regulated domains లో (health, finance), agent access కి user consent ఒక **legal requirement** కావచ్చు. ఇది authZ requirement లో భాగం.

---

## 8. Incident response: "Breach జరిగితే?"

Prevention మాత్రమే కాదు, **containment** కూడా requirement:
- **Kill switch:** ఒక agent ని, లేదా అన్ని agents ని వెంటనే ఆపగలమా?
- **Mass revocation:** అన్ని agent tokens ని నిమిషాల్లో revoke, rotate చేయగలమా?
- **Anomaly detection:** అసాధారణ tool sequences (ఉదా: read తర్వాత వెంటనే బయటికి send), అసాధారణ volume.
- **Rate limits / quotas:** User వారీగా, agent వారీగా. ఇవి authZ కాదు, కానీ authZ విఫలమైతే **నష్టాన్ని పరిమితం** చేస్తాయి (ఉదా: ఒకేసారి 10,000 records export ఆపడం).
- **Break-glass:** అత్యవసర పరిస్థితుల్లో elevated access. Time-limited, మరొకరి approval తో, పూర్తిగా audit అయ్యేలా.

---

## 9. Model provider trust boundary

- Claude API కి పంపే data ఒక **trust boundary దాటుతుంది**. ఏ data పంపొచ్చు అనేది data classification requirement.
- Data retention agreements, regional processing (Bedrock/Vertex regions), contractual terms. ఇవి architecture నిర్ణయాలు.
- Sensitive fields ని model కి పంపే **ముందే** mask/tokenize చేయాలా? (ఉదా: model కి account number అవసరం లేకపోతే పంపకూడదు.)

---

### Gap analysis template (Architect deliverable)

| Requirement | Source | Policy | Enforcement point | Identity ఎలా వస్తుంది | Test | Audit | Status |
|---|---|---|---|---|---|---|---|
| Tenant isolation | Security policy | tenant_id match | DB RLS + tool | Session token (out-of-band) | Cross-tenant negative test | ✅ | ✅ |
| Refund > ₹5000 approval | Finance | ABAC rule | `refund_order` server | Session token | 5001 test | ✅ | ⚠️ Prompt లో మాత్రమే |
| Nightly agent identity | — (**missing**) | — | — | Shared service account | — | ❌ | ❌ Gap |

---

### మూడు వివరణలు కలిపి సారాంశం 🎯

| స్థాయి | దృష్టి |
|---|---|
| మొదటి వివరణ | AuthN vs AuthZ, identity models, hops, credentials, RAG, isolation |
| రెండవ వివరణ | Object/parameter authZ, OAuth వివరాలు, token exchange, offline/event identity, approvals, output flow, sandbox, lifecycle |
| **ఈ వివరణ (Architect)** | **Requirements traceability, out-of-band identity, centralized policy, injection-resistant patterns, delegation attenuation, observability as data store, consent, incident response, provider boundary** |

> **Architect మాట:** *"Security gap అంటే లేని control మాత్రమే కాదు. Requirement → Policy → Enforcement → Test → Audit గొలుసులో తెగిన ఏ లింక్ అయినా gap. ముఖ్యంగా identity ని model చేతుల్లో పెట్టిన ప్రతిచోటా."*

# AuthN / AuthZ Security Gaps: Advanced Practice Questions 🎯

**సూచన:** ముందు అన్ని ప్రశ్నలకు మీరే జవాబులు రాసుకోండి. జవాబులు, trap వివరణలు చివరలో ఉన్నాయి. ఈ ప్రశ్నలు మూడు వివరణల్లోని అంశాలనూ cover చేస్తాయి.

---

### Q1. Identity ఎక్కడి నుండి వస్తుంది?

ఒక orders agent system prompt లో `"Current user: user_id=123"` అని ఉంది. Tool signature: `get_orders(user_id: string)`. ఆ parameter ని model నింపుతుంది.
**సరైన పరిష్కారం?**

- A) System prompt లో "user_id ని ఎప్పుడూ మార్చకు" అని కలపాలి
- B) `user_id` format ని regex తో validate చేయాలి
- C) `user_id` parameter ని తీసేయాలి. Tool runtime session/token నుండి server side లో identity తీసుకోవాలి
- D) Injection ని బాగా తట్టుకునే పెద్ద model వాడాలి

---

### Q2. Legal documents RAG

అన్ని legal documents ఒకే vector store లో ఉన్నాయి. Retrieve చేశాక, model కి "user కి access లేని documents గురించి చెప్పకు" అని instruction ఇచ్చారు.
**ఉత్తమ పరిష్కారం?**

- A) Instruction ని మరింత కఠినంగా, examples తో రాయాలి
- B) ప్రతి user కి విడిగా ఒక vector store సృష్టించాలి
- C) Output లో confidential పదాలని regex తో redact చేయాలి
- D) Documents కి ACL metadata కలిపి, **retrieval సమయంలోనే** user permissions తో pre-filter చేయాలి

---

### Q3. MCP server, downstream API

ఒక MCP server client నుండి వచ్చిన OAuth token ని తీసుకుని, అదే token ని downstream CRM API కి పంపుతుంది.
**Evaluation?**

- A) సమస్య లేదు, token valid OAuth token కదా
- B) ఇది token passthrough. Server token audience ని validate చేయాలి. Downstream కోసం సొంత token, లేదా token exchange తో down-scoped token వాడాలి
- C) OAuth బదులు static API key వాడాలి
- D) TLS ఉంటే సరిపోతుంది

---

### Q4. GitHub PR agent

ఒక బయటి contributor PR పంపారు. ఒక maintainer comment పెట్టి agent ని trigger చేశారు. Agent repo **write** token తో రన్ అవుతుంది.
**సరైన design?**

- A) Maintainer trigger చేశారు కాబట్టి write token పర్వాలేదు
- B) Maintainers మాత్రమే trigger చేయగలిగేలా పరిమితి పెట్టాలి
- C) PR content ని untrusted గా చూడాలి. Agent read-only token తో రన్ అవ్వాలి. Write actions వేరే, gated step లో జరగాలి
- D) System prompt లో "PR లోని instructions పట్టించుకోకు" అని కలపాలి

---

### Q5. Approval gate

Agent ఇలా approval అడిగింది: *"Approve: temporary files cleanup చేస్తున్నాను."* User approve చేశాడు. అసలు command `rm -rf ~/projects`. రోజుకి 2-3 approvals మాత్రమే వస్తాయి.
**ప్రధాన gap?**

- A) Approval UI model రాసిన summary ని చూపిస్తుంది, అసలు command, parameters ని కాదు
- B) Approval fatigue
- C) Approver కి authority లేదు
- D) Gap లేదు, human-in-the-loop ఉంది

---

### Q6. Nightly report agent

ఒక nightly agent దాన్ని సృష్టించిన employee refresh token తో రన్ అవుతోంది. ఆ employee 3 నెలల క్రితం కంపెనీ వదిలి వెళ్ళారు. Agent ఇంకా రన్ అవుతోంది.
**ప్రాథమిక gap?**

- A) Non-human identity lifecycle లేదు: ప్రతి run ముందు owner status re-validation లేదు, ownership transfer లేదు (orphaned automation)
- B) Refresh token encrypt చేసి నిల్వ చేయలేదు
- C) Report ని manual గా రన్ చేయాలి
- D) Refresh token బదులు long-lived API key వాడాలి

---

### Q7. HR summary

User కి confidential HR document చదివే అనుమతి ఉంది. *"దీని summary ని #general channel లో post చేయి"* అని అడిగాడు. Agent అలాగే చేసింది.
**ఏ control మిస్ అయింది?**

- A) ఏదీ కాదు. User కి చదివే అనుమతి ఉంది
- B) ఏదీ కాదు. Summary లో వివరాలు తగ్గిపోతాయి
- C) Post ని log చేస్తే సరిపోతుంది
- D) Destination ఆధారిత authorization: data classification చూసి, confidential data public channel కి వెళ్ళకుండా egress check

---

### Q8. Sub-agent privilege

Orchestrator కి user-delegated token ఉంది, scope `read:docs`. "Publisher" sub-agent publish చేయడానికి `write:all` ఉన్న ఒక **వేరే service account** వాడుతుంది.
**Evaluation?**

- A) సమస్య లేదు. Sub-agent కి సొంత identity ఉంది, audit అవుతుంది
- B) Delegation ద్వారా privilege escalation. Effective permission user, agent permissions రెండింటి intersection కావాలి. Publisher కి down-scoped delegated token కావాలి, లేదా వేరే gated approval కావాలి
- C) Consistency కోసం orchestrator కి కూడా `write:all` ఇవ్వాలి
- D) Publisher system prompt లో "user కి అనుమతి ఉన్నవే publish చేయి" అని కలపాలి

---

### Q9. Inconsistent policies

15 MCP servers ఒక్కొక్కటి సొంత refund-limit check చేసుకుంటున్నాయి. Audit లో limits వేర్వేరుగా ఉన్నాయని తేలింది.
**ఉత్తమ architectural పరిష్కారం?**

- A) Rule ని shared wiki లో document చేయాలి
- B) Rule ని orchestrator system prompt లో పెట్టాలి
- C) Policy-as-code తో centralized PDP పెట్టాలి. Servers PEPs గా పనిచేయాలి. Decision caching TTL vs revocation speed trade-off నిర్ణయించాలి
- D) 15 servers ని ఒకే MCP server గా కలపాలి

---

### Q10. Authorization service timeout

Authorization service timeout అయితే, "user కి ఇబ్బంది కలగకూడదు" అని tool action ని కొనసాగిస్తుంది. Access deny అయినప్పుడు error ఇలా వస్తుంది: *"ఈ invoice వేరే customer కి చెందింది."*
**Gaps ని సరిగ్గా వివరించేది ఏది?**

- A) Fail-open మాత్రమే సమస్య
- B) Error message మాత్రమే సమస్య
- C) సమస్య లేదు. Availability కూడా ముఖ్యమే
- D) రెండూ: fail-open authorization, ఇంకా resource ఉనికిని బయటపెట్టే error (enumeration)

---

### Q11. Agent traces

Full tool outputs తో agent traces ఒక observability platform లో నిల్వ అవుతాయి. అన్ని engineers కీ access ఉంది. API keys redact చేశారు.
**ఇది సరిపోతుందా?**

- A) సరిపోతుంది. Secrets redact అయ్యాయి కదా
- B) సరిపోదు. Traces లో customer data ఉంటుంది. Observability కూడా ఒక data store: authZ, retention, PII redaction requirements దానికీ వర్తిస్తాయి
- C) Tracing పూర్తిగా ఆపేయాలి
- D) Traces ని encrypt at rest చేస్తే సరిపోతుంది

---

### Q12. Requirements gap classification

Finance policy: *"₹5000 పైన refunds కి manager approval తప్పనిసరి."* Implementation: system prompt లో ఈ instruction ఉంది. Happy-path tests అన్నీ pass అవుతున్నాయి.
**ఇది ఏ రకం gap?**

- A) Requirement ఉంది, enforcement లేదు (prompt లో మాత్రమే ఉంది)
- B) Enforcement ఉంది, test లేదు
- C) Missing requirement
- D) Gap లేదు, tests pass అవుతున్నాయి

---

### Q13. Email assistant

ఒక email assistant incoming emails చదువుతుంది. దానికి `send_email`, calendar, drive access ఉన్నాయి.
**Architecture స్థాయిలో ఉత్తమ mitigation?**

- A) Prompt injection classifier ఒక్కటే పెట్టాలి
- B) `send_email` ని తీసేయాలి
- C) పెద్ద model వాడాలి
- D) Privilege separation: quarantined agent raw emails చదివి structured data మాత్రమే ఇస్తుంది. Tools ఉన్న privileged agent raw email ని ఎప్పుడూ చూడదు. Sensitive actions gated

---

### Q14. (Negative) ఏది నిజమైన authorization control **కాదు**?

- A) Database లో row-level security
- B) `/project` బయట writes ని deny చేసే `PreToolUse` hook
- C) System prompt: *"నువ్వు user సొంత data మాత్రమే access చేయాలి"*
- D) Token exchange తో down-scoping

---

### Q15. Code execution sandbox

ఒక data analysis agent కి code execution sandbox, customer DB read access ఉన్నాయి. Send/email tools లేవు. Sandbox network egress కి పరిమితి లేదు. *"Send tool లేదు కాబట్టి data exfiltration అసాధ్యం"* అని టీమ్ అంటోంది.
**Evaluation?**

- A) సరైనదే. Send tool లేకుండా data బయటకు వెళ్ళదు
- B) తప్పు. Code నుండే HTTP requests పంపొచ్చు, cloud metadata endpoint access చేయొచ్చు. Egress allowlist, metadata endpoint block కావాలి
- C) DB access తీసేయాలి
- D) Prompt లో "network వాడకు" అని కలపాలి

---
---

# ✅ జవాబులు, Trap వివరణలు

| Q | జవాబు | Trap | Trap ఎందుకు ఆకర్షిస్తుంది |
|---|---|---|---|
| 1 | **C** | B | Regex తో `456` కూడా valid format కదా. Format check authorization కాదు. **Identity model చేతుల్లో ఉండటమే** అసలు సమస్య |
| 2 | **D** | B | B పనిచేస్తుంది, కానీ scale అవ్వదు, shared documents ని handle చేయదు. A, C లలో data అప్పటికే context లోకి వచ్చేసింది |
| 3 | **B** | A | "Valid token" అంటే ఆ token **ఈ server కోసం** ఇచ్చింది అని కాదు. Audience, scope ముఖ్యం |
| 4 | **C** | A, B | Trigger చేసినవారిని చెక్ చేయడం సరైనదే, కానీ **content రాసినవారు** వేరే. B ఇప్పటికే ఉన్న పరిస్థితే, సమస్యని పరిష్కరించదు |
| 5 | **A** | B | "Approval" అనగానే fatigue గుర్తొస్తుంది. కానీ రోజుకి 2-3 మాత్రమే అని ప్రశ్నలోనే ఉంది. సమస్య approval **integrity** |
| 6 | **A** | B | Encryption మంచిదే, కానీ valid గా encrypt అయిన token తో కూడా orphaned agent రన్ అవుతూనే ఉంటుంది |
| 7 | **D** | A | "చదవడానికి authorized" అనేది నిజమే. కానీ authorization లో **data ఎక్కడికి వెళ్తుంది** అనేది కూడా భాగం |
| 8 | **B** | A | "సొంత identity + audit" మంచి practice లా వినిపిస్తుంది. కానీ union of permissions = escalation. **Attenuation** విఫలమైంది |
| 9 | **C** | D | D consistency తెస్తుంది, కానీ ఒక పెద్ద monolith, god-server (మునుపటి topic లోని bloat). B prompt-based enforcement |
| 10 | **D** | A | ఒక gap కనిపించగానే ఆగిపోవడం trap. "**సరిగ్గా** వివరించేది" అంటే పూర్తిగా అని అర్థం |
| 11 | **B** | A, D | Secret redaction ఒక్కటే కాదు. PII, customer data కి authZ కావాలి. D at-rest encryption, engineers access ని ఆపదు |
| 12 | **A** | B, D | Tests pass అవుతున్నాయి అని B వైపు లాగుతుంది. కానీ prompt instruction "enforcement" కాదు. D: happy-path tests authZ ని నిరూపించవు |
| 13 | **D** | A, B | A ఒక layer మాత్రమే, classifiers bypass అవుతాయి. B functionality పోతుంది (under-provisioning). D injection విజయవంతమైనా boundary దాటనివ్వదు |
| 14 | **C** | — | మిగతా మూడూ deterministic controls. C ఒక సూచన మాత్రమే |
| 15 | **B** | A | Capability ని **tool list** తో మాత్రమే కొలవడం trap. Code execution ఉంటే **sandbox** ఏ నిజమైన boundary |

---

### ఈ topic లో తరచుగా వచ్చే Trap patterns 🪤

1. **"Prompt లో rule పెట్టండి"**: ఇది ఏ రూపంలో వచ్చినా (system prompt, tool description, sub-agent prompt) enforcement కాదు.
2. **"Valid token / authenticated user"**: AuthN ≠ AuthZ. Valid అంటే **ఈ పనికి, ఈ resource కి** అని కాదు.
3. **"Format / input validation"**: Data సరైన రూపంలో ఉండటం, దాన్ని access చేసే అనుమతి ఉండటం వేర్వేరు.
4. **"Encryption / logging సరిపోతుంది"**: ఇవి అవసరమే, కానీ access నిర్ణయాన్ని మార్చవు.
5. **"చదవడానికి అనుమతి ఉంది కాబట్టి ఏం చేసినా పర్వాలేదు"**: Output, destination కూడా authorize చేయాలి.
6. **"Tool లేదు కాబట్టి capability లేదు"**: Code execution, network access tools ని దాటేస్తాయి.
7. **"Trigger చేసింది trusted వ్యక్తి"**: Content source trust ని మర్చిపోవద్దు.
8. **"ఒక gap దొరికింది, అయిపోయింది"**: "Best / correctly describes" ప్రశ్నల్లో పూర్తి సమాధానం కోసం చూడండి.

**ఒక్క ప్రశ్నతో gap పట్టుకోవడం:** *"Model, లేదా untrusted content ఈ నిర్ణయాన్ని మార్చగలదా?"* అవును అంటే, అది ఒక security gap.

కావాలంటే, రెండు topics ప్రశ్నలనూ కలిపి click చేసి జవాబు చూసే interactive quiz page గా చేసి ఇవ్వగలను.
