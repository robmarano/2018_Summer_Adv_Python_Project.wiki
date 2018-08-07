# Meeting Minutes August 6th

* Kelly continued investigating Lambda functionality over the weekend -- pointed out that we should be wary of cost of data use 
  * Can use CloudFront to run once an hour

* Can we have a cap on how much data gets stored in the database? How often will data be discarded and replaced?
 * Can we prevent more data from being added automatically when we near AWS free-tier data storage limit?

* Vlad asked - how will users query the database? BY what means will the data specified for keyword and timeframe by the user be drawn from the database?

* How will we handle Celery getting data into DynamoDB -  will investigate functionality of celery-aws package to see if it facilitates this.
