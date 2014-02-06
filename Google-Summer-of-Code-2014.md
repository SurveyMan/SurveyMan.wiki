SurveyMan is a programming language and runtime system for designing, debugging, and deploying surveys on the web at scale. We provide support for deploying web surveys on crowdsourcing platforms (such as Mechanical Turk) and locally hosted servers. 

Our target users are social scientists and market researchers. These populations have varying expected technical skill and preferred tools, which must be addressed in the SurveyMan front end.

#Project Ideas

## R Interface
R has become the lingua franca of statistical analyses in the social sciences. Currently a user must run SurveyMan in a separate process and query a results file if she is interested in intermediate results. In R, this means that she must continually reload her dataframe from a file to update her analyses, which may cause re-computation of expensive functions data. Since the rate of survey response varies widely depending upon the backend and the nature of the survey, it would be beneficial to communicate with the SurveyMan runtime system directly. 

#### Technical Challenges
The SurveyMan runtime system runs on the JVM, which may make it difficult to communicate with R. The developer will also have to consider the usability of an R interface. We currently have a Python interface in development, which can be used as a model for how a typical user might interact with the system.

#### Ideal Skills
* Experience writing R libraries
* Network programming 

## Web Interface
Designing surveys programmatically isn't ideal for some of our users. We would like to be able to provide a web interface for designing and deploying the survey. Ideally this would be a graphical interface, where users can graphically build surveys according to question type and question flow. The user would then submit the survey to the underlying SurveyMan server, which would email him with responses. 

#### Design Challenges
This interface is designed for non-programmers. It needs to be intuitive and clearly convey the semantics of surveys. We will need an intermediate web server to take the JSON that is produced and pass it over to the SurveyMan runtime system. This web server will need to manage an instance of SurveyMan for each user. Consequently, it will need to have a notion of sessions and accounts.

#### Ideal Skills
* Experience web programming (we recommend writing the web server in Clojure)
* Background and appreciation for UX concerns


## Spreadsheet Plugin
Many researchers express their survey data in spreadsheets, or csv format. We have implemented a tabular programming language for designing surveys that has been designed to add as little as possible to our users' typical workflow. While this language involves very little augmentation of an existing survey in csv format if that survey is short, it can become error-prone and cumbersome for a sufficiently complex survey. 

#### Design Challenges
The plugin should illustrate control flow of the survey without overwhelming the user. It may be beneficial to hide some data from the user.

#### Ideal Skills
* Experience with C# or Java, and Javascript
* Background and appreciation for UX concerns