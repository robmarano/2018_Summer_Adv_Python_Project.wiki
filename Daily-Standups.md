# Team Daily Standups
Answer the following at the beginning of each day:

***

This is a Template
## date
### @name
### What did I do yesterday?
* Item 1
  * Sub Item
### What will I do / have I done today?
* Item 2
### What blockers do I have?
* Item 3

***
## 2018-08-14
### @vlad
### What did I do today?

* Fixed my code to save charts as pictures for Celestino

### What will I do / have I done today?
* Continue Work on the Project 

## 2018-08-08
### @celestinosalim
### What did I do yesterday?
* Issued Certificate for our website

### What will I do / have I done today?
* Fixed all the issues that I had with the Login Page, now is secure and working.

### What blockers do I have?
* Need to figure out the output that we want, what users are gonna see when they log in.



## 2018-08-06
### @yvr2

### What will I do / have I done today?
* Trying to merge API code into the decorator function I created to run the Celery task, currently coming up with an error but I'm troubleshooting.
*Team meeting
### What blockers do I have?
* None


## 2018-08-04
### @yvr2

### What will I do / have I done today?
* Reviewed and posted meeting notes from Thursday
* Retraced some steps with Celery, getting the task running again and looking through backends -- watched a detailed talk on Celery use cases and recommendations -- might not need a backend after all, 
  * django-celery allows us to import django.config file into task scheduling script
  * May not need a back-end after all, according to the overview I watched, the seems to be more for monitoring task    execution but I think we can have data put directly into DynamoDB database 
* Researched AWS Lambda for task scheduling but concerned about switching gears to something different and having to learn from scratch. 
### What blockers do I have?
* There seem to be so many ways to accomplish the same task with different component stacks, trying to figure out which is most logical and efficient for our application can over-complicate things

## 2018-08-01
### @kellycarmody
### What did I do yesterday?
* Investigated different ways to live stream tweets and ultimately get them in dynamodb, all connected through web app process
### What will I do / have I done today?
* Attempted to re-write some of the Tweepy API script for use with a lambda
* Investigated Amazon lambda, looked at some benefits of using lambda vs. celery as event scheduler/for streaming tweets
* Originally thought that a benefit of celery is that it can work within django framework better, but there is a package 
called zappa that can be used to link django and lambda and doesn't look too complicated
* Created an administrative account within my AWS account so I can install lambda
* Attempting to install and configure lambda now so I can pull in tweets and send to a dynamodb table using lambda 
scheduling, we can try celery and taskrabbit also, I just want to experiment with lambda and see which one is easier
### What blockers do I have?
* There are many steps involving installing AWS CLI etc. just to get lambda up and running
* Lack knowledge of django to understand how all this would fit together inside django



## 2018-07-31
### @kellycarmody
### What did I do yesterday?
* Watched AWS video series that Celestino sent
* Watched DynamoDB tutorials
### What will I do / have I done today?
* Investigate how get live stream tweets and process it
### What blockers do I have?
* May need some django knowledge or help from Celestino about django part




## 2018-07-30
### @celestinosalim
### What did I do yesterday?
* Learned how to use Route 53 and Certificate Manager.

### What will I do / have I done today?
* Get the domain for our website.

### What blockers do I have?
* SSL/HTTPS Still working on the certification.

## 2018-07-26
### @vlad
### What did I do today?

* Started work on UML Diagram, got Visio at work as it was removed when not used

### What will I do / have I done today?
* Continue Work on Project UML diagram
* Discuss the plans for keywords and charts (how many)


### What blockers do I have?
* For UML Diagram data fields we plan to have?
***



## 2018-07-26
### @kellycarmody
### What did I do yesterday?
* Looked at resources that Celestino shared about AWS
### What will I do / have I done today?
* Finish watching AWS videos that Celestino shared
* Got data pipeline and scheduling to work, had sample dynamodb table I made sent to S3 bucket every hour over the course of a day, it worked, but now we just have to integrate that piece into everything else with real time changing data
### What blockers do I have?
* Working with small limited dataset in Dynamodb, need to figure out how to connect real time streaming and all other pieces


