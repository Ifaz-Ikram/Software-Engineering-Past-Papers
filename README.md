# CS3023 Software Engineering — Past Paper Model Answers

**University of Moratuwa · Dept. of CSE · Based on Sommerville (Ch1–26) + Cloud/DevOps/Real-time lectures**

Exam-style direct answers, written to be reproducible by hand in 2 hours. Diagrams given in Mermaid (render in any Mermaid viewer / GitHub) — sketch the same shapes on paper.

---

# 2025 PAPER (22 Batch)

## Question 1 (30 marks)

### 1(i) Redefine the job role of a software engineer in the current industry [5]

A software engineer today is no longer just a "coder" but an **end-to-end product engineer** responsible for the whole lifecycle. Key dimensions:

- **Industry practices:** Works in Agile/DevOps teams with CI/CD, infrastructure-as-code and cloud-native deployment; ships small increments continuously rather than one big release.
- **Nature of work:** Cross-functional — gathers requirements, designs architecture, codes, automates tests, deploys, monitors in production and maintains. Strong collaboration (pair programming, code reviews, pull requests).
- **Technology used:** Cloud platforms (AWS/Azure/GCP), containers (Docker/Kubernetes), microservices, version control (Git), automated pipelines, and increasingly **generative-AI assistants** (copilots) for code generation, test writing and review.
- **Professional conduct:** Bound by ethics — confidentiality, intellectual-property respect, honesty about competence, public safety, and responsible use of AI (no blind trust in AI output; the engineer remains accountable).
- **Other factors:** Lifelong learning (fast tech churn), security-by-design mindset, and quality ownership (the engineer owns quality, not just a separate QA team).

> One-line definition: *A software engineer is a professional who applies engineering principles, modern tooling (cloud, DevOps, AI) and ethical judgement to economically build, deploy and evolve dependable software that meets stakeholder needs.*

### 1(ii) 50 KLOC: intern developers vs AI-integrated CASE workbench (algorithmic cost) [5]

Use the **COCOMO base/organic model**: `Effort PM = a × (KLOC)^b`, with the standard organic constants `a = 2.4, b = 1.05`.

**For 50 KLOC:**
`PM = 2.4 × 50^1.05`
`50^1.05 = e^(1.05 × ln50) = e^(1.05 × 3.912) = e^4.108 ≈ 60.8`
`PM ≈ 2.4 × 60.8 ≈ 146 person-months`

This is the **baseline**. Now adjust by the two scenarios using effort multipliers (EAF):

| Scenario | Driver effect | Approx EAF | Adjusted Effort |
|---|---|---|---|
| (a) Group of **intern** developers | Low capability/experience (PCAP, PEXP high cost) | ~1.4 (more effort) | ≈ 146 × 1.4 ≈ **204 PM** |
| (b) Fully **AI-integrated CASE** workbench | High tool support (TOOL very low effort), high productivity | ~0.6 | ≈ 146 × 0.6 ≈ **88 PM** |

So at 50 KLOC the AI/CASE team is ~2.3× more efficient than interns.

**What happens at 1 MLOC (1000 KLOC)?**
`PM = 2.4 × 1000^1.05 = 2.4 × e^(1.05×6.908) = 2.4 × e^7.25 ≈ 2.4 × 1410 ≈ 3385 PM` (baseline).

Because the exponent **b = 1.05 > 1**, effort grows **super-linearly (diseconomy of scale)**. A 20× increase in size (50→1000 KLOC) gives a ~23× increase in effort. The advantage of the AI/CASE workbench widens in absolute terms (it saves a far larger number of person-months), but coordination, integration and communication overheads dominate, and tool/productivity gains alone cannot offset the non-linear growth — at 1 MLOC the project must be decomposed into sub-systems with their own estimates.

### 1(iii) Model effort-estimation variability over the SDLC; how COCOMO 2 manages it [5]

**The variability ("cone of uncertainty"):** Early in the SDLC very little is known, so estimates can be off by a factor of ~4× (over or under). As the project moves through requirements → design → implementation, knowledge increases and the estimate band narrows toward ±0% at delivery.

```mermaid
graph LR
    A[Feasibility<br/>±4x] --> B[Requirements<br/>±2x] --> C[Design<br/>±1.5x] --> D[Implementation<br/>±1.25x] --> E[Delivery<br/>actual]
```

**How COCOMO 2 manages it:** It provides a *family of sub-models* used at successively later stages, each using the information available at that point, so estimates tighten as the project proceeds:

1. **Application-composition model** — earliest; software built from existing components/CASE tools. Uses *application (object) points*. `PM = (NAP × (1 − %reuse/100)) / PROD`.
2. **Early-design model** — requirements known, design not started. Uses function points → KLOC, with 7 broad cost drivers.
3. **Reuse model** — estimates effort to integrate reusable/automatically-generated code.
4. **Post-architecture model** — architecture designed; most detailed. Uses 17 cost drivers + 5 scale factors for high accuracy.

By switching sub-models as more is known, COCOMO 2 directly addresses estimation variability across the SDLC.

### 1(iv) Strengths of Monoliths AND Microservices [5]

**Monolith strengths:**
- Simpler to develop, test and deploy at the start — single codebase, single deployment unit.
- No network latency between modules; simpler debugging (one process, one stack trace).
- Strong consistency — single shared database, easy ACID transactions.
- Lower operational overhead — no service discovery, no distributed tracing needed initially.

**Microservices strengths:**
- **Independent deployability** — each service deployed/updated separately → faster release cycles, ideal for DevOps/CI-CD.
- **Independent scalability** — scale only the hot service, not the whole app.
- **Technology heterogeneity** — each service can use its own language/DB best-suited to its job.
- **Fault isolation & resilience** — failure in one service need not crash the whole system.
- **Team autonomy** — small teams own services end-to-end ("you build it, you run it").

> Trade-off summary: monoliths win on simplicity and early speed; microservices win on scale, resilience and team independence as the system grows.

### 1(v) Short notes [2.5 × 4]

**a. Agile vs DevOps:**
*Agile* is a development philosophy focused on iterative delivery, customer collaboration and responding to change (Scrum, sprints, user stories) — it concerns **how software is built**. *DevOps* extends Agile to **operations**, unifying development and operations teams to automate build–test–deploy–monitor (CI/CD, IaC) so software is **delivered and run** reliably and continuously. Agile produces working increments; DevOps gets those increments into production fast and keeps them running. They are complementary: Agile ends at "done" code, DevOps carries it to live and back.

**b. Containerisation:**
Packaging an application together with all its dependencies, libraries and configuration into a lightweight, isolated, portable unit (a *container*, e.g. Docker) that shares the host OS kernel. Containers start in seconds, are far lighter than VMs (no guest OS), guarantee "runs the same everywhere," and are the building block of microservices and modern CI/CD. Orchestrated at scale by Kubernetes.

**c. AI in Spiral:**
The Spiral model is risk-driven, with each loop = (objectives → **risk analysis** → develop/prototype → plan next). Generative AI strengthens this by: rapidly generating prototypes in the prototyping quadrant, performing automated risk identification/analysis on requirements and code, generating test cases, and producing documentation/plans — shortening each spiral and making risk resolution cheaper and faster.

**d. xUML (Executable UML):**
A subset of UML with precise, well-defined semantics so that the model itself is **executable and can be compiled/translated directly into running code**. It uses three model types — a **domain (class) model** of structure, a **state model** of object behaviour, and an **action/operation model** of processing — enabling generative, model-driven development where the system is built by transforming platform-independent models into platform-specific code.

---

## Question 2 (40 marks) — Hospital Management Solution

> **Stated assumptions:** Web + mobile system; cloud-hosted; modules rolled out incrementally starting with Patient Management and Laboratory Services; integrates with existing billing; complies with health-data privacy regulation.

### 2(i) Three key stakeholders + justification [3]

