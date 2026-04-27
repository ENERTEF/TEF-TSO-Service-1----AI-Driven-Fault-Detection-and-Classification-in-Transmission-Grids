# AI-Driven Fault Detection and Classification in Transmission Grids

**Service:** AI-Driven Fault Detection and Classification in Transmission Grids  
**Author:** ELES  
**TEF:** TEF TSO – Slovenia  
**End User:** ELES  
**Version:** 1.0  
**Last Updated:** 4 Feb 2026  

---

# Overview

The **AI-Driven Fault Detection and Classification in Transmission Grids Service** focuses on the interpretation and advanced analysis of disturbance events recorded by protection relays within the transmission power system.

The service processes and contextualizes fault records to support protection system experts in:

- detection of fault and non-fault events
- review of protection relay records
- labeling of disturbance events
- classification of recorded grid events
- post-fault analysis
- protection system performance assessment

By systematically organizing and interpreting relay event data, the service provides continuous situational awareness of transmission system conditions and enables consistent event classification across the network.

The service supports:

- post-fault analysis
- relay event interpretation
- protection system performance review
- identification of abnormal system behaviour
- improvement of fault response procedures
- further development of protection schemes

The outputs are intended for expert users and must therefore be professional, detailed, reliable, reproducible, and suitable for operational decision support.

---

# 1. Business Context & Definitions

| Term | Definition |
|---|---|
| **Protection relay** | A device that performs protection functions in a transmission system by detecting abnormal conditions and issuing trip commands to control the circuit breaker |
| **COMTRADE file** | Standard file format for the exchange of oscillographs and digital signals |
| **Fault event** | Disturbance event in the transmission grid requiring protection system response |
| **Non-fault event** | Test, switching, or other event that does not represent a real grid fault |
| **Oscillography** | Time-series waveform data recorded by protection relays during events |
| **Classification** | Assignment of an event category or class based on relay records and supporting information |
| **Operational log** | System event log containing contextual information about grid events, assets, causes, and consequences |

---

## 1.1 ELES Context

This service is intended for **ELES**, the combined transmission and distribution system operator of the Republic of Slovenia.

ELES is responsible for safe, reliable, and uninterrupted electric power transmission throughout Slovenia and across its borders. The company plans, constructs, operates, and maintains Slovenia’s high-voltage transmission network at:

- 400 kV
- 220 kV
- part of the 110 kV network

ELES is also the owner of the protection relay infrastructure used for capturing COMTRADE records for this service.

Protection relay infrastructure is primarily used to ensure the safe operation of circuit breakers, but it also records parameters and oscillography data that are valuable for analysing fault events, test events, and other disturbances in the transmission system.

Safe operation of the transmission system is one of the main priorities for ELES. Protection relays are key components in ensuring this safety. By enabling experts to analyse different types of events more efficiently, the service supports faster detection, clearer interpretation, and improved response to future grid disturbances.

---

# 2. Problem Statement

The objective is to deliver a sufficiently mature, production-ready platform for processing and interpreting protection relay records.

The service must provide:

- interpreted event datasets
- classification results
- protection relay event analysis
- performance indicators
- structured results through a defined data interface

The outputs are used by protection system experts. Therefore, the service must provide:

- professional results
- detailed event interpretation
- reliable classification outputs
- reproducible analysis
- transparent processing logic
- support for expert validation

The service must be able to distinguish between real grid faults, non-fault events, and testing events. This distinction is important because test records are not directly relevant for operational fault event interpretation.

---

# 3. Data Description

Data shared for this service will be agreed upon and aligned with the service provider.

Due to data sensitivity, not all data can be disclosed. Only the data strictly necessary for the performance of the service will be shared under specific pre-agreed conditions defined in a Non-Disclosure Agreement (NDA).

The service provider may use the shared data exclusively for the development and implementation of this service and shall not disclose or provide it to third parties.

Certain shared datasets may also be anonymized where applicable.

---

## 3.1 Data Dictionary – COMTRADE Records

The following table summarizes the available features of the protection relay COMTRADE dataset.

| Variable | Variable name | Type | Measurement unit | Description | Allowed values / Examples |
|---|---|---|---|---|---|
| Row ID | `id` | Numeric | - | Row ID | 24242 |
| Event ID | `protel_event_id` | Numeric | - | Event ID | 46000 |
| Location | `location` | String | - | Location description based on COMTRADE standard | RTP XXX / DV 110 kV YYY II / 7SA611 / 7SA611 |
| Trip Date and Time | `trip_date_time` | Timestamp | YYYY-MM-DD HH:MM:SS.ms | Trip start timestamp | 1970-01-01 00:00:00.000 |
| Trip End Time | `trip_end_time` | Timestamp | YYYY-MM-DD HH:MM:SS.ms | Trip event timestamp | 1970-01-01 00:00:00.000 |
| Fetched Time | `fetched` | Timestamp | YYYY-MM-DD HH:MM:SS.ms | Timestamp when record was fetched | 1970-01-01 00:00:00.000 |
| Insert Date and Time | `insert_date_time` | Timestamp | YYYY-MM-DD HH:MM:SS.ms | Timestamp when record was inserted | 1970-01-01 00:00:00.000 |
| Type | `type_text` | String | - | Event type description | NULL |
| Type ID | `type_id` | Numeric | - | Type ID | 28 |
| Trip Cause | `trip_cause` | String | - | Cause of trip event | Slabo vreme |
| Location Distance | `location_distance` | Numeric | km | Exact location of trip event | 16.7 |
| System | `system_text` | String | - | Protection system | SIEMENS SIPROTEC 4 |
| System ID | `system_id` | Numeric | - | System ID | 3 |
| Configuration File | `file_osc_cfg` | String | - | Encoded COMTRADE configuration file | RUxFUyAvIFJUUCBDRVJLTk8gICBEViAxMTAga1YgSURSSUpBICAgN1NBNjExXzdTQTYxMSwwMDAw... |
| Data File | `file_osc_dat` | String | - | Encoded COMTRADE data file | MSwwLC0wMDAwMzIsLTAwMDAzMCwwMDAwNjEsMDAwMDQ1... |
| Information File | `file_event_list` | String | - | Encoded COMTRADE information file | RUxFUy9SVFAgSURSSUpBL0RWIDExMCBrViBBSkRPVlNDSU5BLzdTQTUxMTs... |
| Classification | `classification` | Numeric | - | Classification ID | 3 |
| Deleted | `deleted` | Numeric | - | Deleted information | 1 |
| Successful APV | `APV_succesful` | Numeric | - | Information if APV was successful | 1 |
| VF Response OK | `VF_response_ok` | Numeric | - | Information if VF response was OK | 0 |
| Protection Working OK | `protection_working_ok` | Numeric | - | Information if protection is working OK | 1 |
| Seen | `seen` | Numeric | - | Seen information | 1 |
| User Update Name | `userUpdateName` | String | - | Username of user who checked COMTRADE record | NLOJZE |
| Update Date and Time | `updateDatetime` | Timestamp | YYYY-MM-DD HH:MM:SS.ms | Timestamp of record update | 1970-01-01 00:00:00.000 |

---

## 3.2 Data Dictionary – Operational Log

The following table summarizes the available features of the operational log dataset.

