# **CS 526 F20****15 Computer Graphics 2 : Weekly Research and Project Journal**
***
### I. Articles Summary
**1. Kamvar, Sepandar D., and Jonathan Harris. "We feel fine and searching the emotional web." Proceedings of the fourth ACM international conference on Web search and data mining. ACM, 2011.**  
[Article link](http://dl.acm.org/citation.cfm?id=1935854)    
An emotional search engine, and a web-based artwork. Search blogs, social networks for phrase "I feel...", or "I am feeling..." --> Index the data --> User explore data --> Aware of sympathy, same feeling, .etc  
  

[![link to video](https://farm1.staticflickr.com/580/21379725634_538fc40078.jpg)](http://wefeelfine.org/)  

Principles for design consideration:  
* Sentence-level analysis
* Indexing context
* Sentiment as the primary organizing
* De-emphasizing ranking
* Emphasizing browsing and summarization
* Enabling the user to easily shift between macro and micro
* Visualization that reflect the data
* Direct access to the data  
Architect: 5 modules: Crawler(search the web), Indexer(index the data), DataStore(data storage), Web Server(communication between modules), Client Application  
  
User study: Ask 10 males, 10 females age from 18 - 65 to explore the website without instruction --> Comment, and Interview. Result : no comment on UI, but mostly about the emotion aspect, how they feel same as the bloggers, ...  

***
**2. Rodrigues, Ana, et al. "Sound Visualization Through a Swarm of Fireflies." Progress in Artificial Intelligence. Springer International Publishing, 2015. 664-670.**  
[Article link](http://link.springer.com/chapter/10.1007/978-3-319-23485-4_67)  
[![link to video](https://farm1.staticflickr.com/677/22002582825_c08be46b30.jpg)](https://www.dropbox.com/s/mjc7c2zzpj1c2oa/firefliesecosystem.mp4?dl=0)  
  
Develop a multi-agent model for sound visualization : Computer art + nature-inspired multi-agent system.  
Sound represented by source of light, attract fireflies. And when fireflies get close to light sources, they get more energy, become brighter and live longer.  
Use Reynolds' boids algorithm for fireflies visualization. Use Minim lib in Processing for sound analysis.  
Sound analysis : frequency(vertical position), amplitude(size), and duration.  
Fireflies(agent) : boids algorithm, interact with light source and neighbor. Vision angle 30degree, depth of view is 150 pixel --> move in group, and keep a safe distance from each other.  
  
Different songs --> different pattern of fireflies swarm.  
  
***
**3. Koike, Hideki, Yasushi Matoba, and Yoichi Takahashi. "AquaTop display: interactive water surface for viewing and manipulating information in a bathroom." Proceedings of the 2013 ACM international conference on Interactive tabletops and surfaces. ACM, 2013.**  
[Article link](http://dl.acm.org/citation.cfm?id=2512815)  
  
[![link to video](https://farm6.staticflickr.com/5680/21990330442_83f1c26465.jpg)](https://www.youtube.com/watch?v=6vm12cwIp7M)  
  
Interaction UI use water. System consist of Kinect, Projector, PC, and Water table top. Detect user hands gesture --> interesting interaction scenarios, use in game, entertainment, especially in Japan, where people spend a long time enjoy bathtub.
***
### II. Inventing Abstraction
This week, we study about the movement that started Abstractionism in the early 20th century. Each of us choose an artist and one of his/her work that we found interesting and try to recreate the work in Three.js. I chose the artist David Bomberg and his dynamic painting "On the hold". 
Below is the original painting of David Bomberg 
![](https://farm1.staticflickr.com/740/23734970915_136420cdd6.jpg)  
And here is my interpretation
![](https://farm6.staticflickr.com/5668/23626497562_5483196b1c.jpg)  
To some extent, I have succeeded in mimic the composition of David Bomberg's original painting, it still lacks the orderedness and dynamism of the original version. Further refinement would be needed. 
***
### III. Ideas  
**1. RF frequency visualization of event**  
   
**2. RF frequency visualization : amplitude through time --> line for each interest frequency**    
   