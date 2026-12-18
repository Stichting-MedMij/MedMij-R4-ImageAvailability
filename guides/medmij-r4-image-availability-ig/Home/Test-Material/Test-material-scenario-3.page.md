# Scenario 3

This scenario tests a patient with minimal demographic data (no first names, gender unknown) and one study with an image but no report.

## Patient data

| Scenario 3 | |
| --- | --- |
| NameInformation.FirstNames | |
| NameInformation.Initials | |
| NameInformation.LastName.Prefix | de |
| NameInformation.LastName.LastName | Graaff |
| PatientIdentificationNumber | 120871737 |
| DateOfBirth | 01-01-2008 |
| Gender | Onbekend |

## Study data

| Scenario 3.1 | |
| --- | --- |
| ProcedureStartDate | 03-03-2020 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor') |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 6010754 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Stichting Spaarne Gasthuis |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation.FirstNames | |
| Performer.HealthProfessional.NameInformation.Initials | |
| Performer.HealthProfessional.NameInformation.LastName.Prefix | |
| Performer.HealthProfessional.NameInformation.LastName.LastName | Pieterssen |
| Performer.HealthProfessional.Specialty | Orthopedisch chirurg (code '01.032' from code system 'Role Code NL Zorgverlenertypen') |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.225370106192817013781822914585593250010 |
| ImageInformation.ImageDateTime | 03-03-2020 12:00 |
| ImageInformation.ImageTitle | MRI van linker bovenbeen |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.826.0.1.3680043.8.498.90783674708684117220863480423356599801/series/2.25.293465249639799179250315041314515880819/instances/2.25.225370106192817013781822914585593250010</span> |
| ImageInformation.Modality | Other Modality (code 'OT' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | RAD-20250212-47092 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 6010754 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Stichting Spaarne Gasthuis |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | Radiologie (code '0362' from code system 'Vektis AGB medische specialismen') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.826.0.1.3680043.8.498.90783674708684117220863480423356599801 |

**DICOM content of scenario 3.1**

The KOS object of this study references 1 series with 1 instance in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| Secondary Capture Image Storage | 1.2.840.10008.5.1.4.1.1.7 | Display | 1 | 1 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |