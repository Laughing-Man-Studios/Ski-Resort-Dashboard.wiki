This page will discuss the technical details of the design decisions being made as well as the tools being used. It's also a place for me to jot down my thoughts about the backend architecture and let me think out loud about designs. 

# Database
I am using PostgreSQL as my database since that is what is Heroku uses.

## Tables
I am using a single table called 

##

# Models
I decided to have two separate models, one for currying data from the scraped pages and APIs of resorts and weather websites to the database, and the other for currying data from the database to the front-end. The reason I am doing this is due to the discrepancy between the two use cases. When adding data to the database, I inherently know from when I am getting the data what resort the data is for. Since the columns the data resides in when adding a new row to the table I am using is dictated only by the position of the tuple, there is no need for the resort name to be attached to the data.

# Scheduler
In order to scrape the data from the resorts in a meaningful manner, I want to schedule the scraping to be done at certain times each day. In order to do that, I need to have a scheduled job that runs said scraping. I looked into job schedulers on Heroku, and it turns out there is a free add-on that will do simplistic scheduling. This seemed like the perfect tool for me to use. 

However, the scheduler really only runs bash scripts. Now my first though was how I can I get the bash script to run my scala code which would in turn scrape the data. It turns out you can run scala directly in the bash script. The next hurdle would be to import the libraries I want to use to scrape the data and store it in the database. It is possible by adding the **class** argument to the scala execution line along with  a list of _.jar_ paths to the libraries you want. This starts to become complicated becauses **sbt** installs the library jars in different places depending on the environment. I have no idea where the Heroku environment installs them. Even if I were to get that to work, the Play framework does all sorts of magic behind the scenes with the database configuration and the database DSL that I would then have to replicate since my job runtime won't be running the play framework. I suppose I could have an entirely separate Play runtime environment for these one off jobs, but that seems like overkill and not the purpose for Play in the first place. 

I decided instead to keep all of the scraping logic and execution within the main Play instance and instead create a single API endpoint that can get called to kick off the scraping. Then I will just use the Scheduler add-on to run a simple bash script that calls the endpoint. I might want to think about security for this endpoint because someone could very easily target this and flood my database. Nothing really bad would happen, it would just kill the app or maybe make Heroku charge me. I suppose I could look in the database and see when the last entry was, and if it wasn't time to scrape the data, then do nothing. That would probably be easier then implementing some token or username and password based security. What I do need to figure out is what I can use in the bash shell to hit the endpoint (does heroku have wget?).

So it turns out that the Standard Scala library has a simple get URL function that should suffice to make the API call. I'll just use the Scala REPL in my bash script to do that.