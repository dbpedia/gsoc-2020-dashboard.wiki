# About

* Name: Karan Bhaveshbhai Kharecha
* Mentor: Luca Virgili
* Co-mentors: Sebastian Hellmann, Jan Forberg
* Proposal: [Dashboard for Language/National Knowledge Graphs](https://drive.google.com/file/d/128tpjrR60Ag13qLKgz0j4Daq703fnofD/view?usp=sharing)
* DBpedia support page: [https://dbpedia.atlassian.net/wiki/questions](https://dbpedia.atlassian.net/wiki/questions)

# Project Progress

**[26/08/2020]:**  As per the last meeting, I made the changes and plotted dynamic bar chart that changes that changes itself as per the click events on the ontologies' treemap and zoomable sunburst. Additionally, I made changes in the test cases as new SPARQL query was used and response parsing was changed.

**[25/08/2020]:**  Meeting with mentor Luca and Jan for discussion for few final changes that were required for DBpedia community's feedback.

**[21/08/2020]:**  Meeting with mentor Luca for discussion on final deliverable of dashboard. This meeting included discussions related to documentation, test cases, creating blog/gist to provide the link of the project for final evaluation. In addition to this, we also discussed few more ideas that will be implemented after GSoC gets over.

**[17/08/2020]:**  After test cases, next step is to build continuous integration pipeline using GitHub actions that will help even after GSoC, when multiple developers will be contributing to this project. I studied the concepts of CI/CD pipelines to develop a robust workflow. However, at present,  deployment is done manually on assigned DBpedia's server. Hence, next step is to include continuous deployment. This step will add more commands to .yml file of the repository. These additional commands will build docker image file and after the successful build, it will be deployed on DBpedia's server.

**[14/08/2020]:**  These days, I am building test cases for different scanarios. These test cases will help in determining the quality of code that has been written. The dashboard highly relies on the connectivity with the endpoint, and the response format. Therefore, there are several methods that validates the response and convert it to usable data structures. These methods are critical as they produce specific type of data structures, that are used for plotting graphs. Moreover, test cases to validate the cached files are also included in the code. Below images show the two test cases that validates the cached files and json parser method.

![homepageplots](https://raw.githubusercontent.com/dbpedia/gsoc-2020-dashboard/master/wiki/test_datafiles.png)

![homepageplots](https://raw.githubusercontent.com/dbpedia/gsoc-2020-dashboard/master/wiki/test_jsonparser.png)

**[12/08/2020]:**  I completed the funtionality of storing statistics of current latest core in the file and retrieving from it rather than querying the endpoint.

![homepageplots](https://raw.githubusercontent.com/dbpedia/gsoc-2020-dashboard/master/wiki/general_stats_1.png)

![homepageplots](https://raw.githubusercontent.com/dbpedia/gsoc-2020-dashboard/master/wiki/general_stats_2.png)

**[10/08/2020]:**  These days, I am working on the documentation, test cases and file caching. I explored several ways to implement the functionality that includes caching the data. This will help in loading the data faster than before as statistics will not be calculated everytime the code changes. Additionally, when the latest-core is updated, statistics of previous version will be preserved.

**[06/08/2020]:**  Meeting with all the mentors to discuss plans for the final month of Google Summer of Code. In this meeting, we discussed about the documentation, tests, final product delivery and new ideas that is to be implemented in the dashboard. The new ideas include usage of GitHub API and Docker's SDK. Therefore, I will again draft the ideas and post them in the community forum for the feedback. Additionally, I posted in the forum and Slack channel about the feedback of existing dashboard. Based on community's feedback, I will implement new functionalities and improve the dashboard.

**[03/08/2020]:**  I made changes in the dashboard in the about page for displaying the basic description of the project. This page will include more content link to the GitHub repository, forum of DBpedia and other details related to the dashboard.

**[29/07/2020]:**  I successfully integrated treemap and zoomable sunburst in the dashboard with toggle button that helps users in switching between these two visualizations.

![homepageplots](https://raw.githubusercontent.com/dbpedia/gsoc-2020-dashboard/master/wiki/homepageplots_2.png)

![homepageplots](https://raw.githubusercontent.com/dbpedia/gsoc-2020-dashboard/master/wiki/homepageplots_1.png)

**[27/07/2020]:**  I am coding for the toggle button that helps users in switching the visualization of treemap and sunburst in the common part of the dashboard. This helps in saving the space required on the dashboard. These two graphs are for the same purpose but each of them has its own specifications and use cases. Additionally, I have also included the "about" page in the dashboard and where I will include the information about the dashboard like why it is designed and what problem does it solve. My next step includes designing the documentation page where I will be writting the content that helps users to use the dashboard in effective way.

**[25/07/2020]:**  These days I am working on exploring the plotly library and recently plotly introduced the treemap plot. So, as per the discussions with mentors, I am re-designing the dashboard and plotting the zoomable sunburst and treemap on a single page. Initially, for treemap there was a problem with integration with the flask framework as I was using the library d3.js but now plotly provides the support for treemap (https://plotly.com/python/treemaps/). Below image shows the view of sample treemap that represents the hierarchy:

![sample treemap](https://raw.githubusercontent.com/dbpedia/gsoc-2020-dashboard/master/wiki/sampletreemap.png)

**[23/07/2020]:**  Meeting with mentors (Luca and Jan) for feedback of the design and modifications for visualization of sunburst and bar charts. Modification of sunburst includes making it zoomable and limit the levels of hierarchy. For this feature, I am exploring how to integrate d3.js' functionality with plotly and flask.

**[20/07/2020]:**  In these days, I started with designing the general analytics page of the dashboard by querying the latest core to get the statistics of classes, triples and properties. Additionally, I am working on integration of the SPARQL query editor with the functionality to display the result in different formats

**[17/07/2020]:**  I completed the design of mockups and submitted in the slack channel where my mentors will review them and give comments on each one of them. Based on the comments, I will make changes and create the home page that will be embedded in the live dashboard.

**[16/07/2020]:**  Meeting with the mentor to discuss next steps about adding new statistics from SPORTAL paper's SPARQL queries and submitting the mocks for whole dashboard for reviews and comments.

**[11/07/2020]:**  In these days, I explored tools for prototyping all the webpages of the dashboard and described future plans for home page of the dashboard. For home page, I decided to follow one of the research papers suggested by my mentors for SPARQL queries. Based on the queries, I will display the general statistics of the loaded data core of the dbpedia.

**[09/07/2020]:**  Meeting with mentors (Luca and Jan) to discuss next steps about adding new statistics from SPORTAL paper's SPARQL queries and designing mocks for whole dashboard.

**[04/07/2020]:** These days, I worked on installing the required tools on the DBpedia's server to deploy the dashboard and run _dockerized-dbpedia_. I uploaded the dashboard's docker image on docker hub and pulled it on DBpedia's server. Lastly, I deployed the dashboard on the server (live prototype). As the dashboard will use latest core for all the analysis and visualizations, I ran the _dockerized-dbpedia_ to query the latest core. Downloading, Storing and Loading phases of the latest core took almost 12 hours, after which I connected the latest core with the dashboard. At this point, the visualizations have all the statistics of latest core data.

![sunburst of ontologies hierarchy of latest-core](https://github.com/dbpedia/gsoc-2020-dashboard/blob/master/wiki/sunburst.png)

**[02/07/2020]:** Meeting with mentors to show the progress of designing the treemap and solve the issues of server deployment.

**[30/06/2020]:**  I explored the docker SDK to handle several events of dockerized-dbpedia's docker images. I pushed the docker image of the dashboard on the dockerhub for testing purpose. Additionally, I made changes in the python code to save the results of SPARQL queries in local files that acts as caching.

**[25/06/2020]:** Meeting with all the mentors to discuss about the deployment on the server and plotting the hierarchy graph like treemap. The treemap of ontologies hierarchy consists of classes count with zoomable functionality. I referred this link to design the treemap:
[http://bl.ocks.org/ganeshv/6a8e9ada3ab7f2d88022](http://bl.ocks.org/ganeshv/6a8e9ada3ab7f2d88022)

**[22/06/2020]:** I added polar charts of first three popular classes and their instances count. Along with this, I also implemented the design of fetching the data from json files that are saved after getting the response of SPARQL queries. This helps in displaying the results faster on the dashboard as processing queries may take some time. Therefore, data from the last query response will be stored in the file that will be further process for the visualization.<br>

**[21/06/2020]:** I made changes in the dashboard by adding tabs to visualize multiple charts. In addition to this, I added loaders and callbacks for the visualizations. <br>

**[18/06/2020]:** Meeting with all the mentors on Google Meet to discuss steps about the visualizations of instances count and discussion of SPARQL queries to get the instances count of popular classes. <br>

**[15/06/2020]:** In these days, I studied the processes of docker containers to dockerize the dashboard. <br>

**[12/06/2020]:** Meeting with all the mentors on Google Meet to discuss steps about the prototype and other visualizations for the dashboard. Additionally, deployment on the dbpedia's server using docker container was also discussed. Furthermore, I made changes in the source code by adding the dockerfile to dockerize the application. <br>

**[11/06/2020]:** I committed the code for initializing the dashboard web application. The task was to pull the data from the dbpedia's server using SPARQLWrapper and parse the JSON response in order to visualize the data. I explored the plotly library for plotting the sunburst chart.<br>

**[08/06/2020]:** In these days, I worked with dbpedia's database for fetching the ontology classes and explored the hierarchy. As dbpedia has hundreds of classes and subclasses, it is quite difficult to instantly get the information of the required class. Hence, I worked on fetching the data by executing specific SPARQL queries for the visualization.<br>

**[04/06/2020]:** Meeting with all the mentors on Google Meet to discuss the comparisons of the results that were obtained by executing the SPARQL queries.<br>

**[01/06/2020]:** I made an initial commit of the _project structure_ in the repository. Additionally, I started with the _rdflib's SPARQLWrapper_ library to query the endpoint. Moreover, the reason behind using this library is that, it provides methods that handle the requests efficiently, which is better option than requesting the endpoint manually using _requests_ package of python. My next step includes exploring SPARQLWrapper completely to execute complex queries to the endpoint.<br>

**[28/05/2020]:** Meeting with all the mentors on Google Meet to discuss steps about metrics calculation using SPARQL queries and explore rdflib python library.<br>

**[24/05/2020]:** I am exploring libraries to query the endpoint and as discussed with the mentors, priority will be given to the rdflib as it is a popular standard library. I am also going to explore sparql-client which is similar to rdflib. Apart from this, I am studying to figure out how different versions of the latest core can be determined to show the rate at which the data is increasing.<br>

**[21/05/2020]:** Meeting with all the mentors on Google Meet to discuss steps about visualization on the dashboard and selection of queries for statistical analysis.<br>

**[18/05/2020]:** I performed SPARQL queries on the DBpedia platform from the profiling research paper. In  order to run Dockerized DBpedia, I installed docker and learned the basics of creating image file and composing the docker.<br>

**[15/05/2020]:** I got started with reading the research papers that were given to me and studied how the SPARQL queries work. Papers of performing statistical analysis and profiling using SPARQL queries were given.<br>

**[14/05/2020]:** Meeting with all the mentors on Google Meet to discuss _Getting Started_ phase of the project.<br>

**[04/05/2020]:** Proposal acceptance and community bonding period started.<br>
