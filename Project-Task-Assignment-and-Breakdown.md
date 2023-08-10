## Project Task Assignment and Breakdown

### Team Members
- Sharon Chatragadda
- Mengqi Liu
- Ebubechukwu Alor
- Mayra Sofia Ruiz Rodriguez
- Haoyue Zhang
- Lei Zhou

---

### Core Features and Task Breakdown

#### 1. User Registration and Authentication
This feature enables students and employers to create individual accounts using their email addresses and secure passwords. We will also implement a login system for users to authenticate themselves in the platform.

##### User Stories
- As a user, I want to register into the system to access the career platform and obtain the information I need.
- As a user, I want to be able to login and logout so that I can access my account from anywhere.

##### Front-end Tasks (Lei Zhou, Mayra Sofia Ruiz Rodriguez)
- Design and implement registration and login pages.
- Implement form validation and error handling.

##### Back-end Tasks (Sharon Chatragadda, Mengqi Liu, Ebubechukwu Alor, Haoyue Zhang)
- Implement user registration and login APIs.
- Implement password hashing and secure storage.
- Implement session management and authentication middleware.

---

#### 2. Job Posting and Management
This feature allows employers to post job openings and manage their job postings. They will be able to review applicants, and track the hiring process.

##### User Stories
- As an employer, I want to create a job posting to attract qualified candidates and effectively communicate job details and requirements.
- As an employer, I want to review applications submitted by individuals so that I can assess their qualifications, skills, and experiences in relation to the job requirements.
- As an employer, I want to track job posts to see who applied.
- As an employer, I want to offer interview opportunities to candidates who satisfy the job description.
- As an employer, I want to reject applications from candidates to effectively manage the hiring process and provide timely feedback to applicants.
- As an employer, I want to receive notifications when a candidate applies to a job posting so I can respond promptly.

##### Front-end Tasks (Lei Zhou, Mayra Sofia Ruiz Rodriguez)
- Design and implement the job posting form and job management pages.
- Implement form validation and error handling.

##### Back-end Tasks (Sharon Chatragadda, Mengqi Liu, Ebubechukwu Alor, Haoyue Zhang)
- Implement job posting and management APIs.
- Implement permission checks to ensure only authorized employers can manage jobs.

---

#### 3. Student/Candidate Profile Management
This feature enables students to create and update their professional profiles, including work experience and skill set.

##### User Stories
- As a student/candidate, I want to upload my profile so employers can see my skills and assess whether they match the job position.
- As a student/candidate, I want to update my profile to reflect my latest personal information and job experience.
- As a student/candidate, I want to browse all available job postings to find the ones that match my skill set.
- As a student/candidate, I want to track applications I previously submitted to stay updated on the status of the application.

##### Front-end Tasks (Lei Zhou, Mayra Sofia Ruiz Rodriguez)
- Design and implement the profile creation and update pages.
- Implement form validation and error handling.

##### Back-end Tasks (Sharon Chatragadda, Mengqi Liu, Ebubechukwu Alor, Haoyue Zhang)
- Implement profile creation and update APIs.
- Implement permission checks to ensure only the profile owner can update their profile.

---

#### 4. Notification System
This feature will send real-time notifications to employers when students apply to their job offers. It will also alert students when they are selected for interviews or receive any updates regarding their applications.

##### Front-end Tasks (Lei Zhou, Mayra Sofia Ruiz Rodriguez)
- Design and implement the notifications UI.

##### Back-end Tasks (Sharon Chatragadda, Mengqi Liu, Ebubechukwu Alor, Haoyue Zhang)
- Implement notification creation and delivery mechanisms.
- Implement APIs to retrieve notifications.

---

### Sprint 1
In the first sprint, our focus will be on project documentation, defining user stories, and planning for the next sprint.

#### Tasks
- Everyone: Improve or add to documentation.
- Lei Zhou: Submit the report for Sprint 1.
- Mayra Sofia Ruiz Rodriguez: Record meeting minutes.
- Everyone: Track Sprint 1 work on the wiki.
- Ebubechukwu Alor: Write user stories and task assignments for the wiki.
- Mengqi Liu: Write Task Breakdown document.
- Haoyue Zhang, Sharon Chatragadda: Work on the README file.

