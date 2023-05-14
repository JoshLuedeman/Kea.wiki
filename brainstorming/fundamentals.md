# Fundamentals

This page goes over the fundamental, or foundational concepts of the application

## The Goal

As a data professional that speaks at conferences, there is a perennial problem for someone who, like me, needs to use a data set to tell a story. My career was built on using Microsoft tools to help customers solve problems, but if most technical demos using SQL Server are built on the same fictional company for almost 20 years, AdventureWorks bicycles. As I started to step out and tell stories to conference attendees about using data services to solve problems, I realized not all scenarios could be told in the context of a bicycle distributor. However to be able to tell other stories, you need to be able to download data in other scenarios. 

In this age of Machine Learning, AI, IoT, or whatever other emerging space of technology that you want to site, the one thing we are not short on are sources or types of data. I started a *big data* demo buildout a few years ago with [Bradley Ball](https://twitter.com/sqlballs) and we found MLB baseball game event data as an intriguing dataset to tell different types of stories that we expected a large group of our audiences could relate to. However, we quickly realized that getting this data once was easy, but keeping it up to date was going to be a problem long term because of the manual steps involved in collecting the data.I needed to be able to do this on a regular basis. 

As we dug in to the baseball dataset, we quickly realized that to tell a good story that attendees could relate to conceptually, I needed to be able to get complimentary data sets. This would allow us to better depict concepts that attendees see in their own environments, like bringing together data from multiple sources to derive knowledge. For instance, I also wanted to be able to collect the Lahman database, since it was a good dataset to use for demos and sessions in small relational database scenarios. I began to realize that this was a problem bigger than just baseball data, but could be used by other presenters to collect different types of data to tell different stories. This even had the possibility to be an open source tool that professionals could use to obtain different open data sets.

I started down the journey of solution architecture to lay out how the solution would need to work for this to work as I would need it to so that it would meet my requirements. What are my requirements?? Good question. I'm glad you asked. I wanted the solution to be the following:

- Easy
    - Easily and repeatably deployable
- Repeatable
    - The solution should be able to update the data when the previous season's data is released
- Extensible
    - The data should be able to be used in multiple ways from different data solutions
        - I didn't know yet what exactly that meant, but knew that I wanted this solution to be able to be useful as needs changed
- Simple
    - The solution should be simple to deploy so that it could be useful to those who want to use the data for learning data services, solutions, tools, or even data science
- Scalable
    - I wanted to make sure that it could be scaled out to speed up processing, but also scale out the types of data that it could process

These are brave goals as you can see, but I felt it was possible. My goal outside of this solution, was to also make my journey available to others to learn from as well. I wanted to make videos, blogs, and other materials available to those who wanted to learn how I made this solution so that they could learn from my journey. The good stuff, and the not so good stuff. Every thing will be put in to blog posts on [my blog](https://joshluedeman.com), [docs](../docs/README.md) in this repository, and videos on the [Tales from the Field YouTube channel](https://www.youtube.com/@Tales-from-the-field). As I create those, I will try to add links and embedded videos to the docs that I cover in that content. 

Now that we got that out of the way, let's start doing the research to figure out how to make this happen.