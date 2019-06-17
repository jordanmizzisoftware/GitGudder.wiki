## The GitGudder project, as an accumulation of the product and it's development can be separated into two core layers; **_What the user sees_**, and _**what they do not see**_. In this page, I will attempt to demonstrate the relationships between all of the elements of the project, to show how everything I plan to do will support the product. 

![Project Breakdown](https://i.imgur.com/hlfonC8.jpg)

Because this diagram is pretty heavy, I'll explain it in 5 major components to breakdown what is going on. 

### 1. Coding
**a) Development**

On the coding side, I intend on using Qt Jambi with a java project in eclipse to develop GitGudder, I also intend on testing my JSP files before uploading them onto microsoft Azure in eclipse. Sublime text will be written to improve coding efficiency, and so on. 

**b) What the user sees**

The user will never see the code itself, though the codes robustness and efficiency will be thoroughly tested in the user space. Many bugs can shy anyone away from a product, so in effect the code is very exposed in use. 
### 2. Process
**a) Development**

For process, I'm going to use Google Forms distributed over discord communities to retrieve results. With those I'll determine outcomes, and then break down all required tasks into a backlog, managed with Asana. Habitica will be used as a personal goal setter since I've been using it for a month for my own productivity and it's helped immensely. Habitica will only supplement things already in Asana to help me personally. Clockify will be used to help measure KPIs to ensure I'm evaluating my methods regularly. 

**b) What the user sees**

Since I'm using Google Forms to collect results and am distributing them with Discord, these two components are directly visible to potential users of the product. (Many whom have expressed interest in trying it when it launches.) Therefore, it's important to consider the reasons they answer surveys in the way that they do, and how to frame questions that obtains the most information whilst being as convenient to answer as possible. 
### 3. Repository
**a) Development**

All process will be documented and accessible through the GitHub repository. The Repository will be used for storing all of the source code and releases of the project, to tie everything together. GitHub Desktop will supplement primary use of Git Bash CLI, since I would like to learn to manage GitHub through a CLI as it's more versatile than desktop variants. (Since Git Bash is essentially native whereas there are many Git clients that can be used.) Additionally, all project documentation will be stored here (where you're reading now!). 

**b) What the user sees**

Many users may want to download releases from GitHub itself, especially if my Website fails, so it's important to make sure that people who don't know how to navigate GitHub can get the application. 


### 4. Website
**a) Development**

The website is made from many components, a few of which have been initialized. Javascript will run the download manager (I presume so far) and transfer the file over. There will be a link from the web page to the GitHub repo in case people need a different way to access the application. I have Microsoft Azure setup to host run the website and host an apache server. The main idea will be to make the website a useful platform for explaining the application, as well as getting it into the users hands. 

**b) What the user sees**

Any user could access the webpage, in fact it's probably the most accessible way of downloading the application. it's crucial that it's easy to learn the application with a quick browse, what it does and how it will help practice. Nailing the aesthetic and information architecture is essential. 
### 5. Application 
**Development and What the user sees**

 The payload of the project, the application is the most important aspect of the project, and thus it's very thorough, multi-faceted and at the center of the user's vision in my diagram. GitGudder will be stored locally, so storage size is an important consideration. 

There's a noticeably crucial dependency between the UI and the entire application. If the UI is poor, no one will want to use it. The UI will directly access all of the active components of the application, as indicated in the diagram. 

The core design pillars are also illustrated here, since the application will be a symbiosis of a routine manager, that tracks your progression, and also regulates practice with other life priorities in mind, similar to a coach or a sports psychologist.

The final part denotes the main active components of the application, the schedule generation/management and the routine timers used to keep user's on track. 




