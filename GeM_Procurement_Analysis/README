# GeM Defence Procurement Analysis

This folder contains the consolidated procurement dataset and analysis developed for the India Counter-UAS Market Analysis project.

The objective was to examine publicly available Government e-Marketplace (GeM) bidding and reverse-auction records to understand India's counter-UAS procurement requirements, identify recurring technical specifications and assess how frequently procurement documents address multi-drone or swarm-related capabilities.

## 1. Research Objective

The GeM analysis investigates five questions:

- What types of counter-UAS capabilities are being procured?
- Which government buyers are issuing relevant procurement requirements?
- How frequently do technical specifications mention multi-drone or swarm-related capabilities?
- What detection, jamming and simultaneous-target requirements are specified?
- Do procurement specifications clearly distinguish detection, tracking and neutralisation capabilities?

## 2. Data Source and Collection Methodology

**Primary source:** Government e-Marketplace (GeM).

Official portal: https://gem.gov.in/

Bid portal: https://bidplus.gem.gov.in/

### Search Approach

Relevant procurement records were collected using keyword-based searches, including:

- Counter-UAS
- Anti-drone system
- Counter-drone system
- Drone detection
- RF detection
- Electronic countermeasure
- Drone jamming
- Swarm defence
- UAV neutralisation

### Collection and Consolidation Process

1. Used the Apify GeM India Bids Scraper to collect matching records across multiple search runs.
2. Exported the results into Excel files.
3. Combined the exports into a consolidated dataset.
4. Identified duplicate BID / RA identifiers and removed duplicate rows from the master dataset.
5. Mapped linked reverse-auction records to their parent bids wherever applicable, reducing the risk of counting the same procurement project twice.
6. Shortlisted records relevant to counter-UAS procurement.
7. Reviewed available bid documents and technical specifications.
8. Extracted relevant technical requirements, including detection range, jamming range, simultaneous-target capacity and swarm-related requirements.
9. Consolidated the procurement patterns and research findings.

## 3. Dataset Summary

| Metric | Result |
|---|---:|
| Source exports processed | 14 |
| Total exported rows | 2,369 |
| Unique BID / RA identifiers | 1,444 |
| Duplicate rows removed | 925 |
| Exports reaching the 200-record limit | 11 of 14 |
| Shortlisted records | 51 |
| BID records | 37 |
| RA records | 14 |
| Unique procurement project keys after BID / RA mapping | 48 |
| Records with populated detailed verification logs | 10 of 51 |
| Detailed C-UAS technical document entries | 15 |

**Data collection limitation:** 11 of the 14 scraper exports reached the configured 200-record limit. These searches may therefore have been truncated, and additional matching records may have been omitted.

The dataset is a keyword-driven research sample, not a complete census of GeM or Indian defence procurement.

## 4. Files in This Folder

### 4.1 GeM_Consolidated_Procurement_Dataset.xlsx

Contains the consolidated procurement records, duplicate handling, shortlist and technical-document review.

Its worksheets include:

| Worksheet | Purpose |
|---|---|
| Read Me | Dataset overview and instructions |
| Run Summary | Summary of scraper runs and exports |
| C-UAS Review Queue | Records selected for further review |
| GeM Document Verification | Detailed verification-log entries |
| Deduplicated Master | Consolidated records after duplicate removal |
| Duplicate Audit | Duplicate identification and handling |
| C-UAS Procurement Shortlist | Shortlisted relevant BID / RA records |
| Technical Specification Analysi | Extracted technical requirements from procurement documents |

### 4.2 GeM_Procurement_Analysis_Completed.xlsx

Contains the completed procurement analysis, including the consolidated dataset and additional findings and conclusion worksheets.

Additional worksheets include:

| Worksheet | Purpose |
|---|---|
| GeM Procurement Findings | Consolidated procurement observations |
| GeM Research Conclusion | Overall conclusions from the GeM research |

The completed workbook also retains the underlying data and supporting analysis worksheets.

## 5. Procurement Category Findings

The 48 shortlisted procurement project keys were classified as follows:

| Procurement category | Projects | Share |
|---|---:|---:|
| Kinetic countermeasure projects | 18 | 37.5% |
| Complete C-UAS systems | 14 | 29.2% |
| Detection systems | 5 | 10.4% |
| Electronic countermeasure systems | 5 | 10.4% |
| C-UAS capability unspecified | 3 | 6.3% |
| RF subsystem | 1 | 2.1% |
| Integration / modification | 1 | 2.1% |
| Integration / fabrication | 1 | 2.1% |
| **Total** | **48** | **100%** |

These categories reflect the classification used in this research. They should not be interpreted as a complete measure of India's counter-UAS procurement expenditure or installed system base.

## 6. Technical Specification Findings

The technical review covered 15 detailed C-UAS document entries.

| Technical disclosure | Number of entries |
|---|---:|
| Numerical detection or combined effective range | 8 |
| Numerical jamming / engagement range | 6 |
| Numerical simultaneous-target capacity | 4 |

