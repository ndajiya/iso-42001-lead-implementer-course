# ISO/IEC 42001 Lead Implementer Training Course: The Complete Guide

## Module 10: Case Studies and Practice Exam

### Learning Objectives
By the end of this module, you will be able to:
1. Apply ISO/IEC 42001 concepts to real-world implementation scenarios.
2. Identify common pitfalls in AIMS implementation.
3. Test your knowledge in preparation for a Lead Implementer certification exam.

### 10.1 Implementation Case Study: GlobalBank AI
**The Scenario:**
GlobalBank decided to implement ISO/IEC 42001 for its new AI-driven credit scoring model. The Lead Implementer, Sarah, defined the scope, secured executive buy-in, and drafted an excellent AI Policy. The Data Science team conducted a thorough Risk Assessment (Clause 6.1.2), identifying a high risk of algorithmic bias against certain zip codes.

To treat this risk, Sarah included Annex A control A.6.3 (AI system verification and validation) in the SoA. The Data Science team wrote a script to test for zip-code bias. The script passed, and the model was deployed.

Six months later, during the internal audit, the auditor discovered that while the model did not discriminate based on zip code, it *was* heavily discriminating based on the applicant's primary language--a variable that the Data Science team had not tested for.

**The Implementer's Failure:**
Sarah failed to conduct a comprehensive AI System Impact Assessment (Clause 6.1.4). The initial risk assessment focused too narrowly on the technical risk of zip-code bias (which the bank had been sued for in the past). If Sarah had facilitated a proper Impact Assessment involving diverse stakeholders (e.g., consumer advocacy groups, legal experts), they would have identified primary language as a critical impact vector for credit denial.

Furthermore, Sarah failed to implement effective monitoring (Clause 9.1). The bias went undetected for six months because the AIMS dashboard only monitored system uptime and overall approval rates, not demographic fairness metrics in production.

**The Corrective Action (Clause 10.1):**
1. **React:** GlobalBank immediately suspended the AI model and reverted to manual credit scoring.
2. **Root Cause:** The root cause was a flawed risk and impact assessment methodology that did not require multi-stakeholder input for high-impact AI systems.
3. **Action:** Sarah updated the Risk Assessment SOP to mandate the inclusion of the Legal and Diversity teams in all future AI Impact Assessments. She also updated the monitoring requirements to include monthly fairness metric reviews.

### 10.2 Practice Exam Questions

**Question 1:**
You are the Lead Implementer for a healthcare organization deploying an AI diagnostic tool. The tool was developed by a third-party vendor. Your organization does not write any code or train the model. When drafting the Statement of Applicability (SoA), how should you handle Control A.6.2 (AI system development)?
A) Include it, because your organization is responsible for all AI development globally.
B) Exclude it, providing the justification that your organization acts solely as an AI User and does not develop AI systems, while ensuring vendor management controls (A.10) are robustly implemented.
C) Ignore it and leave it off the SoA entirely.
D) Include it, but mark it as "Failed."

**Question 2:**
During the "Plan" phase of AIMS implementation, which of the following documents is top management explicitly required to establish?
A) The AI Risk Treatment Plan
B) The AI Policy
C) The Statement of Applicability
D) The Internal Audit Schedule

**Question 3:**
An organization's AI chatbot begins providing incorrect and legally risky advice to customers. The IT team takes the chatbot offline and patches the specific dialogue tree that caused the issue. According to ISO/IEC 42001 Clause 10.1 (Nonconformity and corrective action), what is the crucial next step the organization must take?
A) Fire the developer who wrote the dialogue tree.
B) Evaluate the need for action to eliminate the root cause of the nonconformity, to prevent it from recurring elsewhere in the system.
C) Notify the certification body immediately.
D) Rewrite the entire AI Policy.

**Question 4:**
Which Annex A control category focuses specifically on ensuring that users know they are interacting with an AI system and understand how it makes decisions?
A) A.4 Resources for AI systems
B) A.7 Data for AI systems
C) A.8 Information for interested parties
D) A.10 Third-party relationships

**Question 5:**
What is the primary purpose of the AI System Impact Assessment (Clause 6.1.4)?
A) To determine the financial cost of implementing the AI system.
B) To assess the potential consequences of the AI system on individuals and society.
C) To calculate the compute resources required to train the model.
D) To evaluate the risk of the AI project going over budget.

### 10.3 Practice Exam Answer Key
1. **B.** The SoA must list all Annex A controls. If a control does not apply (e.g., development controls for an organization that only uses AI), it must be explicitly excluded with a clear justification.
2. **B.** Clause 5.2 explicitly requires Top Management to establish the AI Policy. The other documents are typically developed by the Implementer or operational teams.
3. **B.** Fixing the immediate issue (patching the dialogue) is only the "reaction." The standard requires a root cause analysis to ensure the underlying process failure is corrected.
4. **C.** Category A.8 covers Transparency, Explainability, and Information for users.
5. **B.** Unlike the organizational risk assessment, the Impact Assessment specifically looks outward at the human and societal impacts of the AI system.

### References
[1] ISO/IEC. (2023). ISO/IEC 42001:2023 Information technology - Artificial intelligence - Management system. https://www.iso.org/standard/81230.html
