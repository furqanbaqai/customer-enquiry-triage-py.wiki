```mermaid
flowchart LR

```
%% =========================================================
%% People
%% =========================================================

Customer["<b>Person: Bank Customer</b><br/><br/>Submits enquiries, service requests, and complaints through the bank's digital channels."]

CallCentreAgent["<b>Person: Call Centre Agent</b><br/><br/>Reviews and manually triages requests when AI assessment fails, exceeds its SLA, or requires human review."]

DepartmentUser["<b>Person: Target Department User</b><br/><br/>Processes customer requests routed to the relevant operational or business department."]

OperationsTeam["<b>Person: IT Operations and Support Team</b><br/><br/>Monitors service availability, queue depth, processing latency, failures, and SLA breaches."]

AIGovernanceTeam["<b>Person: AI Governance and Model Administration Team</b><br/><br/>Approves models, prompts, taxonomies, confidence thresholds, routing policies, and model changes."]

%% =========================================================
%% System of Interest
%% =========================================================

AITriageSystem["<b>Software System: AI Customer Enquiry Triage</b><br/><br/>A custom Java-based asynchronous processing system that analyses customer requests using an on-premises LLM, classifies intent, assigns priority, recommends a target department, enforces SLA deadlines, and produces either an AI assessment or deterministic human-triage fallback.<br/><br/><b>Repository:</b> ai-customer-enquiry-triage"]

%% =========================================================
%% External Systems
%% =========================================================

DigitalChannels["<b>Software System: Digital Banking Channels</b><br/><br/>Web Banking, Internet Banking, and Mobile Banking applications through which customers submit enquiries and complaints."]

IBMACE["<b>Software System: IBM App Connect Enterprise</b><br/><br/>Enterprise integration layer that exposes SOAP services to digital channels, validates and transforms requests, publishes messages to IBM MQ, consumes triage outcomes, and invokes the existing BPM REST API."]

IBMMQ["<b>Software System: IBM WebSphere MQ</b><br/><br/>Enterprise messaging backbone providing persistent asynchronous request, result, fallback, retry, and backout queues."]

BPM["<b>Software System: Backend BPM Platform</b><br/><br/>Creates the official customer request ticket after AI assessment or SLA fallback and assigns it to the target department or existing Call Centre task queue."]

SQLServer["<b>Software System: Microsoft SQL Server 2019</b><br/><br/>Stores request intake records, processing state, SLA deadlines, inference attempts, audit history, routing configuration, idempotency records, and transactional outbox events."]

LlamaServer["<b>Software System: Local LLM Inference Service</b><br/><br/>llama.cpp HTTP server running Qwen 2.5 3B inside Podman on RHEL 9 within the bank's air-gapped environment."]

MonitoringPlatform["<b>Software System: Enterprise Monitoring and SIEM</b><br/><br/>Receives application logs, infrastructure events, security events, health indicators, and operational metrics."]

IdentityPlatform["<b>Software System: Enterprise Identity and Access Management</b><br/><br/>Provides service identities, authentication material, certificates, and access-control policies for internal system communication."]

%% =========================================================
%% Primary Business Flow
%% =========================================================

Customer -->|"Submits an enquiry, complaint, or service request"| DigitalChannels

DigitalChannels -->|"Sends customer request using existing SOAP service"| IBMACE

IBMACE -->|"Publishes a persistent canonical triage request"| IBMMQ

IBMMQ -->|"Delivers asynchronous triage request"| AITriageSystem

AITriageSystem -->|"Invokes local model using internal HTTP API"| LlamaServer

LlamaServer -->|"Returns schema-constrained classification result"| AITriageSystem

AITriageSystem -->|"Reads and writes request state, SLA, audit, routing, and outbox records"| SQLServer

AITriageSystem -->|"Publishes AI assessment or deterministic fallback event"| IBMMQ

IBMMQ -->|"Delivers triage result or fallback event"| IBMACE

IBMACE -->|"Creates customer ticket using existing REST API"| BPM

BPM -->|"Assigns successfully classified request"| DepartmentUser

BPM -->|"Assigns timeout, failure, low-confidence, or manual-review request"| CallCentreAgent

%% =========================================================
%% Secondary and Operational Relationships
%% =========================================================

IBMACE -->|"Registers accepted request and original submission deadline"| SQLServer

IBMACE -->|"Updates BPM case ID and final submission status"| SQLServer

OperationsTeam -->|"Monitors availability, queue depth, processing performance, and failures"| MonitoringPlatform

AITriageSystem -->|"Publishes metrics, structured logs, audit events, and health status"| MonitoringPlatform

IBMACE -->|"Publishes integration logs and transaction monitoring events"| MonitoringPlatform

IBMMQ -->|"Publishes queue-manager, queue-depth, and backout events"| MonitoringPlatform

LlamaServer -->|"Publishes inference health and performance metrics"| MonitoringPlatform

SQLServer -->|"Provides database availability and performance metrics"| MonitoringPlatform

AIGovernanceTeam -->|"Approves prompt, model, schema, taxonomy, and confidence policies"| AITriageSystem

AIGovernanceTeam -->|"Maintains approved routing rules and configuration"| SQLServer

IdentityPlatform -->|"Provides service identity and access controls"| AITriageSystem

IdentityPlatform -->|"Provides service identity and access controls"| IBMACE

IdentityPlatform -->|"Provides service identity and access controls"| IBMMQ

IdentityPlatform -->|"Provides service identity and access controls"| SQLServer

%% =========================================================
%% Styling
%% =========================================================

classDef person fill:#08427b,color:#ffffff,stroke:#052e56,stroke-width:2px;
classDef systemOfInterest fill:#1168bd,color:#ffffff,stroke:#0b4884,stroke-width:4px;
classDef externalSystem fill:#999999,color:#ffffff,stroke:#666666,stroke-width:2px;
classDef infrastructure fill:#6b7280,color:#ffffff,stroke:#374151,stroke-width:2px;

class Customer,CallCentreAgent,DepartmentUser,OperationsTeam,AIGovernanceTeam person;
class AITriageSystem systemOfInterest;
class DigitalChannels,IBMACE,BPM externalSystem;
class IBMMQ,SQLServer,LlamaServer,MonitoringPlatform,IdentityPlatform infrastructure;
```

```