This document outlines all the API endpoints used in the application.
Paramaters marked with ```*``` are required.

# General 
### GET 
| Endpoint | Purpose |
|----------|---------|
|```/api/smmes```|Fetches all distinct SMMEs|
|```/api/smmes/{id}```|Fetches specified SMME|
|```/api/smmmes/{id}/programmes```|Fetches programme associated with an SMME|
|```/api/programmes```|Fetches all distinct programmes|
|```/api/programmes/{id}```|Fetches a specified programme|
|```/api/bdsp-emp```|Fetches BDSP Employees|
# Assessments 
### GET
| Endpoint | Purpose |
|----------|---------|
|```/api/assessments/events```|Fetches all assessment events | 

### POST 
| Endpoint | Purpose | Body |
|---|---|---|
| `/api/assessment/event` | Creates a new assessment event | {<br>&emsp;"SMME": integer*,<br>&emsp;"Programme": integer*,<br>&emsp;"assessment_date": date*,<br>&emsp;"related_assessments": integer[]*,<br>&emsp;"Status": enum (<br>&emsp;&emsp;'Postponed',<br>&emsp;&emsp;'Completed',<br>&emsp;&emsp;'Scheduled',<br>&emsp;&emsp;'Cancelled'<br>&emsp;&emsp;'Requested')*,<br>&emsp;"scheduled_by": string,<br>&emsp;"scheduled_date": date,<br>&emsp;"BDSP_participant": integer*,<br>&emsp;"SMME_participant": integer[],<br>&emsp;"generic_participant": integer[]<br>} |
