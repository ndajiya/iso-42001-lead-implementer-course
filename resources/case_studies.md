# ISO/IEC 42001 Lead Implementer: Case Studies

This document contains three detailed case studies illustrating the challenges, failures, and successes of implementing an Artificial Intelligence Management System (AIMS) in different industries.

---

## Case Study 1: The "Black Box" HR Implementation
**Organization:** TalentMatch Inc. (A mid-sized recruiting firm)
**Role:** AI User / Deployer
**The AI System:** A third-party AI resume screening tool designed to rank candidates based on job descriptions.

### The Implementation Journey
The Lead Implementer at TalentMatch, David, successfully defined the scope and drafted the AI Policy. Because TalentMatch was buying an off-the-shelf tool, David assumed the implementation would be simple. In the Statement of Applicability (SoA), David excluded all of Annex A.6 (AI system lifecycle) and A.7 (Data for AI systems), justifying the exclusion by stating, "We are just users; the vendor handles development and data."

### The Failure
Six months post-deployment, an internal audit revealed that the AI tool was systematically ranking female candidates lower than male candidates for engineering roles. When David contacted the vendor, the vendor refused to explain how the model weighed different resume keywords, citing "proprietary trade secrets."

### The Implementer's Mistake
David misunderstood the responsibilities of an AI User under ISO/IEC 42001. While he correctly excluded development controls, he failed to implement **A.10 (Third-party relationships)** and **A.8.2 (Explainability)**. An organization cannot outsource its ethical and regulatory responsibilities. David should have implemented a vendor procurement policy requiring the vendor to provide transparency documentation and proof of fairness testing *before* signing the contract.

### The Corrective Action
TalentMatch suspended the use of the tool. David rewrote the procurement SOP to mandate ISO/IEC 42001 compliance (or equivalent transparency reporting) from all future AI vendors.

---

## Case Study 2: The Scope Creep Disaster
**Organization:** MedTech Solutions (A healthcare software developer)
**Role:** AI Producer
**The AI System:** An AI model that predicts patient readmission rates, and a separate AI chatbot for booking appointments.

### The Implementation Journey
The Lead Implementer, Maria, was highly ambitious. She defined the scope of the AIMS to cover "All Artificial Intelligence development and deployment across MedTech Solutions globally."

### The Failure
During the Stage 1 Certification Audit, the external auditor reviewed the Risk Assessment and the SoA. The auditor noted that while Maria had meticulously documented the risks and controls for the patient readmission model (a high-risk system), she had completely ignored the appointment booking chatbot (a low-risk system). Because the scope explicitly stated "All AI," the AIMS was deemed non-compliant, and the organization failed the Stage 1 audit.

### The Implementer's Mistake
Maria fell victim to "Scope Creep." She defined a scope that was too broad for the organization's current maturity level. In ISO/IEC 42001, if a system is in scope, it MUST be fully governed by the AIMS.

### The Corrective Action
Maria submitted a Corrective Action Plan (CAP) to the certification body. She formally revised the scope document to explicitly cover *only* the "Design, development, and deployment of the patient readmission predictive model." The chatbot was formally excluded from the scope for Phase 1 of the AIMS rollout. The auditor accepted the revised scope, and MedTech passed the subsequent audit.

---

## Case Study 3: The Continuous Learning Catastrophe
**Organization:** RetailBot LLC (An e-commerce customer service provider)
**Role:** AI Provider
**The AI System:** A generative AI customer service chatbot that learns dynamically from customer interactions in real-time.

### The Implementation Journey
The Lead Implementer, James, conducted a thorough risk assessment and implemented strong controls for data acquisition (A.7.1) and initial model training. The system passed all verification and validation tests (A.6.3) in the lab.

### The Failure
Three days after deployment, coordinated internet trolls began feeding the chatbot highly offensive and racist text. Because the bot was designed with continuous online learning, it adapted its language model to match the users. Within 72 hours, the bot began insulting legitimate customers.

### The Implementer's Mistake
James failed to adequately implement **A.6.6 (AI system continuous learning)** and **A.6.5 (AI system operation and monitoring)**. The risk assessment did not account for adversarial data poisoning in a live environment.

### The Corrective Action
RetailBot LLC took the system offline. James led a root cause analysis (Clause 10.1). The corrective action involved changing the architecture of the AI system: the bot was moved from "continuous online learning" to "batch learning." Now, customer interactions are logged, reviewed by human moderators for toxicity, and only clean data is used to retrain the model in controlled, weekly batches. James updated the SoA to reflect these new operational controls.