---

### Sprint 2
In the second sprint, our focus will be on setting up the environment and delivering two core features: Employer Job Posting and Candidate Profile Management.

**Employer: Create Post, Browse Candidates, Offer Interview Opportunity**

User Story: As an employer, I want to create a job posting to attract qualified candidates and effectively communicate job details and requirements.
- UI creation: Lei Zhou
- API creation: Haoyue Zhang

User Story: As an employer, I want to search for candidates who have applied for a job.
- UI creation: Lei Zhou
- API creation: Mengqi Liu

User Story: As an employer, I want to select candidates who have applied to an offer for an interview.
- UI creation: Lei Zhou
- API creation
- API creation: Haoyue Zhang

**Student/Candidate: Creating Profile, Building Resume, Searching for Available Jobs**

User Story: As a student/candidate, I want to create my profile and upload my resume so employers can browse my information.
- Profile UI: Mayra Ruiz
- Resume UI: Mayra Ruiz
- Resume API: Ebubechukwu Alor
- Profile API: Ebubechukwu Alor

User Story: As a student/candidate, I want to see all available job postings and apply to the jobs I’m interested in.
- UI Creation: Lei Zhou
- Job Posting API: Haoyue Zhang
- Application API: Ebubechukwu Alor

**Account Registration and Login**

User Story: As a user, I want to register into the system so that I can access the career platform to obtain the information that I need.
- UI Creation: Mayra Ruiz
- Registration API: Mengqi Liu

User Story: As a user, I want to login and logout so I can access my account anywhere.
- UI Creation: Lei Zhou
- Login API: Mengqi Liu

**Other Tasks**
- Integration with Travis CI: Sharon Chatragadda
- Everyone: Improve or add to documentation.
- Lei Zhou: Submit the report for Sprint 2.
- Everyone: Record meeting minutes.
- Everyone: Track Sprint 2 work on the wiki.
- Sharon Chatragadda: Write user stories and task assignments for the wiki.

---

### Sprint 3
In the third sprint, our focus will be on delivering last 2 core features and progress towards testing : Admin management and Tracking by employers and candidates.

**Admin: Manage postings of employer and candidate profile information**

User Story: As an admin, I can create all types of accounts so that I can take care of this web application.
- UI creation: Mayra Ruiz
- API creation: Haoyue Zhang

User Story: As an admin, I can modify, browse candidates profile , track candidate job applications so that I can monitor the progress of each application.
- UI creation: Lei Zhou
- API creation: Mengqi Liu

User Story: As an admin, I can modify postings so that I can ensure accurate and up-to-date information is presented to potential candidates and employers
- UI creation: Lei Zhou
- API creation: Mengqi Liu

**Employer: Track progress of my posted applications and based on status offer interviews**

User Story: As an employer, I can see all applications of my posted jobs so I could track the progress
- UI creation: Lei Zhou
- API creation: Haoyue Zhang

**Student/Candidate: Track application to view its status**

User Story: As a student/candidate, I can track an application that I applied for before so that I can check the status of the application. 
- UI creation: Lei Zhou
- API creation: Ebubechukwu Alor,Sharon Chatragadda

**Other Tasks**
- Everyone - Testing the front end and backend
- Lei Zhou: Submit the report for Sprint 3.
- Sharon Chatragadda: Documentation for Sprint 3

---
### Sprint 4
In this Sprint we are focusing on User Acceptance Testing and fixing bugs found to wrap up the project.

**User Acceptance Testing**
Everyone - Testing various API's in frontend and backend

**Write Unit Tests**
- Mengqi Liu,
Haoyue Zhang,
Ebubechukwu Alor

**Write UAT Tests**
- Mengqi Liu,
Mayra Ruiz,
Haoyue Zhang,
Sharon Chatragadda

**Bug fix**
- Mayra Ruiz,
Mengqi Liu

**Additional Feature Accessment** 
- Lei Zhou

**Documentation**
- Sharon Chatragadda,
Haoyue Zhang
