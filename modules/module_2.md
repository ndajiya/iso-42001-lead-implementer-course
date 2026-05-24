# ISO/IEC 42001 Lead Implementer Training Course: The Complete Guide

## Module 2: Fundamental Concepts of AIMS and the PDCA Cycle

### Learning Objectives
By the end of this module, you will be able to:
1. Understand the core terminology used in ISO/IEC 42001.
2. Explain the Plan-Do-Check-Act (PDCA) cycle as it applies to an AIMS.
3. Distinguish between an AI provider, an AI producer, and an AI user.

### 2.1 Core AI Terminology in ISO/IEC 42001
Before implementing the standard, the implementation team must speak a common language. ISO/IEC 42001 relies on specific definitions (often drawing from ISO/IEC 22989, the AI terminology standard).

- **Artificial Intelligence System (AI System):** An engineered system that generates outputs such as content, forecasts, recommendations or decisions for a given set of human-defined objectives.
- **Machine Learning (ML):** A process using computational techniques to enable systems to learn from data or experience.
- **AI System Lifecycle:** The phases an AI system passes through, from conception and design, through data gathering, training, verification, deployment, operation, and eventual retirement.
- **Transparency:** The degree to which appropriate information about an AI system is communicated to relevant stakeholders.
- **Explainability:** The property of an AI system to express important factors influencing the AI system results in a way that humans can understand.
- **Fairness:** The treatment of individuals or groups in a way that is equitable and free from systemic bias.

### 2.2 Roles in the AI Ecosystem
ISO/IEC 42001 recognizes that organizations interact with AI in different ways. The controls you implement will depend heavily on your organization's role.

| Role | Definition | Implementation Focus |
| :--- | :--- | :--- |
| **AI Provider** | An organization that provides an AI system to others (e.g., a company selling a facial recognition API). | Focuses heavily on design, development, testing, and providing transparency documentation to users. |
| **AI Producer** | An organization that creates an AI system, often for internal use (e.g., a bank building its own proprietary credit scoring model). | Focuses on the entire lifecycle, from data sourcing to internal deployment and monitoring. |
| **AI User (Deployer)** | An organization that uses an AI system provided by someone else (e.g., a hospital using a third-party AI diagnostic tool). | Focuses on vendor risk management, appropriate use, monitoring outputs, and managing impacts on affected individuals. |

*Note:* Many organizations act in multiple roles simultaneously. An Implementer must clearly define which roles apply to which systems within the AIMS scope.

### 2.3 The Plan-Do-Check-Act (PDCA) Cycle
The foundation of ISO/IEC 42001, like all ISO management systems, is the Plan-Do-Check-Act (PDCA) cycle. This iterative four-step management method ensures that the AIMS is established methodically, operated effectively, monitored rigorously, and improved continuously.

As a Lead Implementer, your project plan should mirror the PDCA cycle:

#### 1. PLAN (Establish the AIMS)
This is the foundational phase where the Implementer spends the most time. It involves understanding the organization and setting the strategy.
- **Context (Clause 4):** Determine what internal and external issues affect the organization's AI ambitions. Define the scope of the AIMS.
- **Leadership (Clause 5):** Secure top management commitment. Draft the AI Policy. Define roles and responsibilities.
- **Planning (Clause 6):** Conduct the AI Risk Assessment and the AI System Impact Assessment. Develop the Risk Treatment Plan and the Statement of Applicability (SoA).

#### 2. DO (Implement and Operate the AIMS)
This phase involves putting the plans into action and building the actual AI systems or deploying the AI controls.
- **Support (Clause 7):** Ensure the organization has the necessary resources, competent personnel, awareness programs, and document control systems.
- **Operation (Clause 8):** Execute the AI Risk Treatment Plan. Perform the AI System Impact Assessments for specific systems. Implement the Annex A controls across the AI lifecycle (design, development, testing, deployment).

#### 3. CHECK (Monitor and Review the AIMS)
Once the system is running, the organization must verify that it is actually working as intended.
- **Performance Evaluation (Clause 9):** Monitor AI system metrics (e.g., accuracy, drift, bias). Conduct internal audits. Hold formal Management Review meetings with executive leadership to discuss the health of the AIMS.

#### 4. ACT (Maintain and Improve the AIMS)
No system is perfect. The Act phase ensures that when things go wrong, they are fixed permanently.
- **Improvement (Clause 10):** Identify nonconformities (e.g., an AI model failing a fairness test, or an employee bypassing an approval process). Perform root cause analysis and implement corrective actions. Drive continual improvement of the AIMS.

### Knowledge Check
**Question 1:** An e-commerce company purchases a subscription to a cloud-based AI chatbot to handle customer service inquiries on its website. According to ISO/IEC 42001 terminology, what role is the e-commerce company playing?
A) AI Provider
B) AI Producer
C) AI User
D) AI Developer
*Answer: C. The company is using an AI system provided by a third party.*

**Question 2:** During which phase of the PDCA cycle would a Lead Implementer conduct the initial AI Risk Assessment and develop the Statement of Applicability (SoA)?
A) Plan
B) Do
C) Check
D) Act
*Answer: A. Risk assessment and planning the SoA are core activities of the 'Plan' phase.*

### References
[1] ISO/IEC. (2023). ISO/IEC 42001:2023 Information technology - Artificial intelligence - Management system. https://www.iso.org/standard/81230.html
