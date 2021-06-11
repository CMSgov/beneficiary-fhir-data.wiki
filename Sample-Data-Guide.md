**Note: this is in early draft state - don't consult this for official use or publicize widely yet.**

For development and testing purposes, the Beneficiary FHIR Data Server (BFD) provides a set of public synthetic beneficiary and claims data, captured in sample `Patient`, `Coverage`, and `ExplanationOfBenefit` (EOB) resources.  This data set is a resource that you can use as you explore and develop against the API for your organization's use, in our sandbox environments. The sample data contains no personally-identifiable information (PII) or personal health information (PHI).

Our sample data will persist unchanged so that you can rely on it for ongoing use. That is, you can write tests, demos, etc. against this data, and the underlying data should not change later and produce unexpected results.


## Use Cases for Sample Data

This data is intended for use in development and testing activities, e.g. building out an application prior to getting production access and having a safe set of data to use for ongoing development activities. It's also a great resource when demoing your application, giving you a safe way to do that without exposing any beneficiary PII or PHI.


## How to Access the Sample Data

The sample data will be available in each API's sandbox environment. Refer to specific API documentation for details.

* [CMS Blue Button 2.0 (BB2.0)](https://bluebutton.cms.gov/)
* [Beneficiary Claims Data API (BCDA) - Sandbox Environment](https://bcda.cms.gov/guide.html#sandbox-environment)
* [Data at the Point of Care (DPC)](https://dpc.cms.gov/)
* [Medicare Claims Data to Part D Sponsors API (AB2D)](https://ab2d.cms.gov/)


## Sample Data vs. Production Data

It's easy to disambiguate BFD's sample and production data: all sample records have `Patient.id` and `ExplanationOfBenefit.id` values that are negative, and all production records have positive values for those fields.

Please note that, while we are working to improve the coverage and quality of our sample data, there are absolutely still differences between it and our production data. Those differences are not easy to summarize, but in general, you should expect that:

* Not all fields will be present in the sample data.
* Some of the fields that are present may not have realistic values.
* The various iterations/generations of sample data (see below) will have differences with each other.

## Release History
| Time | Description | Details |
| :--- | :--- | :--- |
| 2017 | Initial 30,000 Sample Beneficiaries | 30,000 sample beneficiaries and about 1,000,000 sample claims that covered the following Explanation of Benefits (EOB) profiles: <br> <ul> <li>Carrier</li> <li>Inpatient</li> <li>Part D Events (PDE)</li> </ul> |
| **2020?** | Added outpatient claims | Enhanced the initial set of beneficiaries to include outpatient claims, bringing the full list of EOB profiles to: <br> <ul> <li>Carrier</li> <li>Inpatient</li> <li>Outpatient</li> <li>Part D Events (PDE)</li> </ul> |
| Early 2021 | Additional Sample Beneficiary | A single sample beneficiary was added with exactly one claim for each of the following EOB profiles: <br> <ul> <li>Carrier</li> <li>Durable Medical Equipment (DME)</li> <li>Home Health Aide (HHA)</li> <li>Hospice</li> <li>Inpatient</li> <li>Outpatient</li> <li>Skilled Nursing Facility</li> <li>Part D Events (PDE)</li> </ul> |
| Coming soon in 2021 | 10,000 Enhanced sample beneficiaries | Adding 10,000 more sample beneficiaries with more realistic and robust data in response to user requests. For example, this set will contain: <br> <ul> <li>More recent dates</li> <li>More realistic values for NPIs and ZIP Codes (e.g. not all "99999")</li>
<li>More realistic patient information (e.g. dates of birth that are in line with most Medicare beneficiaries)</li> <li>More realistic clinical scenarios (e.g. prescriptions and procedures that make sense with given diagnoses)</li> <li>All of the same Explanation of Benefits (EOB) profiles that production data can include, which are: <ul> <li>Carrier</li> <li>Durable Medical Equipment (DME)</li> <li>Home Health Aide (HHA)</li> <li>Hospice</li> <li>Inpatient</li> <li>Outpatient</li> <li>Skilled Nursing Facility (SNF)</li> <li>Part D Events (PDE)</li> </ul> </li> </ul> |
 

## 2021 Synthetic Data Updates

In response to your feedback, CMS will be releasing an additional, enhanced set of synthetic beneficiary data. This will be a first release of about 10,000 new synthetic beneficiaries with more recent and realistic data. For example, this set of synthetic data will contain:

* More recent dates.
* More realistic values for NPIs and ZIP Codes (e.g. not all "99999").
* More realistic patient information (e.g. dates of birth that are in line with most Medicare beneficiaries).
* More realistic clinical scenarios (e.g. prescriptions and procedures that make sense with given diagnoses).
* All of the same EOB profiles that production data can include, which are:
    * Carrier.
    * Durable Medical Equipment (DME).
    * Home Health Aide (HHA).
    * Hospice.
    * Inpatient.
    * Outpatient.
    * Skilled Nursing Facility (SNF).
    * Part D Events (PDE).

We plan to gather feedback from the developer community and use that to improve our synthetic data creation process for future releases, with the goal of eventually releasing new data at least quarterly. Future releases will add new sets of beneficiaries and associated claims, with enhanced data.

More information about the timeline of the roll out of the synthetic data can be found in our [FAQ](https://github.com/CMSgov/beneficiary-fhir-data/wiki/Synthetic-Data-FAQ).

## Release History


### 2017: Initial 30,000 Sample Beneficiaries

Since around it's launch, BFD has had an initial set of 30,000 sample beneficiaries and about 1,000,000 sample claims across the following EOB profiles:

* Carrier.
* Inpatient.
* Outpatient.
* Part D Events (PDE).

This data has been updated a bit here and there over the years (for example, outpatient claims are a relatively recent addition), but is nevertheless largely still the same as it was upon its release.


### 2021: Additional Sample Beneficiary

In early 2021, an additional sample beneficiary was added with exactly one claim for all the following EOB profiles:

* Carrier.
* Durable Medical Equipment (DME).
* Home Health Aide (HHA).
* Hospice.
* Inpatient.
* Outpatient.
* Skilled Nursing Facility (SNF).
* Part D Events (PDE).

This sample beneficiary has a `Patient.id` of "`-88888888888888`".


## 2021: First Set of Sample Data Produced from Synthea

**Note:** This data release is upcoming; it has not yet occurred and the details here may be subject to change.

In mid 2021, an additional set of around 10,000 synthetic beneficiaries was added, with around (TBD) synthetic claims across all of the following EOB profiles: 

* Carrier.
* Durable Medical Equipment (DME).
* Home Health Aide (HHA).
* Hospice.
* Inpatient.
* Outpatient.
* Skilled Nursing Facility (SNF).
* Part D Events (PDE).

This data set was produced using [Synthea](https://synthetichealth.github.io/synthea/), an open-source, synthetic patient generator that models the medical history of synthetic patients. Accordingly, each sample beneficiary will have a more realistic health history, as told through the Medicare claims.

Details on these sample beneficiaries IDs and other characteristics can be found here: TBD.

For further questions on this Synthea-produced synthetic data, please see the [FAQ](https://github.com/CMSgov/beneficiary-fhir-data/wiki/Synthetic-Data-FAQ).