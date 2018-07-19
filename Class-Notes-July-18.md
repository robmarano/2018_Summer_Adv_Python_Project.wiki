Rob want a sketch of what goes on the webpage, which will be edited using balsamiq
    -This will show how Django will run in Elastic Beanstalk

    -How often does it refresh
    -How does it get processed
    -How do you get the user to request which data they’d like to see?

-Sketch out a wire frame by hand of broader ideas, what we want to achieve

-Need a dataflow diagram 
    -Where is the data going, how does the file file get stored on s3 (which is capable of dealing with gb of data) etc.
-Need a systems diagram (aka component diagram)
    -How does logic flow in terms of processing end result
    -What pieces are necessary to put together what we want to implement
-Research what is a use case diagram
-Research what is a uml diagram

-We’ll check out what we need to do and have the code for it put in the repository

-Ask questions to Rob through the issues on GH

-Can Tweepy run intermittently on the hour, and pull data for the past hour?

-Might want to use a task scheduler to have Tweedata pull data and populate DyanamoDB
   -i.e. we have on the backend a scheduled task that goes out, grabs information, and dumps info
    into the dynamo db table when a user clicks and requests information

-Rob asked James to create the “gap report”, which outlines what remains to be done

-We need a website sketch, and will work backwards

-Rob also wants a “to do” by issues in the issues tab (to do, in progress, done)
   -Check off boxes, what have we already completed, what is left in the gap, how do we handle to-do's in
    the to-do list, how do we prioritize


-User should be able to choose a keyword, “These are the keywords for the last day”
    -We can present the user with options "These are keywords in last 24 hours" and the user
     can pick one from the list, and have the graphs/charts be generated for them of the analysis/statistics stuff

-Rob wants to see logging, testing, and use of GitHub

-Always use GitHub to commit your code

   -Backend should be in separate folder
   -Put all code that would run in web app in a subdirectory called web app
   -Have a folder with documents, data flows, systems diagrams etc.


-When done with an issue, assign two reviewers, a reviewer will review code, merge, then delete issue branch
   -All code for issues MUST be reviewed by another person before it can be added to main project

-Daily standup required from every one of us, state which issues we worked on, if there were any blockers
 (i.e. we couldn't work on an issue for whatever reason, something else needed to be done first etc.)
 state which tasks we intend to work on for the day

-Work on this every day, a couple hours if possible

-Final due date is august 20th, must have polished, complete product by then
