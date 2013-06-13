**Amazon’s Mechanical Turk (AMT)** is an online crowdsourcing tool where _requesters_ (employers) post _Human Intelligence Tasks_ (HITs) to be accepted and completed by _Turkers_ (workers) for pay. Originally intended for human computation tasks, or tasks that are difficult for computers, AMT can also be used by researchers to recruit and pay subjects for online experiments, including surveys. 
Mason and Suri cite three advantages of using AMT for online experimentation:
* _Subject pool access_: Mechanical Turk offers a large, stable subject pool
* _Subject pool diversity_: Subjects span a wide range of demographics 
* _Low cost/ease of payment_: Subjects can be paid less than laboratory subjects while producing comparable results

##**AMT Basics:**
### Workers: 
Amazon restricts workers to a single account, forbids the use of bots, and maintains a built-in reputation system that records bad workers’ (spammers) work rejection rates
### Requesters: 
Generally companies or intermediary companies that post HITs. There is no built-in reputation system for requesters; Turkers discuss requester reputation through online communities.
### HITs: 
HITs display their title, the requester, the wage, the number of HITs available for completion, the time allotted, and the expiration time, and can be sorted according to these attributes. HITs can be restricted to workers with certain work completion qualifications, and can consist of multiple assignments, each of which can be completed by one worker. HITs are completed and removed when all assignments are completed or they expire. Studies show little correlation between payment and quality of work for some tasks, although they do indicate a positive relationship between wage and completion time. HITs may be internal, where the task is created by an Amazon template and stored on Amazon servers, or external, where the task and data are stored on the requester’s server. External HITs have an advantage in that they are not restricted to single-page HTML form.
## Conducting Studies on Mechanical Turk – Surveys:
 Amazon provides a survey HIT template that allows the user to specify question types and other attributes, then returns results in a .csv file where rows correspond to workers, columns correspond to questions, and cells contain responses. External HITs allow for more control over the survey layout, and external data is more secure.
### Repeated Responses: 
In order prevent workers from retaking the survey, a single HIT with multiple assignments may be created. The code for the external HIT is passed the “HITId”, “WorkerId”, and “AssigmentId” from Amazon; hitting the “submit” button sends the “AssigmentId” back to Amazon. Using this information, the requester can ensure that a worker either cannot retake the survey, cannot experience different survey conditions, or that any subsequent responses from that worker will be disregarded.  Due to the anonymity of workers, there is no way of restricting the subject population based on demographics, other than including survey questions asking for such information. 
### Quality Assurance:
Captcha questions may be included in surveys to discourage bots and spammers. Additional HITs may be created so that workers can check each other for unreasonable responses. Patterns of responses with low entropy may also indicate poor quality, as well as a low completion time. 
### Security:
The code for external HITs is susceptible to attacks such as database injection and Cross Site Scripting (XSS) attacks. In order to prevent these attacks, measures such as input validation should be taken. 
### Informed Consent/Debriefing: 
The purpose, risks, and benefits of the survey, as well as the researchers’ contact information, should be provided to the worker at the beginning and end of the survey to ensure informed consent. 
### Relation to SurveyMan: Ease of distributing SurveyMan surveys with external HITs, quality control of responses using AMT along with SurveyMan metrics to determine outliers/prevent spam
