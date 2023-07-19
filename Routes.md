### Authentication & Authorization
**sign up**

`POST http://localhost:8000/signup`

Request:
`{"email": "aaa555", "password": "bbb555", "role": "employer"}`

Response:
{
  "email": "aaa555",
  "id": "36983bd0515c4b43a07c2d069f1e842f",
  "role": "employer",
  "status": 200
}

**log in**

`POST http://localhost:8000/login`

Request:
`{"email": "aaa555", "password": "bbb555"}`

Response:
{
  "email": "aaa555",
  "id": "36983bd0515c4b43a07c2d069f1e842f",
  "role": "employer",
  "status": 200
}

**log out**

`POST http://localhost:8000/logout`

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

**Change application status(By employer)**.
`PUT http://localhost:8000/employer/application/<application_id>/update'.
Request:
{
    "status": "interview"
}
Response(will return application id):
