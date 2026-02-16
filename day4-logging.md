# Purple Team Lab – Day 4: Centralized Logging & Visibility Validation

## Objective
Validate centralized logging by confirming secure log ingestion, indexing, and authenticated access to Elasticsearch.

---

## Log Ingestion Validation – Filebeat → Elasticsearch

**Action:** 
Validated Filebeat log ingestion by querying Elasticsearch with authenticated API requests.
Command Used:
curl -k -u elastic https://localhost:9200/_cat/indices?v

**Purpose:**  
Confirm that system and authentication logs are successfully ingested, indexed, and searchable. Establish production-grade visibility for detection and investigation.

**Status:**  
Validation successful. Filebeat data streams (.ds-filebeat-*) are present and actively receiving logs.
### Screenshot ![Elasticsearch](screenshots/Elastic-indices-day4.png)


## Logging Pipeline Verification
**Action:** 
Confirmed Filebeat service health and continuous log flow into Elasticsearch.

**Purpose:**  
Ensure reliability and persistence of centralized logging prior to detection engineering and alert validation.

**Status:**  
Logging pipeline operational and stable.
### Screenshot ![Logging Validation](screenshots/log-validation-day4.png)


##Environment Note
All logging and visibility controls were validated successfully during lab execution.
Subsequent host hardware failure prevented additional runtime capture; however, configuration artifacts and validation evidence were preserved for documentation.
