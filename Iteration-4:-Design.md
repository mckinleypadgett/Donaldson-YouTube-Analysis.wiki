The results of the system design process are recorded in the System Design Document (SDD). This document completely describes the system at the architecture level, including subsystems and their services, hardware mapping, data management, access control, global software control structure, and boundary conditions. The SDD should define a virtual machine that implements all requirements in the RAD, and it should provide a foundational guide for further implementation details all the way to an executable solution.

Note that the SDD is a "live" document that should be incrementally expanded and refined during review cycles.

**Audience**
  - Team Members: Andrew DiFranco, Minh Le, Mick Padgett, Dissy Vargas

## To do:
1. Complete Software Design Ddocument (SDD) (below) and submit a PDF copy to Blackboard,
1. Continue implementation,
   - Actively use GitHub for (a) source code development, (b) project management, (c) issue resolution. These will be graded according to individual team members' activity and participation.
   - Update wiki pages for requirement and design changes during development.
   - Make sure that your design and implementation are synced.
## System Design Document (SDD)
1. Introduction
   - Purpose of the system
     - The purpose of our system is to create a system to provide sentiment analysis on specific powertrains and companies for the Donaldson company. Donaldson wants to see the general public sentiments to certain keywords. Our system specifically looks through YouTube comments. It grabs comments from videos that match the keywords provided by Donaldson and then analyzes whether those comments learn more towards positive/negative/or neutral. Using that information, it then creates a report to provide a visual for Donaldson to see. 
   - Design goals: 
     - Successfully grab all the YouTube handles for different companies 
     - Grab all the appropriate comments with relevant keywords
     - Record the instances of those comments in a database 
     - Run VADER sentiment analysis on the comments within the database
     - Create a report using the comments + sentiment analysis results found 
   - Definitions, acronyms, and abbreviations
     - Sentiment Analysis: process of detecting positive or negative sentiment within a text (in our case YouTube comments) 
     - Vader Analysis: The system we are using to run our sentiment analysis
     - Report: The visualization of data we will be giving to Donaldson
   - References
     - API Tools: https://developers.google.com/youtube/v3
     - MySQL Python Connector: https://www.mysqltutorial.org/python-mysql/
     - Donaldson: https://www.donaldson.com/en-us/
   - Overview
     - Donaldson wants to get a summary about how the general public feel about products they are considering. They want to check out various social media sites for any mention about keywords. Our software will be looking specifically at YouTube comments. Donaldson has provided a list of companies and powertrains that they want us to analyze. We are using a YouTube API to find and pull the appropriate comments, then using VADER to run sentiment analysis, and tying it together with data visualization. 
1. Current software architecture
Explain the existing system (if you do not have, skip).
1. Proposed software architecture
   - Overview
   - Subsystem decomposition
     - A [UML Package Diagram](https://www.uml-diagrams.org/package-diagrams-overview.html) to depict the packages or subsystems in your system.
     - ![UMLDeploy drawio](https://user-images.githubusercontent.com/100322424/202769116-74547773-5a87-42a7-8c56-a7ac17f73457.png)
   - Hardware/software mapping
     - A [UML Deployment Diagram](https://www.conceptdraw.com/examples/online-shopping-hardware-software-mapping) to depict what software components are deployed on what kind of hardware components.
![deployDi drawio](https://user-images.githubusercontent.com/100322424/202799955-c407999c-0adc-4848-a98d-18a960d020c7.png)

   - Persistent data management
     - A database model such as [Entity-Relationship Diagram](https://drawio-app.com/entity-relationship-diagrams-with-draw-io/) ([video](https://www.youtube.com/watch?v=lAtCySGDD48)) or a [NoSQL data model](https://docs.mongodb.com/manual/core/data-modeling-introduction/).
![EntityRelationship drawio](https://user-images.githubusercontent.com/100322424/202779972-c7bb5cf7-d878-4739-a2ba-deb8f995eeb3.png)

   - Access control and security
     - We are currently not accounting for access control and security. This is due to the time constraints we have on the project. Further down the line it would be a smart move to implement a user login and password. This would give our program the security it needs. One potential issue that could arise from this is unauthorized people having access to the database. This could be accounted for by implementing a username and password function, but Donaldson has not specifically requested this option be added. This could be because they are planning on integrating the software into their own system, which would already have certain access control and security features.  
   - Global software control
     - This software is not meant for the general public. This is software built specifically to meet the requirements requested by the Donaldson company. No one should be able to edit or even run the program unless it has been distributed by the company, but due to the fact that we are not implementing any security controls other people could access the database information if the software is given out. Requests are immediately sent out when run by our software. We do not offer the ability to configure the data provided, but it could be changed by editing the code. 
   - Boundary conditions
     - To start off with, the program does not automatically update. An employee will have to run the data, then our software will grab the latest information and perform the aforementioned tasks. Startup is easy, as it only requires the necessary packages and code to be able to be run, which we will provide when we deliver our project. As for shutdown, the system will stop running after it has gone through the analysis and the report. Some error behavior can be found in cases where companies may not have a YouTube handle, there are multiple YouTube channels with similar names, or other cases where it may incorrectly grab the handle. 

1. Subsystem services
   - UML Class Diagram for each subsystem in 3.ii
   - ![RealUML3](https://user-images.githubusercontent.com/114169847/196304734-2e4bc84f-5de1-4b37-a8c2-e4c79fd25357.png)

**Glossary**
  - Powertrain: Technically speaking, a powertrain is an assembly of components that push vehicles. More relevantly, we have been given a list of powertrains to look at by Donaldson. They want to look at these specific items as it relates back to what they're currently working on. 
  - Companies: Anytime companies are mentioned, we are referring to the list of companies that Donaldson gave to use as keywords. 
  - YouTube API(Application Programming Interface): The YouTube API is what we use to incorporate functions used on the YouTube website onto our software. The API is what allows us to request information from YouTube and pull it so that we can run VADER analysis on it. 
   - Sentiment Analysis: This is what Donaldson is asking us to do. Sentiment analysis (at least with Vader) is assigning a value to each comment that defines if it's positive, neutral, or negative depending on the words used within that comment. 
   - VADER(Valence Aware Dictionary and sEntiment Reasoner): VADER is usually used for sentiments in social media such as YouTube, Twitter, Facebook, and more. It's a lexicon and rule-based sentiment analysis tool. Essentially what VADER looks at the words within the comment and determines if it has a positive/negative sentiment to it. It can be used to determine an audience's general attitude towards a topic. 

**Appendix. Project Plan**
  - As of now we have a limited amount of time before the project delivery date. We've had to reevaluate priorities and fix our working dynamic. For now, we've decided to split up the work based on three objectives. 
    - Database: Originally, we were using .csv files for all of our information. We decided using a database may be the more efficient option for storing all of the information we gathered. 
    - Sentiment Analysis: Our sentiment analysis is currently only working with a portion of the keywords needed. This needs to be updated to work on all the data we have collected. 
    - Data Visualization: This is the final step of our project. Once all the information has been analyzed, we then need to run a report to provide a visual. It would show aspects of our information such as the frequency of keywords, the positive/negative frequency of words, and more relevant information on the keywords. 
  - **Updated Project Timeline:** https://docs.google.com/spreadsheets/d/10k-NErMkcSa20JmWdKyPWexjr91gyEVVcaDZREsb7EQ/edit#gid=0
1. Reference.
   - [SDD explanations](https://www.cs.fsu.edu/~lacher/courses/COP3331/sdd.html).