This document attempts to answer frequently asked questions regarding the new [Synthea](https://synthetichealth.github.io/synthea/)-produced synthetic beneficiaries that the Beneficiary FHIR Data Server (BFD) began providing in 2021. This synthetic data is being supplied in addition to the various other types of sample data provided by BFD.

This data set was produced using [Synthea](https://synthetichealth.github.io/synthea/), an open-source, synthetic patient generator that models the medical history of synthetic patients. Accordingly, each sample beneficiary will have a more realistic health history, as told through the Medicare claims.

Please see the [Sample Data Guide](https://github.com/CMSgov/beneficiary-fhir-data/wiki/Sample-Data-Guide) for more information.


# How do I access the synthetic data? How are the data useful to my organization? What exactly do the data contain?

See the [Sample Data Guide](https://github.com/CMSgov/beneficiary-fhir-data/wiki/Sample-Data-Guide).


# What is synthetic data, and how does it differ from other types of sample data?

Synthetic data such as this is computer-generated, so there is absolutely no risk to any beneficiary's personally-identifiable information (PII) or personal health information (PHI). De-identified data is based on real people's data but with any identifying information changed, and is sometimes susceptible to re-identification techniques that put PII and PHI at risk.


# What will happen to the other types of sample data? Is it being replaced?

The previously released sets of sample data will persist indefinitely; they are not being replaced. This new set of synthetic data will instead provide additional sample beneficiaries. Either or both sets of sample data can be used going forward.


# What are the differences between this set of synthetic data and the old set?

The most important advantage that this data set provides comes from its use of [Synthea](https://synthetichealth.github.io/synthea/) to produce the data. Synthea models dozens of different diseases and conditions and uses those models to run a simulation of patients' longitudinal health history. For BFD, the output of that simulation is the set of Part A, B, and D Medicare claims that each simulated patient/beneficiary had, resulting in realistic health histories / claims for the synthetic beneficiaries.

For example, this set of synthetic data will contain:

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

That is still TBD. However, the current goal is to continue enhancing the synthetic data generation and regularly add new sets of synthetic beneficiaries and claims, to take advantage of those enhancements.


# Are field values in the synthetic data consistent with real values and expected formats?

Yes, they are consistent with expected formats and we're working hard to ensure that they are consistent with real records and values, as much as is resaonable.


# Does the synthetic data contain at least one record with each possible code set for all coded values?

Yes.


# Does the synthetic data contain all fields? Meaning if I write a parser for the ndjson files produced by Sandbox and that parser works, will my parser also work in production?

Not yet, no, though we're working in that direction. As of TBD, the synthetic data includes TBD% of the possible fields (including standard fields, extensions, etc.).


# Do the data types for fields in the synthetic data always match the data types in the production data (string, bool, integer)?

Yes, it should.


# Does the size distribution of each EOB in synthetic data generally match the size of production EOBs?

TBD (though the answer is likely no for the time being)


# Where can I ask questions not answered here?

Join the Google Groups for any APIs you access and ask there:

* Blue Button 2.0 (BB2.0): <https://groups.google.com/g/developer-group-for-cms-blue-button-api>
* Beneficiary Claims Data API (BCDA): <https://groups.google.com/forum/#!forum/bc-api>
* Data at the Point of Care (DPC): <https://groups.google.com/forum/#!forum/dpc-api>
* Medicare Claims Data to Part D Sponsors (AB2D): <https://groups.google.com/g/ab2d-api>