  
# Table of Contents #

## [VLE](#wiki-vle) ##
* [Startup](#wiki-vleStartup)
* [Step Types](#wiki-stepTypes)
* [Student Work](#wiki-studentWork)
* [Idea Basket (aka Idea Manager)](#wiki-ideaBasket)
* [Show All Work](#wiki-showAllWork)
* [Show Flagged Work](#wiki-showFlaggedWork)
* [Student Asset Uploader](#wiki-studentAssetUploader)
* [Navigation Menu](#wiki-navigationMenu)
* [Theming](#wiki-theming)
* [Tag Maps](#wiki-tagMaps)
* [Constraints](#wiki-constraints)
* [Branching](#wiki-branching)
* [XMPP](#wiki-vleXMPP)
* [Peer Review Sequence](#wiki-peerReviewSequence)
* [Config](#wiki-config)
* [UserAndClassInfo](#wiki-userAndClassInfo)
* [ComponentLoader](#wiki-componentLoader)
* [ConnectionManager](#wiki-connectionManager)
* [ScriptLoader](#wiki-scriptLoader)
* [SessionManager](#wiki-sessionManager)
* [EventManager](#wiki-eventManager)
* [NotificationManager](#wiki-notificationManager)
* [Content](#wiki-content)
* [Project](#wiki-project)
* [Node](#wiki-node)
* [VLE State](#wiki-vleState)
* [Node Visit](#wiki-nodeVisit)
* [Node State](#wiki-nodeState)
* [Hints](#wiki-hints)
* [VLE Utils](#wiki-vleUtils)
* [International Language Support](#wiki-vleInternationalLanguageSupport)
* [VLE Statistics](#wiki-vleStatistics)

## [Grading Tool](#wiki-gradingTool) ##
* [Startup](#wiki-gradingToolStartup)
* [Grade By Step/Team](#wiki-gradeByStepTeam)
* [Comments](#wiki-comments)
* [Scores](#wiki-scores)
* [Flags](#wiki-flags)
* [CRater](#wiki-cRater)
* [Max Scores](#wiki-maxScores)
* [Excel Exports](#wiki-excelExports)
* [XMPP](#wiki-gradingToolXMPP)
* [Premade Comments](#wiki-premadeComments)


## [Authoring Tool](#wiki-authoringTool) ##
* [Startup](#wiki-authoringToolStartup)
* [Projects](#wiki-authoringProjects)
* [Activities](#wiki-authoringActivities)
* [Steps](#wiki-authoringSteps)
* [Assets](#wiki-assets)
* [Project Information (aka Metadata)](#wiki-projectInformation)

## [Portal](#wiki-portal) ##
* [Accounts & Permissions](#wiki-accountsAndPermissions)
* [Projects](#wiki-portalProjects)
* [Runs](#wiki-runs)
* [Workgroups](#wiki-workgroups)
* [Periods](#wiki-periods)
* [Compatibility Checker](#wiki-compatibilityChecker)
* [Contact Us Form](#wiki-contactUsForm)
* [Announcements](#wiki-announcements)
* [Teacher Guides](#wiki-teacherGuides)
* [International Language Support](#wiki-portalInternationalLanguageSupport)
* [ReCaptcha](#wiki-reCaptcha)
* [Portal Statistics](#wiki-portalStatistics)

<br>
<br>
<br>
<a name="vle"></a>
## VLE ##
The VLE (Virtual Learning Environment) is where students learn information and answer questions.

<a name="vleStartup"></a>
### Startup ###
---

<a name="stepTypes"></a>
### Step Types ###
---

**Brainstorm**

**Branching**

**Car Graph**

**Challenge Question**

**Data Graph**

**Draw**

**Explanation Builder**

**Fill In**

**Flash**

**Graph/Sensor**

**Idea Basket**

**Match Sequence**

**Molecular Workbench**

**Multiple Choice**

**My System 2**

**NetLogo**

**Open Response**

**Outside URL**

**Questionnaire**

**Reflection Note**

**Seasons**

**Surge**

**Table**

**Template**

**Text/HTML Page**


<a name="studentWork"></a>
### Student Work ###
<hr>

<a name="ideaBasket"></a>
### Idea Basket (aka Idea Manager) ###
<hr>
**Description**  
The Idea Basket is a tool that allows students to create and save ideas as they navigate through the project. The Idea Basket is a global tool within a run but not across runs. This means that a separate Idea Basket is created for each workgroup for each run. The Idea Basket can be accessed at any time during a run by clicking on the Idea Basket button at the top of the VLE. This is as long as the teacher has enabled the Idea Basket for the run. The Idea Basket can also be loaded from within a step by using the Idea Basket step. The ideas that students create can be used in Explanation Builder steps.

**Important folders/files and the important functions/variables in them**

> vlewrapper/WebContent/vle/ideaBasket

The folder where the files for the Idea Basket are located when it is opened from the global Idea Basket button

> vlewrapper/WebContent/vle/ideaBasket/basket.js  

Contains the logic for the Idea Basket which includes loading the basket, adding ideas, editing ideas, deleting ideas, and saving the basket. This is used regardless of whether it was opened from the global Idea Basket button or from an Idea Basket step.  
load() - used when loading the Idea Basket from the global Idea Basket button  
loadIdeaBasket() - used when loading the Idea Basket for an Idea Basket step  
add() - used when an idea is added to the Idea Basket  
edit() - used when an idea is changed  
remove() - used when an idea is moved to the trash  
saveIdeaBasket() - saves the Idea Basket


> vlewrapper/WebContent/vle/node/ideabasket  

The folder where the files for the Idea Basket step are located
  

> vlewrapper/WebContent/vle/node/ideabasket/ideaBasket.html  

The html that is used to display the Idea Basket when it is opened from an Idea Basket step

> vlewrapper/WebContent/vle/ideaManager.html  

The html that is used to display the Idea Basket when it is opened from the global Idea Basket button

> vlewrapper/src/vle/web/VLEIdeaBasketController.java  

The servlet that handles sending the Idea Basket data to the client and also saving the Idea Basket when the client sends the Idea Basket back to the server to be saved.

> portal/src/main/java/org/telscenter/sail/webapp/presentation/web/controllers/BridgeController.java  

The servlet that handles forwarding the request from the portal context to the vlewrapper context.

**How the code works**  
When the Idea Basket button is clicked, the “displayIdeaBasket” event is fired which then calls displayIdeaBasket(). The ideaManager.html page is then loaded into the Idea Basket popup. When the Idea Basket is opened from an Idea Basket step, the ideaBasket.html page is loaded into the step ifrm like all other steps. Once the html is loaded, the logic from basket.js handles all the logic of loading the ideas, adding ideas, editing ideas, deleting ideas, and saving the basket.

The Idea Basket is loaded and saved to the server by making GET and POST requests to the VLEIdeaBasketController servlet.

The request to retrieve the Idea Basket looks like  
http://wise4.berkeley.edu/webapp/bridge/request.html?type=ideaBasket&runId=639&action=getIdeaBasket  
This request is internally forwarded by the BridgeController servlet to the url below which maps to the VLEIdeaBasketController servlet.  
http://wise4.berkeley.edu/vlewrapper/ideaBasket.html  
This needs to be forwarded to the vlewrapper context because the Idea Basket data is saved in the vle_database.

The request to retrieve the Idea Basket looks like  
http://wise4.berkeley.edu/webapp/bridge/request.html?type=ideaBasket&runId=639&action=saveIdeaBasket  
This request is internally forwarded by the BridgeController servlet to the url below which maps to the VLEIdeaBasketController servlet.  
http://wise4.berkeley.edu/vlewrapper/ideaBasket.html  
This needs to be forwarded to the vlewrapper context because the Idea Basket data is saved in the vle_database.

The Idea Basket data is saved in the vle_database.ideabasket table. Each row in the table represents a revision of a workgroup’s Idea Basket. Every time an Idea Basket is changed and saved, a new row is created. This allows us to maintain a history of how a workgroup’s Idea Basket has changed over time.


<a name="showAllWork"></a>
### Show All Work ###
<hr>

<a name="showFlaggedWork"></a>
### Show Flagged Work ###
<hr>

<a name="studentAssetUploader"></a>
### Student Asset Uploader ###
<hr>

<a name="navigationMenu"></a>
### Navigation Menu ###
<hr>

<a name="theming"></a>
### Theming ###
<hr>

<a name="tagMaps"></a>
### Tag Maps ###
<hr>

<a name="constraints"></a>
### Constraints ###
<hr>

<a name="branching"></a>
### Branching ###
<hr>

<a name="vleXMPP"></a>
### XMPP ###
<hr>

<a name="peerReviewSequence"></a>
### Peer Review Sequence ###
<hr>

<a name="config"></a>
### Config ###
<hr>

<a name="userAndClassInfo"></a>
### User and Class Info ###
<hr>

<a name="componentLoader"></a>
### Component Loader ###
<hr>

<a name="connectionManager"></a>
### Connection Manager ###
<hr>

<a name="scriptLoader"></a>
### Script Loader ###
<hr>

<a name="sessionManager"></a>
### Session Manager ###
<hr>

<a name="eventManager"></a>
### Event Manager ###
<hr>

<a name="notificationManager"></a>
### Notification Manager ###
<hr>

<a name="content"></a>
### Content ###
<hr>

<a name="project"></a>
### Project ###
<hr>

<a name="node"></a>
### Node ###
<hr>

<a name="vleState"></a>
### VLE State ###
<hr>

<a name="nodeVisit"></a>
### Node Visit ###
<hr>

<a name="nodeState"></a>
### Node State ###
<hr>

<a name="hints"></a>
### Hints ###
<hr>

<a name="vleUtils"></a>
### VLE Utils ###
<hr>

<a name="vleInternationalLanguageSupport"></a>
### International Language Support ###
<hr>

<a name="vleStatistics"></a>
### VLE Statistics ###
<hr>

<br>
<br>
<br>
<a name="gradingTool"></a>
## Grading Tool ##
The Grading Tool is where teachers can view student work and give feedback to student work.

<a name="gradingToolStartup"></a>
### Startup ###
<hr>

<a name="gradeByStepTeam"></a>
### Grade By Step/Team ###
<hr>

<a name="comments"></a>
### Comments ###
<hr>

<a name="scores"></a>
### Scores ###
<hr>

<a name="flags"></a>
### Flags ###
<hr>

<a name="cRater"></a>
### C Rater ###
<hr>

<a name="maxScores"></a>
### Max Scores ###
<hr>

<a name="excelExport"></a>
### Excel Export ###
<hr>

<a name="gradingToolXMPP"></a>
### XMPP ###
<hr>

<a name="premadeComments"></a>
### Premade Comments ###
<hr>

<br>
<br>
<br>
<a name="authoringTool"></a>
## Authoring Tool ##
The Authoring Tool is where researchers and teachers create projects and edit content.

<a name="authoringToolStartup"></a>
### Startup ###
<hr>

<a name="authoringProjects"></a>
### Projects ###
<hr>

<a name="authoringActivities"></a>
### Activities ###
<hr>

<a name="authoringSteps"></a>
### Steps ###
<hr>

<a name="assets"></a>
### Assets ###
<hr>

<a name="projectInformation"></a>
### Project Information ###
<hr>

<br>
<br>
<br>
<a name="portal"></a>
## Portal ##
The Portal is where users log in to WISE4 and can launch the VLE, Grading Tool, or Authoring Tool.

<a name="accountsAndPermissions"></a>
### Accounts & Permissions ###
<hr>

<a name="portalProjects"></a>
### Projects ###
<hr>

<a name="runs"></a>
### Runs ###
<hr>

<a name="workgroups"></a>
### Workgroups ###
<hr>

<a name="periods"></a>
### Periods ###
<hr>

<a name="compatibilityChecker"></a>
### Compatibility Checker ###
<hr>

<a name="contactUsForm"></a>
### Contact Us Form ###
<hr>

<a name="teacherGuides"></a>
### Teacher Guides ###
<hr>

<a name="portalInternationalLanguageSupport"></a>
### International Language Support ###
<hr>

<a name="reCaptcha"></a>
### ReCaptcha ###
<hr>

<a name="portalStatistics"></a>
### Portal Statistics ###
<hr>