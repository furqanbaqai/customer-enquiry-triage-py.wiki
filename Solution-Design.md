<html>
<body>
<!--StartFragment--><html><head></head><body><h1>AI Customer Enquiry Triage</h1><h2>Project Overview</h2><p><strong>AI Customer Enquiry Triage</strong> is an on-premises, asynchronous solution designed to automate the classification, prioritisation, and routing of customer enquiries and complaints within the bank.</p><p>The solution uses a locally hosted Qwen 2.5 3B language model through <code inline="">llama.cpp</code> and integrates with the bank’s existing IBM App Connect Enterprise, IBM MQ, Microsoft SQL Server, and BPM platforms.</p><p>The architecture is designed to preserve the existing BPM implementation by completing AI assessment before ticket creation. When AI processing succeeds, the request is routed directly to the appropriate department. When processing fails or exceeds the configured SLA, the request is routed to the existing Call Centre manual-triage queue.</p><hr><h2>Core Objectives</h2><ul><li><p>Reduce manual triage workload and Call Centre queue congestion.</p></li><li><p>Improve request classification and routing turnaround time.</p></li><li><p>Automatically identify enquiries and complaints.</p></li><li><p>Determine department, category, priority, and criticality.</p></li><li><p>Preserve the existing BPM process with minimal changes.</p></li><li><p>Ensure every request is routed safely, including during AI failures.</p></li><li><p>Maintain complete auditability and processing traceability.</p></li><li><p>Keep customer data and AI inference within the bank’s on-premises environment.</p></li></ul><hr><h2>High-Level Processing Flow</h2><pre><code class="language-text">Digital Channels
    ↓
IBM App Connect Enterprise
    ↓
IBM MQ AI Triage Request Queue
    ↓
Java AI Triage Worker
    ↓
Local Qwen Model through llama.cpp
    ↓
Result or Fallback Queue
    ↓
IBM App Connect Enterprise
    ↓
Existing BPM REST API
    ↓
Target Department or Call Centre Queue
</code></pre><p>BPM ticket creation occurs only after:</p><ol><li><p>The AI assessment is completed successfully; or</p></li><li><p>The configured AI-processing SLA expires; or</p></li><li><p>A technical or validation failure requires deterministic fallback.</p></li></ol><hr><h2>Main Solution Components</h2><h3>AI Triage Worker</h3><p>A custom Java service responsible for:</p><ul><li><p>Consuming requests from IBM MQ.</p></li><li><p>Invoking the local LLM inference endpoint.</p></li><li><p>Validating schema-constrained JSON output.</p></li><li><p>Applying routing and confidence rules.</p></li><li><p>Recording processing status and audit information.</p></li><li><p>Publishing successful or fallback outcomes.</p></li></ul><h3>Independent SLA Watchdog</h3><p>A custom Java service responsible for:</p><ul><li><p>Monitoring requests that have not reached a terminal state.</p></li><li><p>Detecting requests that exceed the processing deadline.</p></li><li><p>Atomically assigning a fallback outcome.</p></li><li><p>Publishing timeout events for manual BPM routing.</p></li><li><p>Preventing late AI results from creating duplicate or conflicting tickets.</p></li></ul><h3>IBM App Connect Enterprise</h3><p>Responsible for:</p><ul><li><p>Exposing SOAP services to digital channels.</p></li><li><p>Validating and transforming incoming requests.</p></li><li><p>Generating correlation and request identifiers.</p></li><li><p>Publishing requests to IBM MQ.</p></li><li><p>Consuming AI result and fallback messages.</p></li><li><p>Calling the existing BPM REST API.</p></li></ul><h3>IBM WebSphere MQ</h3><p>Provides:</p><ul><li><p>Durable asynchronous messaging.</p></li><li><p>Request buffering.</p></li><li><p>Competing-consumer workload distribution.</p></li><li><p>Result and fallback queues.</p></li><li><p>Retry, backout, and poison-message handling.</p></li></ul><h3>Local GenAI Inference</h3><p>The approved Qwen 2.5 3B model is hosted through <code inline="">llama.cpp</code> in a Podman container.</p><p>The model performs:</p><ul><li><p>Intent classification.</p></li><li><p>Department and category recommendation.</p></li><li><p>Priority and criticality assessment.</p></li><li><p>Sentiment analysis.</p></li><li><p>Confidence scoring.</p></li><li><p>Human-review determination.</p></li></ul><h3>Microsoft SQL Server 2019</h3><p>Used for:</p><ul><li><p>Request intake registration.</p></li><li><p>Processing state management.</p></li><li><p>Idempotency control.</p></li><li><p>SLA tracking.</p></li><li><p>Inference attempt history.</p></li><li><p>Audit records.</p></li><li><p>Routing configuration.</p></li><li><p>Transactional outbox events.</p></li><li><p>BPM ticket and task references.</p></li></ul><hr><h2>Technology Stack</h2>
Area | Technology
-- | --
Application services | Java 21 LTS and Spring Boot
Container runtime | Podman on RHEL 9
Enterprise integration | IBM App Connect Enterprise
Messaging | IBM WebSphere MQ
Database | Microsoft SQL Server 2019
Local inference | llama.cpp HTTP server
Language model | Qwen 2.5 3B GGUF
Resilience | Resilience4j
JSON processing | Jackson and JSON Schema validation
Monitoring | Micrometer, enterprise logging, ELK, and SIEM
Service lifecycle | Podman Quadlet and systemd

