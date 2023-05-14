# Use Cases

All targeted use cases will have a separate wiki page in this section going over the details of the use case. This will include the type of web pages that a use case will target, the search criteria that will be used, and the data that will be collected. This will also include the data dictionary for the data that will be collected.

Each use case will also have a story about the business side of the use case. Brainstorming pages will eventually be linked to from specific use case pages. Finalized logical diagrams for the code will be in the linked brainstorming page, so as to separtate the use case from the brainstorming that the logical diagram is derived from.

## Use Cases

| Use Case | Description |
| -------- | ----------- |
|[Baseball Statistics](./baseball-statistics.md)|This use case will target downloading baseball statistics files from [Retrosheet.org](https://retrosheet.org). The Use case will create the base functionality to scrape an html page for links, and download files from the links to a storage location.|

# Baseball Statistics

## The Goal

I had multiple goals when I started thinking about putting this together. The Retrosheet Baseball data started as a nice large data set that my partner-in-crime ([Bradley Ball](https://twitter.com/sqlballs)) and I would use to illustrate working with a large event type of dataset. Then as we did more with the data, we would start to use the Lahman Database, which is derived from the Retrosheet data, to work with during sessions and demos that didn't require as large of a dataset. We wanted to use this data as it was more engaging for the audience than the standard AdventureWorks database that is used for most demos in the Microsoft Data Platform space, where we spend most of our time.

Once we did all the work to get the base event data in to a format that was usable, I realized that this wasn't something trivial I could "just do" once a year when the fresh data came out. I needed to be able to do this on a regular basis. I also wanted to be able to do this for the Lahman database, since it was a good dataset to use for demos and sessions. I also wanted to be able to do this for other datasets that I might want to use for demos and sessions. I also began to realize that this would be valuable, in a deployable solution, to anyone looking to easily use baseball game data, at varying levels of granularity, for their own education, demos, or even analysis. 
 able to update the data when the previous season's data is released
- Extensible
    - The data should be able to be used in multiple ways from different data solutions
        - I didn't know yet what exactly that meant, but knew that I wanted this solution to be able to be useful as needs changed
- Simple
    - The solution should be simple to deploy so that it could be useful to those who want to use the data for learning data services, solutions, tools, or even data science
- Scalable
    - I wanted to make sure that it could be scaled out to speed up processing, but also scale out the types of data that it could process
I started down the journey of solution architecture to lay out how the solution would need to work for this to work as I would need it to so that it would meet my requirements. What are my requirements?? Good question. I'm glad you asked. I wanted the solution to be the following:

- Easy
    - Easily and repeatably deployable
- Repeatable
    - The solution should be

These are brave goals as you can see, but I felt it was possible. My goal outside of this solution, was to also make my journey available to others to learn from as well. I wanted to make videos, blogs, and other materials available to those who wanted to learn how I made this solution so that they could learn from my journey. The good stuff, and the not so good stuff. Every thing will be put in to blog posts on [my blog](https://joshluedeman.com), [docs](../home.md) in this repository, and videos on the [Tales from the Field YouTube channel](https://www.youtube.com/@Tales-from-the-field). As I create those, I will try to add links and embedded videos to the docs that I cover in that content.
Now that we got that out of the way, let's start doing the research to figure out how to make this happen.

## Where is everything? Hell, what IS everything?

To start out we will limit the solution to the baseball statistical data. I don't want to recreate the entire solution. For example, I could create the Lahman database from the Retrosheet data as that is where Lahman sources it from, however I'm not going to do that. I will source them as separate data sources and store them separately. Those are the only two at this time, however I do want to move in to collecting  weather data for the games too so that we can open up data analysis opportunities to look at how weather conditions can effect games. That will most definitely be a "V2" feature though.

### Data Sources

Since we're starting focused on baseball data, we only have two sources of data, [Retrosheet.org](https://www.retrosheet.org) and [Sean Lahman](http://seanlahman.com/download-baseball-database/). These each need to be obtained in different ways. I'll dive in to each of these in their own sections.

#### Retrosheet

This data is made publicly available by the Retrosheet organization. To get a list of the files all you need to do is scrape the game files page of the website. Luckily the page is basic html and no large amounts of Javascript or anything else that would make it difficult to scrape. The data comes in zip files in a proprietary columnar storage format that is not readable by standard data solutions without a special serializer to process the data. There's a python library that can be used to read the data and process it in to different formats. Its from the [Chadwick Bureau](https://github.com/ChadwickBureau/) and called [Chadwick](https://github.com/ChadwickBureau/Chadwick/). This allows the files to be processed to CSVs at different levels of granularity.

I should be able to use the [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/) library to scrape the page and get the list of files. I could then use the [requests](https://requests.readthedocs.io/en/master/) library to download the files. I will want to use the [pandas](https://pandas.pydata.org/) library to read the files in to a dataframe. I will then use the [pyarrow](https://arrow.apache.org/docs/python/) library to write the data frames to parquet files. 

This data can also be obtained through the Chadwich Bureau GitHub as well, but that requires waiting for someone else to process the data. While it's possible, I would prefer not to wait.

#### Lahman Baseball Database

The Lahman Baseball database is public on [Sean Lahman's website](http://seanlahman.com/download-baseball-database/). This data is available in CSV format. This data is also available on the [Chadwick Bureau GitHub](https://github.com/chadwickbureau/baseballdatabank) as well. I will use the data from Sean Lahman's website as it is the original source of the data. I want to leave this specific data in CSV format as we can then use it to build and populate relational databases for demos. If I were to make this in to parquet files, I would have to process it out to use it to easily populate relational tables.
