# h6- Mature

# Assignment h6: Cybersecurity Maturity Assessment (Kybermittari / Cybermeter)

This is the 6th assignment for the course https://terokarvinen.com/cyber-security/

---

## x) Read and Summarize

### Traficom: Cybermeter User Guide

#### Summary and Checklist of the Assessment Process (Page 10)
The National Cyber Security Centre Finland (NCSC-FI / Traficom) defines a five-step continuous operational assessment and development process for cybersecurity capabilities:

* **5.1 Initiate Assessment**: The organization’s executive management or board decides to conduct an assessment, defines the target scope/operating area, and appoints an assessment sponsor (senior manager) and an assessment facilitator (internal security officer or external expert).
* **5.2 Prepare for Assessment**: The sponsor and facilitator define the operating area and its critical dependencies (systems, processes, data assets, and supply chains) in detail, identify required cross-functional specialists, and choose the assessment method (guided workshop vs. personnel-driven) and schedule.
* **5.3 Conduct Assessment**: The facilitator trains participants and conducts the assessment workshops using the Kybermittari self-assessment tool. Participants evaluate cybersecurity practices across all domains (typically taking 1–2 working days).
* **5.4 Identify Development Activities**: The facilitator and team analyze the automated reports, establish target maturity levels, and identify and prioritize concrete development activities in a documented development plan with assigned owners and timelines.
* **5.5 Perform Activities and Update Assessment**: Development plan owners execute the planned improvements as part of normal budgeting and operations. The assessment is updated regularly, and a full re-assessment is conducted every 1–2 years to track progress and respond to environment changes.

*Key Takeaway*: Cybermeter is designed as a continuous improvement loop and a stakeholder dialogue framework, not a one-time compliance form to be completed by a single security administrator.

#### Cybermeter Maturity Model (Pages 11–14)
Cybermeter measures cybersecurity capabilities across **four Maturity Indicator Levels (MIL 0 to MIL 3)**:
* **MIL 0 (Non-existent / Very Limited)**: Capability is absent or severely flawed; basic security requirements are not met, leaving critical core processes exposed to unexpected cyber incidents.
* **MIL 1 (Initial / Basic)**: Basic security practices are performed, but activities are largely ad hoc, reactive, and inconsistent.
* **MIL 2 (Defined / Managed)**: Activities are advanced, comprehensive, and characterized by documented procedures, assigned responsibilities, and adequate resourcing and personnel skills.
* **MIL 3 (Optimized / Strategic)**: Activities are guided by institutional policies, governed by performance metrics, integrated with enterprise architecture, and subject to continuous improvement.

*Structural Framework & Calculation Rules*:
* **Structure**: Consists of 11 domains, 52 objectives, and over 350 specific practices.
* **Evaluation Options**: Each practice is rated on a 4-point scale: *1 = Not implemented / unknown*, *2 = Partially implemented*, *3 = Mostly implemented*, *4 = Fully implemented*.
* **Implementation Threshold**: Only options 3 ("Mostly") and 4 ("Fully") count as implemented.
* **Cumulative Level Rules**:
  * **MIL 1**: Requires 100% of Level 1 practices to be implemented.
  * **MIL 2**: Requires 100% of Level 1 practices + more than 50% (>50%) of Level 2 practices.
  * **MIL 3**: Requires 100% of Level 1 and 2 practices + more than 50% (>50%) of Level 3 practices.
* **Weakest Link Rule**: Kybermittari calculates the overall maturity level of an objective based on the practices implemented, and the overall domain level is determined strictly by the **lowest objective rating in that domain**. A high score in advanced tools cannot compensate for a missing basic control.