<hr><h2>Key Architectural Principles</h2><ul><li><p>Fully asynchronous processing.</p></li><li><p>No synchronous channel dependency on LLM response time.</p></li><li><p>No long-running MQ transaction across an inference call.</p></li><li><p>Persistent and traceable request registration.</p></li><li><p>At-least-once message delivery with idempotent processing.</p></li><li><p>Single authoritative terminal outcome per request.</p></li><li><p>Independent SLA enforcement.</p></li><li><p>Deterministic fallback to human triage.</p></li><li><p>Schema-constrained LLM output.</p></li><li><p>Business-rule validation outside the model.</p></li><li><p>Minimal changes to the existing BPM solution.</p></li><li><p>No public AI services or internet-dependent inference.</p></li></ul><hr><h2>Functional Outcomes</h2><p>For each customer request, the solution produces:</p><pre><code class="language-json">{
  "intent": "INQUIRY or COMPLAINT",
  "departmentCode": "Approved department code",
  "categoryCode": "Approved category code",
  "priority": "LOW, MEDIUM, HIGH or URGENT",
  "criticalityScore": 0.0,
  "sentiment": "Approved sentiment value",
  "confidence": 0.0,
  "humanReviewRequired": false,
  "reasonCode": "Controlled reason code",
  "reason": "Brief classification rationale"
}
</code></pre><p>The final BPM destination is resolved through an approved routing matrix rather than being generated directly by the LLM.</p><hr><h2>Failure and Fallback Behaviour</h2><p>A request is routed to the Call Centre manual-triage queue when:</p><ul><li><p>LLM inference exceeds the permitted timeout.</p></li><li><p>The overall processing SLA expires.</p></li><li><p>The <code inline="">llama.cpp</code> service is unavailable.</p></li><li><p>The model produces invalid or non-compliant output.</p></li><li><p>Schema or business validation fails.</p></li><li><p>No valid routing rule is available.</p></li><li><p>Confidence is below the approved threshold.</p></li><li><p>The circuit breaker is open.</p></li><li><p>An unexpected processing failure occurs.</p></li></ul><p>The original customer request, correlation identifiers, submission timestamp, and relevant processing context are preserved.</p><hr><h2>Security and Data Governance</h2><p>The solution operates within the bank’s air-gapped environment.</p><p>Core controls include:</p><ul><li><p>No public LLM or external AI API usage.</p></li><li><p>Sensitive-data masking before inference.</p></li><li><p>TLS-secured internal connectivity.</p></li><li><p>Least-privilege service accounts.</p></li><li><p>Signed and scanned container images.</p></li><li><p>Read-only model artefacts.</p></li><li><p>Prompt, schema, model, and routing-rule versioning.</p></li><li><p>Restricted access to customer request and model-response data.</p></li><li><p>Complete audit trails for automated decisions.</p></li><li><p>Configurable data-retention and purging policies.</p></li></ul><hr><h2>Repository Structure</h2><pre><code class="language-text">ai-customer-enquiry-triage/
├── triage-contracts/
├── triage-domain/
├── triage-worker/
├── triage-watchdog/
├── triage-outbox-publisher/
├── triage-database/
├── triage-integration-tests/
├── schemas/
├── prompts/
├── deployment/
└── docs/
</code></pre><hr><h2>Documentation Sections</h2><p>This Wiki should contain the following supporting pages:</p><ul><li><p>Solution Overview</p></li><li><p>Business and Functional Requirements</p></li><li><p>C4 System Context Diagram</p></li><li><p>C4 Container Diagram</p></li><li><p>End-to-End Sequence Flows</p></li><li><p>Message Contracts</p></li><li><p>Request State Machine</p></li><li><p>Database Design</p></li><li><p>AI Prompt and JSON Schema</p></li><li><p>Error Codes and Fallback Handling</p></li><li><p>SLA Watchdog Design</p></li><li><p>IBM MQ Queue Configuration</p></li><li><p>IBM ACE Integration Design</p></li><li><p>Security Architecture</p></li><li><p>Deployment and Configuration</p></li><li><p>Monitoring and Alerting</p></li><li><p>High Availability and Disaster Recovery</p></li><li><p>Testing Strategy</p></li><li><p>Operational Runbook</p></li><li><p>Architecture Decision Records</p></li><li><p>Release and Change Management</p></li></ul><hr><h2>Project Status</h2><p>The project is under active design and development.</p><p>The initial implementation scope covers:</p><ul><li><p>Java AI Triage Worker.</p></li><li><p>Java Independent SLA Watchdog.</p></li><li><p>SQL Server state and audit model.</p></li><li><p>IBM MQ request, result, and fallback messaging.</p></li><li><p>Local Qwen inference through <code inline="">llama.cpp</code>.</p></li><li><p>IBM ACE integration.</p></li><li><p>BPM ticket creation and fallback routing.</p></li></ul></body></html><!--EndFragment-->

