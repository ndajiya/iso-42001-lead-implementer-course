# Assignment 1: Scenario-Based AIMS Implementation

## Course: ISO/IEC 42001 Lead Implementer
**Total Marks:** 100
**Format:** Scenario Analysis and Document Drafting

---

## The Scenario: "AutoDrive Insurance AI"
You have been hired as the Lead Implementer for **AutoDrive Insurance**, a mid-sized auto insurance provider. AutoDrive is launching a new AI-powered mobile app feature called "ClaimVision."

**How ClaimVision Works:**
When a customer gets into a car accident, they take photos of the damage using the AutoDrive app. The ClaimVision AI model analyzes the photos, estimates the repair cost, and automatically approves payouts under $2,000 without human intervention. For payouts over $2,000, it flags the claim for a human adjuster.

**The Context:**
- AutoDrive developed the AI model entirely in-house using a team of 5 data scientists (AutoDrive is the AI Producer).
- The model was trained on 500,000 historical accident photos purchased from a third-party data broker.
- The Board of Directors wants ISO/IEC 42001 certification within 9 months to assure regulators that the automated payouts are fair and accurate.

---

## Task 1: Define the Scope (20 Marks)
Draft a formal Scope Statement (Clause 4.3) for AutoDrive's AIMS.
*Your response must clearly define the boundaries of the AIMS, including the specific systems, departments, and lifecycle stages covered, and explicitly state any necessary exclusions.*

## Task 2: AI Risk Assessment (30 Marks)
Conduct a preliminary AI Risk Assessment for the ClaimVision system. Identify **three (3)** distinct AI-specific risks. For each risk, provide:
1. A description of the risk scenario.
2. The potential impact on the organization OR the customer.
3. The specific Annex A control(s) you would implement to treat this risk.

*Hint: Consider risks related to data quality, algorithmic bias (e.g., recognizing damage on certain car colors better than others), and automation errors.*

## Task 3: Draft the Statement of Applicability (SoA) (30 Marks)
Based on the scenario, complete the following SoA table for the four listed controls. You must state whether the control is Included (Y) or Excluded (N) and provide a robust justification.

| Control ID | Control Description | Included? (Y/N) | Justification |
| :--- | :--- | :--- | :--- |
| **A.6.2** | AI system development | | |
| **A.6.6** | AI system continuous learning | | |
| **A.7.1** | Data acquisition | | |
| **A.8.1** | Transparency of the AI system | | |

## Task 4: Corrective Action Plan (20 Marks)
**The Incident:** One month after launch, a customer complains on social media that ClaimVision estimated their repair at $500, but the actual mechanic's bill was $2,500. The customer claims the AI is a "scam." The post goes viral.

Upon investigation, your team discovers that the AI model has never seen photos of this specific, newly released electric vehicle model, so it failed to recognize the expensive sensors hidden behind the bumper.

Using the Clause 10.1 (Nonconformity and corrective action) framework, outline your response:
1. **React:** What is your immediate action to contain the issue?
2. **Root Cause Analysis:** What process failed in the AIMS?
3. **Corrective Action:** What systemic change will you implement to ensure this does not happen again as new car models are released?