#### The Cybermeter Maturity Report (Page 23)
The self-assessment tool generates three automated report views:
1. **Management Report (R1)**: High-level executive summary presenting maturity across five NIST Cybersecurity Framework (CSF 1.1) core functions: *Identify, Protect, Detect, Respond, Recover*.
2. **Cybermeter Maturity Report (R2)**: Technical report intended for risk and security professionals, displaying the MIL level (0–3) for all 11 domains and individual objectives.
3. **Detailed NIST CSF Core Report (R3)**: Detailed practice-level cross-reference mapping results to NIST CSF subcategories.

Additionally, organizations can confidentially share assessment data with NCSC-FI to receive anonymized sector-specific benchmarking data.

---

### Traficom: Kybermittari Spreadsheet (The Actual Tool)

The Kybermittari tool is an offline, macro-enabled Excel workbook (`.xlsx` v2.1) maintained by NCSC-FI. Key technical features include:
* **Dynamic Language Selection**: Summary sheet allows switching dynamically between English, Finnish, and Swedish.
* **Domain Worksheets**: 11 dedicated domain tabs (CRITICAL, ASSET, THREAT, RISK, ACCESS, SITUATION, RESPONSE, THIRD-PARTIES, WORKFORCE, ARCHITECTURE, PROGRAM) containing practice questions, rating drop-downs, and text fields for comments, references, and development ideas.
* **Investment & Reporting Tabs**: Dedicated sheets for logging 24-month cybersecurity investments (`Investment`) and automated reporting tabs (`R1` through `R7`, `DataExport`).

*Core Strength & Weakness*: The tool’s greatest strength is its structured structure for facilitating cross-departmental dialogue. Its primary weakness is that it operates strictly on self-reported inputs—if participants make overly optimistic guesses, the tool produces polished reports that reflect wishful thinking rather than operational reality.

---

## a) Make-Belief Analysis

### Fictional Company: Nordic Cold Logistics Oy
To evaluate a subset of Kybermittari practices, I created a scenario for **Nordic Cold Logistics Oy**, a regional logistics enterprise specializing in temperature-controlled transport of pharmaceutical supplies and perishable food products across Finland.

**Workshop Participants**:
1. **Elena** – IT & Information Security Lead (Facilitator)
2. **Tomas** – Operations & Fleet Manager (Operational leadership)
3. **Henrik** – Senior Dispatcher & Logistics Coordinator (Frontline operations)

### Assessment Scenario: CRITICAL Domain (Critical Service Protection)
The team evaluated Objective 1 (*Identification of Critical Services and their dependencies*) within the **CRITICAL** domain.

```
[Dialogue Extract: Kybermittari Assessment Workshop]

Elena (IT Lead): "Let's look at Practice 1a: 'Organization provided services that are critical to society/business have been identified and documented.' From an IT perspective, our central fleet dispatch system and pharmaceutical cold-chain monitoring are fully documented in our business continuity plan."

Tomas (Operations Manager): "Agreed. If our temperature monitoring fails on pharmaceutical cargo, we face severe legal liability and immediate product spoilage. General dry freight transport is secondary, but cold-chain dispatch is definitely our core critical service."

Henrik (Senior Dispatcher): "From the floor, dispatching is what keeps drivers moving. If dispatch goes dark, trucks stop within two hours."

Elena: "Great, we all agree this is fully documented. Let's record Option 4."
---> Practice 1a Rating: 4 - Fully implemented

Elena: "Now Practice 1b: 'The data needed to provide the critical services has been mapped and documented.' We have our central SQL database and telematics server data flows fully mapped in our IT architecture diagram."

Henrik: "Wait a second, Elena. What about when the main telematics gateway glitches during remote Arctic routes? The drivers use an informal Telegram group and share personal Google Sheets to post manual temperature logs and route updates directly with dispatchers."

Elena (surprised): "Telegram and personal Google Sheets? That's unmapped shadow data! It's not in any IT inventory or security policy."

Tomas: "It gets the job done when sensors fail, but Henrik is right—it's completely unmapped from an IT governance perspective."

Elena: "Because our critical data mapping misses these operational workarounds, we cannot claim full implementation. Let's mark this as partially implemented."
---> Practice 1b Rating: 2 - Partially implemented

Elena: "Moving to Practice 1c: 'The processes needed to provide the critical services have been mapped and documented.' We have standard operating procedures (SOPs) for routine dispatch."

Tomas: "Yes, for normal sunny-day operations. But what happens if the telematics server suffers a ransomware attack or network outage?"

Henrik: "We don't have a written fallback protocol for dispatch. The senior guys just improvise over mobile phone calls based on memory. If Tomas or I am on vacation when a major outage hits, things will stall."

Elena: "So our emergency fallback processes are unwritten and exist only in people's heads. That means Practice 1c is not implemented."
---> Practice 1c Rating: 1 - Not implemented or Unknown
```