<h1> APPENDIX 1 - IBM MQ QUEUE Catalogue</h1>

<!--StartFragment--><html><head></head><body><p>The AI Customer Enquiry Triage solution uses dedicated queues for request processing, successful results, deterministic fallback, controlled retry, operational commands, audit events, and poison-message isolation.</p><h2>Queue Usage</h2>
Queue Name | Producer | Consumer | Purpose
-- | -- | -- | --
AI.CUST.ENQ.TRIAGE.REQUEST.Q | IBM App Connect Enterprise intake flow | Java AI Triage Worker | Primary input queue containing validated and canonicalised customer enquiries and complaints awaiting AI assessment.
AI.CUST.ENQ.TRIAGE.RESULT.Q | Java Transactional Outbox Publisher | IBM App Connect Enterprise completion flow | Contains successful AI assessment results, including intent, department, category, priority, confidence, and routing information.
AI.CUST.ENQ.TRIAGE.FALLBACK.Q | Java Transactional Outbox Publisher on behalf of the AI Triage Worker or SLA Watchdog | IBM App Connect Enterprise fallback flow | Contains requests that must be sent to the existing Call Centre manual-triage queue because of timeout, SLA expiry, low confidence, invalid output, unavailable LLM, or another processing failure.
AI.CUST.ENQ.TRIAGE.RETRY.Q | Java AI Triage Worker or retry scheduler | Java AI Triage Worker | Holds requests approved for controlled retry after a transient failure, provided the processing deadline has not expired.
AI.CUST.ENQ.TRIAGE.BACKOUT.Q | Java MQ consumer logic after the configured backout threshold is reached | Application support or controlled replay utility | Holds poison or repeatedly failing messages originating from the request, retry, control, or audit queues. Messages must be investigated before replay.
AI.CUST.ENQ.TRIAGE.RESULT.BACKOUT.Q | IBM ACE result-consumer flow after repeated rollback | Application support or controlled replay utility | Holds successful result events that IBM ACE could not validate, transform, or submit to BPM after repeated attempts.
AI.CUST.ENQ.TRIAGE.FALLBACK.BACKOUT.Q | IBM ACE fallback-consumer flow after repeated rollback | Application support or controlled replay utility | Holds fallback events that IBM ACE could not validate, transform, or submit to the BPM manual-triage flow after repeated attempts.
AI.CUST.ENQ.TRIAGE.CONTROL.Q | Authorised operations utility, configuration service, or deployment automation | Java AI Triage Worker, SLA Watchdog, or Outbox Publisher | Optional operational queue for controlled commands such as configuration refresh, pause, resume, circuit reset, cache invalidation, or AI kill-switch activation.
AI.CUST.ENQ.TRIAGE.AUDIT.Q | AI Triage Worker, SLA Watchdog, Outbox Publisher, or IBM ACE | Enterprise audit collector, ELK integration, SIEM adapter, or audit consumer | Optional queue containing sanitised operational and business audit events for downstream monitoring. SQL Server remains the authoritative processing audit store.

