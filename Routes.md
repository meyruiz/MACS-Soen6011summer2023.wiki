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
![image](https://github.com/meyruiz/MACS-Soen6011summer2023/assets/37736687/cf3df275-d945-4a3a-8c05-88592c489853)

**Change application status(By employer)**

`PUT http://localhost:8000/employer/application/<application_id>/update`
Request:

`{`
    `"status": "interview"`
`}`

Response(will return application id):

`{`
    `"applicationID": "cd47a411caa943a29461ae831fb442c9"`
`}`

**Get applications for one job**

`GET http://localhost:8000/employer/applications/job/<job_id>`

Response:

![image](https://github.com/meyruiz/MACS-Soen6011summer2023/assets/37736687/4cdfd509-910d-44ca-88b6-8f66f7d21c26)


**Get applications for one employer**

'GTE http://localhost:8000/employer/325aa3e0015e4b2c92f4910dfbe05634/'

Response:

![image](https://github.com/meyruiz/MACS-Soen6011summer2023/assets/37736687/fa066eae-b1ab-42e6-b2e6-fe2772222308)

### Candidates, Applications & Resume

### Get Candidate Profile

**URL:** https://7bed-132-205-229-146.ngrok-free.app/candidate/profile/b97aaf745be64b64a2e3785fb36226bb

**Method:** GET

**Headers:**

No headers specified.

**Body:**

\`\`\`
{"email": "bb@gg.com", "password": "1234", "role": "candidate", "first_name": "AAAA", "last_name": "BBBB"}
\`\`\`

**Description:** No description provided.

### Update Candidate Profile

**URL:** https://7bed-132-205-229-146.ngrok-free.app/candidate/profile/df7619c1e8f64f89bb0003eb450034cc

**Method:** POST

**Headers:**

No headers specified.

**Body:**

\`\`\`
{
    "description": null,
    "email": "bb@gg.com",
    "first_name": "OOOO",
    "last_name": "HHHH",
    "location": "Toronto",
    "password": "1234",
    "phone_number": "444555555",
    "previous_experience": null,
    "resume_id": null,
    "role": "candidate",
    "skills": null
}
\`\`\`

**Description:** No description provided.

### Create Candidate Profile

**URL:** https://7bed-132-205-229-146.ngrok-free.app/candidate/profile

**Method:** POST

**Headers:**

No headers specified.

**Body:**

\`\`\`
{
    "description": "I am a web developer with 3 years of experience in HTML, CSS, JavaScript and PHP.",
    "email": "jane.doe@gmail.com",
    "first_name": "Jane",
    "last_name": "Doe",
    "location": "New York",
    "password": "abcd",
    "phone_number": "1112223333",
    "previous_experience": "XYZ Inc., Web Developer, Jan 2020 - Present; ABC Ltd., Web Designer, Jun 2018 - Dec 2019",
    "resume_id": "12345",
    "role": "candidate",
    "skills": "HTML, CSS, JavaScript, PHP"
}
\`\`\`

**Description:** No description provided.

### Apply for Job

**URL:** https://7bed-132-205-229-146.ngrok-free.app/candidate/b97aaf745be64b64a2e3785fb36226bb/apply/649e20adc9314595a7710af7969be61f

**Method:** POST

**Headers:**

No headers specified.

**Body:**

No body specified.

**Description:** No description provided.

### Get Applied Jobs

**URL:** https://7bed-132-205-229-146.ngrok-free.app/candidate/b97aaf745be64b64a2e3785fb36226bb/jobs

**Method:** GET

**Headers:**

No headers specified.

**Body:**

No body specified.

**Description:** No description provided.

### Get Jobs By Employer

**URL:** https://7bed-132-205-229-146.ngrok-free.app/candidate/8c6f1856dba443278049d401f9e68d83/employer/1213

**Method:** GET

**Headers:**

No headers specified.

**Body:**

No body specified.

**Description:** No description provided.

### Create Resume

**URL:** https://7bed-132-205-229-146.ngrok-free.app/candidate/resume/783c1e80079d4ed1adf54532dfa472d2

**Method:** GET

**Headers:**

No headers specified.

**Body:**

\`\`\`
{"string": ""}
\`\`\`

**Description:** No description provided.

### Get Resume

**URL:** https://7bed-132-205-229-146.ngrok-free.app/candidate/b97aaf745be64b64a2e3785fb36226bb/resume

**Method:** GET

**Headers:**

No headers specified.

**Body:**

No body specified.

**Description:** No description provided.

### Sign up

**URL:** https://7bed-132-205-229-146.ngrok-free.app/signup

**Method:** POST

**Headers:**

No headers specified.

**Body:**

\`\`\`
{"email": "bdwffdsd@gg.com", "password": "1234", "role": "candidate"}
\`\`\`

**Description:** No description provided.

### Get Resume by Resume Id

**URL:** https://7bed-132-205-229-146.ngrok-free.app/candidate/resume/783c1e80079d4ed1adf54532dfa472d2

**Method:** GET

**Headers:**

No headers specified.

**Body:**

No body specified.

**Description:** No description provided.

### Get Candidate Applications

**URL:** http://127.0.0.1:8000/candidate/8c6f1856dba443278049d401f9e68d83/applications

**Method:** GET

**Headers:**

No headers specified.

**Body:**

No body specified.

**Description:** No description provided.

### Get Candidate Application

**URL:** http://127.0.0.1:8000/candidate/applications/64b88d7c5a9dd3807acd7880

**Method:** GET

**Headers:**

No headers specified.

**Body:**

No body specified.

**Description:** No description provided.

### Delete Candidate Application

**URL:** http://127.0.0.1:8000/candidate/applications/64b88d7c5a9dd3807acd7881

**Method:** DELETE

**Headers:**

No headers specified.

**Body:**

No body specified.

**Description:** No description provided.

### Delete Candidate

**URL:** http://127.0.0.1:8000/candidate/8c6f1856dba443278049d401f9e68d83

**Method:** DELETE

**Headers:**

No headers specified.

**Body:**

No body specified.

**Description:** No description provided.

