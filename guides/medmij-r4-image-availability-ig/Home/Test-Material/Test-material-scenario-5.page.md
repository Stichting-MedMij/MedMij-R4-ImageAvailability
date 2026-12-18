# Scenario 5

This scenario tests studies from clinical practice with a wide range of SOP classes, both within and outside the minimal set of supported SOP classes.

## Patient data

| Scenario 5 | |
| --- | --- |
| NameInformation.FirstNames | |
| NameInformation.Initials | B. |
| NameInformation.LastName.Prefix | |
| NameInformation.LastName.LastName | XXX-Aansluittest-B |
| PatientIdentificationNumber | 999990019 |
| DateOfBirth | 02-02-1950 |
| Gender | Vrouw |

## Study data

| Scenario 5.1 | |
| --- | --- |
| ProcedureStartDate | 22-08-2024 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor') |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | Janssen |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.98685467489423581429980749441050035880 |
| ImageInformation.ImageDateTime | 22-08-2024 16:45:42 |
| ImageInformation.ImageTitle | MedMij PGO test CT |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.3.12.2.1107.5.1.7.130290.30000024082216430327200000003/series/2.25.62435657674771067210271088065092768055/instances/2.25.98685467489423581429980749441050035880</span> |
| ImageInformation.Modality | Computed Tomography (code 'CT' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | EXT-14117 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.3.12.2.1107.5.1.7.130290.30000024082216430327200000003 |

**DICOM content of scenario 5.1**

The KOS object of this study references 2 series with 223 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| CT Image Storage | 1.2.840.10008.5.1.4.1.1.2 | Display | 2 | 223 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.2 | |
| --- | --- |
| ProcedureStartDate | 17-01-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor') |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | Janssen |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.98689969643066273416183602755420758806 |
| ImageInformation.ImageDateTime | 17-01-2025 08:44:35 |
| ImageInformation.ImageTitle | MedMij PGO CT |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.3.12.2.1107.5.1.7.130290.30000025011708292397300000003/series/2.25.155401871976277323518300317632862814864/instances/2.25.98689969643066273416183602755420758806</span> |
| ImageInformation.Modality | Computed Tomography (code 'CT' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | EXT-14114 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.3.12.2.1107.5.1.7.130290.30000025011708292397300000003 |

**DICOM content of scenario 5.2**

The KOS object of this study references 2 series with 73 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| CT Image Storage | 1.2.840.10008.5.1.4.1.1.2 | Display | 1 | 72 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Secondary Capture Image Storage | 1.2.840.10008.5.1.4.1.1.7 | Display | 1 | 1 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.3 | |
| --- | --- |
| ProcedureStartDate | 25-02-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor'): CR Bekken + heup(en) |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | v.d. Berg |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.5736788717031364046150233872058022718 |
| ImageInformation.ImageDateTime | 25-02-2025 13:53 |
| ImageInformation.ImageTitle | CR CWK MedMij |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.752.24.7.3059655634.36522/series/2.25.327109396484713206896779734146872144676/instances/2.25.5736788717031364046150233872058022718</span> |
| ImageInformation.Modality | Other Modality (code 'OT' from code system 'DICOM Controlled Terminology Definitions') <br/> Computed Radiography (code 'CR' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | cc9008c2-8a08-457e-a928-c42d43b1efb7 |
| ReportInformation.ReportDateTime | 25-02-2025 14:07 |
| ReportInformation.ReportTitle | CR CWK MedMij |
| ReportInformation.Report | Binary/ImageAvailability-Binary-Report-5-3 |
| AccessionNumberInformation.AccessionNumber | 5003249215 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.752.24.7.3059655634.36522 |

**DICOM content of scenario 5.3**

The KOS object of this study references 6 series with 6 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| Encapsulated PDF Storage | 1.2.840.10008.5.1.4.1.1.104.1 | Display (PDF) | 1 | 1 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Secondary Capture Image Storage | 1.2.840.10008.5.1.4.1.1.7 | Display | 2 | 2 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Computed Radiography Image Storage | 1.2.840.10008.5.1.4.1.1.1 | Display | 2 | 2 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| X-Ray Radiation Dose SR Storage | 1.2.840.10008.5.1.4.1.1.88.67 | Display optional; otherwise message | 1 | 1 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.4 | |
| --- | --- |
| ProcedureStartDate | 02-09-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor'): CR THORAX |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Amsterdam UMC |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | Bart Bakker |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.150606558103072029784566806744418491720 |
| ImageInformation.ImageDateTime | 02-09-2025 08:36 |
| ImageInformation.ImageTitle | CR Thorax |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.40.0.13.1.309496748046569320805636965993460666632/series/2.25.195433058229186809480367734543916316743/instances/2.25.150606558103072029784566806744418491720</span> |
| ImageInformation.Modality | Digital Radiography (code 'DX' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | AGFA00000173699 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Amsterdam UMC |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.40.0.13.1.309496748046569320805636965993460666632 |

**DICOM content of scenario 5.4**

The KOS object of this study references 5 series with 5 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| Digital X-Ray Image Storage – For Presentation | 1.2.840.10008.5.1.4.1.1.1.1 | Display | 4 | 4 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Encapsulated PDF Storage | 1.2.840.10008.5.1.4.1.1.104.1 | Display (PDF) | 1 | 1 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.5 | |
| --- | --- |
| ProcedureStartDate | 14-04-2017 |
| ProcedureEndDate | |
| ProcedureType | gastroscopie (code '386831001' from code system 'SNOMED CT') |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | Thomas Hugo Willems |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.150599066413166673819115182759068623778 |
| ImageInformation.ImageDateTime | 14-04-2017 17:54:20 |
| ImageInformation.ImageTitle | ENDOSCOPIE-KAMER 5 |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.276.0.50.10201000171.1821207.15297928.15756/series/2.25.828214698350840955484898921792912694/instances/2.25.150599066413166673819115182759068623778</span> |
| ImageInformation.Modality | Endoscopy (code 'ES' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | V-24031 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.276.0.50.10201000171.1821207.15297928.15756 |

**DICOM content of scenario 5.5**

The KOS object of this study references 1 series with 6 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| VL Endoscopic Image Storage | 1.2.840.10008.5.1.4.1.1.77.1.1 | Display | 1 | 6 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.6 | |
| --- | --- |
| ProcedureStartDate | 04-11-2022 |
| ProcedureEndDate | |
| ProcedureType | orthopantomografie (code '89846007' from code system 'SNOMED CT') |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Amsterdam UMC |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | dr. El Hasnaoui |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.299189956795323170040878896967724638182 |
| ImageInformation.ImageDateTime | 04-11-2022 10:27 |
| ImageInformation.ImageTitle | MKA OPG |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.840.114350.2.408.2.798268.2.195735974.1/series/2.25.323702012275538077411012975373843146745/instances/2.25.299189956795323170040878896967724638182</span> |
| ImageInformation.Modality | Computed Radiography (code 'CR' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | AGFA00000173980 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Amsterdam UMC |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.840.114350.2.408.2.798268.2.195735974.1 |

**DICOM content of scenario 5.6**

The KOS object of this study references 1 series with 1 instance in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| Digital X-Ray Image Storage – For Presentation | 1.2.840.10008.5.1.4.1.1.1.1 | Display | 1 | 1 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.7 | |
| --- | --- |
| ProcedureStartDate | 05-02-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor') |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Amsterdam UMC |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | Prof. Smit |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.248079036533563831387504106862601127541 |
| ImageInformation.ImageDateTime | 05-02-2025 10:56 |
| ImageInformation.ImageTitle | HARTKATHERISATIE PROCEDURE |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.40.0.13.1.69733758576694720070492648219173934289/series/2.25.242760769491036901522158779432493781289/instances/2.25.248079036533563831387504106862601127541</span> |
| ImageInformation.Modality | X-Ray Angiography (code 'XA' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | AGFA00000161857 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Amsterdam UMC |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.40.0.13.1.69733758576694720070492648219173934289 |

**DICOM content of scenario 5.7**

The KOS object of this study references 27 series with 27 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| X-Ray Angiographic Image Storage | 1.2.840.10008.5.1.4.1.1.12.1 | Display | 26 | 26 | 1 to 58 (differs per instance) | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| X-Ray Radiation Dose SR Storage | 1.2.840.10008.5.1.4.1.1.88.67 | Display optional; otherwise message | 1 | 1 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.8 | |
| --- | --- |
| ProcedureStartDate | 05-02-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor'): CT van thorax |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Amsterdam UMC |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | Bart Bakker |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.220898900706959638015881319843209781157 |
| ImageInformation.ImageDateTime | 05-02-2025 11:00 |
| ImageInformation.ImageTitle | CT THORAX ZONDER CONTRAST |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.40.0.13.1.138837531083422306522668993373321653689/series/2.25.270619276528496920951032352575495403911/instances/2.25.220898900706959638015881319843209781157</span> |
| ImageInformation.Modality | Computed Tomography (code 'CT' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | AGFA00000161858 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Amsterdam UMC |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.40.0.13.1.138837531083422306522668993373321653689 |

**DICOM content of scenario 5.8**

The KOS object of this study references 8 series with 1242 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| CT Image Storage | 1.2.840.10008.5.1.4.1.1.2 | Display | 8 | 1242 | 1 <br/> 1 instance without pixel data | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.9 | |
| --- | --- |
| ProcedureStartDate | 05-02-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor'): echografie van thorax |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Amsterdam UMC |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | Prof. Smit |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.233721447186178566629253945530832235048 |
| ImageInformation.ImageDateTime | 05-02-2025 11:04 |
| ImageInformation.ImageTitle | TTE - TRANSTHORACALE ECHO |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.40.0.13.1.178957074549929243218633389655900449143/series/2.25.133607736876396318990498262516943986643/instances/2.25.233721447186178566629253945530832235048</span> |
| ImageInformation.Modality | Ultrasound (code 'US' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | AGFA00000161860 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Amsterdam UMC |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.40.0.13.1.178957074549929243218633389655900449143 |

**DICOM content of scenario 5.9**

The KOS object of this study references 3 series with 12 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| Ultrasound Image Storage | 1.2.840.10008.5.1.4.1.1.6.1 | Display | 1 | 10 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Ultrasound Multi-frame Image Storage | 1.2.840.10008.5.1.4.1.1.3.1 | Display | 1 | 1 | 52 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Comprehensive SR Storage | 1.2.840.10008.5.1.4.1.1.88.33 | Display optional; otherwise message | 1 | 1 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.10 | |
| --- | --- |
| ProcedureStartDate | 02-09-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor'): MG MAMMOGRAFIE |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Amsterdam UMC |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | N. Visser |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.95966818745833947741618595219711037190 |
| ImageInformation.ImageDateTime | 02-09-2025 15:50 |
| ImageInformation.ImageTitle | MG MAMMOGRAFIE |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.40.0.13.1.122947418999141105980865839639187651261/series/2.25.323146501594166118692321542834534350905/instances/2.25.95966818745833947741618595219711037190</span> |
| ImageInformation.Modality | Mammography (code 'MG' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | AGFA00000173698 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Amsterdam UMC |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.40.0.13.1.122947418999141105980865839639187651261 |

**DICOM content of scenario 5.10**

The KOS object of this study references 10 series with 10 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| Digital Mammography X-Ray Image Storage – For Presentation | 1.2.840.10008.5.1.4.1.1.1.2 | Display | 8 | 8 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Encapsulated PDF Storage | 1.2.840.10008.5.1.4.1.1.104.1 | Display (PDF) | 1 | 1 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| X-Ray Radiation Dose SR Storage | 1.2.840.10008.5.1.4.1.1.88.67 | Display optional; otherwise message | 1 | 1 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.11 | |
| --- | --- |
| ProcedureStartDate | 02-09-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor') |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Amsterdam UMC |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | R.J. de Wit |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.307449147627356852524957366186549952381 |
| ImageInformation.ImageDateTime | 02-09-2025 08:02 |
| ImageInformation.ImageTitle | MRI WERVELKOLOM |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.40.0.13.1.68247088999053756731944807439344102682/series/2.25.190154591464996163805893070239744947839/instances/2.25.307449147627356852524957366186549952381</span> |
| ImageInformation.Modality | Magnetic Resonance (code 'MR' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | AGFA00000173701 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Amsterdam UMC |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.40.0.13.1.68247088999053756731944807439344102682 |

**DICOM content of scenario 5.11**

The KOS object of this study references 10 series with 151 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| MR Image Storage | 1.2.840.10008.5.1.4.1.1.4 | Display | 10 | 151 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.12 | |
| --- | --- |
| ProcedureStartDate | 11-09-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor') |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Amsterdam UMC |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | Prof. Smit |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.175209346284073273900540986423954919243 |
| ImageInformation.ImageDateTime | 11-09-2025 09:35:30 |
| ImageInformation.ImageTitle | CARDIALE - IMPORT |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/9.25.17032597195948003129503533750762258202/series/2.25.309460615655030623753206898257276436897/instances/2.25.175209346284073273900540986423954919243</span> |
| ImageInformation.Modality | Electrocardiography (code 'ECG' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | AL99250911093530 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Amsterdam UMC |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 9.25.17032597195948003129503533750762258202 |

**DICOM content of scenario 5.12**

The KOS object of this study references 1 series with 1 instance in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| 12-lead ECG Waveform Storage | 1.2.840.10008.5.1.4.1.1.9.1.1 | Display optional; otherwise message | 1 | 1 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.13 | |
| --- | --- |
| ProcedureStartDate | 01-01-2011 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor') |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Amsterdam UMC |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | R.J. de Wit |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.330111262929410421071085714147237434458 |
| ImageInformation.ImageDateTime | 01-01-2011 14:06:06 |
| ImageInformation.ImageTitle | dS Knee 16ch, T1W, 3D Wats, PDW, PDW SPAIR |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.3.46.670589.11.1.5.0.6560.2011072814060507000/series/2.25.161282779865325765090434193997200815530/instances/2.25.330111262929410421071085714147237434458</span> |
| ImageInformation.Modality | Magnetic Resonance (code 'MR' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | JUGFIKYUGJ |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Amsterdam UMC |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.3.46.670589.11.1.5.0.6560.2011072814060507000 |

**DICOM content of scenario 5.13**

The KOS object of this study references 24 series with 30 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| Enhanced MR Image Storage | 1.2.840.10008.5.1.4.1.1.4.1 | Display | 6 | 6 | 24, 24, 24, 24, 24, 60 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Raw Data Storage | 1.2.840.10008.5.1.4.1.1.66 | Display optional; otherwise message | 18 | 18 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Grayscale Softcopy Presentation State Storage | 1.2.840.10008.5.1.4.1.1.11.1 | Display optional; otherwise message | 6 | 6 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.14 | |
| --- | --- |
| ProcedureStartDate | 19-12-2006 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor') |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Amsterdam UMC |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.8155354506839150953620648368106652370 |
| ImageInformation.ImageDateTime | 19-12-2006 11:11:54 |
| ImageInformation.ImageTitle | |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.3.6.1.4.1.5962.1.2.10.1166562673.14401/series/2.25.74124144285881267481009363901553308280/instances/2.25.8155354506839150953620648368106652370</span> |
| ImageInformation.Modality | Computed Tomography (code 'CT' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | 0010 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Amsterdam UMC |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.3.6.1.4.1.5962.1.2.10.1166562673.14401 |

**DICOM content of scenario 5.14**

The KOS object of this study references 1 series with 3 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| Enhanced CT Image Storage | 1.2.840.10008.5.1.4.1.1.2.1 | Display | 1 | 3 | 2 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.15 | |
| --- | --- |
| ProcedureStartDate | 22-09-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor'): MG Mammadiagnostiek poli controle |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | M. Vermeulen |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.116761086889095445112420115394215297755 |
| ImageInformation.ImageDateTime | 22-09-2025 14:08 |
| ImageInformation.ImageTitle | MG Mammadiagnostiek poli nieuw |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.752.24.7.3059655634.38679/series/2.25.64610254706112505877700170291725645778/instances/2.25.116761086889095445112420115394215297755</span> |
| ImageInformation.Modality | Mammography (code 'MG' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | 5003464504 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.752.24.7.3059655634.38679 |

**DICOM content of scenario 5.15**

The KOS object of this study references 8 series with 8 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| Digital Mammography X-Ray Image Storage – For Presentation | 1.2.840.10008.5.1.4.1.1.1.2 | Display | 4 | 4 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Breast Tomosynthesis Image Storage | 1.2.840.10008.5.1.4.1.1.13.1.3 | Display optional; otherwise message | 4 | 4 | 49, 51, 52, 55 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.16 | |
| --- | --- |
| ProcedureStartDate | 22-09-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor'): RF Slikfoto's |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | De Groot |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.294345119309672963947070671061734905689 |
| ImageInformation.ImageDateTime | 22-09-2025 14:13 |
| ImageInformation.ImageTitle | RF Slikfoto's |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.752.24.7.3059655634.38682/series/2.25.109803258301112139902786026585121598428/instances/2.25.294345119309672963947070671061734905689</span> |
| ImageInformation.Modality | Radiofluoroscopy (code 'RF' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | 5003464515 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.752.24.7.3059655634.38682 |

**DICOM content of scenario 5.16**

The KOS object of this study references 11 series with 11 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| X-Ray Radiofluoroscopic Image Storage | 1.2.840.10008.5.1.4.1.1.12.2 | Display | 11 | 11 | 1, 1, 50, 50, 50, 86, 93, 100, 290, 319, 371 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.17 | |
| --- | --- |
| ProcedureStartDate | 22-09-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor'): MRI Kleine bekken |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | Drs. Peters |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.337427242843909492698887129236242906414 |
| ImageInformation.ImageDateTime | 22-09-2025 14:11 |
| ImageInformation.ImageTitle | MRI Kleine bekken |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.752.24.7.3059655634.38681/series/2.25.53816663829293364096282132029358647592/instances/2.25.337427242843909492698887129236242906414</span> |
| ImageInformation.Modality | Magnetic Resonance (code 'MR' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | 5003464511 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.752.24.7.3059655634.38681 |

**DICOM content of scenario 5.17**

The KOS object of this study references 9 series with 387 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| MR Image Storage | 1.2.840.10008.5.1.4.1.1.4 | Display | 9 | 387 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.18 | |
| --- | --- |
| ProcedureStartDate | 22-09-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor'): CR Pols links |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.NameInformation | v.d. Berg |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.110504336777711299355968964491341709663 |
| ImageInformation.ImageDateTime | 22-09-2025 14:06 |
| ImageInformation.ImageTitle | CR Pols links |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.752.24.7.3059655634.38678/series/2.25.230575252117478056186092211520176569618/instances/2.25.110504336777711299355968964491341709663</span> |
| ImageInformation.Modality | Computed Radiography (code 'CR' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | 5003464501 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06011009 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Catharina Ziekenhuis Eindhoven |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Algemeen ziekenhuis (code 'V6' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.752.24.7.3059655634.38678 |

**DICOM content of scenario 5.18**

The KOS object of this study references 3 series with 4 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| Computed Radiography Image Storage | 1.2.840.10008.5.1.4.1.1.1 | Display | 2 | 2 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Secondary Capture Image Storage | 1.2.840.10008.5.1.4.1.1.7 | Display | 1 | 2 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.19 | |
| --- | --- |
| ProcedureStartDate | 02-09-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor') |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Amsterdam UMC |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.234021917970851461164617206999255728356 |
| ImageInformation.ImageDateTime | 02-09-2025 08:07:00 |
| ImageInformation.ImageTitle | REVA BEWEGINGSLAB INSPANNINGSTEST RAPPORT |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/1.2.40.0.13.1.36321563540218036552979854024549596684/series/2.25.166828643325596231880745342925117718422/instances/2.25.234021917970851461164617206999255728356</span> |
| ImageInformation.Modality | Structured Report Document  (code 'SR' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | AGFA00000173700 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Amsterdam UMC |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 1.2.40.0.13.1.36321563540218036552979854024549596684 |

**DICOM content of scenario 5.19**

The KOS object of this study references 1 series with 1 instance in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| Encapsulated PDF Storage | 1.2.840.10008.5.1.4.1.1.104.1 | Display (PDF) | 1 | 1 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.20 | |
| --- | --- |
| ProcedureStartDate | 15-05-2026 |
| ProcedureEndDate | |
| ProcedureType | Echografie ter bepaling geschatte datum partus (code '133601000146101' from code system 'SNOMED CT') |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 08990001 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Echopraktijk Kijk Eens |
| Location.HealthcareProvider.DepartmentSpecialty | Obstetrics and gynecology (code '394585009' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Echocentrum (code 'B2' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.69488063398918807958724432900532941136 |
| ImageInformation.ImageDateTime | 15-05-2026 09:00:00 |
| ImageInformation.ImageTitle | Termijnecho zwangerschap 2 |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/2.25.167179130424371681039462238568520814285/series/2.25.135209974816537904849330783121214138507/instances/2.25.69488063398918807958724432900532941136</span> |
| ImageInformation.Modality | Structured Report Document (code 'SR' from code system 'DICOM Controlled Terminology Definitions') <br/> Ultrasound (code 'US' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | GEUS260515 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 08990001 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Echopraktijk Kijk Eens |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Echocentrum (code 'B2' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 2.25.167179130424371681039462238568520814285 |

**DICOM content of scenario 5.20**

The KOS object of this study references 2 series with 2 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| Ultrasound Image Storage | 1.2.840.10008.5.1.4.1.1.6.1 | Display | 1 | 1 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Basic Text SR Storage | 1.2.840.10008.5.1.4.1.1.88.11 | Display optional; otherwise message | 1 | 1 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.21 | |
| --- | --- |
| ProcedureStartDate | 28-04-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor'): MRI HERSENEN |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Amsterdam UMC |
| Location.HealthcareProvider.DepartmentSpecialty | Radiological specialties (code '394734003' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.16960346950885449587998291088924199478 |
| ImageInformation.ImageDateTime | 28-04-2025 15:42:41 |
| ImageInformation.ImageTitle | MRI HERSENEN |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/2.25.212389737501749939069042831686874818203/series/2.25.88715876498078433645508380949351295425/instances/2.25.16960346950885449587998291088924199478</span> |
| ImageInformation.Modality | Magnetic Resonance (code 'MR' from code system 'DICOM Controlled Terminology Definitions') <br/> Structured Report Document (code 'SR' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | D05250129478127 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Amsterdam UMC |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 2.25.212389737501749939069042831686874818203 |

**DICOM content of scenario 5.21**

The KOS object of this study references 3 series with 3 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| MR Image Storage | 1.2.840.10008.5.1.4.1.1.4 | Display | 1 | 1 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Enhanced SR Storage | 1.2.840.10008.5.1.4.1.1.88.22 | Display optional; otherwise message | 2 | 2 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |

| Scenario 5.22 | |
| --- | --- |
| ProcedureStartDate | 23-04-2025 |
| ProcedureEndDate | |
| ProcedureType | Other (code 'OTH' from code system 'NullFlavor') |
| ProcedureAnatomicalLocation.Location | |
| ProcedureAnatomicalLocation.Laterality | |
| Location.HealthcareProvider.HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| Location.HealthcareProvider.OrganizationName | Amsterdam UMC |
| Location.HealthcareProvider.DepartmentSpecialty | Cardiology (code '394579002' from code system 'SNOMED CT') |
| Location.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| Performer.HealthProfessional.HealthProfessionalIdentificationNumber | |
| Performer.HealthProfessional.NameInformation | |
| Performer.HealthProfessional.Specialty | |
| Performer.HealthProfessional.HealthProfessionalRole | |
| ImageInformation.ImageInformationIdentificationNumber | 2.25.297805794926402858325905399777488847243 |
| ImageInformation.ImageDateTime | 23-04-2025 16:10:36 |
| ImageInformation.ImageTitle | TTE - TRANSTHORACALE ECHO |
| ImageInformation.Images | <span>https://examplepacs.example.com/wado/studies/2.25.85567660352053762094321422786883514562/series/2.25.110957375770285536125961873494651112937/instances/2.25.297805794926402858325905399777488847243</span> |
| ImageInformation.Modality | Structured Report Document (code 'SR' from code system 'DICOM Controlled Terminology Definitions') <br/> Ultrasound (code 'US' from code system 'DICOM Controlled Terminology Definitions') |
| ReportInformation.ReportInformationIdentificationNumber | |
| ReportInformation.ReportDateTime | |
| ReportInformation.ReportTitle | |
| ReportInformation.Report | |
| AccessionNumberInformation.AccessionNumber | D04250415422527 |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider. <br/> HealthcareProviderIdentificationNumber | 06020701 (in identifier system 'AGB-Z') |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationName | Amsterdam UMC |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.DepartmentSpecialty | |
| AccessionNumberInformation.AssigningAuthority.HealthcareProvider.OrganizationType | Universitair Medisch Centrum (code 'V5' from code system 'Role Code NL Zorgaanbiedertypen') |
| StudyInstanceUID | 2.25.85567660352053762094321422786883514562 |

**DICOM content of scenario 5.22**

The KOS object of this study references 2 series with 4 instances in total.

| SOP class | SOP Class UID | Expected PHR behaviour | Series | Instances | Frames per instance | Transfer syntax |
| --- | --- | --- | --- | --- | --- | --- |
| Ultrasound Multi-frame Image Storage | 1.2.840.10008.5.1.4.1.1.3.1 | Display | 1 | 2 | 10 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Ultrasound Image Storage | 1.2.840.10008.5.1.4.1.1.6.1 | Display | 1 | 1 | 1 | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
| Comprehensive SR Storage | 1.2.840.10008.5.1.4.1.1.88.33 | Display optional; otherwise message | 1 | 1 | n/a | Explicit VR Little Endian (1.2.840.10008.1.2.1) |