| Variable | Variable name | Type | Measurement unit | Description | Allowed values / Examples |
|---|---|---|---|---|---|
| Event ID | `ID` | Numeric | - | Unique ID of event | 12345 |
| Status | `Stanje` | Numeric | - | ID for unique status | 5 |
| Event Start | `Zacetek_dogodka` | Timestamp | YYYY-MM-DD HH:MM:SS.ms | Start timestamp of event | 1970-01-01 00:00:00.000 |
| Event End | `Konec_dogodka` | Timestamp | YYYY-MM-DD HH:MM:SS.ms | End timestamp of event | 1970-01-01 00:00:00.000 |
| Type of Asset 1 | `Vrsta_naprave_1` | String | - | Type of the affected asset | energetske postaje |
| Type of Asset 2 | `Vrsta_naprave_2` | String | - | Subtype of the affected asset | energetski transformator / 400 kV |
| Type of Asset 3 | `Vrsta_naprave_3` | String | - | Subtype of the affected asset | ostala polja / 400 kV |
| Asset ID | `ID_naprave` | Numeric | - | ID of asset | 1000 |
| CIM ID | `CIM_ID` | String | - | Common Information Model ID | _00000000000000000000000000000000 |
| Asset | `Naprava` | String | - | Substation bay information | DV 110 kV XXX-YYY |
| Microlocation | `Mikrolokacija` | String | - | Detailed information about location | Kompenzacijska naprava |
| Maintenance Area | `Obmocje_vzdrzevanja` | String | - | Maintenance area team | CVZ XX |
| Owner | `Lastnik` | String | - | Owner of affected asset | ELES |
| Event Type ID 1 | `ID_vrsta_dogodka1` | Numeric | - | Event type ID | 2 |
| Event Type 1 | `Vrsta_dogodka_1` | String | - | Event type description | načrtovani |
| Event Type ID 2 | `ID_vrsta_dogodka2` | Numeric | - | Event subtype ID | 3 |
| Event Type 2 | `Vrsta_dogodka_2` | String | - | Event subtype description | planski izklop |
| Event Type ID 3 | `ID_vrsta_dogodka3` | Numeric | - | Event subtype ID | 33 |
| Event Type 3 | `Vrsta_dogodka_3` | String | - | Event subtype description | planski izklop |
| Event Cause ID 1 | `ID_vzrok_dogodka1` | Numeric | - | Event cause ID | 40 |
| Event Cause 1 | `Vrsta_vzroka_1` | String | - | Event cause description | lastni |
| Event Cause ID 2 | `ID_vzrok_dogodka2` | Numeric | - | Event sub-cause ID | 44 |
| Event Cause 2 | `Vrsta_vzroka_2` | String | - | Event sub-cause description | osnovni |
| Event Cause ID 3 | `ID_vzrok_dogodka3` | Numeric | - | Event sub-cause ID | 49 |
| Event Cause 3 | `Vrsta_vzroka_3` | String | - | Event sub-cause description | vzdrževanje |
| Event Cause ID 4 | `ID_vzrok_dogodka4` | Numeric | - | Event sub-cause ID | 3349 |
| Event Cause 4 | `Vrsta_vzroka_4` | String | - | Event sub-cause description | revizija |
| Cause Description | `Opis_vzroka` | String | - | Additional cause description | AKZ stebrov |
| Assets | `Naprave` | String | - | Affected assets | DV 110 kV XXX-YYY; RTP ZZZ DV polje 110 kV WWW; |
| Operating Status Before Event | `Obrt_stanje_pred_dogodkom` | String | - | Operating status before event | normalno stanje |
| Operating Status After Event | `Obrt_stanje_po_dogodku` | String | - | Operating status after event | normalno stanje |
| Weather | `Vreme` | String | - | Weather information | dež |
| Event Connection | `Povezava_dogodka` | String | - | Whether event is connected with another event | Da |
| Event Connection 1 | `Povezava_dogodka_1` | Numeric | - | Connected event ID | 24869 |
| Event Consequence | `Posledica_dogodka` | String | - | Event consequence description | ni posledic |
| Trip Start | `Zacetek_prekinitve` | Timestamp | YYYY-MM-DD HH:MM:SS.ms | Timestamp of start of trip event | 1970-01-01 00:00:00.000 |
| Trip End | `Konec_prekinitve` | Timestamp | YYYY-MM-DD HH:MM:SS.ms | Timestamp of end of trip event | 1970-01-01 00:00:00.000 |
| Number of Affected Customers | `St_prizadetih_odjemalcev` | Numeric | - | Number of affected customers during trip event | 10000 |
| Planned Start | `Nacrtovani_zacetek` | String | - | Planned start | NULL |
| Planned End | `Nacrtovani_konec` | String | - | Planned end | NULL |
| Upon Request | `Na_zahtevo` | String | - | Upon request of | NULL |
| Approved | `Odobren` | String | - | Approved | NULL |
| Grounded | `Ozemljen` | String | - | Grounded | NULL |
| Work Coordinator | `Koordinator_del` | String | - | Work coordinator | NULL |
| Description | `Opis` | String | - | Additional event description | AKZ stebrov |

---

# 4. Analytics, Scope & Update Frequency

## Temporal Scope

The analytics are computed on fault or other event records captured by protection relays.

Typical event characteristics:

| Parameter | Value |
|---|---|
| Typical event duration | Around 1–2 seconds |
| Typical fault duration | One or two periods |
| Fault duration range | 50–100 ms |
| Recording scope | Time before, during, and after the event |

Protection relays usually record a short pre-event and post-event window in addition to the disturbance itself, enabling experts to assess the behaviour of analog and digital signals around the event.

---

## Update Frequency

Results are refreshed within the platform after each event is received from the protection relay.

The service operates:

- per recorded event
- after data ingestion into the platform
- with outputs made available to protection system experts

---

## Output Format

For each protection relay record, the service returns interpreted oscillography, parameters, and metadata.

The output package includes:

- system location
- relay information
- event timestamp
- analog signal flow
- digital signal flow
- interpreted event information
- event classification
- supporting metadata

---

# 5. Evaluation Protocols & Metrics

Evaluation ensures that the outputs of the service meet the requirements of protection system experts.

The evaluation focuses on:

- correctness of recorded event interpretation
- correctness of event classification
- quality of oscillograms
- operational performance during data provision
- usefulness of outputs for expert analysis

---

## 5.1 Data Usage & Analytical Protocol

The service shall process every new recorded event received on the platform from protection relays.

The service shall be capable of analysing input data of varying sizes, because event records are not always uniform.

Complete event records shall be analysed in their entirety, as typical protection relay recordings span approximately one to two seconds.

All analytical outputs shall be fully reproducible based on:

- documented model versions
- documented configuration parameters
- documented input datasets

---

## 5.2 Data Gaps and Exceptions

The service must be able to distinguish between:

- real fault events
- testing events
- non-fault events

Data from testing are not directly relevant for fault event interpretation.

Periods with missing or invalid data in fault event records shall be excluded from analysis.

If records are incomplete or invalid, the service should return a structured indication of limited usability rather than an unsupported classification.

---

## 5.3 Service Evaluation Metrics & KPIs

### Classification Accuracy

Classification accuracy measures whether the AI model correctly detects and classifies grid faults based on disturbance recordings.

It is evaluated through:

- true classifications
- false classifications
- correct detection of real fault events
- correct rejection or separation of test events and non-fault events

---

### Response Time for Events

Response time measures the time required for the system to detect, classify, and present event information to experts.

It is evaluated using:

- timestamped processing records
- average response time
- time from event receipt to classification output
- time from event receipt to expert-ready presentation

---

# 6. Deliverables & Submissions

The selected provider shall deliver three reports aligned with the lifecycle of the service, together with the required technical specifications and deployment artifacts.

---

## 6.1 Deliverable Reports

### Pre-Service Deliverable – Service Design & Setup Report

Submitted prior to service start, this report shall describe:

- proposed analytical approach
- calculation methodology
- baseline definition
- data requirements
- system architecture
- security measures
- integration plan
- operational schedule
- procedures for service execution

---

### Intermediate Deliverable – Interim Performance & Operations Report

Submitted at an agreed midpoint of the service period, this report shall summarize:

- service operation to date
- data coverage
- preliminary analytical results
- performance against defined metrics and KPIs
- identified issues
- methodological adaptations
- refinements to the methodology

---

### Final Deliverable – Final Evaluation & Recommendations Report

Submitted at the end of the service period, this report shall present:

- analysed final performance results
- process insights
- identified inefficiencies
- prioritised improvement recommendations
- retrofit recommendations where applicable
- lessons learned
- guidance for future service continuation or scaling

---

## 6.2 Technical Specifications & Submissions

Required technical artifacts include:

- **Service Interface Documentation**
  - API documentation
  - platform instructions
  - data formats
  - authentication
  - access controls

- **Deployment Artifacts**
  - deployment approach
  - runtime environment
  - hosting assumptions
  - operational integration approach

- **Configuration, Versioning & Handover**
  - configuration parameters
  - model versioning
  - data versioning
  - operational handover procedures
  - formal handover of algorithm or platform to the customer

- **Security & Data Protection Documentation**
  - data handling procedures
  - cybersecurity measures
  - access control
  - compliance with applicable data protection requirements
  - NDA-based data use conditions

---

# 7. Notes

The above specification is not final.

Both parties, the service provider and the customer, may modify certain parts of it prior to the commencement of cooperation or during the development phase if such changes prove necessary for the proper performance of the service.
