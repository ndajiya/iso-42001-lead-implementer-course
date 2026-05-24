# ISO/IEC 42001 Lead Implementer Training Course: The Complete Guide

## Module 5: Support and Operations (Clauses 7 & 8)

### Learning Objectives
By the end of this module, you will be able to:
1. Determine and provide the necessary resources for an AIMS.
2. Ensure competence and awareness among staff interacting with AI.
3. Manage documented information effectively.
4. Establish operational planning and control for AI systems.

### 5.1 Clause 7: Support
An AIMS cannot function on policy documents alone; it requires active support mechanisms. The Lead Implementer must build the infrastructure that sustains the system.

**7.1 Resources**
The organization must determine and provide the resources needed for the establishment, implementation, maintenance, and continual improvement of the AIMS. This includes financial budget, computing power, data infrastructure, and human resources.

**7.2 Competence**
AI is a highly specialized field. The organization must:
- Determine the necessary competence of persons doing work under its control that affects AIMS performance.
- Ensure these persons are competent on the basis of appropriate education, training, or experience.
- Retain appropriate documented information as evidence of competence.

*Implementer Task:* Create an "AI Competence Matrix." A Data Scientist needs deep technical competence in ML algorithms. An HR Manager using an AI resume screener does not need to code, but needs competence in understanding the tool's limitations and potential for bias.

**7.3 Awareness**
Everyone within the scope of the AIMS must be aware of:
- The AI policy.
- Their contribution to the effectiveness of the AIMS.
- The implications of not conforming with the AIMS requirements.

*Implementer Task:* Roll out an organization-wide AI awareness training module, similar to standard cybersecurity awareness training, but focused on AI ethics, acceptable use, and data privacy.

**7.4 Communication**
The organization must determine the internal and external communications relevant to the AIMS, including what to communicate, when, with whom, and how.

**7.5 Documented Information**
The AIMS must include documented information required by the standard and determined by the organization as necessary. The Implementer must establish controls for creating, updating, and protecting documents (e.g., version control on the AI Risk Assessment, secure storage for the Statement of Applicability).

### 5.2 Clause 8: Operation
Clause 8 is where the planning from Clause 6 is executed. It is the "Do" phase of the PDCA cycle.

**8.1 Operational planning and control**
The organization must plan, implement, and control the processes needed to meet requirements, and to implement the actions determined in Clause 6.
This includes:
- Establishing criteria for the processes.
- Implementing control of the processes in accordance with the criteria.
- Keeping documented information to have confidence that the processes have been carried out as planned.

*Crucial Requirement:* The organization must control planned changes and review the consequences of unintended changes, taking action to mitigate any adverse effects. In AI, a "change" could be retraining a model with new data. This must be a controlled process.

**Controlling Outsourced Processes:**
If the organization outsources AI processes (e.g., using a third-party API for facial recognition, or hiring an external firm to clean training data), the organization must ensure these outsourced processes are controlled. The organization remains ultimately responsible for conformity.

*Implementer Task:* Update vendor procurement and management policies to include AI-specific security and ethical requirements. Require third-party AI vendors to provide transparency documentation and proof of fairness testing.

### Knowledge Check
**Question 1:** An organization implements a new AI-powered email filtering system. They train the IT staff on how to maintain the servers, but they do not inform the general employees that their emails are now being analyzed by AI. Which sub-clause of ISO/IEC 42001 is most directly being violated?
A) 7.1 Resources
B) 7.3 Awareness
C) 7.5 Documented Information
D) 8.1 Operational planning and control
*Answer: B. Employees must be made aware of AI policies and how AI systems impact their work environment.*

**Question 2:** An organization outsources the development of its customer service chatbot to a third-party vendor. The chatbot later exhibits severe bias against certain dialects. Who is ultimately responsible for this nonconformity under ISO/IEC 42001?
A) The third-party vendor
B) The organization that outsourced the work
C) The customers using the chatbot
D) The cloud hosting provider
*Answer: B. Under Clause 8.1, the organization must control outsourced processes and remains responsible for ensuring they meet AIMS requirements.*

### References
[1] ISO/IEC. (2023). ISO/IEC 42001:2023 Information technology - Artificial intelligence - Management system. https://www.iso.org/standard/81230.html
