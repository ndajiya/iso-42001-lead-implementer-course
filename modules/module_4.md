# ISO/IEC 42001 Lead Implementer Training Course: The Complete Guide

## Module 4: Planning and AI Risk Management (Clause 6)

### Learning Objectives
By the end of this module, you will be able to:
1. Conduct an AI-specific risk assessment.
2. Develop a Risk Treatment Plan.
3. Understand and draft a Statement of Applicability (SoA).
4. Conduct an AI System Impact Assessment.

### 4.1 Actions to address risks and opportunities (Clause 6.1.1)
When planning the AIMS, the organization must consider the issues referred to in 4.1 (Context) and the requirements in 4.2 (Interested Parties) to determine the risks and opportunities that need to be addressed. The goal is to ensure the AIMS can achieve its intended outcomes, prevent undesired effects, and achieve continual improvement.

### 4.2 AI Risk Assessment (Clause 6.1.2)
Risk assessment is the beating heart of ISO/IEC 42001. Traditional IT risk assessments focus heavily on Confidentiality, Integrity, and Availability (CIA). AI risk assessments must expand to include Fairness, Explainability, Safety, and Transparency.

**The Implementation Process:**
1. **Establish Risk Criteria:** Define how the organization will evaluate risk. What is an acceptable level of risk? (e.g., A 5% error rate might be acceptable for a movie recommendation AI, but unacceptable for a medical diagnostic AI).
2. **Identify Risks:** Identify risks associated with the AI systems within the scope. Consider sources like data poisoning, algorithmic bias, model drift, and third-party vendor failures.
3. **Analyze Risks:** Determine the potential consequences if the risk materializes and the likelihood of it occurring.
4. **Evaluate Risks:** Compare the results of the analysis against the established risk criteria to determine which risks require treatment.

*Implementer Tip:* Do not try to reinvent the wheel. Use established frameworks like ISO/IEC 23894 (AI Risk Management) or the NIST AI RMF to structure your risk assessment methodology.

### 4.3 AI Risk Treatment (Clause 6.1.3)
Once risks are evaluated, the organization must select appropriate risk treatment options.

**Treatment Options:**
- **Avoid:** Stop the activity causing the risk (e.g., deciding not to deploy a facial recognition system due to high bias risks).
- **Mitigate:** Implement controls to reduce the likelihood or impact (e.g., implementing fairness testing before deployment).
- **Transfer:** Share the risk with another party (e.g., purchasing cyber insurance or outsourcing to a certified vendor).
- **Accept:** Retain the risk by informed decision (e.g., accepting a low-level risk because the cost of mitigation outweighs the impact).

**The Statement of Applicability (SoA):**
The SoA is a mandatory, auditable document. The Implementer must:
1. Take the 38 controls listed in Annex A of ISO/IEC 42001.
2. Compare them against the Risk Treatment Plan.
3. Document whether each control is included or excluded.
4. Provide a justification for inclusion (e.g., "Required to mitigate Risk #12") and a justification for exclusion (e.g., "Control A.8.3 'AI system retirement' is excluded because the organization is an AI User, not an AI Producer").

### 4.4 AI System Impact Assessment (Clause 6.1.4)
This is a unique and critical requirement of ISO/IEC 42001. While the Risk Assessment (6.1.2) looks at risks *to the organization* (e.g., financial loss, regulatory fines), the Impact Assessment looks at risks *to individuals and society*.

**The Implementation Process:**
The organization must assess the potential consequences of the AI system on individuals or groups of individuals.
- **Example:** If a bank deploys an AI credit scoring model, the Risk Assessment might identify the risk of the model failing and causing the bank financial loss. The *Impact Assessment* must identify the risk of the model unfairly denying mortgages to specific minority groups, thereby impacting their lives and perpetuating systemic inequality.

The organization must define criteria for when an impact assessment is required (e.g., "All AI systems interacting directly with consumers require an impact assessment; internal IT optimization AI does not").

### 4.5 AI Objectives and planning to achieve them (Clause 6.2)
The organization must establish AI objectives at relevant functions and levels.
Objectives must be:
- Consistent with the AI policy.
- Measurable (if practicable).
- Monitored and updated.

*Example Objective:* "Reduce the identified demographic bias in the HR screening algorithm by 50% within the next 12 months."

### Knowledge Check
**Question 1:** What is the primary difference between an AI Risk Assessment (Clause 6.1.2) and an AI System Impact Assessment (Clause 6.1.4)?
A) The Risk Assessment is mandatory, while the Impact Assessment is optional.
B) The Risk Assessment focuses on risks to the organization, while the Impact Assessment focuses on consequences for individuals and society.
C) The Risk Assessment is conducted by IT, while the Impact Assessment is conducted by HR.
D) There is no difference; they are two terms for the same process.
*Answer: B. Impact assessments specifically look outward at the societal and individual human impacts of the AI system.*

**Question 2:** An organization decides not to implement Annex A Control 8.2 (Data for AI systems) because they purchase a fully pre-trained, off-the-shelf AI tool and do not process any training data themselves. Where MUST this decision and its justification be formally documented?
A) The AI Policy
B) The Management Review Minutes
C) The Statement of Applicability (SoA)
D) The Internal Audit Report
*Answer: C. The SoA is the formal record of which Annex A controls are included or excluded, along with justifications.*

### References
[1] ISO/IEC. (2023). ISO/IEC 42001:2023 Information technology - Artificial intelligence - Management system. https://www.iso.org/standard/81230.html
