# **CS 526 F20****15 Computer Graphics 2 : Weekly Research and Project Journal**
***
### I. Articles Summary
**1. Ramallo, Fernando, and Brendan Byrne. "Panoramical." ACM SIGGRAPH 2015 Emerging Technologies. ACM, 2015.**  
[Article link](http://dl.acm.org/citation.cfm?id=2797413)    
An immersive sound and graphic game, where users use MIDI controller or game controller to manipulate the sound composition or landscape. User has all the freedom for the control, and the result is limitless, depend on their creativity and playfulness.
  
![](https://farm6.staticflickr.com/5630/23440821760_0a5707045a.jpg)   
[Website link](http://www.panoramic.al/)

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
[Click here for sourcecode](https://github.com/HoangMinh45/CS526/blob/master/onthehold.html)  
To some extent, I have succeeded in mimic the composition of David Bomberg's original painting, it still lacks the orderedness and dynamism of the original version. Further refinement would be needed. 
   