## 2018-07-26
### @yvr2
### What did I do yesterday?
* Reviewed my notes from Tuesday's meeting
* Installed django-celery, a package which integrates django as backend for celery. Sounds like what we need.
### What will I do / have I done today?
* Hoping to put some work into getting results saved into a data backend for celery so I can move forward to the django specific tutorial.
* Will look into the resources that Celestino shared, I think it might be helpful as I'm having trouble reconciling AWS' task scheduling tool in the data pipeline, with Rob's recommendation of utilizing Celery. Do they have elements that we need exclusively or are we choosing one over the other? Celestino had a similar question about overlapping functionality of DynamoBD and AWS resources.  Kelly's made some headway with the data pipeline so it'll be useful to compare notes. We started discussing this issue on Tuesday.


## 2018-07-24
### @vlad
### What did I do today?

* Team meeting
* Started work on UML Diagram
* Resolved issue for Celestino to get data Frames and Charts using Kelly csv file

### What will I do / have I done today?
* Continue Work on Project UML diagram


### What blockers do I have?
* UML Diagram is for data?
***





## 2018-07-24
### @celestinosalim
### What did I do yesterday?
* Learned more about AWS, shared today a simple but perfect explanation of AWS with the team.
 
### What will I do / have I done today?
* Team meeting, decided together how we want the data to be shown to the user.

### What blockers do I have?
* SSL/HTTPS trying to get free certification / Being working a lot, don't have this week lot of time to work on the project.


## 2018-07-24
### @kellycarmody
### What did I do yesterday?
* Watched tutorials on wireframes, developed 11 sample brainstorming wireframes of ideas for website layout, and uploaded them on github for review by team
### What will I do / have I done today?
* Watched tutorial on S3 and created sample S3 bucket
* Created sample dynamodb table on AWS
* Created sample data pipeline template trying to send data from dynamo db table to S3 bucket, setting hourly scheduling 
  and examining components involved in pipeline
### What blockers do I have?
* Actual Dynamodb table is not set up yet
* Didn't have time to get scheduling fully operational yet

***
## 2018-07-24
### @jamesravenell
### What did I do yesterday?
* Worked on boto3 for dynamodb
  * Trying to get a working version of code for db item additions