<p>Queue-level authorities should be granted using dedicated service identities rather than shared application accounts.</p></body></html><!--EndFragment-->

## Queues Creation Script

Save this file as:

```text
create-ai-customer-enquiry-triage-queues.mqsc
```

```mqsc
* =====================================================================
* AI Customer Enquiry Triage
* IBM MQ Local Queue Definitions
*
* Repository:
*   ai-customer-enquiry-triage
*
* Notes:
*   1. Run against the intended queue manager using runmqsc.
*   2. Queue names are environment-neutral.
*   3. Messages are persistent by default.
*   4. Backout handling must be implemented by the consuming
*      application or IBM ACE flow.
* =====================================================================


* ---------------------------------------------------------------------
* Backout queues
* ---------------------------------------------------------------------

DEFINE QLOCAL('AI.CUST.ENQ.TRIAGE.BACKOUT.Q') +
       DESCR('Backout queue for AI triage request retry control and audit messages') +
       DEFPSIST(YES) +
       MAXDEPTH(5000) +
       MAXMSGL(4194304) +
       GET(ENABLED) +
       PUT(ENABLED) +
       DEFSOPT(SHARED)

DEFINE QLOCAL('AI.CUST.ENQ.TRIAGE.RESULT.BACKOUT.Q') +
       DESCR('Backout queue for AI triage result messages not processed by ACE') +
       DEFPSIST(YES) +
       MAXDEPTH(5000) +
       MAXMSGL(4194304) +
       GET(ENABLED) +
       PUT(ENABLED) +
       DEFSOPT(SHARED)

DEFINE QLOCAL('AI.CUST.ENQ.TRIAGE.FALLBACK.BACKOUT.Q') +
       DESCR('Backout queue for AI triage fallback messages not processed by ACE') +
       DEFPSIST(YES) +
       MAXDEPTH(5000) +
       MAXMSGL(4194304) +
       GET(ENABLED) +
       PUT(ENABLED) +
       DEFSOPT(SHARED)


* ---------------------------------------------------------------------
* Primary request queue
* Producer: IBM ACE
* Consumer: Java AI Triage Worker
* ---------------------------------------------------------------------

DEFINE QLOCAL('AI.CUST.ENQ.TRIAGE.REQUEST.Q') +
       DESCR('Customer enquiry requests awaiting asynchronous AI triage') +
       DEFPSIST(YES) +
       MAXDEPTH(10000) +
       MAXMSGL(4194304) +
       BOTHRESH(3) +
       BOQNAME('AI.CUST.ENQ.TRIAGE.BACKOUT.Q') +
       GET(ENABLED) +
       PUT(ENABLED) +
       DEFSOPT(SHARED)


* ---------------------------------------------------------------------
* Successful result queue
* Producer: Java Transactional Outbox Publisher
* Consumer: IBM ACE completion flow
* ---------------------------------------------------------------------

DEFINE QLOCAL('AI.CUST.ENQ.TRIAGE.RESULT.Q') +
       DESCR('Successful AI customer enquiry triage assessment results') +
       DEFPSIST(YES) +
       MAXDEPTH(10000) +
       MAXMSGL(4194304) +
       BOTHRESH(3) +
       BOQNAME('AI.CUST.ENQ.TRIAGE.RESULT.BACKOUT.Q') +
       GET(ENABLED) +
       PUT(ENABLED) +
       DEFSOPT(SHARED)


* ---------------------------------------------------------------------
* Fallback queue
* Producer: Java Transactional Outbox Publisher
* Consumer: IBM ACE fallback flow
* ---------------------------------------------------------------------

DEFINE QLOCAL('AI.CUST.ENQ.TRIAGE.FALLBACK.Q') +
       DESCR('AI triage fallback events requiring manual BPM assignment') +
       DEFPSIST(YES) +
       MAXDEPTH(10000) +
       MAXMSGL(4194304) +
       BOTHRESH(3) +
       BOQNAME('AI.CUST.ENQ.TRIAGE.FALLBACK.BACKOUT.Q') +
       GET(ENABLED) +
       PUT(ENABLED) +
       DEFSOPT(SHARED)


* ---------------------------------------------------------------------
* Controlled retry queue
* Producer: Java AI Triage Worker or retry scheduler
* Consumer: Java AI Triage Worker
* ---------------------------------------------------------------------

DEFINE QLOCAL('AI.CUST.ENQ.TRIAGE.RETRY.Q') +
       DESCR('Controlled retry queue for transient AI triage failures') +
       DEFPSIST(YES) +
       MAXDEPTH(5000) +
       MAXMSGL(4194304) +
       BOTHRESH(3) +
       BOQNAME('AI.CUST.ENQ.TRIAGE.BACKOUT.Q') +
       GET(ENABLED) +
       PUT(ENABLED) +
       DEFSOPT(SHARED)


* ---------------------------------------------------------------------
* Operational control queue
* Producer: Authorised operations or configuration utility
* Consumer: Java triage services
* ---------------------------------------------------------------------

DEFINE QLOCAL('AI.CUST.ENQ.TRIAGE.CONTROL.Q') +
       DESCR('Operational control and configuration events for AI triage services') +
       DEFPSIST(YES) +
       MAXDEPTH(1000) +
       MAXMSGL(1048576) +
       BOTHRESH(3) +
       BOQNAME('AI.CUST.ENQ.TRIAGE.BACKOUT.Q') +
       GET(ENABLED) +
       PUT(ENABLED) +
       DEFSOPT(SHARED)


* ---------------------------------------------------------------------
* Audit event queue
* Producer: AI triage services and IBM ACE
* Consumer: Enterprise audit monitoring or SIEM adapter
* ---------------------------------------------------------------------

DEFINE QLOCAL('AI.CUST.ENQ.TRIAGE.AUDIT.Q') +
       DESCR('Sanitised AI triage operational and business audit events') +
       DEFPSIST(YES) +
       MAXDEPTH(20000) +
       MAXMSGL(4194304) +
       BOTHRESH(3) +
       BOQNAME('AI.CUST.ENQ.TRIAGE.BACKOUT.Q') +
       GET(ENABLED) +
       PUT(ENABLED) +
       DEFSOPT(SHARED)


* ---------------------------------------------------------------------
* Validation
* ---------------------------------------------------------------------

DISPLAY QLOCAL('AI.CUST.ENQ.TRIAGE.*') +
        DESCR +
        DEFPSIST +
        MAXDEPTH +
        MAXMSGL +
        BOTHRESH +
        BOQNAME +
        GET +
        PUT +
        DEFSOPT
```

