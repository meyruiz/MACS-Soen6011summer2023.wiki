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

**Query jobs**

'GET http://localhost:8000/jobs/all?<query_param>=<query_value>'

Example:

'GET http://localhost:8000/jobs/all?companyName=google&skillSets=skill1&skillSets=skill2'

Response:
`[`
    `{`
        `"_id": "7ee69b8006a74fbd996c756958dd2f4d",`
        `"companyName": "google",`
        `"creation_date": "Fri, 28 Jul 2023 17:58:13 GMT",`
        `"employerId": "325aa3e0015e4b2c92f4910dfbe05634",`
        `"jobDescription": "dsdsd",`
        `"jobTitle": "testtitdddle",`
        `"skillSets": [`
            `"skill1",`
            `"skill2"`
        `]`
    `},`
    `{`
        `"_id": "6ee61c9bc3a44d83a35fb192e761f33b",`
        `"companyName": "google",`
        `"creation_date": "Fri, 28 Jul 2023 19:00:23 GMT",`
        `"employerId": "325aa3e0015e4b2c92f4910dfbe05634",`
        `"jobDescription": "THIS IS A JOB SESCRIPTION",`
        `"jobTitle": "JAVA FdddULL STACK",`
        `"skillSets": [`
            `"skill1",`
            `"linux",`
            `"skill2"`
        `]`
    `}`
`]`

**Change application status(By employer)**

`PUT http://localhost:8000/employer/application/<application_id>/update'.
Request:

`{`
    `"status": "interview"`
`}`

Response(will return application id):

`{`
    `"applicationID": "cd47a411caa943a29461ae831fb442c9"`
`}`

**Get applications for one job
`GET http://localhost:8000/employer/applications/job/<job_id>`
Response:

{
    "jobInformation": {
        "_id": "e299b0c9814b4962bde7ad41873bdd10",
        "companyName": "EMAPLE.INC",
        "creation_date": "Fri, 28 Jul 2023 15:09:44 GMT",
        "employerId": "325aa3e0015e4b2c92f4910dfbe05634",
        "jobDescription": "THIS IS A JOB SESCRIPTION",
        "jobTitle": "JAVA FdddULL STACK"
    },
    "numberOfApplications": 3
}

** Get applications for one employer

'GTE http://localhost:8000/employer/325aa3e0015e4b2c92f4910dfbe05634/'

Response:

![image](https://github.com/meyruiz/MACS-Soen6011summer2023/assets/37736687/fa066eae-b1ab-42e6-b2e6-fe2772222308)
