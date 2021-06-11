This document attempts to answer frequently asked questions regarding sample data released in 2021 for the following APIs that provide access to Medicare claims data:

* [CMS Blue Button 2.0 (BB2.0)](https://bluebutton.cms.gov/).
* [Beneficiary Claims Data API (BCDA)](https://bcda.cms.gov/).
* [Data at the Point of Care (DPC)](https://dpc.cms.gov/).
* [Medicare Claims Data to Part D Sponsors API (AB2D)](https://ab2d.cms.gov/).

Please see the [Sample Data Guide](https://github.com/CMSgov/beneficiary-fhir-data/wiki/Sample-Data-Guide) for more information.

# How do I access the sample data? How are the data useful to my organization? What exactly do the data contain?

See the [Sample Data Guide](https://github.com/CMSgov/beneficiary-fhir-data/wiki/Sample-Data-Guide).


# Is there any risk of this data exposing PII or PHI?

This data is entirely computer-generated using an open-source tool called [Synthea](https://github.com/synthetichealth/synthea), so there is absolutely no risk to exposing any beneficiary's personally-identifiable information (PII) or personal health information (PHI).


# What will happen to the other types of sample data? Is it being replaced?

The previously released sets of sample data will persist indefinitely; they are not being replaced. This new set of sample data will instead provide additional sample beneficiaries. Either or both sets of sample data can be used going forward.


# What are the differences between this set of sample data and the old set?

**NEED TO REFACTOR WITH GUIDE**

The most important advantage that this data set provides comes from its use of [Synthea](https://synthetichealth.github.io/synthea/) to produce the data. Synthea models dozens of different diseases and conditions and uses those models to run a simulation of patients' longitudinal health history. For BFD, the output of that simulation is the set of Part A, B, and D Medicare claims that each simulated patient/beneficiary had, resulting in realistic health histories / claims for the sample beneficiaries.

For example, this set of sample data will contain:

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


# How often are the data updated?

That is still TBD. However, the current goal is to continue enhancing the way we generate sample data and regularly add new sets of sample beneficiaries and claims, to take advantage of those enhancements.


# Are field values in the sample data consistent with real values and expected formats?

Yes, they are consistent with expected formats and we're working hard to ensure that they are consistent with real records and values, as much as is reasonable.


# Does the sample data contain at least one record with each possible code set for all coded values?

Yes.


# Does the sample data contain all fields? Meaning if I write a parser for the ndjson files produced by the sandbox environment and that parser works, will my parser also work in production?

Not yet, no, though we're working in that direction. As of TBD, the sample data includes **TBD%** of the possible fields (including standard fields, extensions, etc.).


# Do the data types for fields in the sample data always match the data types in the production data (string, bool, integer)?

Yes, it should.


# Does the size distribution of each EOB in sample data generally match the size of production EOBs?

TBD (though the answer is likely no for the time being)


# Where can I ask questions not answered here?

Join the Google Groups for any APIs you access and ask there:

* Blue Button 2.0 (BB2.0): <https://groups.google.com/g/developer-group-for-cms-blue-button-api>
* Beneficiary Claims Data API (BCDA): <https://groups.google.com/forum/#!forum/bc-api>
* Data at the Point of Care (DPC): <https://groups.google.com/forum/#!forum/dpc-api>
* Medicare Claims Data to Part D Sponsors (AB2D): <https://groups.google.com/g/ab2d-api>