## Execution

```bash
runmqsc <QUEUE_MANAGER_NAME> \
  < create-ai-customer-enquiry-triage-queues.mqsc
```

Example:

```bash
runmqsc QM_AI_PRD \
  < create-ai-customer-enquiry-triage-queues.mqsc
```

## Execution with Log Capture

```bash
runmqsc QM_AI_PRD \
  < create-ai-customer-enquiry-triage-queues.mqsc \
  > create-ai-customer-enquiry-triage-queues.log 2>&1
```

## Validation

```bash
runmqsc QM_AI_PRD
```

```mqsc
DISPLAY QLOCAL('AI.CUST.ENQ.TRIAGE.*') ALL

DISPLAY QLOCAL('AI.CUST.ENQ.TRIAGE.*') +
        CURDEPTH +
        MAXDEPTH +
        IPPROCS +
        OPPROCS

DISPLAY QLOCAL('AI.CUST.ENQ.TRIAGE.REQUEST.Q') +
        BOTHRESH +
        BOQNAME

DISPLAY QLOCAL('AI.CUST.ENQ.TRIAGE.RESULT.Q') +
        BOTHRESH +
        BOQNAME

DISPLAY QLOCAL('AI.CUST.ENQ.TRIAGE.FALLBACK.Q') +
        BOTHRESH +
        BOQNAME

DISPLAY QLOCAL('AI.CUST.ENQ.TRIAGE.RETRY.Q') +
        BOTHRESH +
        BOQNAME

END
```


</body>
</html>