This page will discuss the technical details of the design decisions being made as well as the tools being used.

# Database
I am using PostgreSQL as my database since that is what is Heroku uses.

## Tables
I am using a single table called 

##

# Models
I decided to have two separate models, one for currying data from the scraped pages and APIs of resorts and weather websites to the database, and the other for currying data from the database to the front-end. The reason I am doing this is due to the discrepancy between the two use cases. When adding data to the database, I inherently know from when I am getting the data what resort the data is for. Since the columns the data resides in when adding a new row to the table I am using is dictated only by the position of the tuple, there is no need for the resort name to be attached to the data.

# Scheduler
In order to scrape the data from 