### Kybermittari Assessment Output & Results

Below is the summary of the evaluated practices in the **CRITICAL** domain:

| MIL | Practice Code | Practice Description | Answer Rating | Comments & Operational References |
| :---: | :---: | :--- | :---: | :--- |
| **1** | **CRITICAL-1a** | Organization provided services critical to business/society are identified and documented. | **4 - Fully implemented** | Hospital pharma transport and cold-chain fleet dispatch documented as primary critical services. |
| **1** | **CRITICAL-1b** | The data needed to provide critical services has been mapped and documented. | **2 - Partially implemented** | Central SQL telematics database is mapped; driver workaround via personal Telegram/Google Sheets is unmapped. |
| **1** | **CRITICAL-1c** | The processes needed to provide critical services have been mapped and documented. | **1 - Not implemented or Unknown** | Standard dispatch SOPs exist for normal operations, but manual fallback protocols during cyber outages are unwritten. |

**Domain Rating Result**:  
Even though Practice 1a was rated *4 (Fully Implemented)*, Practices 1b and 1c received ratings of *2* and *1* respectively. According to Kybermittari’s cumulative calculation rules, **MIL 1 requires 100% of Level 1 practices to be mostly or fully implemented (rating 3 or 4)**. Because 1b and 1c failed to meet this threshold, Objective 1 remains at **MIL 0**. Following the **Weakest Link Rule**, the overall **CRITICAL domain score is MIL 0**.

<img width="519" height="308" alt="image" src="https://github.com/user-attachments/assets/4c132be5-36ce-4313-8e37-9c7be4694a76" />

As a plus, here is a different version i imagined earlier for example 
<img width="1600" height="665" alt="WhatsApp Image 2026-12-01 at 12 19 48" src="https://github.com/user-attachments/assets/3253d15a-7ec5-42f2-a71d-2cc515ce77a3" />

### My Observations
In my analysis of this exercise, the most striking finding was the disconnect between IT documentation and operational reality. If Elena (IT Security) had completed this self-assessment alone at her desk, she would have rated Practice 1b as "4 - Fully Implemented" because IT was completely unaware of the drivers' informal Telegram channel. Including Henrik (a frontline dispatcher) revealed shadow IT and unmapped manual procedures that directly affect business continuity. This proves that Kybermittari’s true value lies in forcing cross-functional conversations between IT, operations, and field personnel.

---

## b) Sucks or Succeeds

### How Kybermittari Could "Suck" (Be Completely Useless)
The Kybermittari assessment process becomes a useless, wasteful exercise under the following conditions:
1. **Isolated CISO / Checkbox Exercise**: A single IT manager or CISO fills out the spreadsheet alone in an office without consulting business units, operations, or legal teams, treating it purely as a compliance task.
2. **Over-Optimism & Score Gaming**: Participants select "3 - Mostly implemented" or "4 - Fully implemented" based on intentions or draft policies rather than actual operational practices, inflating scores to present a green, flattering report to executive management.
3. **No Follow-up or Action Plan**: The organization completes the spreadsheet, generates the automated report, presents it once to the board, and files it away as "shelfware" without creating a budgeted development plan or assigning owners to fix identified gaps.

