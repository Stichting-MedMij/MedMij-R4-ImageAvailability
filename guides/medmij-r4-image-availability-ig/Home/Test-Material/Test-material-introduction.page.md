---
topic: TestMaterial
---

# Introduction

The functional test data can be found on the underlying pages for each of the different test scenarios. This test data is intended to support interoperability testing. FHIR and DICOM test material corresponding to the functional test material can be found on [GitHub](https://github.com/Stichting-MedMij/MedMij-R4-ImageAvailability/tree/main/examples). The FHIR test material can also be found in the Simplifier project.

For mapping between metadata, functional dataset and FHIR, please refer to the {{pagelink: TD, text: technical design, anchor: RelatingFHIRToFunctionalCounterpart}}.

## Structure
- This IG contains the functional test data from which the FHIR resources are generated.
- The Simplifier project and the `examples/fhir` folder on GitHub both contain the FHIR test resources.
- The `examples/dicom` and `examples/kos` folders on GitHub contain the DICOM files referenced by the FHIR resources and corresponding KOS objects, respectively.

## DICOM content per study
Each scenario page starts with one sentence that states what the scenario tests. Below the functional data of each study, a table lists the DICOM content of that study, so that the test material can be selected per SOP class without opening the DICOM files. The table is based on the instances that the KOS object of the study references, which are the instances a PHR retrieves. It contains the following columns:
- *SOP class* and *SOP Class UID*: the SOP class of the instances.
- *Expected PHR behaviour*:
  - *Display*: the SOP class is in the {{pagelink: TD, text: minimal set of supported SOP classes, anchor: SupportedSOPClasses}}, so the PHR displays the instances.
  - *Display (PDF)*: the PHR displays the Encapsulated PDF Storage instance as a PDF document.
  - *Display optional; otherwise message*: the SOP class is not in the minimal set. The PHR may display the instances. If it does not, the series is not displayed completely and the PHR shows a message to the user, as described in requirement 16 of the {{pagelink: FunctioneleEisen, text: functional requirements}}.
- *Series* and *Instances*: the number of series and instances of the SOP class in the study.
- *Frames per instance*: the number of frames in each instance. *n/a* means that the instances contain no pixel data, such as PDF documents, structured reports and presentation states.
- *Transfer syntax*: the transfer syntax of the DICOM files.

## Important notes
- Various identifiers, such as the Study Instance UID, Accession Number and `DocumentReference.masterIdentifier`, are dummy/mocked values and may not reference any actual data. While testing, these should be adjusted as needed to fit the testing scenarios for the source system which is subject to the test.
- The `.content.attachment.url` in the DocumentReference resources for images points to an example URL. It is expected that this is replaced with a real URL (e.g. to a PACS) so that actual DICOM JSON metadata and images can be retrieved.
- Any referenced reports are example PDFs provided in Binary format. Instead, these may be changed as needed to reference PDFs or reports from the source system which is subject to the test.

## Disclaimer
The FHIR resources and DICOM files are for testing purposes only and may not be entirely correct.