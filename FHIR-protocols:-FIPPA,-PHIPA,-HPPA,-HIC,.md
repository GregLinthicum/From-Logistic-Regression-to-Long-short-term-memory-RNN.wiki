### Disclaimer: The [author](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/Greg%20Bobrowski%20Computer%20System%20Analyst.pdf) of notes has experience limited to three years of data flow testing according to CMS protocols and content specifications in the USA. 
[Affordable Care Act](https://www.cms.gov/marketplace/about/affordable-care-act)
***

## FHIR
**FHIR (Fast Healthcare Interoperability Resources)** was created by the standards development organization Health Level 7 **(HL7)** and was introduced in May **2012**.  **FHIR** started as a draft standard with 49 resources, but it has now expanded to 145 resources.
**FHIR** is a set of rules and specifications for exchanging electronic health care data. supports multiple data representation formats:
* JSON: A lightweight, human-readable format.
* XML: A widely used format for structured data.
* RDF (Resource Description Framework): A format for representing information about resources in a graph form.

Documentation Links

* Access the [Canadian HL7 FHIR Baseline Implementation Guide](http://build.fhir.org/ig/HL7-Canada/ca-baseline/branches/master/index.html)
* Access the [Canadian FHIR Baseline Profiles](http://build.fhir.org/ig/HL7-Canada/ca-baseline/branches/master/allartifacts.html)
* Access the [Canadian Baseline Artifact List](http://build.fhir.org/ig/HL7-Canada/ca-baseline/branches/master/artifacts.html)
* Link to [FHIR R4 (v4.0.1)](http://hl7.org/fhir/R4/)
* Access the [GitHub Repository for CA Baseline](https://github.com/HL7-Canada/ca-baseline)

[FHIR implementation challenges in the USA](https://www.caqh.org/news/3-challenges-and-lessons-learned-fhir-implementations)

[FHIR Implementations in Canada](https://infocentral.infoway-inforoute.ca/en/collaboration/wg/fhir-implementations)

[Ontario eReferral HL7® FHIR® Implementation Guide and message definitions](https://simplifier.net/guide/ca-on-eReferral-r4-iguide-v0.10.1/Introduction?version=current)

[eConsult](https://ehealthontario.on.ca/en/standards/ontario-ereferral-implementation-guide-fhir-overview)

**FHIR Artifacts** (sample only)
* MessageDefinition: ServiceRequest Bundle
* MessageDefinition: Task Bundle
* MessageDefinition: Appointment Bundle
* MessageDefinition: Communication Bundle
* StructureDefinition: Bundle Profile
* StructureDefinition: MessageHeader Profile
* StructureDefinition: OperationOutcome Profile
* StructureDefinition: ServiceRequest Profile
* StructureDefinition: Task Profile
* StructureDefinition: Appointment Profile
* StructureDefinition: Communication Profile
* [StructureDefinition:](https://simplifier.net/guide/ca-on-eReferral-r4-iguide-v0.10.1/Patient?version=current) Patient Profile
* StructureDefinition: PractitionerRole Profile
* StructureDefinition: Practitioner Profile
* StructureDefinition: Organization Profile
* StructureDefinition: Location Profile
* StructureDefinition: AllergyIntolerance Profile
* StructureDefinition: Condition Profile
* [StructureDefinition:](https://simplifier.net/guide/ca-on-eReferral-r4-iguide-v0.10.1/Consent?version=current) Consent Profile
* StructureDefinition: DocumentReference Profile
* StructureDefinition: QuestionnaireResponse Profile


[Ontario Patient Summary – HL7® FHIR® Implementation Guide (Release 1)](https://ehealthontario.on.ca/en/standards/ontario-patient-summary-hl7-fhir-implementation-guide-release-1)
* [Business Model](https://simplifier.net/guide/ca-on-ps-r4-iguide/Table-of-Contents/BusinessContext/BusinessModel?version=0.11.0)
* [Conformance Rules](https://simplifier.net/guide/ca-on-ps-r4-iguide/Table-of-Contents/ImplementationGuidance/ConformanceRules?version=0.11.0)
* [Data Consumer Responsibility](https://simplifier.net/guide/ca-on-ps-r4-iguide/Table-of-Contents/ImplementationGuidance/DataConsumerResponsibility?version=0.11.0)
* [Use Cases](https://simplifier.net/guide/ca-on-ps-r4-iguide/Table-of-Contents/BusinessContext/Use-Cases?version=0.11.0)


## SMART on FHIR:
**Substitutable Medical Applications and Reusable Technologies (SMART on FHIR)** takes FHIR to the next level.
* It adds a security layer based on open standards, including OAuth2 and OpenID Connect.
* With SMART on FHIR, applications can access clinical information through a data store, such as an Electronic Health Record (EHR) system.
* Developers can create apps that work across different healthcare organizations, regardless of the specific EHR in use.
* It’s all about making healthcare apps seamless, secure, and interoperable.


## Health Information Custodian (HIC) requirements 
* [Health information custodian](https://www.ontario.ca/laws/statute/04p03?search=Health+Information+Custodian#BK4)

* [Health Information Custodians and Non-Health Information Custodians](https://support.cognisantmd.com/hc/en-us/articles/360020640672-What-is-the-difference-between-Health-Information-Custodians-and-Non-Health-Information-Custodians)


## PHIPA
* [Guide to PHIPA](https://www.ipc.on.ca/wp-content/uploads/Resources/hguide-e.pdf)


## FIPPA
* [Freedom of Information and Protection of Privacy Act (FIPPA)](https://www.ontario.ca/laws/statute/90f31)
* [FIPPA manual](https://www.ontario.ca/document/freedom-information-and-protection-privacy-manual)
* [.. disclosure](https://www.oic-ci.gc.ca/en/information-commissioners-guidance/exemption-disclosure-personal-information)


## HPPA
* [Health Protection and Promotion Act](https://www.canlii.org/en/on/laws/stat/rso-1990-c-h7/latest/rso-1990-c-h7.html)

## MFIPPA
* [The Municipal Freedom of Information and Protection of Privacy Act](https://www.ipc.on.ca/wp-content/uploads/Resources/municipal%20guide-e.pdf)

## PIA Privacy Impact Assessment
* [PIA tools](https://privacymatters.ubc.ca/pia-guidelines-tools)


## SERIS
* [The Ontario Surgical Efficiency Reporting Information System (“SERIS”) HL7® FHIR® Implementation Guide (IG)](https://ehealthontario.on.ca/en/standards/ontario-surgical-efficiency-reporting-information-system-hl7-fhir-implementation-guide)

## EHR/DHDR
* [The Electronic Health Record (EHR), the Digital Health Drug Repository (DHDR)](https://ehealthontario.on.ca/en/standards/ontario-digital-health-drug-repository-hl7-fhir-implementation-guide)

## Patient Summary Submission Bundle
* [The Ontario Patient Summary Implementation Guide](https://ehealthontario.on.ca/en/standards/ontario-patient-summary-hl7-fhir-implementation-guide-release-1)
* [PSON-example-Bundle-01](https://simplifier.net/packages/ca.on.oh.patient-summary/0.11.3/files/2219655)



***
## News
* [Archana Dhaka](https://www.linkedin.com/in/archana-dhaka-toronto/) and [Swetha Raman Chakravarthy](https://www.linkedin.com/in/swetha-rc), [MHI Program, IHPME, University of Toronto](https://digitalhealthcanada.com/fhir-a-choice-or-a-necessity/) -  JANUARY 27, 2023

* [How 4 EHR Vendors Are Leveraging Generative AI in Clinical Workflows](https://www.techtarget.com/searchhealthit/feature/How-4-EHR-Vendors-Are-Leveraging-Generative-AI-in-Clinical-Workflows) - DECEMBER 1, 2023

* [FHIR wird europaweiter Standard](https://www.aerzteblatt.de/nachrichten/142159/Gesundheitsdaten-FHIR-wird-europaweiter-Standard)


***
## Libraries, Implementations, integrators
* [Developer tool for SMART apps](https://docs.smarthealthit.org/)
* [FHIR Validator](https://confluence.hl7.org/display/FHIR/Using+the+FHIR+Validator)
* [binariks](https://binariks.com/blog/fhir-explained/)
* [Emorphis](https://blogs.emorphis.com/guide-on-fhir-implementation/)
* [OpenText](https://www.opentext.com/fr-fr/solutions/interoperabilite-des-soins-de-sante)
* [Oracle](https://www.oracle.com/ca-fr/health/interoperability/interoperability/)
* [Siemens](https://xcelerator.siemens.com/global/en/industries/healthcare/documents-resources/smart-hospital-digital-transformation-whitepaper.html)
* [Astera](https://www.astera.com/de/type/blog/healthcare-data-interoperability/)
* [Enovacom](https://www.enovacom.com/de/)

***
## Marketplaces
* Microsoft [Azure API for FHIR](https://azuremarketplace.microsoft.com/en-us/marketplace/apps?search=FHIR&page=1) (71 offerings); **SaaS** (56/756 offerings)
* Google Cloud Healthcare API (87) [FHIR](https://console.cloud.google.com/marketplace/browse?q=FHIR) (5 offerings); **SaaS** (2/79 offerings)
* AWS HealthLake [FHIR](https://aws.amazon.com/marketplace/search/results?searchTerms=FHIR) (79 offerings); **SaaS** (7/28 offerings)
* Oracle Marketplace [FHIR](https://cloudmarketplace.oracle.com/)( 3 offerings) Healthcare (101 offerings)


***
## Echoes
**FHIR Adoption Accelerates in European Healthcare Systems**:
In a groundbreaking move, several European countries have ramped up their adoption of FHIR standards. Countries like Germany, France, and Sweden are actively integrating FHIR into their healthcare infrastructure. This shift aims to enhance data exchange, streamline patient care, and improve interoperability across borders. Experts predict that this momentum will continue to grow as more nations recognize the benefits of FHIR.


**Ontario’s FHIR Sandbox Revolutionizes Health App Development:**
The Ontario Ministry of Health has launched an innovative FHIR sandbox environment for developers. This platform allows app creators to test and refine their health-related applications using real-world data while adhering to FHIR standards. By fostering collaboration between developers, healthcare providers, and patients, Ontario aims to spur the development of cutting-edge health apps that enhance patient engagement and data sharing.

**Hamilton Health Sciences (HHS) Adopts FHIR for Instant Lab Results:**
[HHS](https://www.oha.com/news/hhs-is-first-ontario-hospital-to-use-cutting-edge-fhir-technology-for-instant-lab-results), a prominent hospital system in Ontario, has become the first in the province to utilize cutting-edge FHIR technology for instant lab results. With the implementation of FHIR, lab results from the Ontario Laboratories Information System ([OLIS](https://ehealthontario.on.ca/en/standards/ontario-laboratories-information-system-standard)) are now available instantly to HHS physicians. This achievement is made possible through HHS’ new hospital information system, Epic. The integration allows seamless access to lab test orders and results across the province, eliminating delays and improving patient care.


**OLIS FHIR Integration in the Innovation Lab:**
As of June 29th, registered users of the Innovation Lab can explore integration with OLIS using the draft FHIR specification. FHIR, as a next-generation standards framework, facilitates the exchange of health care information electronically. This initiative aims to enhance data sharing and interoperability within the Ontario health system. OLIS [automation and security](https://www.ontariohealth.ca/sites/ontariohealth/files/2022-03/MORE-FAQ-Security.pdf) 


**Digital Health Immunization Repository Consumer Access Specification – FHIR:**
Ontario is committed to creating a provincial immunization system where individuals, health care providers, and public health have real-time access to comprehensive, accurate, and timely immunization records. The Digital Health Immunization Repository ([DHIR](https://ehealthontario.on.ca/en/standards/digital-health-immunization-repository-consumer-access-specification-fhir)) serves as a centralized repository for standardized electronic immunization data. Through the DHIR Consumer Access FHIR, authorized health care providers can retrieve and contribute immunization data, supporting clinical practice and empowering individuals to manage their health actively

![Is PIA needed](https://www.priv.gc.ca/media/5096/graphic1_flowchart_eng.png)
[https://www.priv.gc.ca/en/privacy-topics/privacy-impact-assessments/gd_exp_202003/](https://www.priv.gc.ca/en/privacy-topics/privacy-impact-assessments/gd_exp_202003/)  ( [Justice Laws Website](https://laws-lois.justice.gc.ca/eng/acts/P-21/page-2.html#docCont))


***
* [L’interopérabilité pancanadienne](https://www.infoway-inforoute.ca/fr/component/edocman/6445-vous-connecter-a-des-soins-de-sante-modernes-feuille-de-route-commune-de-l-interoperabilite-pancanadienne/view-document?Itemid=107)

***
Glossary:
* Loi sur l'accès à l'information et la protection de la vie privée (LAIPVP)==Freedom of Information and Protection of Privacy Act (FIPPA)
* Ressources d'interopérabilité rapide des soins de santé (FHIR) == Fast Healthcare Interoperability Resources (FHIR)


***
* ## Open source

* HAPI FHIR (Java): Developed by James Agnew and the University Health Network, HAPI FHIR provides a comprehensive Java library for creating FHIR servers and clients. It’s designed to quickly add FHIR capabilities to existing applications, supporting all resource types, most operations, and both XML and JSON encodings. [You can find it on GitHub ](https://github.com/jamesagnew/hapi-fhir).

* Firely .NET SDK (C#): Firely’s .NET SDK offers object models, parsers/serializers, utilities, and a client for FHIR. It supports all resource types, searches, validation, FhirPath, and basic terminology server implementation. [You can explore it on GitHub ](https://github.com/FirelyTeam/firely-net-sdk)[here](https://github.com/FirelyTeam/firely-net-sdk).

* Spark (C#): Spark is a reference server built in parallel with Grahame’s to test the FHIR specification. It supports all resource types, searches, and many operations. Built in .NET with the .NET reference implementation, it uses WebApi 2.0 library and MongoDB for storage and search. [Check it out on GitHub ](https://github.com/FirelyTeam/spark)[here](https://github.com/FirelyTeam/spark)
.
* SMART on FHIR (Java): SMART on FHIR is an open-source reference implementation of the SMART on FHIR stack in Java and MySQL. It incorporates synthetic and de-identified data sets for DSTU2 and STU3, along with data management tools like the SMART Patient Browser and FRED FHIR Resource Editor. You can find more information at the [SMART on FHIR documentation](http://docs.smarthealthit.org/)[ and explore the code on GitHub ](https://confluence.hl7.org/display/FHIR/Open+Source+Implementations)[here](https://github.com/smart-on-fhir).

* Snow Owl (Java): Snow Owl is a terminology server that supports FHIR. It’s production-ready, scalable, and includes a CQL evaluation engine. [You can find it on GitHub here](https://confluence.hl7.org/display/FHIR/Open+Source+Implementations)


***
***
## EUROPE
* [Joint Action on eHealth (JAseHN)](https://jasehn.eu/)
* [Proposal on adopting a European eHealth Reference Architecture](http://ehaction.eu/wp-content/uploads/2021/06/eHAction-D8.2.3-Proposal-on-adopting-a-European-eHealth-Reference-Architecture-_-for-adoption_19th-eHN.pdf)
* [eHAction: Policy document about technology report](http://ehaction.eu/wp-content/uploads/2021/06/eHAction-D8.2-Policy-document-about-technology-report-_-for-adoption_19th-eHN.pdf)
* [... instructions for submitting tenders ...](https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/topic-details/sc1-dth-09-2019)
* [Springer Link: eHDSI 2023 capability of cross-border health](https://link.springer.com/article/10.1007/s10916-023-01920-9) eHDSI (eHealth Digital Service Infrastructure)
* [MyHealth@EU Monitoring Framework (KPIs)](https://webgate.ec.europa.eu/santegis/eHDSI/)
* [ FPFIS (Framework for the Provision of Generic Services in the Member State)](https://webgate.ec.europa.eu/fpfis/wikis/login)

***
***

## USA
* [CMS](https://www.cms.gov/priorities/key-initiatives/e-health/records)
* > [CMS: Authorization prior Final Rule CMS-0057-F](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-and-prior-authorization-final-rule-cms-0057-f)
* > [CMS: FHIR API(s)](https://www.cms.gov/priorities/key-initiatives/burden-reduction/implementation-guides-standards/application-programming-interfaces-apis-and-relevant-standards-and-implementation-guides-igs)
* > [CMS: Interoperability](https://www.cms.gov/priorities/key-initiatives/burden-reduction/interoperability)



* [Microsodt: FHIR R4 Introduction](https://learn.microsoft.com/en-us/azure/healthcare-apis/fhir/centers-for-medicare-tutorial-introduction)
* > [FHIR R4 Core Implementation Guide](https://www.hl7.org/fhir/us/core/index.html)

***
***

## Elicitation and Requirement Modeling

[advanced-level-elicitation-handbook 2024-03](https://www.ireb.org/content/downloads/11-cpre-advanced-level-elicitation-handbook/advanced_level_elicitation_handbook_en_v2.1.pdf)

[advanced-level-requirements-modeling 2022-08](https://www.ireb.org/content/downloads/19-handbook-cpre-advanced-level-requirements-modeling/ireb_cpre_handbook_requirements-modeling_advanced_level_en_v2.0.pdf)

[Change Request and traceability to code](https://re-magazine.ireb.org/articles/tracing-change-requests)

Note: in 2022: The IREB Advanced Level (AL) certification was replaced by the IREB Expert Level certification. 

***
**Elicitation Techniques: IREB vs BABOK**


![ElicitationTechniques_IREB_vs_BABOK](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/ElicitationTechniques_IREB_vs_BABOK.JPG)


Here are some popular graphical visualization tools that fit these criteria and are commonly used by IREB or BABOK practitioners:

* Miro: A collaborative whiteboard tool that excels at mind mapping with its real-time co-editing features and visually engaging interface.
* XMind: An open-source mind mapping tool offering various layouts, themes, and brainstorming modes for efficient requirements capture.
* MindMeister: A user-friendly mind mapping tool with a focus on clarity and ease of use, making it suitable for various stakeholders.
* Microsoft Visio: While primarily a diagramming tool, Visio can also be used for mind mapping. Its strength lies in its ability to integrate with other Microsoft products.

## Mind mapping
Mind Mapping Technique specifically recommends to avoid using sterile, alike looking lines between entities and rather using color-coded, width-coded, meaning and purpose hinting interconnections. 

***

# Tools
* Digital identity trust frameworks: 
* * [PCTF](https://diacc.ca/trust-framework/), 
* * [eIDAS](https://digital-strategy.ec.europa.eu/en/library/european-digital-identity-architecture-and-reference-framework-outline) [eIDAS sectigo](https://www.sectigo.com/resource-library/what-is-eidas-regulation), [eIDAS toolkit](https://digital-strategy.ec.europa.eu/en/news/eidas-toolkit-businesses)
* * A very flexible tool for BA became [Miro that offers a deep zooming, into artifacts](https://miro.com/integrations/zoom/)

[back to BA](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/wiki/BA-Business-Analysis-IREB-&-IIBA)
***

* Digital Identity standards: 
* * NIST, 
* * FIDO, 
* * Open ID Connect, 
* * SAML
