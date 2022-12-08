
***
 # Requirements Analysis Document (RAD)
## Introduction
1. Purpose of the system: 
   - The purpose of our system is to create a system to provide sentiment analysis for Donaldson. Donaldson wants to see the general public sentiments to certain keywords. Our system specifically looks through YouTube comments. It grabs comments from videos that match the keywords provided by Donaldson and then analyzes whether those comments are positive/negative/or neutral. Using that information, it then creates a report to provide a visual for Donaldson to see. 
2. Scope of the system
   - The system will allow Donaldson to run sentiment analysis on different keywords. Our initial system will take the list of powertrains and companies they have provided us with, but they will be able to change the form and use the system with other values. It will run the analysis then the company will be able to see the report in a way that separates out the information. 
3. Objectives and success criteria of the project
   - Have a system that grabs all the necessary YouTube handles
   - Look at all the keywords (powertrains and companies provided by Donaldson)
   - Create a report for Donaldson using the information grabbed by our system 

4. Definitions, acronyms, and abbreviations
   - Sentiment Analysis: process of detecting positive or negative sentiment within a text (in our case YouTube comments) 
   - Vader Analysis: The system we are using to run our sentiment analysis
   - UI: User Interface
   - Report: The visualization of data we will be giving to Donaldson
5. References
   - vaderSentiment: https://github.com/cjhutto/vaderSentiment
   - API Tools: https://developers.google.com/youtube/v3
   - MySQL Python Connector: https://www.mysqltutorial.org/python-mysql/
   - Donaldson: https://www.donaldson.com/en-us/
## Current system
There is no current system for this at Donaldson as far as we are aware.
## Proposed system
1. Overview
    - Our system is meant to provide Donaldson with a way to provide sentiment analysis. We will pull YouTube comments from YouTube. Our system grabs the comment, the author name, the replies, likes, the title of the video, and the date posted. It will then use Vader to conduct sentiment analysis. It will put the comments into categories like positive/negative/neutral. Then the other information we gathered for it will be posted alongside to provide more context behind the context. As of now this is all that our system is doing. 
 
1. Functional requirements
   - Grab YouTube comments
   - Analyze comments, using Vader analysis 
   - Once the information is cleaned and separated, it should be put into categories for analyzation.
   - Graph out the analyzation 

1. Non functional requirements
   - Usability: The product is created to provide YouTube sentiment analysis specifically from Donaldson. This application can help them decide what type of powertrains is setting the trend in the world by analyzing their client's and their audiences' YouTube videos and comments.
   - Reliability: The data will be saved in the database so that it can be editable.
   - Performance: As far as we've been told Donaldson is only concerned with the report our system will run. They did not set any performance requirements. They are more concerned with what the report includes. It appear they want to see the type of information we are grabbing when they run the report
   - Supportability: Most of the machines that run Windows, Mac, and probably Linux are capable of running our applications. Our packages (Python, Panda, MySQL) are mainly developed in Windows.
   - Implementation: So far we've used a YouTube API and Vader. Our software is built to be run on a laptop or desktop device. It can handle the current number keywords and powertrains given to us by Donaldson, but we have not attempted to run it using larger sizes. 
   - Interface:  Donaldson did not request an interface. We plan to build a simple one (if time allows) so that Donaldson employees are more easily able to use our software to run reports. We are unsure if they are going to be using the reports more than once or simply want the information once. They could easily choose not to use the interface and instead run the code itself. It should be relatively easy to understand after we add the data visualization portion. 
   - Packaging: There are certain packages that have to be installed so that our code can run. We could explain this in a user manual or by prefacing it in a comment in our code when it's delivered to Donaldson. 
   - Legal: Although all data used is publicly available information, we must store it utilize it within ethical and legal guidelines. Furthermore, this data will be retrieved and analyzed through a suite of tools created by other developers. Credit must be cited accordingly when appropriate to avoid any copywrite infringement/ misplaced credit.

1. System Models
   - Use Case Model


![RealUML3](https://user-images.githubusercontent.com/114169847/196304734-2e4bc84f-5de1-4b37-a8c2-e4c79fd25357.png)
   - **Object model**
![Donaldson Sequence Diagram](https://user-images.githubusercontent.com/16281716/198915095-6d6b3981-f67b-4b22-be36-cbfd1ef388a5.png)
   - **Dynamic model**
![UpdatedArch drawio](https://user-images.githubusercontent.com/114169847/198927750-89550e72-d655-4478-9f9b-9cff49b50379.png)
   - **Architecture**
![Donaldson Class Diagram](https://user-images.githubusercontent.com/16281716/198908767-13ee8570-57ed-46ad-b594-d342d9df9632.png)
   - **User interface—navigational paths and screen mock-ups (Due to time constraints, we have made the decision not to implement a User Interface. **
![UISketches](https://user-images.githubusercontent.com/100322424/193494907-3bd1feb5-2d6f-4602-8836-3ec871b1cf6f.png)

## Glossary
   - YouTube API(Application Programming Interface): The YouTube API is what we use to incorporate functions used on the YouTube website onto our software. The API is what allows us to request information from YouTube and pull it so that we can run VADER analysis on it. 
   - Sentiment Analysis: This is what Donaldson is asking us to do. Sentiment analysis (at least with Vader) is assigning a value to each comment that defines if it's positive, neutral, or negative depending on the words used within that comment. 
   - VADER(Valence Aware Dictionary and sEntiment Reasoner): VADER is usually used for sentiments in social media such as YouTube, Twitter, Facebook, and more. It's a lexicon and rule-based sentiment analysis tool. Essentially what VADER looks at the words within the comment and determines if it has a positive/negative sentiment to it. It can be used to determine an audience's general attitude towards a topic. 

## First Implementation
Give a summary of code developed for the first implementation. List the developed code structure (with subsystems), the names of the programs, and their functionality briefly explained (with links to the related program code on GitHub).

#### Sample Data 
We have gathered sample data from a few of the companies' YouTube channels. It includes statistics from the channels themselves, all videos for a particular channel and comments made on those videos. They are linked below. 

[Video Comments](https://github.com/mckinleypadgett/Donaldson-YouTube-Analysis/blob/main/Prototypes/all_comments.csv) \
[Video ID Data](https://github.com/mckinleypadgett/Donaldson-YouTube-Analysis/blob/main/Prototypes/all_videos.csv)\
[Channel Statistics](https://github.com/mckinleypadgett/Donaldson-YouTube-Analysis/blob/main/Prototypes/channel_stats.csv)

#### Data collection from YouTube API
[youtubeData.py](https://github.com/mckinleypadgett/Donaldson-YouTube-Analysis/blob/main/Prototypes/youtubeData.py) includes functions to get YouTube channel statistics to include:
* Channel name
* Subscribers
* Number of videos
* Number of total views

It also allows us to get the names and ids of all videos from a specific channel and to gather the comments made on each of those videos

#### Sentiment Analysis
[Sentiment.py](https://github.com/mckinleypadgett/Donaldson-YouTube-Analysis/blob/main/Prototypes/Sentiment.py) is the portion of our code that takes the comments from each video and feeds it through the Vader Sentiment Analyzer. It also includes a formula developed by our team to add a weight to each comment to include the baseline Vader sentiment along with the number of likes a comment receives (to be interpreted as support for that comment).



_References:_
_[Use Case Model Tutorial](http://csis.pace.edu/~marchese/SE616_New/Tutorials/Use%20Case%20Diagrams.pdf)_
_[Object/Domain Model Tutorial](http://csis.pace.edu/~marchese/SE616_New/Tutorials/DomainModel-UML_short.pdf)_
_[Sequence Diagram Tutorial](http://csis.pace.edu/~marchese/SE616_New/Tutorials/Sequence%20Diagram%20Tutorial.pdf)_
_[Sommerville's Case Studies](https://iansommerville.com/software-engineering-book/case-studies/)_
_[User Flow Tools and Templates](https://www.mockplus.com/blog/post/user-flow-tools)_
_Example: [Online (mobile) Shop](https://overflow.io/s/JFYWDY?node=ea0b2b6b)_
_Submission_
_In the Wiki pages of the repo, create a page named “Iteration 3 - RAD and First Implementation”. Submit all requirements (above) in this page._
_Wiki text should be formatted using markdown. See: [Adam's Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for a few tips. Or https://github.com/tchapi/markdown-cheatsheet/blob/master/README.md._
_You will need to make a well-organized and readable wiki page._
_Use [draw.io](http://draw.io/) to draw UML Use Case Model, UML Class Diagrams (domain model) and Architecture, UML Sequence Diagram(s), UML State Chart Diagram(s)._
_Print the wiki page as PDF and upload to BB._