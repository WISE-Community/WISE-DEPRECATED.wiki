<br>
# Table of Contents #

## [VLE](#wiki-vle) ##
* [Startup](#wiki-vleStartup)
* [Step Types](#wiki-stepTypes)
* [Student Work](#wiki-studentWork)
* [Idea Basket (aka Idea Manager)](#wiki-ideaBasket)
* [Show All Work (aka My Work)](#wiki-showAllWork)
* [Show Flagged Work](#wiki-showFlaggedWork)
* [Student Asset Uploader](#wiki-studentAssetUploader)
* [Navigation Menu](#wiki-navigationMenu)
* [Navigation Arrows](#wiki-navigationArrows)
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
* [Grade By Step/Grade By Team](#wiki-gradeByStepGradeByTeam)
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

<br>
<a name="vleStartup"></a>
### Startup ###
---

<br>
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

<br>
<a name="studentWork"></a>
### Student Work ###
---

<br>
<a name="ideaBasket"></a>
### Idea Basket (aka Idea Manager) ###
---
**Description**  
The Idea Basket is a tool that allows students to create and save ideas as they navigate through the project. The Idea Basket is a global tool within a run but not across runs. This means that a separate Idea Basket is created for each workgroup for each run. The Idea Basket can be accessed at any time during a run by clicking on the Idea Basket button at the top of the VLE. This is as long as the teacher has enabled the Idea Basket for the run. The Idea Basket can also be loaded from within a step by using the Idea Basket step. The ideas that students create can be used in Explanation Builder steps.

**Important folders/files and the important functions/variables in them**

`vlewrapper/WebContent/vle/ideaBasket`  
The folder where the files for the Idea Basket are located when it is opened from the global Idea Basket button

`vlewrapper/WebContent/vle/ideaBasket/basket.js`  
Contains the logic for the Idea Basket which includes loading the basket, adding ideas, editing ideas, deleting ideas, and saving the basket. This is used regardless of whether it was opened from the global Idea Basket button or from an Idea Basket step.  
load() - used when loading the Idea Basket from the global Idea Basket button  
loadIdeaBasket() - used when loading the Idea Basket for an Idea Basket step  
add() - used when an idea is added to the Idea Basket  
edit() - used when an idea is changed  
remove() - used when an idea is moved to the trash  
saveIdeaBasket() - saves the Idea Basket

`vlewrapper/WebContent/vle/node/ideabasket`  
The folder where the files for the Idea Basket step are located
  
`vlewrapper/WebContent/vle/node/ideabasket/ideaBasket.html`  
The html that is used to display the Idea Basket when it is opened from an Idea Basket step

`vlewrapper/WebContent/vle/ideaManager.html`  
The html that is used to display the Idea Basket when it is opened from the global Idea Basket button

`vlewrapper/src/vle/web/VLEIdeaBasketController.java`  
The servlet that handles sending the Idea Basket data to the client and also saving the Idea Basket when the client sends the Idea Basket back to the server to be saved.

`portal/src/main/java/org/telscenter/sail/webapp/presentation/web/controllers/BridgeController.java`  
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

<br>
<a name="showAllWork"></a>
### Show All Work (aka My Work) ###
---
**Description**  
The Show All Work page allows the student to easily view all the work they have completed for the project and also any feedback they have received from their teacher. All the steps in the project that the student can perform work on are listed on the page. If the student has completed work for a step, it will be displayed under that step. If the teacher has provided the student with score or comment feedback, it will also be displayed under that step. In addition to this, the total accumulated score and project percentage completion are displayed at the top of the Show All Work page.

**Important folders/files and the important functions/variables in them**  

`vlewrapper/WebContent/vle/view/vle/vleview_topmenu.js`  
Contains the logic for a lot of the buttons that are displayed in the top bar of the VLE
showAllWork() - this is called when the student clicks on the “My Work” button. it retrieves the teacher annotations and project meta data. then it loads the Show All Work page.
getShowAllWorkData() - retrieves the teacher annotations and project meta data
getAnnotations() - retrieves the teacher annotations from the server
displayShowAllWork() - starts generating the HTML to display in the Show All Work page

`vlewrapper/src/vle/web/VLEAnnotationController.java`  
The servlet that handles the requests for annotations

`vlewrapper/WebContent/vle/view/view_utils.js`  
getProjectMetaData() - retrieves the project meta data from the server

`portal/src/main/java/org/telscenter/sail/webapp/presentation/web/controllers/ProjectMetadataController.java`  
The servlet that handles the request for project meta data

`portal/src/main/java/org/telscenter/sail/webapp/presentation/web/controllers/BridgeController.java`  
The Java servlet that handles forwarding the request from the portal context to the vlewrapper context.

`vlewrapper/WebContent/vle/project/Project.js`  
Contains the logic for the project
getShowAllWorkHtml() - generates the HTML for all the steps, student work, and teacher feedback that is displayed in the Show All Work page

**How the code works**  
When the student clicks on the “My Work” button, the “showAllWork” event is fired which then calls the showAllWork() function. This function makes a request for the teacher feedback and project meta data.

The request to the annotations servlet looks like this  
http://wise4.berkeley.edu/webapp/bridge/request.html?type=annotation&runId=639&runId=639&toWorkgroup=27371&fromWorkgroups=27368&periodId=29185  
This request is internally forwarded by the BridgeController servlet to the url below which maps to the VLEAnnotationController servlet.  
http://wise4.berkeley.edu/vlewrapper/annotations.html  
This needs to be forwarded to the vlewrapper context because the annotation data is saved in the vle_database.

The annotation data is saved in the vle_database.annotation table.

The request to the project meta data servlet looks like this  
http://wise4.berkeley.edu/webapp/metadata.html?command=getProjectMetaData&projectId=684

The project meta data is saved in the sail_database.project_metadata table.

After the VLE successfully receives the teacher feedback and project meta data, it calls displayShowAllWork() to start generating the HTML for the Show All Work page. This function calls getShowAllWorkHtml() to handle the generating of the HTML for the steps, student work, and teacher feedback. Once the HTML is generated, the VLE insert the HTML into the Show All Work popup and then makes the popup visible.

<br>
<a name="showFlaggedWork"></a>
### Show Flagged Work ###
---
**Description**  
Teachers can choose specific student work that they would like to share with the whole class. Once the teacher flags some student work, all of the students in the same period as that work can visit the Flagged Work section to view it. This allows teachers to share a student’s work with the whole class and start a discussion.

This section describes the student side of the interaction. If you would like to read about the teacher side, you should navigate to the “Grading Tool: Flags” section of this document.

**Important folders/files and the important functions/variables in them**  
`vlewrapper/WebContent/vle/view/vle/vleview_topmenu.js`  
Contains the logic for a lot of the buttons that are displayed in the top bar of the VLE
showFlaggedWork() - this is called when the “showFlaggedWork” event is fired, which calls getShowFlaggedWorkData()
getShowFlaggedWorkData() - gets the flagged work data by calling getFlaggedWork()
getFlaggedWork() - retrieves the flagged work and then calls displayFlaggedWork()
displayFlaggedWork() - displays the flagged work in the popup

`vlewrapper/src/vle/web/VLEGetData.java`  
The servlet that retrieves the flagged work for the period that the student is in.

`portal/src/main/java/org/telscenter/sail/webapp/presentation/web/controllers/BridgeController.java`  
The Java servlet that handles forwarding the request from the portal context to the vlewrapper context.

**How the code works**  
When the student clicks the “Flagged” button, the “showFlaggedWork” event is fired which then calls showFlaggedWork(). The flagged work is then retrieved by making a request to the server.

The request looks liks this  
http://wise4.berkeley.edu/webapp/bridge/getdata.html?type=flag&runId=639&userId=27371&periodId=29185&isStudent=true  
This request is internally forwarded by the BridgeController servlet to the url below which maps to the VLEAnnotationController servlet.  
http://wise4.berkeley.edu/vlewrapper/getdata.html  
This needs to be forwarded to the vlewrapper context because the flag data is saved in the vle_database.

The flag data is saved in the vle_database.annotation and vle_database.annotation_flag tables.

<br>
<a name="studentAssetUploader"></a>
### Student Asset Uploader ###
---

<br>
<a name="navigationMenu"></a>
### Navigation Menu ###
---
**Description**  
The navigation menu shows up on the left of the VLE and allows students to navigate throughout the project. The menu has two levels, activity and step. There can be multiple activities and each activity can contain multiple steps. The activities can be collapsed to save space. When a step is clicked on within the menu, the VLE loads that step. The current step the student is on is highlighted in the menu.

**Important folders/files and the important functions/variables in them**  
`vlewrapper/WebContent/vle/ui/menu/sdmenu.js`  
init() - initializes the menu  
expandMenu() - expands an activity  
collapseMenu() - collapses an activity  

`vlewrapper/WebContent/vle/ui/menu/NavigationPanel.js`  
render() - creates the HTML for the navigation menu  
createSequenceHtml() - creates the HTML for an activity in the menu  
createStepHtml() - creates the HTML for a step in the menu  

`vlewrapper/WebContent/vle/css/sdmenu.css`  
Contains the styling for the menu

`vlewrapper/WebContent/vle/view/vle/vleview_core.js`  
renderNode() - opens the step in the VLE  

**How the code works**  
After the VLE retrieves the project file, the navigation menu is created. When an activity in the menu is clicked, a “toggleMenu” event will be fired. This will expand or collapse the activity. When a step in the menu is clicked, a “renderNode” event will be fired. This event opens up the corresponding step in the VLE.

<br>
<a name="navigationArrows"></a>
### Navigation Arrows ###
---
**Description**  
The green left and right arrows at the top of the VLE allow the student to navigate backwards and forwards within the project. These arrows are an alternative to using the navigation menu on the left of the VLE.

**Important folders/files and the important functions/variables in them**  
`vlewrapper/WebContent/vle/view/vle/vleview_navigation.js`  
renderPrevNode() - tells the VLE to open the previous step  
renderNextNode() - tells the VLE to open the next step  

`vlewrapper/WebContent/vle/view/vle/vleview_core.js`  
displayGlobalTools() - generates the HTML arrow buttons and inserts them into the VLE when the VLE starts up  

**How the code works**  
When the left arrow is clicked, the “renderPrevNode” event is fired which tells the VLE to open the previous step. When the right arrow is clicked, the “renderNextNode” event is fired which tells the VLE to open the next step.

<br>
<a name="theming"></a>
### Theming ###
---

<br>
<a name="tagMaps"></a>
### Tag Maps ###
---

<a name="constraints"></a>
### Constraints ###
---

<br>
<a name="branching"></a>
### Branching ###
---

<br>
<a name="vleXMPP"></a>
### XMPP ###
---

<br>
<a name="peerReviewSequence"></a>
### Peer Review Sequence ###
---

<br>
<a name="config"></a>
### Config ###
---

<br>
<a name="userAndClassInfo"></a>
### User and Class Info ###
---

<br>
<a name="componentLoader"></a>
### Component Loader ###
---

<br>
<a name="connectionManager"></a>
### Connection Manager ###
---

<br>
<a name="scriptLoader"></a>
### Script Loader ###
---

<br>
<a name="sessionManager"></a>
### Session Manager ###
---

<br>
<a name="eventManager"></a>
### Event Manager ###
---

<br>
<a name="notificationManager"></a>
### Notification Manager ###
---

<br>
<a name="content"></a>
### Content ###
---

<br>
<a name="project"></a>
### Project ###
---

<br>
<a name="node"></a>
### Node ###
---

<br>
<a name="vleState"></a>
### VLE State ###
---

<br>
<a name="nodeVisit"></a>
### Node Visit ###
---

<br>
<a name="nodeState"></a>
### Node State ###
---

<br>
<a name="hints"></a>
### Hints ###
---

<br>
<a name="vleUtils"></a>
### VLE Utils ###
---

<br>
<a name="vleInternationalLanguageSupport"></a>
### International Language Support ###
---

<br>
<a name="vleStatistics"></a>
### VLE Statistics ###
---

<br>
<br>
<br>
<a name="gradingTool"></a>
## Grading Tool ##
The Grading Tool is where teachers can view student work and give feedback to student work.

<br>
<a name="gradingToolStartup"></a>
### Startup ###
---

<br>
<a name="gradeByStepGradeByTeam"></a>
### Grade By Step/Grade By Team ###
---
**Description**  
This tool allows the teacher to view all the work the students have submitted. Teachers can also give scores and comments to the student work. There are two views available for the grading tool, “Grade By Step” and “Grade By Team”. In “Grade By Step”, all the steps in the project are listed and when the teacher clicks on one of the steps, all of the student work for that step is displayed. In “Grade By Team”, all of the workgroups for the run are listed and when the teacher clicks on one of the workgroups, all of the work for that workgroup is displayed. There is also the option of loading only the “Latest Work” or “All Revisions”. The “Latest Work” option is used when the teacher only needs to view the latest work from the students. This reduces the wait time since only the latest work is retrieved from the server. The “All Revisions” option is used when the teacher wants to see all the work revisions from the students.

**Important folders/files and the important functions/variables in them**
`portal/src/main/webapp/WEB-INF/jsp/tels/teacher/grading/gradework.jsp`  
This portal page contains an iframe that we use to load the grading tool. The gradework.html page gets loaded into the iframe which starts the process of loading the grading tool.

`vlewrapper/WebContent/vle/gradework.html`  
This HTML page gets loaded into the gradework.jsp iframe. When this HTML page is loaded, it begins the process of loading the grading tool.

`vlewrapper/WebContent/vle/view/grading`  
The folder where all the grading .js files are located.

`vlewrapper/WebContent/vle/view/grading/gradingview_display.js`  
initiateGradingDisplay() - once all the necessary data is retrieved from the server (such as the project file, student work, annotations, etc.), this function is called and begins generating the HTML for the grading tool.

**How the code works**  
The grading tool is launched from the portal but all of the code and logic is actually in the vlewrapper. We do this because we use the portal for authentication. Once the user is authenticated through the portal, we hand off the logic to the vlewrapper.  

The portal loads gradework.jsp and that file loads gradework.html into its iframe. When gradework.html is loaded, the following chain of events occur  

“gradingConfigUrlReceived” event is fired and getGradingConfig() is called  
“getGradingConfigComplete” event is fired and loadProject() is called  
“loadingProjectComplete” event is fired and getStudentUserInfo() is called  
“processUserAndClassInfoComplete” event is fired and getProjectMetaData() is called  
“getProjectMetaDataComplete” event is fired and getAnnotations() is called  
“getAnnotationsComplete” event is fired and getIdeaBaskets() is called  
“getIdeaBasketsComplete” event is fired and initiateGradingDisplay() is called  

When initiateGradingDisplay() is called, the HTML for the grading tool is generated and inserted into the popup.  

If the teacher chose to load “Latest Work” then getRevisions=true.  
If the teacher chose to load “All Revisions” then getRevisions=false  

<br>
<a name="comments"></a>
### Comments ###
---
**Description**  
In the Grading Tool, the teacher can give comments to student work.  

**Important folders/files and the important functions/variables in them**  
`vlewrapper/WebContent/vle/view/grading`  
The folder where all the grading js files are located.  

`vlewrapper/WebContent/vle/view/grading/gradingview_display.js`  
initiateGradingDisplay() - once all the necessary data is retrieved from the server (such as the project file, student work, annotations, etc.), this function is called and begins generating the HTML for the grading tool.  
getScoringAndCommentingTdHtml() - this is where the comment textarea is generated. the teacher will type their comment in the textarea.  

`vlewrapper/WebContent/vle/view/grading/gradingview_annotations.js`  
saveComment() - called when the teacher gives a comment to a student work. this sends the comment to the server to be saved.  

**How the code works**  
When the teacher gives a comment to a student work, the textarea sends the comment back to the server onblur. This means after the textarea loses focus, such as when the teacher clicks on anything else in the Grading Tool, the comment will be saved back to the server. We also check to make sure the comment has actually changed before saving back to the server in order to prevent any unnecessary data transfer.  

Example of a comment annotation  
{"stepWorkId":"1438864","nodeId":"node_34.al","fromWorkgroup":"34640","value":"Good work! You are showing some good thinking.","runId":"823","type":"comment","toWorkgroup":"34646"}  

The database tables for scores are automatically created by Hibernate.  
The score data is saved in the vle_database.annotation and vle_database.annotation_score tables.  

<br>
<a name="scores"></a>
### Scores ###
---
**Description**  
In the Grading Tool, the teacher can give a score to student work.  

**Important folders/files and the important functions/variables in them**  
`vlewrapper/WebContent/vle/view/grading`  
The folder where all the grading js files are located.  

`vlewrapper/WebContent/vle/view/grading/gradingview_display.js`  
initiateGradingDisplay() - once all the necessary data is retrieved from the server (such as the project file, student work, annotations, etc.), this function is called and begins generating the HTML for the grading tool.  
getScoringAndCommentingTdHtml() - this is where the score input is generated. the teacher will type their score in the input.  

`vlewrapper/WebContent/vle/view/grading/gradingview_annotations.js`  
saveScore() - called when the teacher gives a score to a student work. this sends the score to the server to be saved.  

**How the code works**  
When the teacher gives a score to a student work, the input sends the score back to the server onblur. This means after the input loses focus, such as when the teacher clicks on anything else in the Grading Tool, the score will be saved back to the server. We also check to make sure the score has actually changed before saving back to the server in order to prevent any unnecessary data transfer.  

Example of a score annotation  
{"stepWorkId":"1440316","nodeId":"node_1.or","fromWorkgroup":"34784","value":"10","runId":"875","type":"score","toWorkgroup":"34785"}  

The database tables for comments are automatically created by Hibernate.  
The comment data is saved in the vle_database.annotation and vle_database.annotation_comment tables.  

<br>
<a name="flags"></a>
### Flags ###
---
**Description**  
In the Grading Tool, the teacher can flag specific student work if they would like to share it with the rest of the class.  

**Important folders/files and the important functions/variables in them**  
`vlewrapper/WebContent/vle/view/grading`  
The folder where all the grading js files are located.  

`vlewrapper/WebContent/vle/view/grading/gradingview_display.js`  
initiateGradingDisplay() - once all the necessary data is retrieved from the server (such as the project file, student work, annotations, etc.), this function is called and begins generating the HTML for the grading tool.  
getFlaggingTdHtml() - this is where the flagging checkbox is generated. the teacher will check this checkbox when they want to flag the associated student work.  

`vlewrapper/WebContent/vle/view/grading/gradingview_annotations.js`  
saveFlag() - called when the teacher flags or unflags a student work. this sends the flag or unflag to the server to be saved.  

**How the code works**  
When the teacher checks or unchecks the flag checkbox, we save the flag or unflag annotation back to the server. The JSON data that is sent back to the server has the “value” field set to “flagged”. A flag is an annotation and we never overwrite or delete annotations from the database, we only create new ones. This means that if a flag for a specific student work is created, it will forever exist in the database. If we want to unflag that specific student work, we need to create a new flag annotation with the JSON “value” field set to “unflagged” and save it back to the server.  

Example of a flag annotation  
{"stepWorkId":"1439530","nodeId":"node_163.al","fromWorkgroup":"34730","value":"flagged","runId":"858","type":"flag","toWorkgroup":"34742"}  

Example of an unflag annotation  
{"stepWorkId":"1375269","nodeId":"node_84.al","fromWorkgroup":"31790","value":"unflagged","runId":"773","type":"flag","toWorkgroup":"32402"}  

The database tables for flags are automatically created by Hibernate.  
The flag data is saved in the vle_database.annotation and vle_database.annotation_flag tables.  

<br>
<a name="cRater"></a>
### C Rater ###
---

<br>
<a name="maxScores"></a>
### Max Scores ###
---

<br>
<a name="excelExport"></a>
### Excel Export ###
---

<br>
<a name="gradingToolXMPP"></a>
### XMPP ###
---

<br>
<a name="premadeComments"></a>
### Premade Comments ###
---

<br>
<br>
<br>
<a name="authoringTool"></a>
## Authoring Tool ##
The Authoring Tool is where researchers and teachers create projects and edit content.

<br>
<a name="authoringToolStartup"></a>
### Startup ###
---
**Description**  
The Authoring Tool allows users to create and author projects. They can add and author activities and steps within projects. Any project they create can then be used to set up a run.

**Important folders/files and the important functions/variables in them**
`portal/src/main/webapp/WEB-INF/jsp/tels/author/authorproject.jsp`  
The Portal page that is loaded when the user wants to launch the Authoring Tool. The authorproject.html page maps to this jsp page. This page contains an iframe which is loaded with author.html.  

`vlewrapper/WebContent/vle/author.html`  
This HTML page gets loaded into the authorproject.jsp iframe. When this HTML page is loaded, it begins the process of loading the Authoring Tool.  

`vlewrapper/WebContent/vle/view/authoring`  
The folder where all the authoring .js files are located.  

`vlewrapper/WebContent/vle/view/authoring/authorview_startup.js`  
startPortalMode() - loads the authoring tool. if the Authoring Tool is being loaded with a specific project, the parameters for that project will be passed into this function and that project will automatically be loaded into the Authoring Tool.  

**How the code works**  
The Authoring Tool is launched from the Portal but all of the code and logic is actually in the vlewrapper. We do this because we use the portal for authentication. Once the user is authenticated through the portal, we hand off the logic to the vlewrapper.  

<br>
<a name="authoringProjects"></a>
### Projects ###
---

<br>
<a name="authoringActivities"></a>
### Activities ###
---

<br>
<a name="authoringSteps"></a>
### Steps ###
---

<br>
<a name="assets"></a>
### Assets ###
---

<br>
<a name="projectInformation"></a>
### Project Information ###
---

<br>
<br>
<br>
<a name="portal"></a>
## Portal ##
The Portal is where users log in to WISE4 and can launch the VLE, Grading Tool, or Authoring Tool.

<br>
<a name="accountsAndPermissions"></a>
### Accounts & Permissions ###
---

<br>
<a name="portalProjects"></a>
### Projects ###
---

<br>
<a name="runs"></a>
### Runs ###
---

<br>
<a name="workgroups"></a>
### Workgroups ###
---

<br>
<a name="periods"></a>
### Periods ###
---

<br>
<a name="compatibilityChecker"></a>
### Compatibility Checker ###
---

<br>
<a name="contactUsForm"></a>
### Contact Us Form ###
---

<br>
<a name="teacherGuides"></a>
### Teacher Guides ###
---

<br>
<a name="portalInternationalLanguageSupport"></a>
### International Language Support ###
---

<br>
<a name="reCaptcha"></a>
### ReCaptcha ###
---

<br>
<a name="portalStatistics"></a>
### Portal Statistics ###
---