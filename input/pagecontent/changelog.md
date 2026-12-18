All significant changes to this FHIR implementation guide will be documented on this page.  

### v2.0.2 (unreleased)

### STU 2.0.1 (2026-12-18)

#### Changed / Updated
* Remove the STU Note box from the home pages
* Corrects the version information of the earlier versions on fhir.ch

### STU 2 (2026-12-18)

#### Changed / Updated
* Update dependencies: CH Core 7.0.0-ballot -> 7.0.0, CH Term 3.4.x -> 3.5.x, hl7.terminology.r4 7.1.0 -> 7.5.0
* Set the status of all value sets and of the code systems IVR and IVR-sct-supplement from `draft` to `active`
* [#50](https://github.com/hl7ch/ch-ems/issues/50): Clarify the mustSupport definition: an element may only be omitted if it has a minimum cardinality of 0
* [#74](https://github.com/hl7ch/ch-ems/issues/74): Fix typo in IVR code for "Stridor rechts" (`100076` → `1000076`)
* [#71](https://github.com/hl7ch/ch-ems/issues/71), [#72](https://github.com/hl7ch/ch-ems/issues/72): Use English only for the short descriptions in the StructureDefinitions (profiles and logical model); multilingual descriptions listing all languages (e.g. Composition section titles) are kept
* [#53](https://github.com/hl7ch/ch-ems/issues/53): Fix typos in the German and French index and use case pages
* [#54](https://github.com/hl7ch/ch-ems/issues/54): Use PLS number CHAA349 consistently for the unknown patient in use case 2 (French page and example Patient 2-PatientUnbekannt)
* [#55](https://github.com/hl7ch/ch-ems/issues/55): Rename extension `ch-ems-ext-performer` to `ch-ems-ext-performer-qualification` (slice `performerQualification` in CH EMS Procedure: Pretreatment) and describe it in more detail, to distinguish it from `Procedure.performer`
* [#86](https://github.com/hl7ch/ch-ems/issues/86): Fix typo in SNOMED CT code for work accident in IVR-VS-event (`7542004` → `17542004`)
* [#59](https://github.com/hl7ch/ch-ems/issues/59): Remove the `contained` aggregation constraint on `ServiceRequest.requester` (and the mustSupport flag on `ServiceRequest.contained`) in CH EMS ServiceRequest: the requesting organization can be contained or a separate entry in the document Bundle
* [#51](https://github.com/hl7ch/ch-ems/issues/51): Remove the hand-written narratives of the Model Maps, so the IG Publisher (3.0.1 or later) generates them with the element types instead of `todo`
* [#63](https://github.com/hl7ch/ch-ems/issues/63): Remove the statements on EPR conformance from the use case examples, as the patient of use case 1 contains the AHVN13, which must not be stored in the EPR
* [#73](https://github.com/hl7ch/ch-ems/issues/73): Declare the base profile CH EMS Observation (Base) as abstract, it is not intended to be instantiated directly
* [#58](https://github.com/hl7ch/ch-ems/issues/58): Use the German display for ICD-10-GM I21.0 in example 1-Diagnose, so the de-CH example Bundles validate without errors
* [#65](https://github.com/hl7ch/ch-ems/issues/65): Fix invalid concept translations: AVPU `P` (de-CH), 3-lead ECG `1000139` (it-CH), death of unknown cause (it-CH) and the language tags of tachycardia (it-CH) and hospital (fr-CH)
* [#66](https://github.com/hl7ch/ch-ems/issues/66): Add IVR code `NACA-V` for NACA V "akute Lebensgefahr" and use it in IVR-VS-NACA instead of `V`, which keeps only its AVPU meaning "Reaktion nur bei lauter Ansprache"
* [#66](https://github.com/hl7ch/ch-ems/issues/66): Remove the duplicate IVR code `100005` "no information"; IVR-VS-event uses `1000058` instead
* [#64](https://github.com/hl7ch/ch-ems/issues/64): The destination of the mission is mandatory: `mission.destination` is 1..1 in the logical model, and `Encounter.hospitalization` is 1.. in CH EMS Encounter, as `hospitalization.destination` was only required if `hospitalization` was present
* [#67](https://github.com/hl7ch/ch-ems/issues/67): Remove the dubious usage of `Identifier.assigner` for the team reference in CH EMS Practitioner (`identifier[GLN].assigner`); the team is now represented by `PractitionerRole.organization` (Model Map EmsMission2Fhir and examples)
* [#69](https://github.com/hl7ch/ch-ems/issues/69): Align the German, French and Italian designations of all SNOMED CT concepts in the value sets with the SNOMED CT Swiss Extension and its translation guidelines (case, gender forms, typos, wrong language tags, missing designations). Terms missing in the Swiss Extension are listed as proposals for eHealth Suisse in `ballots/2.0.0_STU2-snomedct-translations.md`
* [#69](https://github.com/hl7ch/ch-ems/issues/69): Fix typos and wrong terms in the IVR code system and the value sets using it (e.g. `1000072` "Vollschutzanzug", `1000086` "Vakuummatratze", `1000106` "Knieknick", German term of `P`), the French and Italian terms of `1000084` layperson ("Témoin") and `1000097` principal ("Mandant" / "Mandante"), and the frostbite grades `1000143`–`1000146` ("Erfrierung", "gelure", "congelamento"). The German, French and Italian designations of the IVR code system follow the case rules of the SNOMED CT translation guidelines: German terms start with a capital, French and Italian terms with a lowercase letter, except acronyms and product names. The displays of the IVR code system (English, some German) start with a capital, also in the value sets and examples. The codes are unchanged
* [#56](https://github.com/hl7ch/ch-ems/issues/56): Add the incident number assigned by the originating dispatch centre (`mission.incident` in the logical model, slice `Encounter.identifier:incidentNumber` with the new IVR code `IN` in CH EMS Encounter), so the patients of one incident can be tracked across missions and organisations. The mission number becomes `mission.mission` with `number` and `issuingOrganisation`; the GLN of the issuing dispatch centre is `Identifier.assigner.identifier` of both identifiers, and `Identifier.system` is optional. The incident number is also described in use case 2
* [#75](https://github.com/hl7ch/ch-ems/issues/75): Add the value set IVR-VS-diagnosis with the IVR diagnoses (123 diagnoses: 85 SNOMED CT concepts and 38 IVR codes) and the value set IVR-VS-bodyRegion with the body regions of the IVR diagnosis list (25 regions: 23 SNOMED CT body structures and 2 IVR codes); new IVR codes in the range `1000200`–`1000242` for the diagnoses and body regions without a matching SNOMED CT concept; both value sets carry a note that some terms still need to be verified with the IVR
* [#75](https://github.com/hl7ch/ch-ems/issues/75): CH EMS Observation: Diagnosis: bind the diagnosis (`value[x]`) to IVR-VS-diagnosis, in parallel to the ICD-10 code, and add the body region of an injury as `bodySite`, bound to IVR-VS-bodyRegion, with the side of the body as extension `ch-ems-ext-laterality`; the logical model (`diagnosis.ivrDiagnosis`, `diagnosis.bodyRegion`, `diagnosis.laterality`), the Model Map EmsDiagnosis2Fhir and the examples are extended accordingly
* [#70](https://github.com/hl7ch/ch-ems/issues/70): Remove the German, French and Italian designations from the value sets. The translations of the IVR codes are in the IVR code system; the translations of the SNOMED CT concepts are the terms of the SNOMED CT Swiss Edition, and the terms that it does not provide (yet) are in the new code system supplement IVR-sct-supplement, which the value sets reference. A SNOMED CT concept now has the same translation in all value sets: the value-set-specific wording of `260389003` (GCS), `260413007` (pre-treatment), `74964007` (role, disinfection) and `62315008` (diarrhoea) is replaced by the general term
* Fix QA errors raised by IG Publisher 3:
  * Logical model: elements with sub-elements are now `BackboneElement` instead of `HumanName`, `Address` or `CodeableConcept` (paths unchanged); qualifiers of coded elements are now siblings (`mission.urgencyAdequacy`, `findings.circulation.bloodPressure.bodySite`, `findings.disability.fast.faceLaterality`, `findings.disability.fast.armLaterality`), Model Maps updated accordingly
  * Examples: unique titles for the Composition examples and correct heading levels in the narrative

### v2.0.0-ballot (2026-06-10)

First version 

published as an HL7.ch STU ballot.

#### Open Issues 

See also open issues on [GitHub](https://github.com/hl7ch/ch-ems/issues).

#### Added
* [#2](https://github.com/hl7ch/ch-ems/issues/2): Include 'Propose a change' link in the footer
* [#20](https://github.com/hl7ch/ch-ems/issues/20): Integration of medical data 
   * Composition.section:anamnesis.entry:allergyIntolerance -> 0..* CH EMS AllergyIntolerance
   * Composition.section:anamnesis.entry:medicationStatement -> 0..* CH EMS MedicationStatement
   * Composition.section:procedures.entry:medicationAdministration -> 0..* CH EMS MedicationAdministration
* Add SCT#5558000 'Working diagnosis' to VS IVR Diagnosis Type   
* Introduction of the concept must support (incl. adding the data type profiles for CodeableConcept, Coding and Quantity with MS)   
* [#37](https://github.com/hl7ch/ch-ems/issues/37): Add logical model and model maps

#### Changed / Updated
* Updates according the current published version 6.0.0-ballot of CH Core (see also [changelog](https://fhir.ch/ig/ch-core/changelog.html))
   * Change the links to the Swiss terminology implementation guide because of its renaming from CH EPR Term to CH Term
   * Remove outdated (CDA) extensions: http://fhir.ch/ig/ch-core/StructureDefinition/ch-ext-epr-setid, http://fhir.ch/ig/ch-core/StructureDefinition/ch-ext-epr-versionnumber
   * Change the value for AHVN13 in example 1-ThomasMueller, because CH Core integrated a check on it
   * Update license and copyright like other Swiss IGs (see [here](https://github.com/hl7ch/ch-core/issues/226)) from 'CC-BY-SA-4.0' to 'CC0-1.0'
   * Include automatic generated sections IP Statements, Cross Version Analysis, Dependency Table, Globals Table on Home
   * Use new introduced CH Core ServiceRequest as parent profile for CH EMS ServiceRequest
   * Define slice Encounter.identifier:missionNumber because underlying profile already sliced this element and add code 'MN' (Einsatznummer) to IVR Code System to be able to define the required identifier type
   * [#35](https://github.com/hl7ch/ch-ems/issues/35): Remove previously requested name element in the example for CH EMS Location: Ambulance
* Change outdated discriminator type 'pattern' to 'value'
* [#3](https://github.com/hl7ch/ch-ems/issues/3): Remove fixed display values
* [#4](https://github.com/hl7ch/ch-ems/issues/4): Remove 'Profile' from profile title
* [#5](https://github.com/hl7ch/ch-ems/issues/5): Usage of URL instead of OID for IVR CodeSystem
* [#10](https://github.com/hl7ch/ch-ems/issues/10): Update intro text: date of birth is also required for an EPR document
* [#9](https://github.com/hl7ch/ch-ems/issues/9): Update use cases ([DE](usecase-german.html)/[FR](usecase-french.html))
   * Text links to resources contained in the document (Bundle)
   * Rename persons for simpler understanding (Hans Beispiel -> Hans Transportsanitäter; Hans Notarzt -> Pierre Urgentiste; Hans Spezialarzt -> Claude Spitalarzt; Peter & Erika Muster -> Thomas & Erika Müller)
   * Use the same personal names for DE and FR so that it matches the contents of the resources
   * Adjust times according to the use case 
   * Consequent use of the terms primary ans secondary mission
   * Some clarifications in the story board
   * Update of the process images
* [#11](https://github.com/hl7ch/ch-ems/issues/11): Add involved participant slice with relationship code 'thirdParty'
* [#24](https://github.com/hl7ch/ch-ems/issues/24): Add slices for all Bundle.entry
   * Add a CH EMS Observation base profile with all common observation requirements defined
   * Add a CH EMS Procedure base profile with all common procedure requirements defined (rename former CH EMS Procedure to CH EMS Procedure: Pretreatment)
* [#18](https://github.com/hl7ch/ch-ems/issues/18): Add value set binding to profiles/elements 
   * Add CH EMS Observation: Death Manner
   * Add CH EMS Procedures: Precautions Infection, Transportation, Wound Treatment
   * Add CH EMS Location: Ambulance (rename former CH EMS Location to CH EMS Location: Location and Destination)
   * Add CH EMS Device
   * Add CH EMS Extensions: Urgency Adequate, Emergency Doctor System, Valuables Patient, Identification, Disinfection, Violence, Owner
* [#19](https://github.com/hl7ch/ch-ems/issues/19): Include all ABCDE sections in section findings and procedures
   * Add CH EMS Observations: Breathing, Heat Exposure, Cold Exposure, Heart Rate, Blood Pressure, Pupil Shape, Pupil Size
   * Add a CH EMS Procedure base profile with all common procedure requirements defined
   * Rename CH EMS Procedure to CH EMS Procedure: Pretreatment
   * Add CH EMS Procedures: Airways, Breathing
* [#33](https://github.com/hl7ch/ch-ems/issues/33): Add structured data to the use case 1 example
* [#15](https://github.com/hl7ch/ch-ems/issues/15): Include the new elements in the illustration of the FHIR document
* [#17](https://github.com/hl7ch/ch-ems/issues/17): Update metadata of value sets, incl. changes in titles and descriptions
* [#21](https://github.com/hl7ch/ch-ems/issues/21): Value set content update
   * [#22](https://github.com/hl7ch/ch-ems/issues/22): Add new codes (arrival time emergency doctor, pick-up time emergency doctor) in [IVR valueset role mission time](ValueSet-IVR-VS-missionTimeRole.html) (and IVR Code System)
   * [#36](https://github.com/hl7ch/ch-ems/issues/36): Use Swiss VS for Allergies (remove VS IVR Allergy)
   * [#8](https://github.com/hl7ch/ch-ems/issues/8): Change inactive codes for 'left' and 'right', add VS Laterality   
   * [#7](https://github.com/hl7ch/ch-ems/issues/7): Change inactive code for 'yellow'
   * [#28](https://github.com/hl7ch/ch-ems/issues/28): Change inactive codes for 'Traffic accident' and 'Otalgia'
   * [#12](https://github.com/hl7ch/ch-ems/issues/12): Add ICD-10 slice with fixed code system value

#### Fixed
* [40](https://github.com/hl7ch/ch-ems/issues/40): Use http://fhir.de/CodeSystem/bfarm/icd-10-gm for icd-10-gm
* [42](https://github.com/hl7ch/ch-ems/issues/42): Clean Error in ConceptMaps
* Replace ci-build links with links to stable version
* [#27](https://github.com/hl7ch/ch-ems/issues/27): Add [expansion-parameter](https://build.fhir.org/codesystem-guide-parameter-code.html#:~:text=expansion%2Dparameter,as%20SNOMED%20CT) for the usage of SNOMED CT Swiss Extension
* [#39](https://github.com/hl7ch/ch-ems/issues/39): Add [pin-canonicals](http://build.fhir.org/ig/FHIR/fhir-tools-ig/branches/master/CodeSystem-ig-parameters.html#:~:text=for%20further%20information-,pin%2Dcanonicals,-Pin%20Canonical%20Versions) parameter to define the handling of unversioned canonical references
* [#38](https://github.com/hl7ch/ch-ems/issues/38): Replace deprecated extension ordinalValue

### v1.9.0 (2020-08-25)
Initial published version.    
_[eCH-0207 v2.0.0](https://www.ech.ch/de/ech/ech-0207/2.0.0) (2021-03-02) is based on this version._
