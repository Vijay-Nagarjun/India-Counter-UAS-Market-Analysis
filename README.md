# India Defence-Tech: Counter-UAS Market & Procurement Analysis

An independent research project examining India's counter-unmanned aerial system (C-UAS) market, defence procurement landscape, competitive capabilities and opportunities in defending against coordinated drone swarms.

## 1. Project Overview

India's counter-drone ecosystem includes established defence companies, emerging technology startups, government research organisations and multiple procurement programmes.

However, the existence of counter-drone systems does not automatically establish their ability to detect, track, classify and neutralise multiple coordinated drones simultaneously.

This project investigates that gap through public-source research, procurement-document analysis, competitor benchmarking and strategic recommendations, using Armory's SURGE platform as the focal product case study.

**Research question:**

> Despite India's existing counter-drone capabilities, where are the biggest remaining gaps in defending against coordinated drone swarms, and which of these gaps represents a realistic opportunity for an Indian defence-tech startup?

## 2. Research Scope

- **Geography:** India.
- **Primary market:** Armed forces and paramilitary / internal-security buyers.
- **Technology focus:** Counter-UAS systems, multi-drone detection, tracking, electronic countermeasures, swarm defence and related procurement requirements.
- **Focal company:** Armory.
- **Focal product:** SURGE.

Civilian critical infrastructure, airports, commercial campuses and public-event security are outside the core demand assessment, even where companies describe these as potential application areas.

## 3. Research Methodology

The project combines five areas of research.

### 3.1 Defence Procurement Analysis — GeM

Used Government e-Marketplace (GeM) bidding and reverse-auction records to investigate India's counter-UAS procurement requirements.

The process included:
- Keyword-based collection of relevant BID and RA records.
- Consolidation of multiple scraper exports.
- Duplicate identification and removal.
- Mapping linked reverse auctions to their parent bids.
- Shortlisting relevant procurement records.
- Reviewing technical specifications for detection range, jamming range, simultaneous-target capacity and swarm-related requirements.
- Separating buyer requirements from evidence of actual procurement and operational performance.

The analysis produced 48 unique procurement project keys and a detailed review of 15 C-UAS technical-document entries.

[View the GeM analysis and methodology](02_GeM_Procurement_Analysis/README.md).

### 3.2 Company and Competitor Research

Reviewed company annual reports, investor presentations, product documentation, technical disclosures and public contract announcements.

Companies examined:

- **Zen Technologies:** ZADS, Vyomkavach and related counter-UAS capabilities.
- **Grene Robotics:** Indrajaal product ecosystem and distributed counter-drone architecture.
- **ideaForge:** UAV, ISR and own-fleet multi-UAV development. Included as adjacent market context rather than a dedicated counter-UAS competitor.
- **Armory:** SURGE product family, public disclosures, reported procurement milestones and performance-validation requirements.

The research distinguishes company-reported claims from government disclosures, external reporting, procurement requirements and independently verifiable technical evidence.

### 3.3 Competitive Landscape and International Benchmarking

Compared disclosed technology architectures, detection and tracking capabilities, response options, swarm-related claims and evidence limitations.

Selected international systems were also reviewed as architectural references. These comparisons are not intended to establish a like-for-like ranking of operational performance.

### 3.4 Root-Cause Analysis

Evaluated five potential explanations for the gap between existing counter-drone capabilities and publicly demonstrated, quantified swarm-defence performance:

1. Technical maturity and performance verification.
2. Capital and development financing.
3. Procurement requirements and evaluation.
4. Institutional technology transfer.
5. Testing and evaluation access.

### 3.5 Strategic Recommendations

Developed RICE-prioritised recommendations for Armory, covering procurement and evidence management, SURGE performance validation, production scale-up, buyer-led interoperability and longer-term opportunities.

## 4. Key Findings

1. **Counter-UAS procurement demand exists.** The reviewed GeM shortlist contains 48 unique procurement project keys across detection, electronic countermeasures, complete systems, kinetic countermeasures and integration-related requirements.

2. **Some specifications explicitly address multiple drones.** Selected procurement documents include requirements for simultaneous detection of 5, 10 or 15 drones, while other specifications refer to group or swarm neutralisation.

3. **Indian companies already disclose meaningful capabilities.** Zen Technologies has a dedicated counter-UAS portfolio, while Grene Robotics markets a modular, swarm-oriented counter-drone ecosystem.

4. **Detection and neutralisation are different performance measures.** A system's ability to detect multiple targets does not establish its ability to continuously track, classify and simultaneously neutralise them.

5. **The strongest public-evidence gap concerns end-to-end swarm performance.** The reviewed sources do not consistently provide independently verifiable results connecting detection, tracking, classification, prioritisation, target allocation and simultaneous neutralisation.

6. **Armory has a reported procurement milestone.** Business Standard reported three MoD contracts / tenders totalling approximately ₹100 crore in May 2026. Underlying contract documents, quantities, delivery status and acceptance evidence require separate verification.

7. **Armory's near-term opportunity is execution and validation.** Configuration-specific SURGE testing, acceptance evidence, procurement operations and production readiness should take priority over speculative expansion.

## 5. Strategic Recommendations

The analysis recommends that Armory prioritise:

1. **Procurement and evidence management:** Establish a reliable contract, bid, testing and evidence-management process.
2. **SURGE performance validation:** Measure detection, continuous tracking, classification and simultaneous electronic engagement separately across product configurations.
3. **Production readiness:** Strengthen manufacturing capacity and supplier resilience against confirmed contract schedules.
4. **Buyer-led interoperability:** Pursue integration when a specific buyer requirement is established.
5. **Longer-term opportunities:** Keep hard-kill expansion and exports as gated, longer-term options.

The RICE assessment ranked procurement, contract and evidence operations as the highest-scoring internal enabler, while SURGE performance assurance was the first product priority.

## 6. Repository Structure

```text
india-counter-uas-market-analysis/
│
├── README.md
│
├── 01_Executive_Report/
│   └── Armory_Counter_UAS_Market_Opportunity_Teardown.pdf
│
├── 02_GeM_Procurement_Analysis/
│   ├── README.md
│   ├── GeM_Consolidated_Procurement_Dataset.xlsx
│   └── GeM_Procurement_Analysis_Completed.xlsx
│
├── 03_Company_Research/
│   ├── Zen_Technologies/
│   ├── Grene_Robotics/
│   └── ideaForge/
│
├── 04_Competitive_Analysis/
│   ├── Counter_UAS_Competitive_Landscape_Matrix.pdf
│   └── International_Benchmark_and_Swarm_Technology_Transfer.xlsx
│
├── 05_Root_Cause_Analysis/
│   └── Step5_Root_Cause_Analysis_REVISED_Testing_and_SURGE.pdf
│
├── 06_Recommendations/
│   └── Step6_RICE_Recommendations.pdf
│
└── 07_Open_Questions_and_Final_Judgment/
    └── Step7_Open_Questions_Assumptions.pdf
```

## 7. Sources and References

This research uses publicly available information from the following source categories.

| Source category | Examples |
|---|---|
| Government and procurement | Government e-Marketplace (GeM), Ministry of Defence, Press Information Bureau, DRDO and iDEX |
| Company disclosures | Zen Technologies, Grene Robotics, ideaForge and Armory annual reports, product pages and technical materials |
| Industry reporting | Business Standard, Janes and other defence-industry publications |
| International references | Rafael, Anduril and Rheinmetall product and technology announcements |

Important public references:

- [Government e-Marketplace](https://gem.gov.in/)
- [Ministry of Defence](https://mod.gov.in/)
- [Press Information Bureau](https://pib.gov.in/)
- [DRDO](https://www.drdo.gov.in/)
- [iDEX](https://idex.gov.in/)
- [Zen Technologies](https://www.zentechnologies.com/)
- [Grene Robotics](https://grenerobotics.com/)
- [ideaForge](https://ideaforge.co.in/)
- [Armory](https://www.armory.in/)

The complete clickable source register, including individual GeM documents, company materials, policy documents and international references, is provided in **Appendix D of the Executive Report**. Relevant source references are also recorded in the research workbooks.

## 8. Methodological Limitations

The findings must be interpreted within the following limitations:

- The GeM dataset is keyword-driven and represents a selected procurement sample, not a census of all Indian defence procurement.
- 11 of the 14 scraper exports reached the configured 200-record limit. Additional matching records may therefore have been omitted.
- The 51 shortlisted BID / RA records resolve to 48 unique project keys after parent-BID mapping.
- Detailed document-verification logs are populated for 10 of the 51 shortlisted records.
- The 15 detailed technical entries are document-level observations, not 15 suppliers, delivered systems or operational deployments.
- Tender specifications represent buyer requirements, not proof of actual system performance.
- Company-reported performance claims are not treated as independent test results unless separately supported.
- International product comparisons are architectural references and are not controlled performance comparisons.
- Absence of public performance data is treated as an evidence gap, not proof that a capability does not exist.

## 9. Disclaimer

This is an independent public-source research project prepared for educational, analytical and portfolio purposes.

It is not commissioned by, affiliated with, or endorsed by Armory, the Ministry of Defence, the Indian Armed Forces or any government organisation.

The analysis is not an engineering certification, official procurement assessment, legal opinion or operational evaluation. Company statements and tender requirements are attributed to their respective sources and should not be interpreted as independently verified system performance.
