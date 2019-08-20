## Common Data Model to FHIR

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