One document providing a combined effective range is included in both the detection / combined-range and jamming / engagement-range counts. These are disclosure counts, not mutually exclusive categories.

### Selected Multi-Drone Requirements

| GeM reference | Requirement observed |
|---|---|
| GEM/2026/R/775159 | Simultaneous detection and jamming of up to 5 drones. |
| GEM/2026/R/781371 | At least 10 drones detected simultaneously; this does not necessarily mean all 10 must be jammed simultaneously. |
| GEM/2026/B/8210858 | At least 10 targets detected simultaneously. |
| GEM/2026/B/8124766 | Vehicle-mounted C-UAS subsystem specifying up to 15 drones simultaneously and a 2 km effective operational range. |
| GEM/2026/B/8251546 | Multiple-UAV detection and group / swarm neutralisation, without a specified maximum target count. |

**Important interpretation:** Detection capacity, continuous tracking capacity, classification accuracy, target prioritisation and simultaneous neutralisation are different performance measures. A tender specifying simultaneous detection does not automatically establish simultaneous jamming or hard-kill performance.

### Mixed Procurement Caution

GEM/2026/B/8124766 includes C-UAS, ISR UAV, swarm UAV and tactical data-link requirements.

The total procurement quantity of 274 applies to the broader mixed procurement and must not be attributed entirely to the C-UAS subsystem.

## 7. Key Research Observations

1. The shortlisted GeM records indicate procurement demand across detection, electronic countermeasures, kinetic countermeasures, complete systems and integration-related requirements.

2. Some procurement specifications explicitly ask for simultaneous multi-drone detection or group / swarm response.

3. The level of technical detail varies considerably between procurement documents.

4. Numerical detection requirements do not necessarily include continuous tracking or classification requirements.

5. Some documents specify simultaneous-target capacity, while others use qualitative terms such as multiple UAVs or swarm neutralisation.

6. A common interface, shared GUI or data-transfer capability does not by itself establish automatic sensor-to-effector hand-off or coordinated simultaneous engagement.

7. Procurement specifications establish buyer requirements, not proof of award, delivery, installation, acceptance or operational performance.

## 8. Verification and Data Limitations

The following limitations must be considered when interpreting the workbooks:

- **Scraper limits:** 11 of 14 exports reached the configured 200-record ceiling. Results from these searches may be incomplete.
- **Keyword coverage:** Procurement notices using different terminology may not have been captured.
- **Verification coverage:** The shortlist contains 51 records, but detailed verification logs are populated for only 10. The remaining records should not be described as individually verified through that log.
- **BID / RA mapping:** Linked reverse auctions were mapped to parent bids to reduce double-counting. Original identifiers are retained for traceability.
- **Document availability:** Technical specifications and bid documents may be revised, withdrawn or become inaccessible.
- **Procurement status:** A bid or RA status is time-specific and should not be treated as evidence of operational deployment.
- **Technical claims:** Tender requirements do not demonstrate that a procured system achieved the specified performance.
- **Sample limitations:** The shortlisted projects are not a complete representation of all Indian counter-UAS procurement.

## 9. Sources and References

The primary research material consists of GeM bidding and reverse-auction records and their associated procurement documents.

Additional institutional context:

- [Government e-Marketplace](https://gem.gov.in/)
- [GeM Bid Portal](https://bidplus.gem.gov.in/)
- [Ministry of Defence](https://mod.gov.in/)
- [Press Information Bureau](https://pib.gov.in/)
- [Department of Expenditure — Procurement Manuals](https://doe.gov.in/)

The Government's *Manual for Procurement of Goods, Second Edition 2024* provides broader context on GeM's role in public procurement.

Individual GeM bid identifiers and supporting document references are recorded in the Excel workbooks and in Appendix D of the main Executive Report.

## 10. How to Navigate the Workbooks

Recommended review sequence:

1. Start with **Run Summary** to understand how the data was collected.
2. Open **Deduplicated Master** to inspect the consolidated records.
3. Review **C-UAS Procurement Shortlist** to understand which records were retained.
4. Open **GeM Document Verification** to inspect the populated verification entries.
5. Review **Technical Specification Analysi** for extracted technical requirements.
6. Open **GeM Procurement Findings** and **GeM Research Conclusion** in the completed workbook for the final observations.

## 11. Relationship to the Main Project

The GeM analysis provides demand-side evidence for the wider research question:

> Despite India's existing counter-drone capabilities, where are the biggest remaining gaps in defending against coordinated drone swarms, and which of these gaps represents a realistic opportunity for an Indian defence-tech startup?

The findings contribute to the project's competitive landscape, root-cause analysis and final recommendations.

They are not, by themselves, proof that Indian counter-UAS systems lack swarm-defence capability.

## 12. Disclaimer

This is an independent analysis of publicly available procurement information for educational, research and portfolio purposes.

It is not an official Ministry of Defence assessment, a complete national procurement census, an engineering evaluation or confirmation of system performance.
