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
* Bunsen also allows users to load data via JSON or XML using spark map functions or directly load fhir bundles
* Provides functionality to load FHIR Bundles to Spark and save all entities within a bundle to a distinct table (e.g. observation, condition and so on)
* Users can use Spark SQL or underlying Java/Python APIs to perform queries on loaded data (supports complex queries)
* Converts results of a Bunsen query back into bundles
* Supports R4 Python APIs

**Cons**
* Does not provide/expose RESTful APIs
* An intermediate component is required to convert FHIR to Spark SQL
* Cannot control the query since it is not a web API call (might be hard to direct it to Adeptia agent)
* Users must load terminologies into a different Spark database. Cannot configure to an external terminology service

## MS FHIR Server
**Pros**
* Deployment is easy
* Creates search indices which are helpful while querying
* Advantages of Cosmos DB
* References to other resource types
* Recovery of deleted resources

**Cons**
* Azure API for FHIR is still in preview phase (does not confirm to API standards)
* The id of the resource is replaced with a GUID and stored in Cosmos DB (Original patient id is not preserved)
* Because of this masking of Id, it is not possible to query with patient Id. Users can only search for patients by their Cosmos GUID instead of the actual patient ids
* Duplicate records or records with same patient id are treated as distinct records in Cosmos DB
* Searching with invalid filters/values returns all the resources of that type instead of returning an empty result or error
* No endpoint to post multiple records at a time. So we cannot do an incremental update to the FHIR server from our data model (for e.g. inserting data from OMOP to MS FHIR)
* No proper API endpoint to insert data (accepts objects on “https://aspefhirservice.azurewebsites.net/Patient” or “https://aspefhirservice.azurewebsites.net/Patient?activity=false”), security risk of anyone being able to insert data
* No default authentication enabled for open source deployment
* No support for R4 FHIR version yet (slated for 2019)
* FHIR server will not be on Data Provider physical location, it will be on cloud
* Managed service deployment failed thrice in azure environment
