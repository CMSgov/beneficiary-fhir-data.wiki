**Note: this is in early draft state - don't consult this for official use or publicize widely yet.**

For development and testing purposes, the following claims data APIs: 

* [CMS Blue Button 2.0 (BB2.0)](https://bluebutton.cms.gov/)
* [Beneficiary Claims Data API (BCDA) - Sandbox Environment](https://bcda.cms.gov/)
* [Data at the Point of Care (DPC)](https://dpc.cms.gov/)
* [Medicare Claims Data to Part D Sponsors API (AB2D)](https://ab2d.cms.gov/)

provide a set of public sample beneficiary and claims data, captured in sample `Patient`, `Coverage`, and `ExplanationOfBenefit` (EOB) resources.  This is a resource that you can use as you explore and develop against the APIs in the sandbox environments. The sample data contains no personally-identifiable information (PII) or personal health information (PHI).

Our sample data will persist unchanged so that you can rely on it for ongoing use. That is, you can write tests, demos, etc. against this data, and the underlying data should not change later and produce unexpected results.

## Use Cases for Sample Data

This data is intended for use in development and testing activities, e.g. building out an application prior to getting production access and having a safe set of data to use for ongoing development activities. It's also a great resource when demoing your application, giving you a safe way to do that without exposing any beneficiary PII or PHI.

## How to Access the Sample Data

The sample data will be available in each API's sandbox environment. Refer to specific API documentation for details.

* [CMS Blue Button 2.0 (BB2.0)](https://bluebutton.cms.gov/)
* [Beneficiary Claims Data API (BCDA) - Sandbox Environment](https://bcda.cms.gov/guide.html#sandbox-environment)
* [Data at the Point of Care (DPC)](https://dpc.cms.gov/)
* [Medicare Claims Data to Part D Sponsors API (AB2D)](https://ab2d.cms.gov/)


## Distinguishing Sample Data from Production Data

It's easy to distinguish the sample data from production data: all sample records have `Patient.id` and `ExplanationOfBenefit.id` values that are negative. All production records have positive values for those fields.

Please note that, while we are working to improve the coverage and quality of our sample data, there are absolutely still differences between it and our production data. In general, you should expect that:

* Not all fields will be present in the sample data.
* Some of the fields that are present may not have realistic values.
* The various releases of sample data (see below) will have differences from each other.

## Available Sample Beneficiaries
| Title | Beneficiary ID Ranges | Characteristics |
| :--- | :--- | :--- |
| Sample A? | `-88888888888888` | A single sample beneficiary was added with exactly one claim for each of the following EOB profiles: <br> <ul> <li>Carrier</li> <li>Durable Medical Equipment (DME)</li> <li>Home Health Aide (HHA)</li> <li>Hospice</li> <li>Inpatient</li> <li>Outpatient</li> <li>Skilled Nursing Facility</li> <li>Part D Events (PDE)</li> </ul> |
| | |
| | |

## Release History
| Time | Description | Details |
| :--- | :--- | :--- |
| Coming soon in 2021 | 10,000 Enhanced sample beneficiaries | Adding 10,000 more sample beneficiaries with more realistic and robust data in response to user requests. For example, this set will contain: <br> <ul> <li>More recent dates</li> <li>More realistic values for NPIs and ZIP Codes (e.g. not all "99999")</li><li>More realistic patient information (e.g. dates of birth that are in line with most Medicare beneficiaries)</li> <li>More realistic clinical scenarios (e.g. prescriptions and procedures that make sense with given diagnoses)</li> <li>All of the same Explanation of Benefits (EOB) profiles that production data can include, which are: <ul> <li>Carrier</li> <li>Durable Medical Equipment (DME)</li> <li>Home Health Aide (HHA)</li> <li>Hospice</li> <li>Inpatient</li> <li>Outpatient</li> <li>Skilled Nursing Facility (SNF)</li> <li>Part D Events (PDE)</li> </ul> </li> </ul>|
| Early 2021 | Additional Sample Beneficiary | A single sample beneficiary was added with exactly one claim for each of the following EOB profiles: <br> <ul> <li>Carrier</li> <li>Durable Medical Equipment (DME)</li> <li>Home Health Aide (HHA)</li> <li>Hospice</li> <li>Inpatient</li> <li>Outpatient</li> <li>Skilled Nursing Facility</li> <li>Part D Events (PDE)</li> </ul> |
| **2020?** | Added outpatient claims | Enhanced the initial set of beneficiaries to include outpatient claims, bringing the full list of EOB profiles to: <br> <ul> <li>Carrier</li> <li>Inpatient</li> <li>Outpatient</li> <li>Part D Events (PDE)</li> </ul> |
| 2017 | Initial 30,000 Sample Beneficiaries | 30,000 sample beneficiaries and about 1,000,000 sample claims that covered the following Explanation of Benefits (EOB) profiles: <br> <ul> <li>Carrier</li> <li>Inpatient</li> <li>Part D Events (PDE)</li> </ul> |


For further questions on this sample data, please see the [FAQ](https://github.com/CMSgov/beneficiary-fhir-data/wiki/Sample-Data-FAQ).