### How Kybermittari Could "Succeed" (Be Exceptionally Useful)
Conversely, Kybermittari delivers immense strategic value when executed correctly:
1. **Cross-Functional Collaboration**: It brings together IT, OT, operations, HR, legal, and executive leadership into a shared workshop, breaking down departmental silos and establishing a common security language.
2. **Exposing Operational Realities**: As demonstrated in my make-belief scenario, honest group scoring uncovers unmapped data flows, shadow IT, undocumented emergency procedures, and single points of failure that management previously overlooked.
3. **Driving Prioritized Remediation**: Kybermittari’s "weakest link" scoring model prevents management from spending money on fancy security tools in already mature areas while fundamental security hygiene gaps remain open.
4. **Actionable Roadmap**: The assessment directly feeds into a prioritized 12-to-24-month roadmap with clear task ownership, defined budgets, and scheduled annual re-assessments to measure actual maturity growth over time.

---

## c) Competition

To evaluate alternatives to Kybermittari, I examined two major competing frameworks: the **U.S. Department of Energy C2M2** and the **CIS Critical Security Controls v8.1**.

### 1. U.S. DOE C2M2 (Cybersecurity Capability Maturity Model, Version 2.1)
*Overview*: C2M2 is the international benchmark framework developed by the U.S. Department of Energy upon which Kybermittari was originally modeled. It evaluates cybersecurity capabilities across 10 domains and 350+ practices using Maturity Indicator Levels (MIL 0–3).

* **Pros (+)**: Globally recognized standard, highly detailed, free official toolkits, and enables direct capability comparisons with international partners and energy-sector peers.
* **Cons (-)**: Employs a stricter scoring model (requires 100% implementation of all practices at a level to advance, whereas Kybermittari uses a lighter >50% threshold for MIL 2 and MIL 3). Additionally, C2M2 lacks Finland’s dedicated *CRITICAL (Critical Service Protection)* domain and does not integrate with Traficom’s national benchmarking data.

### 2. CIS Critical Security Controls (v8.1)
*Overview*: Developed by the Center for Internet Security, CIS Controls v8.1 provides a prioritized set of 18 security controls and 153 concrete safeguards, organized into three Implementation Groups (IG1 for basic cyber hygiene, IG2, and IG3).

* **Pros (+)**: Extremely practical, prescriptive, and technical. It tells IT and security engineers exactly what technical defenses to deploy first (e.g., inventory control, MFA, automated patch management, logging).
* **Cons (-)**: Heavily technical and tactical; it lacks the strategic maturity framework, organizational governance focus, and executive/board-level discussion structure that Kybermittari provides.

### My Comparison & Synthesis
Kybermittari and CIS Controls serve different but complementary roles in an organization's security strategy:
* **Kybermittari** is an **organizational assessment and alignment tool**. It is ideal for evaluating overall maturity, facilitating cross-departmental dialogue, exposing process gaps, and communicating security posture to executive boards.
* **CIS Controls (v8.1)** is a **technical remediation playbook**. Once Kybermittari identifies a gap (such as weak asset management or logging), CIS Controls provides the exact technical steps needed to fix it.

---

## References

1. Traficom / National Cyber Security Centre Finland (NCSC-FI). *Cybermeter – National framework for the assessment of cybersecurity capabilities: User guide (Version 1.0)*. Helsinki: Finnish Transport and Communications Agency, 2020.
2. Traficom / NCSC-FI. *Kybermittari Self-assessment Tool (Excel Spreadsheet Version 2.1)*. Helsinki: NCSC-FI, August 29, 2023. Available at: `https://terokarvinen.com/kybermittari/`
3. Karvinen, Tero. *Kybermittari – Traficom security maturity spreadsheet (Assignment h6 Instructions & Course Materials)*. Available at: `https://terokarvinen.com/kybermittari/`
4. *Cyber Security Class Lecture Note (25th November 2026)*. Haaga-Helia University of Applied Sciences, 2026.