1. **Patient** — primary end-user; registers, books appointments, views lab reports and bills. Goal: easy, accurate, private access to care.
2. **Doctor / Clinician** — requests lab tests, views patient history and results, prescribes. Goal: fast, reliable clinical information at point of care.
3. **Lab Technician** — receives test orders, records and uploads results. Goal: accurate sample tracking and result entry.

(Other valid: Hospital Administrator, Pharmacist, Receptionist, Regulator.)

### 2(ii) Three use-case diagrams (one per stakeholder) [3]

**Patient:**
```mermaid
graph TD
    P((Patient))
    P --- U1[Register / Login]
    P --- U2[Book Appointment]
    P --- U3[View Lab Reports]
    P --- U4[Pay Bill]
```

**Doctor:**
```mermaid
graph TD
    D((Doctor))
    D --- V1[View Patient History]
    D --- V2[Order Lab Test]
    D --- V3[View Test Results]
    D --- V4[Write Prescription]
```

**Lab Technician:**
```mermaid
graph TD
    L((Lab Technician))
    L --- W1[Receive Test Order]
    L --- W2[Record Sample]
    L --- W3[Enter / Upload Result]
    L --- W4[Flag Abnormal Result]
```

### 2(iii) Three functional + three non-functional requirements [6]

**Functional (FR):**
1. The system shall allow a patient to register an account and book an appointment with an available doctor.
2. The system shall allow a doctor to order a lab test, which is routed to the laboratory subsystem.
3. The system shall allow a lab technician to enter results that are then visible to the ordering doctor and the patient.

**Non-functional (NFR):**
1. **Security/Privacy:** All patient health data shall be encrypted in transit (TLS) and at rest; access controlled by role-based authentication. *(Metric: 0 unauthorised disclosures; 100% encrypted traffic.)*
2. **Availability:** The system shall be available 99.9% of the time (≤ ~8.8 h downtime/year).
3. **Performance:** 95% of page/report requests shall complete within 2 seconds under normal load (e.g. 500 concurrent users).

### 2(iv) Sequence diagram — patient registration [4]

> **Assumption:** Patient registers via web portal; email uniqueness checked; confirmation email sent.

```mermaid
sequenceDiagram
    actor Patient
    participant UI as Web UI
    participant RS as Registration Service
    participant DB as Patient DB
    participant NS as Notification Service
    Patient->>UI: Enter details + submit
    UI->>RS: register(details)
    RS->>DB: checkEmailExists(email)
    DB-->>RS: not found
    RS->>DB: createPatient(record)
    DB-->>RS: patientId
    RS->>NS: sendConfirmation(email)
    NS-->>Patient: Confirmation email
    RS-->>UI: success(patientId)
    UI-->>Patient: Registration complete
```

### 2(v) Architecture at large [5]

A **cloud-native, layered + microservices** architecture. Brief illustration:

```mermaid
graph TD
    subgraph Client
      W[Web App] 
      M[Mobile App]
    end
    W & M --> GW[API Gateway / Load Balancer]
    GW --> PM[Patient Mgmt Service]
    GW --> LAB[Laboratory Service]
    GW --> PH[Pharmacy Service]
    GW --> FIN[Finance Service]
    GW --> HR[HR Service]
    GW --> OT[Operating Theatre Service]
    PM --> DB1[(Patient DB)]
    LAB --> DB2[(Lab DB)]
    PH --> DB3[(Pharmacy DB)]
    GW --> AUTH[Auth / Identity]
```

**Explanation:** Clients talk to an **API gateway** that handles auth, routing and load-balancing. Each subsystem is an independent **microservice** with its own database (database-per-service), allowing incremental rollout (start with Patient Mgmt + Lab) and independent scaling. Cross-cutting concerns (authentication, logging, notifications) are shared services. Deployed in containers on the cloud for elasticity and high availability.

### 2(vi) Detailed architecture diagrams [5 + 5]

**a. Class diagram (component breakdown):**
```mermaid
classDiagram
    class Patient {
      +int patientId
      +String name
      +Date dob
      +register()
      +bookAppointment()
    }
    class Doctor {
      +int doctorId
      +String specialty
      +orderTest()
      +prescribe()
    }
    class Appointment {
      +int apptId
      +DateTime time
      +String status
    }
    class LabTest {
      +int testId
      +String type
      +String result
      +String status
    }
    class Prescription {
      +int rxId
      +String drugList
    }
    Patient "1" --> "*" Appointment
    Doctor "1" --> "*" Appointment
    Doctor "1" --> "*" LabTest : orders
    Patient "1" --> "*" LabTest
    Doctor "1" --> "*" Prescription
    Patient "1" --> "*" Prescription
```

**b. Sequence diagram (component-level interaction — ordering a lab test):**
```mermaid
sequenceDiagram
    actor Doctor
    participant PM as Patient Mgmt Svc
    participant LAB as Lab Svc
    participant NS as Notification Svc
    actor Tech as Lab Technician
    Doctor->>PM: orderTest(patientId, testType)
    PM->>LAB: createTestOrder(order)
    LAB-->>PM: orderId
    LAB->>Tech: notify new order
    Tech->>LAB: enterResult(orderId, result)
    LAB->>NS: resultReady(patientId, doctorId)
    NS-->>Doctor: result available
    NS-->>PM: update patient record
```

### 2(vii) Project plan with key information [5]

| Element | Plan |
|---|---|
| **Methodology** | Agile/Scrum, 2-week sprints, incremental delivery |
| **Phase 1 (M1–3)** | Requirements + architecture; deliver Patient Management subsystem |
| **Phase 2 (M4–6)** | Laboratory Services subsystem + integration |
| **Phase 3 (M7–10)** | Pharmacy, Finance, HR, OT subsystems |
| **Phase 4 (M11–12)** | System test, UAT, compliance audit, go-live |
| **Team** | Product owner, 2 scrum teams (5 devs each), QA/DevOps engineer, UX |
| **Milestones** | Patient module live (M3), Lab live (M6), full system (M12) |
| **Risks** | Data privacy/compliance, integration with legacy billing, scope creep |
| **Quality/CI-CD** | Automated tests + pipeline, staging environment, code reviews |

```mermaid
gantt
    title Hospital System Project Plan
    dateFormat  YYYY-MM
    section Patient Mgmt
    Requirements & Arch   :2025-01, 1M
    Build Patient Module  :2025-02, 2M
    section Laboratory
    Build Lab Module      :2025-04, 2M
    Integration           :2025-06, 1M
    section Other Modules
    Pharmacy/Fin/HR/OT    :2025-07, 4M
    section Release
    Test + UAT + Go-live  :2025-11, 2M
```

### 2(viii) Technology / product stack + sketch [4]

| Layer | Technology |
|---|---|
| Front-end | React (web) + React Native / Flutter (mobile) |
| API Gateway | Kong / NGINX / AWS API Gateway |
| Services | Node.js / Spring Boot microservices |
| Datastores | PostgreSQL per service; Redis cache; S3 for reports/images |
| Messaging | Kafka / RabbitMQ (async events e.g. result-ready) |
| Containers/Orchestration | Docker + Kubernetes |
| CI/CD | GitHub Actions / Jenkins + Terraform (IaC) |
| Cloud | AWS / Azure |
| Monitoring | Prometheus + Grafana, ELK |

```mermaid
graph LR
    React[React / Flutter] --> Kong[API Gateway]
    Kong --> Spring[Spring Boot Services in Docker]
    Spring --> PG[(PostgreSQL)]
    Spring --> Kafka[Kafka]
    Spring --> Redis[(Redis)]
    K8s[Kubernetes] -.orchestrates.-> Spring
    GH[GitHub Actions CI/CD] -.deploys.-> K8s
    Terraform[Terraform IaC] -.provisions.-> AWS[(AWS Cloud)]
```

---

## Question 3 (30 marks)

