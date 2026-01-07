**Table of Contents**
- [What is BFD?](#what-is-bfd)
- [What is BFD version 3 (v3)?](#what-is-bfd-version-3-v3)
  - [v1 and v2: two upstream data sources](#v1-and-v2-two-upstream-data-sources)
  - [v3: a single Integrated Data Repository](#v3-a-single-integrated-data-repository)
  - [Data for Medicare Advantage Beneficiaries](#data-for-medicare-advantage-beneficiaries)
    - [v2 limitations in Medicare Advantage enrollee data](#v2-limitations-in-medicare-advantage-enrollee-data)
    - [v3 additions to available data](#v3-additions-to-available-data)
- [v3 development process](#v3-development-process)
- [Transitioning from BFD v1/v2 to BFD v3](#transitioning-from-bfd-v1v2-to-bfd-v3)
- [Field mappings and data element changes from v2 to v3](#field-mappings-and-data-element-changes-from-v2-to-v3)
- [BFD Data Dictionary](#bfd-data-dictionary)
  - [Data Dictionary improvements in BFD v3](#data-dictionary-improvements-in-bfd-v3)
  - [Resource-specific notes for v3](#resource-specific-notes-for-v3)
    - [Patient resource](#patient-resource)
    - [Coverage resource](#coverage-resource)
    - [ExplanationOfBenefit resource](#explanationofbenefit-resource)
- [New feature: Patient merge](#new-feature-patient-merge)
- [v3 FHIR conformance](#v3-fhir-conformance)
  - [\Extension/Terminology changes to CodeSystem/StructureDefinition resources ](#extensionterminology-changes-to-codesystemstructuredefinition-resources)
    - [Example](#example)
- [Data ingestion frequency in BFD v3](#data-ingestion-frequency-in-bfd-v3)
- [v3 synthetic data](#v3-synthetic-data)
- [Extracting data elements from BFD data](#extracting-data-elements-from-bfd-data)
- [Partially adjudicated claims data in BFD v3](#partially-adjudicated-claims-data-in-bfd-v3)
- [Deduplicating claims and identifying duplicates](#deduplicating-claims-and-identifying-duplicates)
  - [Institutional claims](#institutional-claims)
  - [Professional claims](#professional-claims)
  - [Part D claims](#part-d-claims)
---
# What is BFD?

Created by Centers for Medicare & Medicaid Services (CMS), Beneficiary FHIR Data server (BFD) helps a variety of healthcare organizations better serve the health and health information needs of Medicare beneficiaries. BFD powers CMS [Blue Button API](https://bluebutton.cms.gov/), [Claims Data to Part D Sponsors API](https://ab2d.cms.gov/), [Beneficiary Claims Data API](https://bcda.cms.gov/), and [Data at the Point of Care](https://dpc.cms.gov/) APIs, which share healthcare data with app developers, insurers, healthcare providers, and provider groups. BFD uses [Fast Healthcare Interoperability Resources (FHIR)](https://hl7.org/fhir/?utm_referrer=https%3A%2F%2Fwww.hl7.org%2F) to make sure beneficiary data is shared securely in standard formats accessible to a wide range of systems.

# What is BFD version 3 (v3)?
BFD was created in 2020. In v3, BFD has made improvements including:
* [Improved data refresh rates](https://github.com/CMSgov/beneficiary-fhir-data/wiki/V2-%E2%80%90-V3-Migration-Guide-%28Draft%29#data-ingestion-frequency-in-bfd-v3)
* [Utilizing a consistent source between partially and fully adjudicated claims](https://github.com/CMSgov/beneficiary-fhir-data/wiki/V2-%E2%80%90-V3-Migration-Guide-%28Draft%29#partially-adjudicated-claims-data-in-bfd-v3)
* [Reduced/elimination of instances of missing enrollees](https://github.com/CMSgov/beneficiary-fhir-data/wiki/V2-%E2%80%90-V3-Migration-Guide-%28Draft%29#patient)
* [Additional information for Part D](https://github.com/CMSgov/beneficiary-fhir-data/wiki/V2-%E2%80%90-V3-Migration-Guide-%28Draft%29#coverage)
* [Improved FHIR conformance](https://github.com/CMSgov/beneficiary-fhir-data/wiki/V2-%E2%80%90-V3-Migration-Guide-%28Draft%29#fhir-conformance)
* [Addition of StructureDefinition and CodeSystem resources](https://github.com/CMSgov/beneficiary-fhir-data/wiki/V2-%E2%80%90-V3-Migration-Guide-%28Draft%29#extensionterminology-changes-codesystemstructuredefinition-resources-sub-header-of-conformance)
* [Verified FHIRPath for each data element to ease extraction of data](https://github.com/CMSgov/beneficiary-fhir-data/wiki/V2-%E2%80%90-V3-Migration-Guide-%28Draft%29#extracting-data-elements-from-bfd-data)

## v1 and v2: two upstream data sources

Initially BFD leveraged the Chronic Conditions Warehouse (CCW) and Replicated Data Access API (RDA). CCW was created in 2003 with a research focus targeted on chronic conditions, health policy analysis, and other CMS initiatives. RDA supplies data from the CMS Shared Systems (specifically, the Multi-Carrier System and Fiscal Intermediary Shared System) that process claims, supplying claims at all stages of their lifecycle*. With v3 it offers a single source of helpful data, including both partially and fully-adjudicated claims.

*Claims that have been submitted to Medicare but are not fully processed or paid. 

## v3: a single Integrated Data Repository

v3 is the next iteration of BFD, a FHIR R4 server powered by CMS's Integrated Data Repository (IDR).

## Data for Medicare Advantage Beneficiaries

### v2 limitations in Medicare Advantage enrollee data

Like BFD v2, v3 surfaces claims for beneficiaries covered by a Medicare Advantage (Part C) plan. Certain claims are limited in v2. For 1) Medicare Advantage enrollees in research studies and 2) those in a 30-month transition period for End-Stage Renal Disease (ESRD), claims are generally limited to certain SNF claims, hospice claims, and professional/carrier claims.

### v3 additions to available data

 v3 makes information-only inpatient data available to organizations. If a beneficiary enrolled in a Medicare Advantage plan has an inpatient stay at a facility using the [Inpatient Prospective Payment System (IPPS)](https://www.cms.gov/cms-guide-medical-technology-companies-and-other-interested-parties/payment/ipps), the facility will submit claims to:

* The Medicare Advantage plan
* As a copy to the [Medicare Administrative Contractor (MAC)](https://www.cms.gov/medicare/coding-billing/medicare-administrative-contractors-macs/whats-mac) marked as "no bill" 

These claims have a `CLM_RLT_COND_CD` value of `04` (indicating information only). They also have claim type codes of `61`, `62`, `63`, or `64`.

# v3 development process
BFD v3 is currently under active development and subject to change. Mappings can change at any time. 

* All mappings align with the BFD v3 Data Dictionary
* Users should expect frequent updates and modifications until BFD v3 is stable
* CMS will announce when BFD v3 transitions from active development to a stable release

Watch for official announcements before implementing v3 in production environments.

# Transitioning from BFD v1/v2 to BFD v3
BFD v1 and v2 will remain operational and be supported through at least December 31, 2026. This transition to v3 won't just affect the core BFD v1/v2 system. All APIs that depend on these versions will also be migrated to v3 simultaneously. This coordinated approach ensures consistency across the ecosystem and prevents orphaned dependencies that could cause integration issues.

# Field mappings and data element changes from v2 to v3
The BFD team created a comprehensive Data Dictionary for individual data elements. These include the element name, description, FHIRPath expressions, and other information such as which Code Systems are applicable (for CMS-specific terminology).

# BFD Data Dictionary
The BFD Data Dictionary is the authoritative source for mappings between the IDR and BFD's representation of them using FHIR. The Data Dictionary also contains mappings from Claim and Claim Line Feed (CCLF) to FHIR, as well as the CCW column (from the BFD v1/v2 Data Dictionary) to the FHIR element in v3. Not all of the elements are an exact match, and have been consolidated where possible. 
## Data Dictionary improvements in BFD v3
Some improvements include:

* In BFD v1/v2, there are 37 separately defined extensions to represent "present on admission" indicators for a diagnosis. BFD v3 eliminates all of these extensions by using the ExplanationOfBenefit.diagnosis.onAdmission field with the industry-standard "CMS Present On Admission Indicator Codes Value Set."
* In BFD v1/v2, fields from the CCW such as `BENE_PTNT_STUS_CD` and `NCH_PTNT_STATUS_IND_CD` are present but duplicative. The Data Dictionary in v3 notes that these fields are consolidated and represented by `BENE_PTNT_STUS_CD` alone.
* In BFD v1/v2, fields such as `CST_SHR_GRP_CD_01` are represented using 13 extensions that are co-dependent. In BFD v3, the concept of the cost sharing group is represented by multiple extensions, but has no monthly component to it, rather it's tied to the currently active coverage.

BFD will continually update the "notes" column for each field to address questions about the appropriate usage of each field. We recommend referencing the Data Dictionary while migrating from v1/v2 to v3.

## Resource-specific notes for v3

### Patient resource
* Conformance to C4BB 2.1.0
* Populates the US Core Sex Extension to represent Sex
* Dual eligibility status extensions have been removed and are now available through the Coverage resource
* "Member Number" now refers to an individual's MBI
* Patient Resource IDs are different between v2 and v3. In v3, the resource ID has no intrinsic meaning and is unrelated to the v2 resource ID
* Patient merge implemented - See dedicated section below

### Coverage resource
* All extensions replaced with FHIR-conformant extensions + proper CodeSystems
* Now conform with C4BB 2.1.0, as well as US Core 6.1.0.
* Rx elements from Part D plans are included in the Part D Coverage resource
* Additional Coverage resource for Dual Medicare-Medicaid eligibility status
* Reference year + reference month concepts deprecated in favor of start and end dates for individual Coverage resources
* Last Updated times are shared between Parts A + B and C + D. If it is important to determine which coverage changed, we recommend parsing the resource as if it would be signed using static canonicalization (https://build.fhir.org/signatures.html#variants)

### ExplanationOfBenefit resource
* All extensions replaced with FHIR-conformant extensions + proper code systems
* Claims are mapped to conform with C4BB 2.1.0
* DME claims now correctly use the Professional profile
* Partially adjudicated claims are represented using the ExplanationOfBenefit resource. These claims may not be available in all APIs
* Notice of hospice election is available in BFD v3, with claim types 1900 and 2900. These claims do not receive an adjudicated version, but are almost always followed up with a submitted hospice claim several weeks after the notice of election is available
* A new metadata field, `source`, has been added to identify the CMS system the information originated from:
  * `NCH` = National Claims History (All adjudicated claims)
  * `FISS` = Fiscal Intermediary Shared System (Partially Adjudicated Institutional Claims)
  * `MCS` = Multi-Carrier System (Partially Adjudicated Professional Claims)
  * `VMS` = Viable Information Processing Systems (ViPS) Medicare Shared System (Partially Adjudicated DME claims)
* A new metadata field, `tag`, indicates whether an ExplanationOfBenefit 
* Includes metadata security labels. BFD will return the security tag `42CFRPart2` if an item is determined to be sensitive under an inter-agency agreement with SAMHSA. Partially and fully adjudicated data will have tags to that effect
* Cost information unrelated to an actual "benefit" beyond payment has been moved from ExplanationOfBenefit.benefitBalance to ExplanationOfBenefit.total. Other fields remain unchanged. For example, "lifetime reserve days" remain under benefitBalance
* [Addition of claim control numbers to track prior versions of a claim](#deduplicating-claims-and-identifying-duplicates)

# New feature: Patient merge
This feature addresses situations where either duplicate patient records exist or patient information requires consolidation.
Blue Button API and the CMS Bulk APIs can search for patients using any Medicare Beneficiary Identifier (MBI), regardless of whether it's a previous or current identifier.
The system will always return the active patient record, ensuring consistent access to patient information. The Patient.link element captures the relationship between merged records, showing the directional flow of the merge (whether a record "replaces" another or was "replaced-by" another).

# v3 FHIR conformance
BFD v3 resources conform with CARIN for Blue Button version 2.1.0, which itself builds upon US Core 6.1.0. BFD v3 supports FHIR R4.
## \Extension/Terminology changes to CodeSystem/StructureDefinition resources 
BFD v3 retires the usage of http://bluebutton.cms.gov/resources/ to represent extensions and CodeSystems. Instead, these are properly represented in v3 using StructureDefinition and CodeSystem resources.
### Example

**In v2**

The "Near Line Record Identification Code" uses an extension with the url
https://bluebutton.cms.gov/resources/variables/nch_near_line_rec_ident_cd/. This address references a code system with the same URL.

**In v3**

The extension has a url of https://bluebutton.cms.gov/fhir/StructureDefinition/CLM-NRLN-RIC-CD, is represented as a StructureDefinition, and references the FHIR CodeSystem resource
https://bluebutton.cms.gov/fhir/CodeSystem/CLM-NRLN-RIC-CD.

In the BFD data dictionary, fields populated by a CMS code system have a link to the CodeSystem URL in the referenceTable column.. FHIRPath expressions for extracting these fields also reference the extension urls to target extraction of individual resources.

There are a few instances where BFD deliberately breaks the C4BB specification: The published C4BB 2.1.0 Institutional profiles disallow Practitioner resources for rendering providers. In CMS data, the overwhelming majority of institutional claims have an individual as a rendering provider. When C4BB 2.2.0 is released, BFD will conform.

# Data ingestion frequency in BFD v3
In BFD v1/v2, there can be several months' delay between creation of an enrollee's information and when it is received by BFD. Following internal testing we eliminated this lag time. An enrollee's information will often be present in BFD several months before Medicare coverage starts.

The following table shows the frequency of updates for data ingested into BFD in each version of BFD.

| **Resource**                                            | **v1/v2**                                             | **v3**                                          |
|---------------------------------------------------------|-------------------------------------------------------|-------------------------------------------------|
| Patient                                                 | Weekly, on Friday                                     | 6x/week, Sunday to Friday                       |
| Coverage                                                | Weekly, on Friday                                     | 6x/week, Sunday to Friday                       |
| ExplanationOfBenefit - Part A/B (Adjudicated)           | Weekly, on Friday<sup>[1](#14-day-delay)</sup>        | Weekly, on Tuesday<sup>[2](#7-day-delay)</sup>. |
| ExplanationOfBenefit - Part D                           | Weekly, on Friday<sup>[1](#14-day-delay)</sup>        | 5x/week, Sunday to Thursday                   |
| ExplanationOfBenefit - Part A/B (Shared Systems) | 4x/week on Sunday and Tuesday to Thursday (BCDA-only) | 4x/week, Sunday and Tuesday to Thursday         |

* <sup><a id="14-day-delay"></a>1</sup> Data is loaded the Friday after it is loaded into the source system. 1 to 2 weeks from "adjudication" (BFD ingestion)
* <sup><a id="7-day-delay"></a>2</sup> Data is loaded the Tuesday after it is loaded into the source system. 0-7 days from "adjudication" (BFD ingestion)

# v3 synthetic data
In BFD v2 Synthetic data was generated using [Synthea](https://synthetichealth.github.io/synthea/#home) to approximate the mathematical and statistical properties of real data. 

In v3, synthetic data represents the way individual fields may populate. It does not necessarily represent a longitudinal progression of an individual's life. There are future plans to regenerate synthetic data using Synthea. The timeline for this change is TBD. If you find issues with the synthetic data in v3, please reach out to the API that you received a given resource from. We love talking to customers!

# Extracting Data Elements from BFD data
BFD recommends using FHIRPath expressions to extract discrete data elements. FHIRPath expressions are populated in the BFD Data Dictionary. FHIRPath is a specification that provides path-based navigation, and is uniquely suited to provide a consistent way to recommend isolation of specific elements with minimal code. Review the specification at [hl7 FHIRpath release](https://hl7.org/fhirpath/N1/).

To resolve references to contained resources, make sure your FHIRPath implementation is context-aware. The BFD Data Dictionary itself populates examples using [fhirpath.js](https://github.com/hl7/fhirpath.js/), but additional implementations are listed at [the FHIRpath implementations page on Confluence](https://confluence.hl7.org/spaces/FHIRI/pages/161060129/FHIRPath+Implementations).
FHIRPath expressions can be conveniently used to create ViewDefinitions for use with SQL on FHIR (https://build.fhir.org/ig/FHIR/sql-on-fhir-v2/). 

# Partially adjudicated claims data in BFD v3
BFD v3 enables more widespread availability of partially adjudicated claim elements and more consistency with adjudicated claims than in v2. They are represented with the ExplanationOfBenefit resource, and are profiled to CARIN for Blue Button 2.1.0 profiles.

Partially adjudicated claims are limited to certain APIs. For questions about their availability for a given CMS API, please contact that API team via their Google Group.

**Notes on partially adjudicated claims**
* They have lower data quality than adjudicated claims in their early phases. This is especially true for those with a claim type code of 1XXX.
* The Meta.tag key can be used to determine if a claim is considered adjudicated or partially adjudicated.
* Not all fields are available in partially adjudicated claims. Most of these relate to benefit balance information that isn't available until a claim has been fully adjudicated.

# Deduplicating claims and identifying duplicates
In most cases BFD automatically handles claims deduplication from the same source. It will only surface the latest version of a claim as indicated by its upstream source. BFD does not de-duplicate between sources of claims information (e.g., there may be both an adjudicated and a partially adjudicated version of a claim present. See the following for methods that enable de-duplication between partially and fully adjudicated claims.) Since it is inefficient to perform full pulls for each patient each time and enable comparison to other formats such as CCLF, we've tested ways of de-duplicating claims.

To de-duplicate an individual's claims, the `CLM-CNTL-NUM` identifier `ExplanationOfBenefit.identifier.where('system'='https://bluebutton.cms.gov/fhir/CodeSystem/CLM-CNTL-NUM')` can be used to identify which claims are the same within a claim type. 
Additionally, if a claim receives a new claim control number, the previous claim control number will be available in ExplanationOfBenefit.related, and can be used to de-duplicate claims even if the claim control number has changed.

There may be some instances in which a claim can't be de-duplicated via the `CLM-CNTL-NUM`. This happens infrequently, most often when a claim is submitted incorrectly or goes through a significant number of revisions. Some elements that may help determine if two claims are actually the same claim broken down by claim domain are institutional claims, professional claims, and Part D claims.

## Institutional claims

* billablePeriod.start
* billablePeriod.end
* Provider NPI

## Professional claims
Professional claims should be de-duplicated by the `CLM-CNTL-NUM` on a per-enrollee basis.

## Part D claims


Part D claims should always be deduplicated by the `CLM-CNTL-NUM` on a per-enrollee basis.

For claims that have been previously submitted, when a new claim control number is obtained, the prior one is available in the EOB.related element. This relationship is only one level deep. If a claim has been re-submitted multiple times, and a consumer only has the first and final versions of a claim, using the `CLM-CNTL-NUM` will not fully populate the linked list of claim control numbers. You can use other fields to do this. In practice this will only affect institutional claims.

**Note**

Phase 1 (claim type code 1XXX) claims can contain many duplicates that may not be marked as related upstream of BFD. This means BFD cannot de-duplicate them with the claim that eventually gets processed. These claims are abandoned in claims processing. To avoid leaving duplicates, any partially adjudicated claims that have no updates for 60 days will be deleted from BFD. This is most common with institutional claims. It can generally be inferred by a significant number of fields for two resources being the exact same in everything except payment and `CLM-CNTL-NUM`.

