Your document needs to include all of the following components.

# Donaldson YouTube Comments Analysis

# Team Info:
 Team Name: DIY (Donaldson Information for YouTube)

* Minh Le
* Dissy Vargas
* Andrew DiFranco
* McKinley Padgett


# Vision Statement: 
We want to develop a system made to gather data and information from YouTube and analyze it for the users’ sentiments based on requirements from Donaldson. Ideally, our system would use an API to gather information from YouTube for various companies/keywords, it would then analyze the comments and mark it as positive or negative. With that information, our system would analyze and create visualizations (i.e. infographics) to showcase the results.

### Key Features
1. Data Collection
   a. Use company list provided by Donaldson to create a list of YouTube channel ids for companies that have a YouTube channel 
2. Analysis
Use the collected information (YouTube comments, subscribers, general information about the company) 
3. Report
The reports will be in the form of infographics separating the information found. It will separate by companies, powertrains, positive/negative, and more categories. 
### If Time Permits

# UML Use Case Diagram: 
![RealUML3](https://user-images.githubusercontent.com/114169847/196304734-2e4bc84f-5de1-4b37-a8c2-e4c79fd25357.png)

Improved use case model from the previous iterations.

# Key use-cases: 
* Report - A Donaldson client will be able to see reports of their inputted data. The report will be in the form of an infographic as seen in the UI sketches. 
* Sentiment Analysis - This will be the actual analysis of the data. The Donaldson client can choose to see either the company or powertrain analysis or both. 
* Data Collection - This will be the list of companies/powertrains that they want our system to consider. 


# Sequence Diagrams: 

![Donaldson Sequence Diagram](https://user-images.githubusercontent.com/16281716/198915095-6d6b3981-f67b-4b22-be36-cbfd1ef388a5.png)

# Architecture: 
![UpdatedArch drawio](https://user-images.githubusercontent.com/114169847/198927750-89550e72-d655-4478-9f9b-9cff49b50379.png)



**Backend:**
* Python


**Frontend:**
* HTML
* CSS
* JavaScript

**Database/Server:**
* sqlite3
* AWS

**APIs/Packages:**
* YouTube Data API
* Google API Client Library for Python
* vaderSentiment for Python
* Pandas library for Python
* Seaborn library for Python
* importlib.resources for Python

How it Works:
* **Controller** will filter by channel_id attribute and is directly interfaced with **user** (donaldson)
* **Model** will determine if controller request is previously saved information (in **AWS** as file) or if the information is new (requests the **YouTube Database**)
* * Raw data is received and Business Logic is executed (sentiment analysis conducted)
* Business Logic sentiment is conducted and sent to **View** where information will be formatted for user-readability
* * Employs Panda Python library, JS, CSS and HTML
* **View** sends the results of the sentiment analysis to the **user** (donaldson)
# UML Class diagram(s):

![Donaldson Class Diagram](https://user-images.githubusercontent.com/16281716/198908767-13ee8570-57ed-46ad-b594-d342d9df9632.png)

# Initial code:

The initial implementation of the code tests some basic data collection from the YouTube API and displays it as a data frame. Knowing that this works, we will be gathering the rest of the channels to collect data from. There is an implementation in the main repository as well as in the prototype directory.

[Initial code](https://github.com/mckinleypadgett/Donaldson-YouTube-Analysis/blob/main/Prototypes/youtubeData.py)

All the comments from some of the YouTube channels we managed to pull for the prototype:

[All comments](https://github.com/mckinleypadgett/Donaldson-YouTube-Analysis/blob/main/Prototypes/all_comments.csv)\
[All channel IDs](https://github.com/mckinleypadgett/Donaldson-YouTube-Analysis/blob/main/Prototypes/all_videos.csv)\
[Channel Statistics](https://github.com/mckinleypadgett/Donaldson-YouTube-Analysis/blob/main/Prototypes/channel_stats.csv)

# Project Timeline:
[Project Timeline](https://docs.google.com/spreadsheets/d/10k-NErMkcSa20JmWdKyPWexjr91gyEVVcaDZREsb7EQ/edit?usp=sharing)
![Screenshot (27)](https://user-images.githubusercontent.com/100322424/198923738-3f1e67f9-589e-4cec-80f9-83eaa9e1921a.png)



