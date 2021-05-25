Frequently Asked Questions about the synthetic data upgrade for:

Blue Button 2.0 API (BB2.0)

Beneficiary Claims Data API (BCDA)

Data at the Point of Care (DPC)

Medicare Claims Data to Part D Sponsors API (AB2D)

# How do I access the synthetic data? How are the data useful to my organization? What exactly do the data contain?
See the [Synthetic Data Guide](https://github.com/CMSgov/beneficiary-fhir-data/wiki/Synthetic-Data-Guide).

# What is synthetic data, and how does it differ from de-identified data?
Synthetic data (the data here) is computer-generated, so it is entirely fictitious. De-identified data is based on real people's data but with any identifying information changed. 

# What will happen to the old synthetic data? Is it being replaced?
The previously released set of synthetic data will persist indefinitely. It is not being replaced. This new set of synthetic data is for additional beneficiaries. Either set can be used going forward.

# What are the differences between this set of synthetic data and the old set?
This data will contain: 
1. More recent dates
1. More realistic values for NPIs and ZIP Codes (e.g. not all "99999") 
1. More realistic patient information (e.g. dates of birth that are in line with most Medicare beneficiaries)
1. More realistic clinical scenarios (e.g. prescriptions and procedures that make sense with given diagnoses)

# How often are the data updated?

# Are field values in the synthetic data consistent with real values and expected formats?

# Does the synthetic data contain at least one record with each possible code set for all coded values?

# Does the synthetic data contain all fields? Meaning if I write a parser for the ndjson files produced by Sandbox and that parser works, will my parser also work in production?

# Do the data types for fields in the synthetic data always match the data types in the production data (string, bool, integer)?

# Does the synthetic data contain all extensions added onto EOBs or are some of those extensions only present at runtime?

# Does the size distribution of each EOB in synthetic data generally match the size of production EOBs?

# Where can I ask questions not answered here?
Join the Google Groups for any APIs you access and ask there:
* [Blue Button 2.0 (BB2.0)](https://groups.google.com/g/developer-group-for-cms-blue-button-api)
* [Beneficiary Claims Data API (BCDA)](https://groups.google.com/forum/#!forum/bc-api)
* [Data at the Point of Care (DPC)](https://groups.google.com/forum/#!forum/dpc-api)
* [Medicare Claims Data to Part D Sponsors (AB2D)](https://groups.google.com/g/ab2d-api)