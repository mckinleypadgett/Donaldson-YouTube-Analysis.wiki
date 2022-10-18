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

# Feature List:
Improved list the features from the previous iteration. Identify key features of your project, the features or use-cases you plan on targeting first for implementation, and the "if time permits" features as extended features.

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
* Sentiment Analysis - This will be the actual analyzation of the data. The Donaldson client can choose to see either the company or powertrain analysis or both. 
* Data Collection - This will be the list of companies/powertrains that they want our system to consider. 


# Sequence Diagrams: 
Key use-cases explained as sequence diagrams (a few of them) to identify key components of the system.
![Sequence Diagram](https://user-images.githubusercontent.com/65459910/196313285-2452fcac-465e-4f55-92bb-5d6adf22fdf2.jpg)

# Architecture: 
![Arch](https://user-images.githubusercontent.com/114169847/196313811-1dcdaaf5-470b-4c55-b6fe-7ebb37c54fa6.png)


**Backend:**
* Python


**Frontend:**
* HTML
* CSS
* JavaScript

**Database/Server:**
* MySQL
* AWS

**APIs/Packages:**
* YouTube Data API
* Google API Client Library for Python
* Pandas library for Python
* Seaborn library for Python
* importlib.resources for Python

How it Works:
* **Controller** will filter by channel_id attribute and is directly interfaced with **user** (donaldson)
* **Model** will determine if controller request is previously saved information (in **AWS** as file) or if the information is new (requests the **YouTube Database**)
* * Raw data is received and Business Logic is executed (sentiment analysis conducted)
* Business Logic data is sent to **View** where information will be formatted for user-readability
* * Employs Panda Python library, JS, CSS and HTML
* **View** sends the formatted data to the **user** (donaldson)
# UML Class diagram(s):

![classDiagram drawio (2)](https://user-images.githubusercontent.com/16281716/196316110-bd67edb1-6784-4801-aec2-d7aada5e0c7a.png)

* The goal here is to make an initial crack at what the data structures and actions/methods will be for your application.
* You don't need the fanciest class diagrams but we do expect appropriate use of associations, including the multiplicity (0..n, 2, *, etc) and whole-part (diamond) annotations; use the proper arrow for inheritance; and, include fields not otherwise shown in the diagram as well as methods (no getters/setters, just meaty stuff) in the class box. Check this reference [design lecture notes](http://pl.cs.jhu.edu/oose/lectures/design.shtml#uml). Give examples and list the features of UML you need to use.
* The diagram(s) should be reasonably complete in that associations and actions (aka methods) alluded to in the use-cases/storyboards should be shown in the diagram.
* Keep the diagrams from becoming so big and the edges so tangled that it is not readable. An unreadable diagram is a useless diagram. For instance, don't include obvious stuff like getter/setter methods.
* Consider diagramming each package/component separately so there are many small diagrams instead of one large diagram.
# Initial code:
* For this iteration the goals are to get everyone with a good development environment, getting familiar with the development stack you are using, and writing initial code.
* If you want to write some prototyping code to test some library or framework you are using, put it in a special spot in your Github repository, for example in a prototyping/ directory.
* You are required to have at least something there, including a hundred (or more) lines of original code. Please add a sentence or two to the wiki under this heading describing your initial implementation.
* All members of the group need to be able to have the dev stack stood up on their own development platform.
* Everyone will also need to make at least one commit to the GitHub repo for the group. If it is just a line in the readme so be it, but you need to have checked out the repo on your own computer and made the change there, don't just use the GitHub interface to edit.
# Project Timeline:
[Project Timeline](https://docs.google.com/spreadsheets/d/10k-NErMkcSa20JmWdKyPWexjr91gyEVVcaDZREsb7EQ/edit?usp=sharing)
![Screenshot (24)](https://user-images.githubusercontent.com/100322424/196329832-8e761a7e-d809-4a69-83ee-bc7fac7132f1.png)

* Make sure you have project backlog created in the Projects tab of your GitHub projects repo. Assign tasks to your team members.
* Make a project timeline chart (using google sheets) to show your project's planning of activities, dependencies, and task assignments. Add a snapshot of it here. Make sure that all task deadlines finish by the end of the semester before project presentation.
# Submission
1. In the Wiki pages of the repo, create a page named “Iteration 2 - Design”. Submit all requirements (above) in this page.
1. Wiki text should be formatted using markdown. See: [Adam's Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for a few tips. Or https://github.com/tchapi/markdown-cheatsheet/blob/master/README.md.
1. You will need to make a well-organized and readable wiki.
1. Use [draw.io](http://draw.io/) to draw UML Use Case Model and UML Class Diagrams, as well as Architecture.
1. Print the wiki page as PDF and upload to BB.
# Reading
* [UML Class Diagram Tutorial](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-class-diagram-tutorial/)
* [UML Class Diagram by Ambler](http://agilemodeling.com/artifacts/classDiagram.htm)
* [UML Use Case Diagram by Ambler](http://www.agilemodeling.com/artifacts/useCaseDiagram.htm)
* [JHU lecture notes on requirements capture phase](http://pl.cs.jhu.edu/oose/lectures/requirements.shtml)
* [UI/UX Sketching Techniques](https://uxdesign.cc/ui-ux-sketching-techniques-101-7e91d854ae3d)
* [Guide to UI/UX Tools 2020](https://www.karimmuhtar.com/the-definitive-guide-to-different-ux-design-tools-in-2020/)
* [Design Patterns Tutorial from SourceMaking](https://sourcemaking.com/design_patterns