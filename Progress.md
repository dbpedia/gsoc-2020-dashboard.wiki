### 2-3 lines about your daily/2 days work

# About

* Name: Karan Bhaveshbhai Kharecha
* Mentor: Luca Virgili
* Co-mentors: Sebastian Hellmann, Jan Forberg
* Proposal: [Dashboard for Language/National Knowledge Graphs](https://drive.google.com/file/d/128tpjrR60Ag13qLKgz0j4Daq703fnofD/view?usp=sharing)
* DBpedia support page: [https://dbpedia.atlassian.net/wiki/questions](https://dbpedia.atlassian.net/wiki/questions)

# Project Progress

**[22/06/2020]:** I added polar charts of first three popular classes and their instances count. Along with this, I also implemented the design of fetching the data from json files that are saved after getting the response of SPARQL queries. This helps in displaying the results faster on the dashboard as processing queries may take some time. Therefore, data from the last query response will be stored in the file that will be further process for the visualization<br>

**[21/06/2020]:** I made changes in the dashboad by adding tabs to visualize multiple charts. In addition to this, I added loaders and callbacks for the visualizations. <br>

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