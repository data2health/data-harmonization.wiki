# FHIR REPOSITORY
|FHIR Server | Bunsen | MS FHIR Opensource/Managed | Google FHIR | Vonk FHIR (licensed) | HAPI FHIR | Smile CDR |
|------------|--------|----------------------------|-------------|----------------------|-----------|-----------|
|RESTful APIs|No    |Weak |Yes |Yes |Yes |Yes |Yes|
|Authentication|N/A|No/Yes|Yes|Yes|No|Yes|
|Bulk Insert Endpoints/Tools|Yes|No|Yes|Yes|Yes|Yes|
|FHIR Version|R4(python)|STU3|STU3|R4|R4|R4|
|Database control/location|Yes/On premise|No/Cloud|No/Cloud|Yes/On premise|Yes/On premise|Yes/On premise|
|Data security/Compliance|N/A|Yes/Unknown|Yes|N/A|N/A|N/A|
|External Terminology Server|No|No|No|Unknown|No|No|
<td colspan = "7" align="right"> Sai Simhadri, Raju Hemadri, Vandana Chopra</td>


## Scope and Purpose
* Our scope is limited to setting these servers using the documentation available without any expert consultation
* We have set them up on develop's local machine to conduct a high-level review and have hands-on experience to evaluate their fit int CDMH Phase II architecture
* They were compared with each other based on their ability to do RESTful APIs, Authentication, Bulk Support, FHIR Version supported, Access to backend database and data security/compliance

## Bunsen
    **Pros**
    * Provides FHIR analytic capabilities via a Java and Python API using FHIREncoders

