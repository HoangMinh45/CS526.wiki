# **CS 526 F20****15 Computer Graphics 2 : Weekly Research and Project Journal**
***
### I. Articles Summary
**1. Levin, Golan, and Zachary Lieberman. "In-situ speech visualization in real-time interactive installation and performance." NPAR. Vol. 4. 2004.**  
[Article link](http://dl.acm.org/citation.cfm?id=987659) - International Symposium on Non-Photorealistic Animation and Rendering 2004  
If we can visualize our speech, how does it look like. This paper presents 3 artworks to explore the image of voice/speech. And it takes inspiration from the animation Reci Reci Reci (Word Word Word) by Czech artist Michaela Pavlatova. Speech is visualized in different shapes and their forms or colors show the emotional aspect of the speech.  
  

[![link to video](https://farm1.staticflickr.com/683/21060494860_415d84d845.jpg)](https://www.youtube.com/watch?v=gd5tJcvnGUo)  
  
**Artwork 1:Hidden World**  
Voice/Speech comming out of participants are visualized as interesting cloud shape, and can be seen through VR goggles. Speeches is segmented, analyzed and visualized. Duration --> length of the shape; Volume --> Diameter; Pitch --> Movement characteristic  
  
![Hidden Worlds](https://farm1.staticflickr.com/640/20625920354_60814bd204.jpg)  
![Hidden Worlds](https://farm6.staticflickr.com/5641/21256610461_60da4f54cc.jpg)    
  
**Artwork 2:RE:MARK**  
Similar to Hidden World, voice/speech of participants is visualized. This time, the speech is analyzed, if a certain phonemes are recognized --> display that phoneme; if not, displayed shaped based on the timbral character of vocalization: the higher the frequency the pointier and more irregular the shape is. Use CV to make shape displayed just like they come out of participants' heads.  
  
![Re:Mark](https://farm6.staticflickr.com/5830/20627483153_dfa1a5b26d.jpg)  
  
**Performance: Messa di Voce**  
Similar to RE:MARK, but this time incorporating body movement interaction.  
  
[![link to video](https://farm1.staticflickr.com/687/21248621955_f5826b1425.jpg)](https://www.youtube.com/watch?v=STRMcmj-gHc) 
  
**Personal Comment:**
The 3 artworks are very fascinating (interest a lot of kids when in exhibition). They help to answer the question "what does speech look like", and the aesthetic aspect of speech.

***
**2. Leigh, Sang-won, and Pattie Maes. "AfterMath: Visualizing Consequences of Actions through Augmented Reality." Proceedings of the 33rd Annual ACM Conference Extended Abstracts on Human Factors in Computing Systems. ACM, 2015.**  
[Article link](http://dl.acm.org/citation.cfm?id=2732695) - CHI EA '15 Proceedings of the 33rd Annual ACM Conference Extended Abstracts on Human Factors in Computing Systems    
This paper presents AfterMath, a user interface concept to predict and display consequence of users' actions. In this research, the authors built an prototype and use physics simulation and AR Technology to demonstrate the use of such system.  
This system will help us make better decision based on what we learn about in the potential consequences.  
Related works in AR : Sixthsense (display info on existing objects), FreeD (use AR as guidance/steps to do something). But there hasn't been any research on AR-based afforded consequence.  
  
![AfterMath](https://farm1.staticflickr.com/579/21246242342_1101553db2.jpg)  
  
There are 2 types of Afforded Consequences Prediction  
* Model-driven Prediction : based on physics simulation
* Data-driven Prediction : observe the object overtime --> make prediction based on database/machine learning  
  
![AfterMath](https://farm1.staticflickr.com/601/21264779581_94a886eea5.jpg)  
  
**Potential Application**  
Make better decision in irreversible actions.
Or in situation that human cannot make precise prediction.  
  
**Discussion**  
How can best visualize the consequence according to context: some need specific, and some need abstract
  
**Personal Comment:**
The research (WIP) has a wide range of application in several fields --> make better decisions: manual creation, action predictions in rescue, civilian/military use.  

***
**3. Martini, Andrea, et al. "A novel 3D user interface for the immersive design review." 3D User Interfaces (3DUI), 2015 IEEE Symposium on. IEEE, 2015.**  
[Article link](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=7131757&tag=1) - 2015 IEEE Symposium on 3D User Interfaces  
This paper presents a hardware/software platform used in design review session. The system allows user to interact with CAD and visualize different data types simultaneously. The work includes the development of an immersive interface, and a smart 3D disk (projected on to the display) to interact with virtual object.  
  
[![link to video](https://farm1.staticflickr.com/588/21072923638_08d0325e43.jpg)](https://www.youtube.com/watch?v=afF78uhJqsQ)  
  
The software part of the system is coded in C++ based on popular VR libraries, such as OpenSceneGraph, Delta3D, OpenCascade and VRPN. The software includes the Dune core, components, engines, IO and visualization.
The user uses the Wii controller and Kinect to interact with virtual objects as well as the 3D smart disk.  
  
![3DUI](https://farm1.staticflickr.com/696/21268861051_d9187c8845.jpg)  
  
The system has been used and evaluated by both designers and people from outside of design field, and they both gave good feedback about the smart disk. But more works will need to be done to improve the usability.  
***
### II. Symposium  
**2015 Workshop on Computational Aesthetics (Expressive 2015 - Joint Symposium on Computational Aesthetics and Sketch Based Interfaces and Modeling and Non-Photorealistic Animation and Rendering - Istanbul, Turkey — June 20 - 22, 2015)**  
[Proceeding link](http://dl.acm.org/citation.cfm?id=2811239&picked=prox&CFID=542004281&CFTOKEN=10404832)  
The workshop was divided in to 3 sessions: Rendering and modeling, Stylization, Working with images. In particular, I am most interested in the Stylization and Working with Images sessions, the research papers in these 2 sessions are fascinating and beautiful:   
[Style-aware robust color transfer](http://dl.acm.org/citation.cfm?id=2811244&CFID=542004281&CFTOKEN=10404832)  
  
![color](https://farm6.staticflickr.com/5812/21246327586_291ac6f4d6.jpg)  
  
[Shake it up - image decomposition and rearrangements of its constituents](http://dl.acm.org/citation.cfm?id=2811247&CFID=542004281&CFTOKEN=10404832)  
  
![Shake](https://farm1.staticflickr.com/636/21272586945_015877af66.jpg)  
  
[Image stylization by oil paint filtering using color palettes](http://dl.acm.org/citation.cfm?id=2811248&CFID=542004281&CFTOKEN=10404832)  
  
![Oil](https://farm6.staticflickr.com/5823/20649874514_6d53354a34.jpg)
  
[Non-photorealistic rendering of portraits](http://dl.acm.org/citation.cfm?id=2811249&CFID=542004281&CFTOKEN=10404832)  
  
![Puppet](https://farm1.staticflickr.com/621/21084690908_3fb77bca89.jpg)  
  
[Painting with Flowsnakes](http://dl.acm.org/citation.cfm?id=2811251&CFID=542004281&CFTOKEN=10404832)  
  
![Snowflake](https://farm6.staticflickr.com/5777/21272585475_45ef137495.jpg)  
  
[Video granular synthesis](http://dl.acm.org/citation.cfm?id=2811252&CFID=542004281&CFTOKEN=10404832)  
  
![Video](https://farm1.staticflickr.com/582/21246294646_8c2e51fd14.jpg)  
  
These works are every interesting since either they explore new ideas, such as combine video and sound in video granular synthesis, or complex algorithms in Painting with flowsnakes, and Image stylization by oil paint filtering using color palettes, or funny idea+complex algorithm in Non-photorealistic rendering of portraits.  
***
### III. Ideas  
**1. SoundConnection**  
![Idea1](https://farm6.staticflickr.com/5786/21278137035_396994e5fa.jpg)  
  
**2. SoundScape**  
![Idea2](https://farm6.staticflickr.com/5664/21090241118_40d211a923.jpg)  
  
**3. SoundPainting**  
![Idea3](https://farm6.staticflickr.com/5758/21278136975_ab5d89bfbf.jpg)  
