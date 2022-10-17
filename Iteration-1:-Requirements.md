# Donaldson YouTube Comments Analysis
## Team Info
Team Name: DIY (Donaldson Information for YouTube) 
* Andrew DiFranco
* Minh Le
* McKinley Padgett
* Dissy Vargas
## Vision Statement
We want to develop a system made to gather data and information from YouTube and analyze it for the users’ sentiments based on requirements from Donaldson. Ideally, our system would use an API to gather information from Youtube for various companies/keywords, it would then analyze the comments and mark it as positive or negative. With that information, our system would analyze and create visualizations (i.e. infographics) to showcase the results. 
## Feature List
* Collect public user data from Youtube with Keywords
* Perform data analysis on data with filters/ infographics
* *  Further sort by powertrains/ comment sentiment rating, e.g.
* Summarize key findings in an auto-generated report
* Separate the information into categories (positive/negative)


## UML Use Case Diagram
![newSon drawio](https://user-images.githubusercontent.com/100322424/193341801-43820a1c-3d30-4ec7-9aa2-8313f55e391e.png)

[Use Case Diagram](https://app.diagrams.net/)

## UI Sketches

![UISketches](https://user-images.githubusercontent.com/100322424/193494907-3bd1feb5-2d6f-4602-8836-3ec871b1cf6f.png)

## Key use-cases
* Employees can input new values to generate new reports 
* Infographics can be pulled to use during meetings 
* Found data will be put into categories to assist the company in business research 
## Architecture
**Software:** The main software we will be working with is the YouTube API. It will allow us to gather necessary information about the companies/powertrains from YouTube. API requests will be executed with a python backend using the googleapiclient library. This library will help us connect unique API keys to user queries. Information pulled from these queries will then be managed using mySQL and visualized via Panda Notebook (another python library) for the report.

**Deployment Methodology:** We will create a web based application to deploy the UI that Donaldson will be able to use in order to gather data and create the infographics for analysis.  

