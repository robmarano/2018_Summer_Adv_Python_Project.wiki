# Project Business Requirements

**Business Problem**

Twitter’s volume of user-created content presents a valuable source of data on cultural trends. However, Twitter’s basic search functionality is limited to searching tweets based on a single hashtag, and more detailed information about time and user location are obscured. This makes assessing the prevalence of a given trend and determining the geographic and cultural factors that may influence that trend impractical. We need a means for a more comprehensive way of searching tweets, from which relevant tweets and more detailed user information can be parsed out for analysis.  

**Scope**

Twitter’s Standard Search API limits us to searching the past 7 days of tweets and 180 requests per 15 minute window, and our solution will have to work within those parameters. 

Around 10% of Twitter users report their location in a standard two-letter state format, so we will use only that data to maintain accuracy. 

**Restrictions**

We need to be diligent about protecting the privacy of user data mined from Twitter, user authentication information for accessing the web app, and the security of our API keys.


# Project Description

TweeData is a webapp that pulls tweets, and data about those tweets, from Twitter based on predefined parameters and presents visualized time series analysis of these tweets on the TweeData website. Our initial use case searches for common slang terms used across the United States and provides geographical and temporal data for those terms. This presents to the users a means of understanding the difference in usage of contemporary slang in different states at different times of day.

**Components**

* Python powered API Search, using Tweepy wrapper
* Putting mined data in dataframes
* Creating charts to visualize trends in data
* Storage of mined data in DynamoDB
* Web interface built in Django and hosted on AWS using Elastic Beanstalk
* Presentation of data on webapp
* User interface on webapp
* User authentication system on webapp

