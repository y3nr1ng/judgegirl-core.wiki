# Judge Girl - Core
This is the core function of the entire Judge Girl system, to install any module, you MUST install this before hand.

## Features
* **Additional features implemented as modules**  
Simply decide what functions you'd like to have, don't want a sandbox? Then don't install the judgegirl-util-sandbox! Tailor to everyone's unique need.
* **Login system re-write**  
Tired of typing the hideous passwords? Afraid of security being compromised by Chrome's non-encrypted password storage? All sorts of social networks can tide into your account. One-click, and you are back in Judge Girl's embrace.  
_Note: Register interface is planned to be implemented, for foreign members from Coursera the capability to use this system as well._
* **Bulletin board**  
No more hard coded interface, a blog style bulletin board, with the capability to broad cast online code editing (check _Integrated editor_ for more details) from the instructor is now possible.
* **Sandbox**  
Ever afraid of evil students' malicious codes? Ever wonder why every student's code crashed? By using the sandbox, every single resource that is accessed or requested will be logged right under your finger tips. No more guessing.  
_Note: This function disable during the deployment._
* **Real-Time score board**  
Still pressing F5 to update the score board? Well, this is going to be the dusk of the nightmare. Thanks to more modern frameworks, real-time update for statistics is no longer a dream.
* **Online editor**  
When asking students to use other famous online compilation platform, why not using the one that come with Judge Girl? No more gcc environment setup for newbies, no more confusing online compilation shenanigans, every student's files can edit, store and compiled with interpreted/raw message on-the-fly, sharing and discussing with peers is much easier in this manner.
_Note: Message output from compiler/sandbox can be interpreted for beginners, or output the raw result for geeks.
* **Responsive design**  
Students nowadays tend to make use of their little handheld devices, by adapting the responsive design, they can do their own code review ANYwhere at ANYtime.
* **Problem sets database**  
Hosting all your problem sets on other platforms? With the database come with Judge Girl, classifying problems by difficulties and chapters can't be easier. Filtering problems or lock-them-up during midterms and finals is also a piece of cake.
* **Multilingual**  
Freshman can now learn the "programming" language itself without struggling with the "display" language first!
* **And many more!**  
Original features are still there, but better. 

## TODO
- [ ] Base framework  
 - [ ] Modularize adapter  
 - [ ] Login system   
 - [ ] Login as common social service  
 - [ ] Register interface  
- [ ] Bulletin board  
 - [ ] Video (fetch content from youtube)  
 - [ ] News update  
- [ ] Judge system  
 - [ ] Sandbox (constraints: memory availability, execution time, instructions)  
 - [ ] Score registration  
- [ ] Online editor  
 - [ ] Highlight  
 - [ ] Personal file storage  
 - [ ] File browser  
 - [ ] Instructor-side real-time editing
- [ ] Question database  
 - [ ] Real-time personal score update  
 - [ ] Real-time history statistics   
 - [ ] Question storage  
 - [ ] Question label (i.e. difficulty, chapter)  
 - [ ] Due date  