### What will I do / have I done today?
* Update Daily Standups Wiki
* Review of Open Issues / Request Updates from Team / Add necessary Issues
   * Created [Issue 18: Create DynamoDB Table](https://github.com/robmarano/2018_Summer_Adv_Python_Project/issues/18)
  
### What blockers do I have?
* Knowledge gaps



## 2018-07-24
### @yvr2
### What did I do yesterday?
* Worked on getting a results backend running for the Celery process using RabbitMQ.  
* Familiarized myself with the Balsamiq interface and threw together a quick wireframe. 
### What will I do / have I done today?
* Will work more on the backend configuration for Celery.
* Team meeting.
### What blockers do I have?
* Job interview tomorrow so I need to turn in early tonight.

## 2018-07-23
### @vlad
### What did I do today?

* Team meeting
* Started work on UMP Diagram
* Work to Resolve issue for Celestino to get data Frames and Charts using Kelly csv file

### What will I do / have I done today?
* Continue Work on Project UML diagram
* Continue on the Celestino issue

### What blockers do I have?
* None
***


## 2018-07-23
### @kellycarmody
### What did I do yesterday?
* Researched Data pipeline, played around with templates
### What will I do / have I done today?
* Made some brainstorming wireframes on balsamiq
* Tomorrow will take over setting up S3 and trying to define parameters of pipeline from Yasha while he preps for interview, hopefully will have something to show for meeting
### What blockers do I have?
* Full content that will be on website hasn't been agreed upon yet


***
## 2018-07-23
### @yvr2
### What will I do / have I done today?
* I'm going to continue working through the Celery tutorial, next step is to actually save task output.
* Team meeting tonight 
* Took a glance at Balsamiq last night but will take a more in depth look tonight, time permitting, as James has assigned the wireframe as a team effort. I do think it will help understand the big picture to do it collectively. 

### What blockers do I have?
* I have a job interview on Wednesday and prepping for that needs to be my priority over the next couple days.

## 2018-07-22
### @yvr2
### What will I do / have I done today?
* I tried to activate a data pipeline on AWS to test/explore functionality, but it requires some setup with S3, will have to familiarize myself with that. It seems like a prerequisite for activating the pipeline is getting S3 storage setup in order to define parameters for the pipeline. I think S3 is involved in how output will be stored each time the scheduler ## 2018-07-20
### @vlad
### What did I do yesterday?

* Team meeting
* Updated high-level architecture diagram
* Provided data Frames and Charts code to Celestino

### What will I do / have I done today?
* Work on Project UML diagram
* Read up on AWS Python API

### What blockers do I have?
* None
***
runs.

  * Once we understand the DynamoDB portion better and have a table to work with, there are two pipeline templates for                       dataflow between DynamoDB and S3. 

* I went through the Celery intro tutorial. Installed Erlang and RabbitMQ dependencies and got a task to run with Celery. Celery uses an @app.task decorator in a task definition script, which I think our API call will be under as a function. We can then integrate Celery by adding it in the Django directory. I downloaded Celestino's webapp files in order to work on the integration.


### What blockers do I have?
* I'm starting to understand how Celery works but unsure of how it will integrate into the rest of the project.



## 2018-07-20
### @kellycarmody
### What did I do yesterday?
* Team meeting
  * updated notes on project wiki from meeting
* Familiarized self with outstanding issues, uml diagrams
### What will I do / have I done today?
* Research Data pipeline, different stages in data pipeline and which services will need to be used in which order
* Investigate querying methods on dynamoDB, format that our data will come in for analysis in datafames
### What blockers do I have?
* Still trying to understand how all pieces of project fit together in entirety, and what needs to be done next

***
## 2018-07-20
### @yvr2
### What did I do yesterday?
* Team meeting 
* Began reading about Celery and Data Pipeline
### What will I do / have I done today?
* Continue looking into components and implementation of AWS Data Pipeline: Pipeline definition file and task runner. Experiment with getting a test implementation running.
* Compare Celery and RQ for scheduling, based on the size or our project and ease of integration with DynamoDB
### What blockers do I have?
* Anxiety


## 2018-07-19

### @celestinosalim

### What did I do yesterday?

* Class meeting, set a deadline for the project, presented what we had.

### What will I do / have I done today?
* Gonna work with the views on django / check what I needed to work on.

### What blockers do I have?
* security on website (HTTPS)

## 2018-07-19
### @yvr2
### What did I do yesterday?
* Class meeting, took notes on project plan and expectations and posted to wiki
  
### What will I do / have I done today?
* Team meeting to discuss gap report and other components
* Will research and investigate AWS Data Pipeline and Celery for scheduling of script execution 
* Read up on AWS S3 and how we will use it to work with DynoamoDB
### What blockers do I have?
* No previous experience with scheduling 

### @kellycarmody
### What did I do yesterday?
* Item 1
  * Met with class and Rob
  * Took notes on expectations about project
### What will I do / have I done today?
  * Added to Yasha's notes in wiki from yesterday's class
  * Review and understand outstanding issues-where we are in project
      *Become familiar with issue cards and project layout in  github
  * Research use case diagram
  * Research uml diagram
     *Report back to James with findings
  *Had meeting with team
  *Updated wiki with meeting notes
### What blockers do I have?
 * None yet

## 2018-07-19
### @jamesravenell
### What did I do yesterday?
* Met with Class and Rob for assessment.
* Assigned PM for Project

### What will I do / have I done today?
* Update Daily Standups Wiki
   * Added a template at head of document.
* Review of Open Issues / Request Updates from Team / Add necessary Issues
   * Closed [Issue 14](https://github.com/robmarano/2018_Summer_Adv_Python_Project/issues/14)
   * Created [Issue 18: Create DynamoDB Table](https://github.com/robmarano/2018_Summer_Adv_Python_Project/issues/18)
* Work on Gap Document
* Research Wireframe, and assign the task
* Research Dataflow, and assign the task
* Poll team for assignments based on strength and need based on Gap Document

### What blockers do I have?
* Knowledge gaps

## 2018-07-18
### @rob
### What did I do yesterday?
 * Worked on [Issue #14](https://github.com/robmarano/2018_Summer_Adv_Python_Project/issues/14)
### What will I do / have I done today?
 * Work on [Issue #12](https://github.com/robmarano/2018_Summer_Adv_Python_Project/issues/12)
### What blockers do I have?
 * The data is not loading because of decoding problems...