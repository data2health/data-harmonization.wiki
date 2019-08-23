## Common Data Model to FHIR (FDA/NCATS/CDC/NCI)

## Goal:
Build a data infrastructure for conducting patient-centered outcomes research using Real World Data (RWD)/observational data derived from the delivery of health care in routine clinical settings.  
1. Develop a common data architecture as the intermediary between various Common Data Models 
      Harmonize the 5 Common Data Models (CDMs) to a common model (i.e. Biomedical Research Integrated 	Domain Group (BRIDG))
2. Build upon existing resources, standards and tools
      Map to open, consensus-based standards (e.g. CDISC SDTM and HL7 FHIR) 
3. Validate the common data architecture through a specific use case that would evaluate the safety of newly approved oncology drugs
4. Establish methods and develop processes, policies and governance for ongoing curation, maintenance and sustainability of the common data architecture, building upon existing resources, standards and tools

BRIDG Model has published a view of CDMH model https://cbiit.github.io/bridg-model/HTML/BRIDG5.3/ 

## CDMH HL7 FHIR Implementation Guide
Leverage the mapping between BRIDG and the Four CDMs (PCORnet CDM, i2b2, OMOP and Sentinel) and BRIDG to FHIR Mappings to create:
* Mappings between the Four CDMs and FHIR 
* Identify the Resources, profiles and extensions necessary to map the four CDMs to FHIR 
* Specify the standards based infrastructure components necessary to enable researchers to query multiple existing networks and data models 

## Common Data Element Registration
<ul>
<li>Metadata Annotation and Registration
<ul>
<li>Makes the meaning of data publicly available and reusable in human and machine readable format, e.g. concept annotations, data validation, data transformation</li>
<li>Persistent, unique identifier including version number</li>
<li>Normalizes the meaning of the fields and the data values using standard terminology</li>
</ul>
</li>
<li>Senantically different elements were mapped to the same BRIDG Class.attribute (DEC)</li>
<li>NCI Registration of CDMs in caDSR</li>
<li>Annotation with common terminology concepts</li>
<li>Since we already have mapped each CDM data element to BRIDG, we can derive the FHIR-BRIDG mappings using the caDSR metadata</li>
</ul>

## Challenges and Future Solutions
* Systems and Data Heterogeneity (Database): Various relational database management systems in use by data partners
* Systems and Data Heterogeneity (CDM Versions): CDMH data partners running different versions of CDMs
* Systems and Data Heterogeneity (Terminologies): CDMH data partners running different versions of controlled terminologies or no terminologies
* Systems and Data Heterogeneity (Optimization): Technical requirements for production-scale data query failures due to out of memory and temporary storage limitations when using traditional relational database systems 
* Systems and Data Heterogeneity (Source Data Variations): Differences in the data loaded into the CDM
* Systems and Data Heterogeneity (Variations in Tables Mapping): Differences in the tables and mapping used between the CDMs at different sites, often due to tables being optional during implementation 
* Additional challenges for agencies: Logistical/Organizational, Lack of access to de-identified EHR and claims data for queries development and testing, Variations in data partners infrastructure
