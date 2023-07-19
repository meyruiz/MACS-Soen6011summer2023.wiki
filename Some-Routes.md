# MACS - SOEN 6011

This is a Postman collection for testing some API endpoints related to candidates and employers.

## Variables

The collection uses the following variables:

- `base_url`: The base URL of the API server. Default value is `http://127.0.0.1:8080`.
- `candidate_id`: The ID of the candidate who is using the API. Default value is `df7619c1e8f64f89bb0003eb450034cc`.

## Requests

The collection contains the following requests:

### Get Candidate Profile

This request gets the profile of a candidate by their ID.

- Method: `GET`
- URL: `{{base_url}}/candidate/profile/:id`
- URL Parameters:
  - `id`: The ID of the candidate to get the profile of.
- Body: None
- Response: A JSON object with the following fields:
  - `_id`: The ID of the candidate.
  - `description`: A brief description of the candidate.
  - `email`: The email address of the candidate.
  - `first_name`: The first name of the candidate.
  - `last_name`: The last name of the candidate.
  - `location`: The location of the candidate.
  - `password`: The password of the candidate.
  - `phone_number`: The phone number of the candidate.
  - `previous_experience`: A summary of the previous work experience of the candidate.
  - `resume_id`: The ID of the resume file of the candidate.
  - `role`: The role of the user. Should be `"candidate"`.
  - `skills`: A list of skills that the candidate has.

### Update Candidate Profile

This request updates the profile of a candidate by their ID.

- Method: `PUT`
- URL: `{{base_url}}/candidate/profile/:id`
- URL Parameters:
  - `id`: The ID of the candidate to update the profile of.
- Body: A JSON object with the fields that need to be updated. The fields are the same as in the get candidate profile request, except that the `_id` and `role` fields are not allowed to be updated.
- Response: A JSON object with the following fields:
  - `candidate`: The updated candidate profile object.
  - `message`: A success message indicating that the candidate profile was updated successfully.

### Create Candidate Profile

This request creates a new candidate profile.

- Method: `POST`
- URL: `{{base_url}}/candidate/profile`
- URL Parameters: None
- Body: A JSON object with the fields that define the candidate profile. The fields are the same as in the get candidate profile request, except that the `_id` field is not required and will be generated automatically by the server.
- Response: A JSON object with the following fields:
  - `_id`: The ID of the newly created candidate.
  - `description`: A brief description of the candidate.
  - `email`: The email address of the candidate.
  - `first_name`: The first name of the candidate.
  - `last_name`: The last name of the candidate.
  - `location`: The location of the candidate.
  - `password`: The password of the candidate.
  - `phone_number`: The phone number of the candidate.
  - `previous_experience`: A summary of the previous work experience of the candidate.
  - `resume_id`: The ID of the resume file of the candidate.
  - `role`: The role of the user. Should be `"candidate"`.
  - `skills`: A list of skills that the candidate has.

### Apply for Job

This request allows a candidate to apply for a job by their ID and the job ID.

- Method: `POST`
- URL: `{{base_url}}/candidate/:candidate_id/apply/:job_id`
- URL Parameters:
  - `candidate_id`: The ID of the candidate who is applying for the job.
  - `job_id`: The ID of the job that the candidate is applying for.
- Body: None
- Response: A JSON object with the following fields:
  - `message`: A success message indicating that the candidate applied for the job successfully, or an error message indicating that the candidate has already applied to this job or the job does not exist.

### Get Applied Jobs

This request gets the list of jobs that a candidate has applied for by their ID.

- Method: `GET`
- URL: `{{base_url}}/candidate/:id/jobs`
- URL Parameters:
  - `id`: The ID of the candidate to get the applied jobs of.
- Body: None
- Response: A JSON array of job objects that the candidate has applied for. Each job object has the following fields:
  - `_id`: The ID of the job.
  - `companyName`: The name of the company that posted the job.
  - `creation_date`: The date and time when the job was posted.
  - `employerId`: The ID of the employer who posted the job.
  - `jobDescription`: A brief description of the job.
  - `jobTitle`: The title of the job.

### Get Jobs By Employer

This request gets the list of jobs that are posted by a specific employer by their ID.

- Method: `GET`
- URL: `{{base_url}}/candidate/:candidate_id/employer/:employer_id`
- URL Parameters:
  - `candidate_id`: The ID of the candidate who is using the API.
  - `employer_id`: The ID of the employer to get the jobs of.
- Body: None
- Response: A JSON array of job objects that are posted by the employer. Each job object has the same fields as in the get applied jobs request.


