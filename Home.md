Welcome to the ai-customer-enquiry-triage wiki!
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>AI Customer Enquiry Triage</h1><h2>Overview</h2><p><strong>AI Customer Enquiry Triage</strong> is an on-premises, asynchronous solution that automates the classification, prioritisation, and routing of customer enquiries and complaints.</p><p>The solution integrates with the bank’s existing digital channels, IBM App Connect Enterprise, IBM WebSphere MQ, Microsoft SQL Server, and BPM platform. A locally hosted Qwen 2.5 3B model, exposed through <code inline="">llama.cpp</code>, performs the AI assessment within the bank’s air-gapped environment.</p><p>The project is maintained in the following repository:</p><pre><code class="language-text">ai-customer-enquiry-triage
</code></pre><hr><h2>Business Objective</h2><p>The primary objective is to reduce manual triage workload and Call Centre queue congestion by automatically determining:</p><ul><li><p>Whether a request is an enquiry or complaint.</p></li><li><p>The appropriate department and category.</p></li><li><p>The required priority and criticality.</p></li><li><p>Whether human review is required.</p></li><li><p>The correct BPM assignment destination.</p></li></ul><hr><h2>High-Level Architecture</h2><pre><code class="language-text">Digital Banking Channels
        ↓
IBM App Connect Enterprise
        ↓
IBM WebSphere MQ
        ↓
Java AI Triage Worker
        ↓
Local Qwen Model through llama.cpp
        ↓
Result or Fallback Queue
        ↓
IBM App Connect Enterprise
        ↓
Existing BPM Platform
        ↓
Target Department or Call Centre Queue
</code></pre><p>The BPM ticket is created only after:</p><ol><li><p>The AI assessment is completed successfully.</p></li><li><p>The AI-processing SLA expires.</p></li><li><p>A technical, validation, or confidence-related failure requires human fallback.</p></li></ol><hr><h2>Core Components</h2><h3>AI Triage Worker</h3><p>A custom Java service that:</p><ul><li><p>Consumes requests from IBM MQ.</p></li><li><p>Invokes the local LLM.</p></li><li><p>Validates the structured AI response.</p></li><li><p>Applies deterministic routing rules.</p></li><li><p>Records processing and audit information.</p></li><li><p>Publishes either an AI result or fallback outcome.</p></li></ul><h3>Independent SLA Watchdog</h3><p>A custom Java service that:</p><ul><li><p>Monitors requests that have not completed.</p></li><li><p>Detects expired processing deadlines.</p></li><li><p>Generates deterministic fallback events.</p></li><li><p>Prevents late AI responses from creating conflicting outcomes.</p></li></ul><h3>IBM App Connect Enterprise</h3><p>IBM ACE remains the enterprise integration layer responsible for:</p><ul><li><p>Receiving channel requests.</p></li><li><p>Validating and transforming payloads.</p></li><li><p>Publishing and consuming IBM MQ messages.</p></li><li><p>Creating BPM tickets through the existing REST API.</p></li></ul><h3>Microsoft SQL Server</h3><p>SQL Server is used for:</p><ul><li><p>Request registration.</p></li><li><p>Processing state management.</p></li><li><p>SLA tracking.</p></li><li><p>Idempotency.</p></li><li><p>Audit trails.</p></li><li><p>Routing configuration.</p></li><li><p>Transactional outbox records.</p></li><li><p>BPM case references.</p></li></ul><hr><h2>Key Design Principles</h2><ul><li><p>Fully asynchronous processing.</p></li><li><p>No synchronous dependency on LLM response time.</p></li><li><p>Persistent request registration before AI processing.</p></li><li><p>At-least-once message delivery with idempotent handling.</p></li><li><p>Independent SLA enforcement.</p></li><li><p>Single authoritative outcome per request.</p></li><li><p>Deterministic fallback to human triage.</p></li><li><p>Schema-constrained LLM output.</p></li><li><p>Business-rule validation outside the model.</p></li><li><p>Minimal impact on the existing BPM implementation.</p></li><li><p>No use of public AI services.</p></li></ul><hr><h2>Technology Stack</h2>
Area | Technology
-- | --
Application services | Java 21 and Spring Boot
Container runtime | Podman on RHEL 9
Integration | IBM App Connect Enterprise
Messaging | IBM WebSphere MQ
Database | Microsoft SQL Server 2019
Inference engine | llama.cpp
Language model | Qwen 2.5 3B GGUF
Resilience | Resilience4j
Monitoring | Micrometer, ELK, and SIEM

<hr><h2>Expected Outcome</h2><p>The solution enables customer requests to be routed directly to the correct department when AI confidence and routing policies allow.</p><p>When AI processing fails, exceeds the SLA, or produces an uncertain result, the original request is safely routed to the existing Call Centre manual-triage queue without losing context or auditability.</p></body></html><!--EndFragment-->
</body>
</html>