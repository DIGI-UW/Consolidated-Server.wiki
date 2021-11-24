# consolidated-server-data
A postgres DB that stores data for fhir-hose.openelis.org, and hapi-fhir-jpaserver. Contains schema datamart, and hapi_fhir

# mongo
A mongodb instance for OpenHIM functionality

# hapi-fhir-jpaserver
A hapi-fhir-jpaserver that stores fhir objects that are submitted from the locator-form webapp. Access to these resources is permitted only to requests that have a trusted client cert.

# fhir-hose.openelis.org
A spring boot app that polls fhir.openelis.org for new resources and converts them into resources friendly for bulk data querying

# locator-form-frontend
A react app that collects and submits data to locator-form-webapp. Secured pages will redirect to keycloak for authentication

# openhim-core
Provides the actual functionality of OpenHIM. Will Authenticate/Authorize and direct https traffic coming into port 5000

# openhim-console
Allows configuration of openhim-core and allows viewing of audit/transaction logs

# nginx
Directs client traffic to the appropriate services. (currently only to openhim-console)



