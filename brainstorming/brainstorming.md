# Brainstorming

This section will be a chronology of the brainstorming process for the project. This will include all of the ideas that I have for the project, and will conclude with design decisions and why they were made. As decisions and ideas are made, they will be reflected at the end of the brainstorming document for that piece of the application. If a decision is revisited or changed as the project moves forward, the revision of the decision will be added as an additional dated comment in that document.

## The Flow

To begin with, I want to lay out what the overall goal of this architecture is. We can't make a map until we understand where we want to go. This will be the goal of the application for the MVP. If this is revised as the project goes on, I will update this document to reflect that.

This document will end with a layout of the data that I need to collect and where it is. This will help with understanding what libraries I will need to access the data. This will include the data sources, the data types, and the data locations. I also want to include a data dictionary about the data. I don't have a plan to include a data catalog at this time, but if I decide that would be good later, this documentation will help populate that. I will use links where possible to the information so that I don't end up having to duplicate information to manage.

## Table of Contents

| Topic | Description |
| ----- | ----------- |
|[Fundamentals](./Fundamentals.md)|This page goes over the fundamental, or foundational concepts of the application|
|[Use Cases](../use-cases/use-cases.md)|This is the main page for the section that goes over the targeted use cases for the application. As use cases are identified or targeted, a new page will be added to document that use case here.|
|[Requirements](../brainstorming/requirements.md)|This page will go over the requirements for the application.|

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

# Requirements

## Architecture Requirements

I don't want cost to be a barrier for people to be able to use this solution. I want to create deployments for my infrastructure to be cloud/vendor agnostic, and be able to run on open source software. This way its a good tool for learning and can be used by anyone, anywhere. There is no compromise on this point. It is a foundational requirement.

### Compute

While there are probably different languages that might have characteristics that are better suited for what I'm trying to do, I'm not a full time application developer and I'm trying to minimize complexity. For data processing and application compute, I will be using Python. I know enough Python already to do what I need to do, and it can do everything I need to do between scraping, processing, and analyzing.

The architecture the compute runs on needs to be able to do a lot with a little. For that reason, I'm looking to use a Kubernetes based solution. That way I can deploy containers to do what needs to be done. I can also use configurations in Kubernetes to control scaling, it can support distributed solutions like Spark, and I can use apps and config databases to control the deployment on the cluster for deploying the needed services.

### Storage

The storage for the solution is a little bit of everything. I will need storage for:

- Relationally structured data 
- NoSQL Key/Value structured data

Also, for storage we need to adhere to the foundational requirement of using open source tooling so that it can be deployed to any cloud, public or private. Data platforms, both relational and NoSQL will run on the Kubernetes platform. The solution will need to be extensible to target specific endpoints for users to direct their files to. The solution will need to start with common protocols including  protocols used by public cloud providers since I don't expect users to only store their data in a local environment.

### Deployability

The solution will need to be built to be redeployed at each step. This means that each piece of the architecture will be accompanied by and update to the GitHub Action based build to deploy that step of the solution. Each application will include a docker file to build the container image. All deployments will be handled by GitHub action build and deploy paths that will be included in the repository.

*Using tools to configure virtual machines to run the Kubernetes cluster on is outside the scope of this solution. It will require an existing Kubernetes cluster to be deployed to.*

### Manageability

I will also be looking to add monitoring tools to the solution as well to collect logs and performance metrics. I expect this will be done with the [Prometheus](https://prometheus.io/) and [Grafana](https://grafana.com/) tools. This will allow me to monitor the solution and make sure that it is running as expected.