### 3(i) LIMS: traditional on-premises product vs SaaS — pros/cons [6]

**On-premises product (sold/installed at each lab):**

*Start-up's view:* Pros — one-time licence revenue; customer owns hosting (no infra cost to you). Cons — hard to update (every lab on a different version), expensive per-site support, slow to patch, hard to scale the business.

*Lab customer's view:* Pros — full data control & on-site security (important for forensic/clinical/regulated data); works offline; no recurring fee. Cons — high upfront cost, own hardware + IT staff, manual upgrades, no easy multi-site access.

**SaaS (cloud, subscription):**

*Start-up's view:* Pros — recurring subscription revenue; single code version to maintain; push updates instantly; easy to onboard new labs; central monitoring. Cons — you bear cloud/ops cost and uptime/SLA responsibility; must handle multi-tenancy and security.

*Lab customer's view:* Pros — low upfront cost, no IT/hardware burden, automatic updates, anywhere access, elastic scaling. Cons — data leaves premises (regulatory/forensic concern), depends on internet, ongoing fees, vendor lock-in.

**Recommendation:** Offer **SaaS as the default** (best for the start-up's growth and most labs), but provide an **on-premises/private-cloud option** for forensic and highly-regulated labs that cannot send data off-site.

### 3(ii) Infrastructure as Code (IaC) and its benefits [4]

**IaC** is the practice of defining and provisioning computing infrastructure (servers, networks, load balancers, databases) through **machine-readable definition files/code** (e.g. Terraform, Ansible, CloudFormation) instead of manual configuration.

**Benefits:**
- **Repeatability & consistency** — identical environments every time; eliminates "works on my machine"/config drift.
- **Version control** — infrastructure is in Git: reviewable, auditable, roll-back-able.
- **Speed & automation** — spin up/tear down whole environments in minutes; fits CI/CD.
- **Scalability & disaster recovery** — recreate infrastructure anywhere quickly.
- **Reduced human error** and lower cost.

### 3(iii) Centralized vs distributed code management [8]

**Centralized (CVCS)** — single central server holds the one authoritative repository; developers check out a working copy and commit back to the server. Needs network for most operations; if the server is down, no commits/history. *Tools: SVN (Subversion), CVS, Perforce.*

**Distributed (DVCS)** — every developer has a **full local clone** including complete history. Commits are local; developers push/pull between repositories. Works offline, fast, supports easy branching/merging, no single point of failure. *Tools: Git, Mercurial.*

```mermaid
graph TD
    subgraph Centralized
      CS[(Central Server<br/>only full repo)]
      D1[Dev 1 working copy] -->|commit/update| CS
      D2[Dev 2 working copy] -->|commit/update| CS
    end
```
```mermaid
graph TD
    subgraph Distributed
      R[(Central/Remote repo<br/>e.g. GitHub)]
      L1[(Dev 1 full local repo)] <-->|push/pull| R
      L2[(Dev 2 full local repo)] <-->|push/pull| R
      L1 <-->|can share directly| L2
    end
```

| | Centralized | Distributed |
|---|---|---|
| Repo copy | Server only | Every clone is full |
| Offline work | No | Yes |
| Branching/merging | Heavy | Cheap, fast |
| Single point of failure | Yes | No |
| Tools | SVN, CVS, Perforce | Git, Mercurial |

### 3(iv) Components of a Real-Time Operating System (RTOS) [8]

1. **Real-time clock** — provides timing information used to schedule processes periodically.
2. **Interrupt handler** — manages aperiodic (unpredictable) requests for service from sensors/devices.
3. **Scheduler** — chooses the next process to run from the set of ready (executable) processes according to the scheduling policy.
4. **Resource manager** — allocates memory and processor resources to scheduled processes.
5. **Dispatcher** — takes the process selected by the scheduler, loads it onto the processor and starts its execution.

(Higher-level RTOS may also include configuration/fault management.)

```mermaid
graph LR
    Clock[Real-time Clock] --> Sched[Scheduler]
    IH[Interrupt Handler] --> Sched
    Sched --> RM[Resource Manager]
    RM --> Disp[Dispatcher]
    Disp --> CPU[Process runs on CPU]
```

### 3(v) Two main scheduling strategies in an RTOS [4]

1. **Non-pre-emptive scheduling** — once a process is scheduled it **runs to completion** (or until it voluntarily blocks, e.g. for I/O). Simpler and predictable, but a long-running process can delay urgent ones.
2. **Pre-emptive scheduling** — a running process **can be stopped** if a higher-priority process becomes ready; the CPU is given to the higher-priority process. Essential for hard real-time deadlines. Common algorithms: round-robin, rate-monotonic, shortest-deadline-first.

---
---

# 2024 PAPER (21 Batch)

## Question 1 (30 marks)

### 1(i) Future of SE methods/techniques given generative-AI tools [5]

Generative AI is reshaping every lifecycle stage, so SE methods will evolve rather than disappear:

- **Requirements:** AI helps elicit, draft and check requirements for ambiguity/completeness.
- **Design & coding:** AI copilots generate code, suggest architectures, refactor — the engineer shifts from writing every line to **specifying, reviewing and validating** AI output (prompt → verify).
- **Testing:** Automated test-case and test-data generation; AI-driven bug detection.
- **Maintenance:** AI explains legacy code and proposes fixes.
- **Net effect:** Faster cycles, higher abstraction (closer to model-driven/xUML), but **new risks** — hallucinated/incorrect code, IP/licensing issues, security flaws, over-reliance. Methods will add **verification, validation and governance of AI output** as first-class activities. The engineer's role moves up the value chain to architecture, judgement, ethics and accountability. SE methods endure but become **AI-augmented**.

### 1(ii) Software development WITH a proper process vs WITHOUT [5]

**With a defined process** (e.g. an incremental/Scrum model): activities (requirements, design, build, test, release) are planned, repeatable and visible; quality gates and reviews catch defects early; progress is measurable; risk is managed; the result is **predictable, maintainable, higher-quality** software delivered on schedule.

**Without a process** ("code-and-fix"): work is ad-hoc; requirements drift; no documentation or testing discipline; defects found late and expensively; unpredictable schedule/cost; hard to maintain; high failure risk.

*Example (incremental model):* requirements → build increment 1 (login) → test/deliver → increment 2 (orders) → … Each increment is validated with the customer, so problems surface early and the product evolves predictably — impossible to achieve reliably in an unstructured approach.

### 1(iii) Abstraction in models across the lifecycle; models useful but not fully accurate [10]

**Core observation:** Models abstract away detail to focus attention on one concern. This abstraction is exactly what makes them useful (they simplify analysis and design) but also why they are **never fully accurate** — detail is deliberately omitted. Models are *aids to understanding and communication*, not the system itself.

**Across the major lifecycle activities** (example project: a *library management system*):

| Activity | Model(s) used | What is abstracted / why not exact |
|---|---|---|
| **Requirements analysis** | Use-case diagram, context model | Shows *what* actors do (Borrow Book, Return Book), hides internal logic. Useful to scope/communicate; inaccurate because it omits exact rules (fines, limits). |
| **Design** | Class diagram, sequence diagram, state diagram | Class diagram shows structure (Book, Member, Loan) without method bodies; sequence shows one scenario, not all paths. Useful for structure decisions; not exact because it idealises behaviour. |
| **Architecture** | Layered/component diagram | Shows components & dependencies, hides protocols and failure handling. Guides build; abstracts real network/timing behaviour. |
| **Implementation** | (code is the precise model) | — |
| **Testing** | Test models, state coverage | Models expected behaviour to derive tests; can't capture every real-world input. |

**Discussion:** Because models trade accuracy for clarity, engineers use **multiple complementary models** (structural + behavioural) and validate them against reality. A model is "accurate enough" if it supports the decision at hand. For safety-critical parts, more accurate/formal models are used; for early scoping, rough abstract models suffice. Thus abstraction is both the strength (focused analysis, better design choices) and the limitation (never a complete truth) of modelling.

Example use-case model:
```mermaid
graph TD
    M((Member))
    M --- B[Borrow Book]
    M --- R[Return Book]
    M --- S[Search Catalogue]
    L((Librarian))
    L --- A[Add Book]
    L --- F[Manage Fines]
```

### 1(iv) High-level architecture combining xUML + generative AI for fully automated software creation [4]

```mermaid
graph LR
    REQ[Natural-language requirements] --> GENAI[Generative AI<br/>requirements to model]
    GENAI --> XUML[xUML executable models<br/>domain + state + action]
    XUML --> VAL[AI validation & simulation]
    VAL --> COMPILE[Model compiler / code generator]
    COMPILE --> CODE[Platform-specific code]
    CODE --> CICD[Automated CI/CD deploy]
    VAL -.feedback.-> GENAI
```

**Explanation:** Generative AI converts stakeholder requirements into **precise xUML models** (which have executable semantics). AI then validates/simulates the models; a model compiler transforms the platform-independent xUML into platform-specific code automatically; CI/CD deploys it. Because xUML is executable, no dev team needs to hand-write code — humans only supply requirements and approve at validation gates. A feedback loop lets AI refine models from validation results.

### 1(v) Short notes [3 × 2]

**a. Volatile requirements:** Requirements that **change frequently** during development or after delivery — driven by changing business, regulations, or environment (e.g. tax rules). They demand a flexible (Agile/incremental) process and good change management; contrast with *enduring* requirements (stable core domain).

**b. COCOMO Post-architecture model:** The most **detailed COCOMO 2 sub-model**, used **after the system architecture is designed**. Estimates effort from estimated KLOC using `PM = A × Size^B × ∏(effort multipliers)`, where B is adjusted by **5 scale factors** and there are **17 cost drivers (effort multipliers)**. Gives the most accurate estimate because the most information is available.

**c. Version control:** A system that **records changes to files over time** so you can recall specific versions, see who changed what/when, branch and merge parallel work, and roll back. Provides a single source of truth and supports collaboration (e.g. Git). Core concepts: codeline, baseline, branching, merging.

---

## Question 2 (40 marks) — DIE Passport Issuance System

> **Assumptions:** Web + agent-assisted online system; integrates with biometric capture devices, payment gateway and a risk-modelling module; cloud-hosted; secure government data handling.

### 2(i) Five key stakeholders + goal [5]

1. **Citizen (applicant)** — applies online, uploads documents, pays, books appointment, gives biometrics. *Goal: obtain a passport quickly and easily.*
2. **DIE Officer (approving authority)** — reviews applications by risk channel and approves/rejects. *Goal: accurate, fraud-free approval per risk level.*
3. **Regional Branch / Authorised Agent** — captures biometrics (photo, fingerprints) and verifies identity. *Goal: reliable biometric capture and verification.*
4. **Risk-Modelling Module / Analyst** — classifies applications Red/Yellow/Green. *Goal: correct risk classification to route processing.*
5. **System Administrator** — manages users, security, availability. *Goal: secure, available, compliant system.*

(Also valid: Payment provider, Head-office issuance/printing unit, Courier/delivery.)

### 2(ii) Five use-case diagrams (one per stakeholder) [5]

```mermaid
graph TD
    C((Citizen))
    C --- a1[Submit Application]
    C --- a2[Upload Documents]
    C --- a3[Pay Fee Online]
    C --- a4[Reserve Appointment]
```
```mermaid
graph TD
    O((DIE Officer))
    O --- b1[Review Application]
    O --- b2[Check Risk Channel]
    O --- b3[Approve / Reject]
```
```mermaid
graph TD
    A((Agent / Branch))
    A --- c1[Capture Biometrics]
    A --- c2[Verify Identity]
    A --- c3[Confirm Appointment]
```
```mermaid
graph TD
    R((Risk Module / Analyst))
    R --- d1[Run Risk Model]
    R --- d2[Classify Red/Yellow/Green]
    R --- d3[Route to Authority Level]
```
```mermaid
graph TD
    S((System Admin))
    S --- e1[Manage Users / Roles]
    S --- e2[Monitor Security]
    S --- e3[Backup / Audit]
```

### 2(iii) 3 functional + 3 non-functional requirements with metrics [6]

**Functional:**
1. System shall let a citizen submit an application, upload documents and pay online. *(Metric: % applications completed online without staff help.)*
2. System shall classify each application into Red/Yellow/Green and route to the correct authority level. *(Metric: classification accuracy %.)*
3. System shall capture and store biometrics (photo, fingerprint) linked to the application. *(Metric: biometric capture success rate %.)*

**Non-functional:**
1. **Security:** All personal/biometric data encrypted at rest and in transit; RBAC. *(Metric: 0 breaches; 100% encrypted.)*
2. **Performance:** 95% of transactions complete < 3 s under 1000 concurrent users. *(Metric: p95 response time.)*
3. **Availability:** 99.9% uptime. *(Metric: monthly downtime minutes.)*

### 2(iv) Sequence diagram — biometric capturing [4]

> **Assumption:** Citizen visits a branch with a confirmed appointment; biometric device sends data to the capture service which links it to the application and stores it.

```mermaid
sequenceDiagram
    actor Citizen
    actor Agent
    participant BD as Biometric Device
    participant BS as Biometric Service
    participant DB as Application DB
    Agent->>BS: openSession(applicationId)
    BS->>DB: validateAppointment(applicationId)
    DB-->>BS: valid
    Agent->>BD: capture(photo, fingerprints)
    BD-->>BS: biometricData
    BS->>BS: qualityCheck(data)
    BS->>DB: storeBiometrics(applicationId, data)
    DB-->>BS: stored
    BS-->>Agent: capture successful
    BS-->>Citizen: confirmation
```

### 2(v) Architecture at large [5]

Same shape as 2025 Q2(v): **cloud-native layered + microservices** with an API gateway, separate services (Application, Biometric, Risk-Modelling, Payment, Issuance), database-per-service, shared Auth, deployed in containers.

```mermaid
graph TD
    W[Web / Agent Portal] --> GW[API Gateway]
    GW --> APP[Application Svc]
    GW --> BIO[Biometric Svc]
    GW --> RISK[Risk-Modelling Svc]
    GW --> PAY[Payment Svc]
    GW --> ISS[Issuance/Delivery Svc]
    GW --> AUTH[Auth]
    APP --> DB1[(App DB)]
    BIO --> DB2[(Biometric Store)]
    RISK --> DB3[(Risk DB)]
```

### 2(vi) Detailed architecture diagrams [5 + 6 + 4]

**a. Class diagram (component breakdown):**
```mermaid
classDiagram
    class Application {
      +int appId
      +String status
      +submit()
      +pay()
    }
    class Citizen {
      +int nic
      +String name
    }
    class Biometric {
      +int bioId
      +blob photo
      +blob fingerprint
    }
    class RiskAssessment {
      +String channel
      +classify()
    }
    class Passport {
      +int passportId
      +Date issued
    }
    Citizen "1" --> "*" Application
    Application "1" --> "1" Biometric
    Application "1" --> "1" RiskAssessment
    Application "1" --> "0..1" Passport
```

**b. Interaction (sequence) diagram — application processing:**
```mermaid
sequenceDiagram
    actor Citizen
    participant APP as Application Svc
    participant PAY as Payment Svc
    participant RISK as Risk Svc
    participant OFF as Officer
    Citizen->>APP: submitApplication(docs)
    APP->>PAY: requestPayment(fee)
    PAY-->>APP: paid
    APP->>RISK: assess(applicationId)
    RISK-->>APP: channel = Yellow
    APP->>OFF: routeForApproval(Yellow)
    OFF-->>APP: approved
    APP-->>Citizen: passport in process
```

**c. Package diagram (high-level structure):**
```mermaid
graph TD
    UI[UI Package] --> SVC[Services Package]
    SVC --> APP[Application]
    SVC --> BIO[Biometric]
    SVC --> RISK[Risk]
    SVC --> PAY[Payment]
    SVC --> ISS[Issuance]
    SVC --> DATA[Data Access Package]
    SVC --> SEC[Security Package]
    DATA --> DBS[(Databases)]
```

## Question 3 (30 marks)

### 3(a) Container vs VM virtualization [5]

| | Virtual Machine | Container |
|---|---|---|
| Virtualizes | Hardware (full guest OS per VM) | OS (shares host kernel) |
| Size/weight | GBs, heavy | MBs, lightweight |
| Boot time | Minutes | Seconds |
| Isolation | Strong (separate OS) | Process-level (lighter) |
| Overhead | High (hypervisor + OS) | Low |
| Examples | VMware, VirtualBox, Hyper-V | Docker, containerd |

```mermaid
graph TD
    subgraph VM
      HWv[Hardware] --> Hyp[Hypervisor]
      Hyp --> G1[Guest OS + App1]
      Hyp --> G2[Guest OS + App2]
    end
    subgraph Container
      HWc[Hardware] --> Host[Host OS]
      Host --> Eng[Container Engine]
      Eng --> C1[App1 + libs]
      Eng --> C2[App2 + libs]
    end
```

A VM runs a **full guest OS** on a hypervisor, giving strong isolation but heavy resource use; a **container** shares the host OS kernel and packages only the app + dependencies, making it far lighter and faster — ideal for microservices and CI/CD.

### 3(b) Memo — LandWatchLK in-house vs public cloud [6]

> **MEMO**
> **To:** NBRO Director Board **From:** Lead Software Engineer **Re:** Hosting recommendation for LandWatchLK

**Context:** LandWatchLK periodically downloads terabytes of satellite imagery, pre-processes it, and runs scientist-initiated analyses that can take minutes to hours — i.e. **highly variable, bursty compute and very large, growing storage**, funded by a one-off World Bank grant.

**In-house (on-premises) — Pros:** full data control/sovereignty; no recurring cloud bills (fits a one-off grant); predictable for steady load. **Cons:** must buy hardware for *peak* demand (idle most of the time); large capital outlay; storage growth into TBs needs continual hardware purchase; you run/maintain/patch it; poor elasticity for bursty analyses; long procurement.

**Public cloud — Pros:** **elastic compute** — pay only for the minutes/hours analyses actually run (perfect for bursty workloads); **elastic storage** that scales to TBs on demand; no hardware capex; quick to start; managed reliability/backup. **Cons:** **recurring operating cost** — risky once the one-off grant ends; data egress costs for large downloads; data leaves premises.

**Recommendation:** Use a **public cloud** for LandWatchLK. The bursty, occasional, compute-heavy and storage-heavy nature of the workload is exactly what cloud elasticity serves best — paying for peak hardware in-house would waste most of the grant on idle machines. **Mitigate the recurring-cost risk** by: setting auto-shutdown of compute after analyses, lifecycle-deleting old intermediate/result files (the description requires this), using cheaper archival storage tiers, and budgeting a sustainable post-grant operating fund.

### 3(c) "Broke the build" [3 + 2]

**(i)** "Breaking the build" means a developer's committed change causes the **automated build/compilation or the test suite to fail**, so the integrated codebase no longer compiles or passes tests — blocking everyone. In a **DevOps/CI** environment this is flagged automatically: every push triggers the **CI pipeline (e.g. Jenkins/GitHub Actions)** which builds and runs the test suite; on failure it **marks the build red and notifies the team** (and can block the merge).

**(ii)** Piyal should **run the build and full test suite locally before committing**, work on a **feature branch and open a pull request** so CI runs *before* merge, and only merge after the pipeline is green and the code is reviewed (use pre-commit hooks).

### 3(d) Infrastructure as Code + problem it solves [4]

IaC = provisioning/managing infrastructure through versioned **code/definition files** (Terraform, Ansible) rather than manual setup. **Problem it solves:** manual configuration is slow, error-prone and irreproducible, causing **environment drift** ("works in staging, fails in prod") and difficult disaster recovery. IaC makes environments consistent, repeatable, version-controlled, auditable and quick to recreate.

### 3(e) Why Java/C# are not suited for real-time systems [3]

- **Garbage collection** pauses are non-deterministic — unpredictable stop-the-world delays violate hard deadlines.
- **JIT/VM execution** (JVM/CLR) adds variable, hard-to-predict timing; not as close to the hardware.
- **High-level memory management** prevents the precise, deterministic control over memory and timing that real-time systems need.

Real-time systems prefer C/C++/Ada with deterministic execution and direct hardware/timing control.

### 3(f) Why Android OS is unsuitable for real-time; suitable OS + its components [7]

**Why Android is unsuitable:** Android is a **general-purpose, throughput-oriented OS** built on a Linux kernel that is **not hard-real-time** — its scheduler optimises fairness/responsiveness for apps, not guaranteed deadlines; it has background services, GC (managed runtime), and non-deterministic latency, so it **cannot guarantee bounded worst-case response times** required by real-time control.

**Suitable OS:** a **Real-Time Operating System (RTOS)** such as **FreeRTOS, VxWorks, or QNX**.

**Basic RTOS components:** (1) **Real-time clock** – timing for scheduling; (2) **Interrupt handler** – handles aperiodic service requests; (3) **Scheduler** – selects the next ready process; (4) **Resource manager** – allocates memory/CPU; (5) **Dispatcher** – starts the chosen process on the CPU.

---
---

# 2023 PAPER (20 Batch)

## Question 1 (30 marks)

### 1(i) Job role of a software engineer [5]
*(Same as 2025 Q1(i) — define as an end-to-end product engineer covering modern practices, cross-functional work, cloud/DevOps/AI tooling, professional ethics, and lifelong learning. See that answer.)*

### 1(ii) Future of software process models and their importance [5]

Process models (waterfall, incremental, spiral, Agile, DevOps) frame how we manage the lifecycle. **Future direction:**
- Movement away from heavyweight plan-driven models toward **lightweight, adaptive, continuous** models (Agile + DevOps + continuous delivery).
- **Hybrid models** — combine discipline (for safety/regulated parts) with agility.
- **AI-augmented processes** — generative AI accelerates each phase, possibly enabling model-driven/automated pipelines.
- **Importance endures:** even with AI, you still need a *process* to manage requirements volatility, quality, risk, coordination and accountability. The process becomes lighter and more automated but does not vanish — without it, large-scale software is unmanageable. So process models will persist as **adaptive, tool-supported frameworks** rather than rigid stage gates.

### 1(iii) One advantage + one disadvantage of standard APIs/Frameworks/Platforms (architecture only) [5]

**Advantage (architecture):** Reuse of proven, well-structured components imposes a **sound, consistent architecture** and standard interfaces, reducing design effort and improving interoperability and maintainability — you inherit tested architectural patterns.

**Disadvantage (architecture):** **Architectural constraint / lock-in** — the framework dictates structure and assumptions; if requirements don't fit its architecture you must work around it, inherit its limitations and dependencies, and changing framework later is costly.

### 1(iv) xUML-based generative system development; three model types + example [9]

**xUML (Executable UML)** uses UML with precise semantics so models can be **compiled into executable code** (model-driven, generative development): build platform-independent models → transform → platform-specific code.

**Three model types (example: an ATM system):**
1. **Domain / Class model (structure)** — classes, attributes, associations. *ATM: Account, Card, Transaction, ATMMachine.*
2. **State model (behaviour over time)** — the lifecycle/states of an object and transitions on events. *ATM: Idle → CardInserted → PINVerified → Dispensing → Idle.*
3. **Action / Operation model (processing)** — the precise actions/algorithms executed in states/operations, written in an action language. *ATM: validatePIN(), debitAccount(), dispenseCash().*

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> CardInserted: insertCard
    CardInserted --> PINVerified: validPIN
    PINVerified --> Dispensing: withdraw
    Dispensing --> Idle: ejectCard
```

Combined, these three precise models are transformed automatically into running code — the basis of generative development.

### 1(v) Short notes [3 × 2]

**a. System Test:** Testing the **complete, integrated system** against its specified requirements (functional + non-functional) in an environment close to production, done by the developing organisation before delivery. Verifies the whole system works together (vs unit/integration tests of parts).

**b. Algorithmic Cost Models:** Estimation models that compute effort/cost from a **mathematical formula** based on size (KLOC/function points) and adjustment factors, e.g. `Effort = A × Size^B × M`. COCOMO is the classic example. Objective and repeatable, but depend on accurate size estimates and calibration.

**c. Risk Severity:** A measure of the **impact/consequence** of a risk if it occurs (e.g. catastrophic, serious, tolerable, insignificant). Combined with **risk probability/likelihood** it gives risk exposure, used to prioritise which risks to manage. (Severity = how bad; Likelihood = how probable.)

---

## Question 2 (40 marks) — SL-FEB Foreign Employment System

> **Assumptions:** Web portal + admin back-office; matches registrants to employers; monitors remittances; recommends benefits; cloud-hosted; secure handling of personal data.

### 2(i) Five key stakeholders + justification [5]
1. **Job-seeking citizen (registrant)** — registers skills/qualifications, seeks foreign jobs. *Wants matching jobs and benefits.*
2. **Foreign employer** — posts requirements, searches candidates. *Wants qualified matched workers.*
3. **SL-FEB officer/administrator** — manages registrations, approves, monitors remittances, grants benefits. *Wants accurate records and compliance.*
4. **Government / regulator** — oversees foreign employment policy, tax exemptions, import permits. *Wants policy compliance and revenue tracking.*
5. **Bank / remittance provider** — supplies remittance data. *Wants secure integration.*

### 2(ii) Five use-case diagrams [5]
```mermaid
graph TD
    R((Registrant))
    R --- a1[Register Profile]
    R --- a2[Upload Qualifications]
    R --- a3[Search Jobs]
    R --- a4[Apply to Job]
```
```mermaid
graph TD
    E((Employer))
    E --- b1[Post Requirement]
    E --- b2[Search Candidates]
    E --- b3[Shortlist / Match]
```
```mermaid
graph TD
    O((SL-FEB Officer))
    O --- c1[Verify Registration]
    O --- c2[Monitor Remittance]
    O --- c3[Recommend Benefits]
```
```mermaid
graph TD
    G((Regulator))
    G --- d1[View Reports]
    G --- d2[Approve Tax Exemption]
    G --- d3[Approve Import Permit]
```
```mermaid
graph TD
    B((Bank))
    B --- e1[Send Remittance Data]
    B --- e2[Confirm Transfer]
```

### 2(iii) 3 functional + 3 non-functional [6]
**Functional:** (1) register a job-seeker with skills/qualifications; (2) match employer requirements against registrant skills; (3) monitor remittances and recommend tax-exemption/import-permit benefits.
**Non-functional:** (1) Security — personal data encrypted, RBAC; (2) Availability — 99.9% uptime; (3) Performance — search/match results < 3 s for 95% of queries.

### 2(iv) Activity diagram — employee registration [4]
> **Assumption:** Online registration with document verification.
```mermaid
flowchart TD
    Start([Start]) --> A[Enter personal details]
    A --> B[Upload qualifications]
    B --> C{Valid & complete?}
    C -- No --> A
    C -- Yes --> D[Submit application]
    D --> E[Officer verifies documents]
    E --> F{Approved?}
    F -- No --> G[Notify rejection] --> End([End])
    F -- Yes --> H[Create active profile]
    H --> I[Send confirmation]
    I --> End
```

### 2(v) Architecture at large [5]
Cloud-native layered + microservices (Registration, Matching, Remittance, Benefits, Auth) behind an API gateway, database-per-service, containerised. *(Same illustration pattern as 2025 Q2(v).)*
```mermaid
graph TD
    W[Web Portal] --> GW[API Gateway]
    GW --> REG[Registration Svc]
    GW --> MATCH[Matching Svc]
    GW --> REM[Remittance Svc]
    GW --> BEN[Benefits Svc]
    GW --> AUTH[Auth]
    REG --> D1[(Registrant DB)]
    MATCH --> D2[(Jobs DB)]
    REM --> D3[(Remittance DB)]
```

### 2(vi) Detailed diagrams [5 + 6 + 4]
**a. Class diagram:**
```mermaid
classDiagram
    class Registrant {
      +int id
      +String[] skills
      +register()
    }
    class Employer {
      +int id
      +postRequirement()
    }
    class Job {
      +int jobId
      +String requiredSkills
    }
    class Remittance {
      +double amount
      +Date date
    }
    class Benefit {
      +String type
      +recommend()
    }
    Registrant "1" --> "*" Job : applies
    Employer "1" --> "*" Job : posts
    Registrant "1" --> "*" Remittance
    Registrant "1" --> "*" Benefit
```
**b. Sequence diagram — job matching:**
```mermaid
sequenceDiagram
    actor Employer
    participant MATCH as Matching Svc
    participant REGDB as Registrant DB
    participant NS as Notification
    Employer->>MATCH: postRequirement(skills)
    MATCH->>REGDB: query(matching skills)
    REGDB-->>MATCH: candidate list
    MATCH->>NS: notify matched registrants
    MATCH-->>Employer: shortlist
```
**c. Package diagram:**
```mermaid
graph TD
    UI[UI] --> SVC[Services]
    SVC --> REG[Registration]
    SVC --> MATCH[Matching]
    SVC --> REM[Remittance]
    SVC --> BEN[Benefits]
    SVC --> DATA[Data Access]
    SVC --> SEC[Security]
    DATA --> DB[(DBs)]
```

---

## Question 3 (30 marks) — Portabella Tower Elevator (Real-time)

### 3(i) Three uses of graphical models + required accuracy [6]
1. **As a discussion/communication aid** (with stakeholders) — accuracy can be **low/abstract**; purpose is shared understanding, exact detail would obscure the discussion.
2. **As documentation of a system** (during/after design) — accuracy should be **high/precise**, because others rely on it to understand and maintain the real system; an inaccurate doc misleads.
3. **As a detailed system description to drive implementation / code generation** (e.g. xUML) — accuracy must be **very high/complete**, because code is generated or written directly from it; any inaccuracy becomes a defect.

### 3(ii) What is a behavioural model [3]
A **behavioural model** describes the **dynamic behaviour** of a system — how it responds to events/stimuli and how it changes over time as it executes (its data processing and state changes). Examples: state machine diagrams, sequence diagrams, activity/data-flow models. (Contrast with *structural* models that show static organisation.)

### 3(iii) Behavioural model for the elevator [3 + 3 + 3]

**a. States:**
- **Idle (DoorOpen at a level)** — carriage stationary, door open, waiting.
- **DoorClosing** — GO pressed, door closing.
- **Moving Up** — carriage travelling up.
- **Moving Down** — carriage travelling down.
- **DoorOpening** — arrived at level, door opening.

**b. Stimuli (events):**
- **Request button pressed** (Top or Ground) — call elevator.
- **GO button pressed** — start closing door & move.
- **Door-closed limit switch** — door fully closed (allow motion).
- **Level limit switch (top/ground)** — carriage reached target level.

**c. State machine model:**
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> DoorClosing: GO pressed
    DoorClosing --> Moving: door-closed switch ON
    Moving --> DoorOpening: level switch ON
    DoorOpening --> Idle: door fully open
    Idle --> Idle: request button (same level)
```

### 3(iv) Expand "Moving" super-state into up/down [3]
```mermaid
stateDiagram-v2
    state Moving {
      [*] --> Decide
      Decide --> MovingUp: target above
      Decide --> MovingDown: target below
      MovingUp --> ArrivedTop: top limit switch
      MovingDown --> ArrivedGround: ground limit switch
      ArrivedTop --> [*]
      ArrivedGround --> [*]
    }
```

### 3(v) Soft vs hard real-time [3]
- **Hard real-time:** Missing a deadline is a **total failure / catastrophic** — deadlines are absolute. *Example: airbag deployment, pacemaker, flight control.*
- **Soft real-time:** Missing a deadline **degrades quality but is tolerable** — late results still have (reduced) value. *Example: video streaming, online booking display.*

### 3(vi) Worst-case execution time for S2 (Data-Centre power switch) [6]

**Given:** Total switch must complete within **45 ms**. Three steps S1 (detect failure), S2 (switch off mains + start generators), S3 (generators operational = **20 ms**). Voltage checked every **3 ms**; failure assumed only after a **significant drop sustained for 3 readings**.

**Step 1 — time to detect the failure (S1, worst case):**
Assume power fails **immediately after** a reading (worst case). Reading R1 is the start reading. The drop must be sustained for **3 readings** to confirm failure, i.e. readings R2, R3, R4 confirm it.
- From the moment of failure to R2 = 3 ms (next check)
- R2 → R3 = 3 ms
- R3 → R4 = 3 ms
- **S1 (detection) = 3 readings × 3 ms = 9 ms** (worst case from failure to confirmed detection).

**Step 2 — budget equation:**
`S1 + S2 + S3 ≤ 45 ms`
`9 + S2 + 20 ≤ 45`
`S2 ≤ 45 − 29`
`**S2 ≤ 16 ms**`

**Answer:** The worst-case execution time available for the switching process **S2 is 16 ms**. (Detection 9 ms + S2 16 ms + generators 20 ms = 45 ms total, exactly meeting the deadline.)

---
---

# 2022 PAPER (19 Batch)

## Question 1 (25 marks)

### 1(i) Functional, non-functional, domain requirements (National Fuel Pass example) [6]

Using the **National Fuel Pass** system:
- **Functional requirements** — what the system must *do*: register a vehicle with NIC; generate a unique QR fuel pass; record fuel quota; deduct issued litres at the station. *(Specific services/behaviour.)*
- **Non-functional requirements** — *qualities/constraints*: handle millions of users (scalability); respond < 3 s (performance); secure personal & vehicle data (security); 99.9% availability. *(How well, not what.)*
- **Domain requirements** — derived from the **application domain** (fuel/transport rules): quota limits per vehicle category set by government policy; weekly quota reset cycle; one pass per vehicle. These come from domain regulations and constrain the system regardless of stakeholder wishes.

### 1(ii) Future of software process models [5]
*(Same as 2023 Q1(ii) — shift to adaptive/Agile/DevOps + AI-augmented, hybrid for regulated work; process discipline remains essential. See that answer.)*

### 1(iii) Short notes [4 × 2]

**a. User Acceptance Test (UAT):** Final testing performed **by the customer/users** (not developers) in a realistic environment to confirm the system meets *their* needs and is acceptable for deployment. Gate before go-live.

**b. Service-Oriented Architecture (SOA):** An architectural style structuring software as a set of **loosely-coupled, reusable services** that communicate over a network via standard interfaces/protocols (e.g. web services). Promotes reuse, interoperability and independent deployment; a precursor to microservices.

**c. Software Evolution:** The continuous process of **changing software after delivery** — fixing faults, adapting to new environments, and adding/enhancing features — because requirements and environments keep changing. Maintenance is part of evolution; well-structured software evolves cheaply.

**d. Requirement amalgamation:** Combining/merging requirements gathered from **multiple stakeholders/sources** into a single coherent, consistent, conflict-free set — resolving overlaps and contradictions during requirements engineering.

### 1(iv) Web Services in a travel & tourism booking solution + design diagram [6]

In a travel-booking solution, **web services** let the platform integrate independent providers over the internet via standard interfaces (REST/SOAP). The booking site calls flight, hotel and payment web services, composes the results, and presents a single booking. This gives loose coupling, reuse and easy addition of new providers (SOA style).

```mermaid
graph TD
    User[Customer] --> Portal[Travel Booking Portal]
    Portal --> FW[Flight Web Service]
    Portal --> HW[Hotel Web Service]
    Portal --> CW[Car-rental Web Service]
    Portal --> PW[Payment Web Service]
    FW --> Air[(Airline Systems)]
    HW --> Hotels[(Hotel Systems)]
    PW --> Bank[(Bank Gateway)]
```

The portal **orchestrates** calls to each external web service and aggregates responses into one itinerary/booking — adding a new airline = plugging in another service.

---

## Question 2 (50 marks) — Fuel Distribution Management System

> **Assumptions:** National-scale web + mobile system; geo-restricted phased rollout (Colombo first, 500,000 users); real-time fuel status dashboard; predictions/reports; integrates refineries, fuel stations, large consumers (CEB, SLTB), public.

### 2(i) Five key stakeholders + justification [5]
1. **Ministry of Power & Energy / Admin** — oversees distribution, views dashboards, decisions. *Wants visibility & control.*
2. **Fuel station operator** — receives allocations, records sales to public. *Wants reliable supply data.*
3. **Retail customer (public)** — checks availability, gets notifications. *Wants accurate fuel-availability info.*
4. **Large consumer (CEB, SLTB, exporters)** — bulk fuel allocation/distribution. *Wants guaranteed bulk supply.*
5. **Refinery / supplier** — supplies refined/crude fuel; status tracked. *Wants accurate procurement & refinement tracking.*

### 2(ii) Five use-case diagrams [5]
```mermaid
graph TD
    A((Admin/Ministry))
    A --- a1[View Real-time Status]
    A --- a2[Generate Predictions/Reports]
    A --- a3[Plan Distribution]
```
```mermaid
graph TD
    S((Station Operator))
    S --- b1[Receive Allocation]
    S --- b2[Record Sale]
    S --- b3[Report Stock]
```
```mermaid
graph TD
    C((Retail Customer))
    C --- c1[Check Availability]
    C --- c2[Receive Notification]
```
```mermaid
graph TD
    L((Large Consumer))
    L --- d1[Request Bulk Fuel]
    L --- d2[Track Delivery]
```
```mermaid
graph TD
    R((Refinery/Supplier))
    R --- e1[Update Supply Status]
    R --- e2[Report Refinement]
```

### 2(iii) Three non-functional requirements [3]
1. **Scalability/Performance** — support 500,000 concurrent users in Colombo, scaling countrywide; 95% requests < 3 s.
2. **Availability** — 99.9% uptime (critical national service).
3. **Security** — encrypted data, RBAC; notifications generated conservatively to avoid panic (controlled, authorised messaging).

### 2(iv) Activity diagram — retail customer registration [3]
```mermaid
flowchart TD
    S([Start]) --> A[Enter NIC + vehicle/phone]
    A --> B{Geo-restricted area eligible?}
    B -- No --> X[Reject / waitlist] --> E([End])
    B -- Yes --> C[Verify details]
    C --> D{Valid?}
    D -- No --> A
    D -- Yes --> F[Create account]
    F --> G[Send confirmation]
    G --> E
```

### 2(v) Architecture at large [2]
Cloud-native layered + microservices behind an API gateway (Distribution, Station, Notification, Prediction/Reporting, Auth), database-per-service, containerised, with a real-time dashboard. *(Same pattern as 2025 Q2(v).)*

### 2(vi) Detailed diagrams [5 + 6 + 4]
**a. Class diagram:**
```mermaid
classDiagram
    class FuelStation {
      +int id
      +double stock
      +recordSale()
    }
    class Allocation {
      +double litres
      +Date date
    }
    class Customer {
      +int nic
      +checkAvailability()
    }
    class Refinery {
      +double output
    }
    class Report {
      +generate()
    }
    Refinery "1" --> "*" Allocation
    Allocation "*" --> "1" FuelStation
    FuelStation "1" --> "*" Customer : serves
    FuelStation "1" --> "*" Report
```
**b. Sequence diagram — fuel allocation:**
```mermaid
sequenceDiagram
    participant Admin
    participant DIST as Distribution Svc
    participant STN as Station Svc
    participant NS as Notification Svc
    actor Customer
    Admin->>DIST: allocate(station, litres)
    DIST->>STN: updateStock(litres)
    STN-->>DIST: confirmed
    DIST->>NS: notifyAvailability(region)
    NS-->>Customer: fuel available
```
**c. Package diagram:**
```mermaid
graph TD
    UI[UI / Dashboard] --> SVC[Services]
    SVC --> DIST[Distribution]
    SVC --> STN[Station]
    SVC --> NOT[Notification]
    SVC --> PRED[Prediction/Report]
    SVC --> DATA[Data Access]
    SVC --> SEC[Security]
    DATA --> DB[(DBs)]
```

### 2(vii) DevOps for rapid development [3 + 5 + 2]

**a. Three DevOps best practices:** (1) **Continuous Integration/Continuous Delivery (CI/CD)** — automated build, test, deploy on every commit; (2) **Infrastructure as Code** — provision environments via versioned code; (3) **Automated monitoring & logging** — continuous feedback from production. *(Also: automated testing, microservices, config management.)*

**b. CI/CD pipeline flow chart:**
```mermaid
flowchart LR
    Dev[Developer commits] --> VC[Git push]
    VC --> Build[Build]
    Build --> Test[Automated tests]
    Test --> Q{Pass?}
    Q -- No --> Notify[Notify dev / fail] --> Dev
    Q -- Yes --> Stage[Deploy to staging]
    Stage --> AT[Acceptance tests]
    AT --> Prod[Deploy to production]
    Prod --> Mon[Monitor]
```

**c. Advantages of IaC here:** consistent, repeatable environments for the phased nationwide rollout; fast spin-up of new regional environments; version-controlled and auditable; easy disaster recovery and scaling for 500,000+ users.

### 2(viii) Most suitable deployment strategy + justification [5]

**Blue-Green deployment** (or Canary). Justification: the system needs **frequent updates with zero downtime** for a critical national service. Blue-Green keeps two identical production environments — deploy the new version to "green", test it, then switch traffic from "blue" to "green" instantly; if anything fails, switch back immediately (instant rollback). **Canary** is also strong here: release to the small Colombo geo-restricted group first, watch metrics, then expand district-wise — matching the phased rollout described. Both minimise risk and downtime for frequent releases.

```mermaid
graph LR
    LB[Load Balancer] --> Blue[Blue: current version]
    LB -.switch.-> Green[Green: new version]
```

### 2(ix) Two benefits of frequently rewriting large-scale software [2]
1. **Reduces technical debt** — keeps the codebase clean, modern and maintainable, avoiding decay.
2. **Enables adoption of better technology/architecture** — improves performance, scalability, security and developer productivity by moving to current platforms.

---

## Question 3 (25 marks)

### 3(i) Combined algorithmic + expert estimation model [5]
> **Assumptions:** project size estimable in KLOC; experts available.

Derive a **combined (hybrid) estimate** that uses both:
1. **Algorithmic estimate** (COCOMO): `E_algo = A × Size^B × EAF`.
2. **Expert estimate** `E_expert` — use a structured technique (e.g. **three-point / Delphi**): experts give Optimistic (O), Most-likely (M), Pessimistic (P); `E_expert = (O + 4M + P) / 6`.
3. **Combine** with weights reflecting confidence:
   `E_combined = w₁ × E_algo + w₂ × E_expert`, where `w₁ + w₂ = 1` (e.g. 0.5/0.5, or weight the more trusted method higher).

This balances the **objectivity** of the algorithmic model with the **experience/context-awareness** of experts, reducing the bias of either alone. *Work to derive:* estimate size → compute E_algo; run Delphi rounds → compute E_expert; agree weights → compute E_combined.

### 3(ii) Engineers changing employers — Maslow's hierarchy [5]

Maslow's hierarchy (physiological → safety → social/belonging → esteem → self-actualisation) explains the frequent job changes:
- Basic **physiological & safety** needs (salary, job security) are easily met in a high-demand field, so engineers quickly look higher.
- **Social/belonging** — team/culture fit; leave if poor.
- **Esteem** — recognition, title, responsibility; engineers move for promotions/respect.
- **Self-actualisation** — challenging, meaningful, cutting-edge work and growth. Since lower needs are readily satisfied in the industry, engineers chase **esteem and self-actualisation** — interesting projects, learning, autonomy — which the current employer often can't keep providing, so they change jobs more frequently than other professions.

### 3(iii) Generic risk-management model (severity × likelihood) + examples [5]

Risk management = **identify → analyse (severity & likelihood) → plan → monitor**. Prioritise by combining the two parameters:

| Likelihood ↓ / Severity → | Low | High |
|---|---|---|
| **High** | Monitor | **Avoid/Mitigate (top priority)** |
| **Low** | Accept | Contingency plan |

```mermaid
flowchart LR
    A[Identify risks] --> B[Assess severity x likelihood]
    B --> C{Exposure level}
    C -- High --> D[Mitigate / Avoid]
    C -- Medium --> E[Contingency plan]
    C -- Low --> F[Accept / Monitor]
    D & E & F --> G[Monitor continuously]
```

**Examples:** *High severity + high likelihood* — key developer leaves (mitigate: knowledge sharing, documentation). *High severity + low likelihood* — data-centre fire (contingency: backups/DR). *Low severity + high likelihood* — minor UI bugs (monitor/accept). *Low + low* — accept.

### 3(iv) Need for version control — codeline, baseline, merging, branching [5]

**Need:** coordinate many developers on a shared codebase, track every change, recover old versions, work in parallel without overwriting each other, and reproduce any release.

- **Codeline** — a sequence of versions of a component/source file over time (its change history).
- **Baseline** — a defined, stable snapshot of a set of components at a point in time (e.g. a release); a fixed reference you can rebuild.
- **Branching** — creating an independent line of development from a codeline so work (e.g. a new feature or fix) proceeds in parallel without affecting the main line.
- **Merging** — combining changes from different branches back together, reconciling any conflicts, to produce a unified codeline.

```mermaid
gitGraph
    commit
    branch feature
    commit
    commit
    checkout main
    commit
    merge feature
```

Version control (e.g. Git) provides all four, making collaborative, parallel, recoverable development possible.

### 3(v) Software replacing jobs / AI replacing custom software — safeguarding your profession [5]

**Critical examination:** It is true software has automated many manual systems, and generative AI now writes code, so routine "custom coding" jobs are at risk. But software engineering is **more than typing code** — it is requirements understanding, architecture, judgement, integration, ethics, validation and accountability. AI is a **tool that augments** engineers, not a full replacement; someone must specify, verify, secure and own AI-produced systems, and novel/complex/safety-critical problems still need human engineering.

**How I would safeguard my profession:**
- **Move up the value chain** — specialise in architecture, system design, domain expertise and problem framing (hard to automate).
- **Master AI tools** — become the engineer who *directs and validates* AI, not competes with it.
- **Develop human skills** — communication, ethics, stakeholder management, leadership.
- **Lifelong learning** — continuously adopt new tech (cloud, security, ML, emerging domains).
- **Focus on accountability & trust** — security, verification, compliance — areas where human responsibility is mandatory.

Thus the profession adapts and survives by shifting from low-level coding to high-level engineering, judgement and AI stewardship.

---

*End of model answers — 2022, 2023, 2024, 2025.*
