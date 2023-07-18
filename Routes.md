### Jobs
**Post a new job**

`POST http://localhost:8000/employer/<employer_id>`

Request: 
`{"jobTitle":"JAVA FULL STACK","jobDescription":"THIS IS A JOB SESCRIPTION","companyName":"EMAPLE.INC"}`

Response:
`{`
    `"jobId": "1449926572494f5daa51a2f39359c591"`
`}`

**Get one job by Ids**

`GET http://localhost:8000/employer/<employer_id>/<job_id>`

Response:

`"{'_id': '1449926572494f5daa51a2f39359c591', 'employerId': '325aa3e0015e4b2c92f4910dfbe05634', 'jobTitle': 'JAVA FULL STACK', 'jobDescription': 'THIS IS A JOB SESCRIPTION', 'companyName': 'EMAPLE.INC', 'creation_date': datetime.datetime(2023, 7, 18, 12, 2, 56, 688000)}"`

**Update a job** 

`PUT http://localhost:8000/employer/<employer_id>/<job_id>`

Support udating job title, company name and description

Request:

`'{"jobTitle":"newjobtitle","companyName":"newcompanyname"}'`

**Delete a job** 

`DELETE http://localhost:8000/employer/<employer_id>/<job_id>`


**Get all jobs from one employer**

`GET http://localhost:8000/employer/<employer_id>/jobs`

**Get all jobs in the marketplace**

`GET http://localhost:8000/jobs/all`