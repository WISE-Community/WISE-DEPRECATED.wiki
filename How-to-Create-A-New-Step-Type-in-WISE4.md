#summary Step by step instructions on how to create a new Wise 4 step

=How to create a new step type in Wise 4=

Table of Contents

{{{
1. Java Requirements
2. Obtain the StepTypeCreator.jar
3. Run the StepTypeCreator.jar
4. Test your new step in the authoring tool
5. Test your new step in the vle
6. Test your new step in the grading tool
}}}

===1. Java Requirements===

You must have a Java JRE or Java JDK installed in order to run the jar.<br>
{{{
If you already have a JRE or JDK installed and have already set your PATH variable, you can move to step 2.
}}}

If you do not have a JRE or JDK installed, you can obtain it here <br>
http://www.oracle.com/technetwork/java/javase/downloads/index.html

You will need to set your PATH variable in order to be able to run java from the command line, you can learn how to set your PATH variable here <br>
http://download.oracle.com/javase/tutorial/essential/environment/paths.html

===2. Obtain the !StepTypeCreator.jar===

Download the !StepTypeCreator.jar by visiting the link below and clicking on 'View raw file'<br>
http://code.google.com/p/wise4/source/browse/utils/stepTypeCreator/StepTypeCreator.jar

===3. Run the !StepTypeCreator.jar===

Move the !StepTypeCreator.jar to your *vlewrapper/!WebContent/vle/node* folder.<br>

Open your command prompt and navigate to the *vlewrapper/!WebContent/vle/node* folder.<br>

Run the !StepTypeCreator.jar by running the command below<br>
{{{
java -jar StepTypeCreator.jar <new step type name without brackets> <new step type extension without brackets>
}}}

you must provide two arguments, the name of your new step type and the file extension of your new step type e.g.<br>
{{{
java -jar StepTypeCreator.jar chocoTaco ct
}}}

This will create a new folder containing all the files for your new step type. It will also add an entry for your new step into your setupNodes.js file.

Now you have a brand new step that is fully functional and can be used right away. It will work in the authoring tool, student vle, and grading tool. All you need to do now is customize it to your liking.

===4. Test your new step in the authoring tool===
1. Log in as a teacher. If you do not have a teacher account you will need to make one.<br>
2. You will need a project to try adding your step to. You have 3 options
{{{
1. Create a new project
Click (Projects>Launch Authoring Tool)
When the authoring tool loads, click "Create Project"

2. Edit an existing project (not associated with a run)
Click (Projects>View My Projects)
Find your project you want to author.
Click "Edit/Author"

3. Edit an existing project (already associated with a run)
In your "My Current Project Runs" tab, find your run.
Under the "Tools" column, click "Edit"
}}}
3. Once you have your project open, make sure you have an activity in your project so you can add steps to it.<br>
{{{
If you do not have an activity in your project click "Add Activity"
}}}
4. Once you have your activity, click "Add Step" and add an instance of your step to your project.
{{{
If your step does not show up in the drop down box you should try clearing the cache on your browser and refreshing 
the authoring tool with F5.
}}}
5. Once you have your step added into your project, click "Edit" on your step.<br>
6. Author the contents of your step such as the prompt, etc. You should see a preview of how it will look like in the right window. Click "Save & Close" once you are done authoring.<br>
7. Click on the "Edit" button again on your step to make sure your changes were saved. If all your changes were saved correctly, it means your step works properly in the authoring tool.<br>
8. Click "Exit to Home"<br>

===5. Test your new step in the vle===
1. You will need to set up a run with the project you just authored.
{{{
If your project is already associated with a run, you do not need to set up a new run. All you need to do is copy the 
Access Code for the run. To find the Access Code for the associated run, look in your "My Current Project Runs" 
tab, find the row for the run that is associated with your project. Then copy the Access Code.

If your project is not associated with a run, you will need to set up a run with your project.
To set up a run, click (Projects>View My Projects)
Find the project you just authored.
Click "Set up Project Run"
Navigate through the steps in the wizard. On the "Project Run Created" confirmation page you will be given an 
"Access Code". Copy the Access Code.
}}}
2. Log in as a student.
{{{
If you do not have a student account you will need to make one. When you fill out the form to create a student, use the 
Access Code from your run.

If you already have a student account, after you have logged in, you will need to click on "Add a Project" and use the 
Access Code from your run.
}}}
3. Click on "Run Project" to launch the vle.<br>
4. Navigate to your step and perform work on the step.<br>
5. Refresh the vle by pressing F5 to make sure the student data was saved.<br>
6. If your student data was saved, it means your step works properly in the vle.<br>
7. Log out of the vle by clicking "Sign Out"<br>

===6. Test your new step in the grading tool===

1. Log in as the teacher you used to set up your run.<br>
2. In your "My Current Project Runs" tab, find your run.<br>
3. Under the "Tools" column, find "Grade By Step" and click "Only Latest". This will load the grading tool.<br>
4. Once the grading tool loads, click on your new step. This will load the grading view for your step.<br>
5. Find the row that corresponds to the student you used to perform work.<br>
6. If the work that you performed as the student shows up, it means your step works properly in the grading tool.<br>

<br>
<br>
<br>
----
<br>

=How to create a new step type in Wise 4 (Deprecated)=


Table of Contents

{{{
1. Copy the template folder
2. Rename the files in your new folder
3. Modify setupNodes.js
4. How to get the step to show up in the vle
5. How to implement authoring for the new step
6. How to get the new step to display data in the grading tool
}}}


===1. Copy the template folder===

The template step was created to help developers create new steps. It is a fully functional step
that developers will copy and modify to create new steps.

Make a copy of the template folder and rename the copied folder. Your copied folder should be in the
same folder as the template folder.

Here is the path to the template folder

{{{vlewrapper/WebContent/vle/node/template}}}

You will put your new folder here

{{{vlewrapper/WebContent/vle/node/<new step type name>}}}

For example if you are creating a quiz step, your would rename your copied folder to something 
like "quiz" and it would be located here

{{{vlewrapper/WebContent/vle/node/quiz}}}


===2. Rename the files in your new folder===

Now your new folder should contain 8 files in it

{{{
authorview_template.js
setup.js
template.html
template.js
templateEvents.js
TemplateNode.js
templatestate.js
templateTemplate.te
}}}

You will need to rename all these files to represent the new type of step you are making.

{{{
authorview_<new step type name>.js
setup.js (this one does not need renaming)
<new step type name>.html
<new step type name>.js
<new step type name>Events.js
<New step type name>Node.js (capitalize this one for consistency with other *Node.js files)
<new step type name>state.js
<new step type name>Template.<extension for your new step type>
}}}

For example if you are creating a quiz step, you would rename the files respectively to

{{{
authorview_quiz.js
setup.js (this one does not need renaming)
quiz.html
quiz.js
quizEvents.js
QuizNode.js (capitalize this one for consistency with other *Node.js files)
quizstate.js
quizTemplate.qz
}}}


===3. Modify setupNodes.js===

This file is located here

{{{vlewrapper/WebContent/vle/node/setupNodes.js}}}

Open up setupNodes.js and add another entry into the setupFiles array. The entry you will add
will be the path to the setup.js file in your new folder.

{{{vle/node/<new step type name>/setup.js}}}

For example if you are creating a quiz step, your setup.js file would be located at this path

{{{vlewrapper/WebContent/vle/node/quiz/setup.js}}}

You only need to add the path starting from vle/ so if you are making a quiz step you would 
add something like this to the setupFiles array

"vle/node/quiz/setup.js"


===4. How to get the step to show up in the vle===

You will need to modify these files

{{{
setup.js
<new step type name>.html
<new step type name>.js
<new step type name>Events.js
<New step type name>Node.js
<new step type name>state.js
}}}

All of these files have comments in them that will instruct you how to modify the file. Make sure
you read the comment at the very top of each of the files first. 


===5. How to implement authoring for the new step===

You will need to modify these 2 files

{{{
authorview_<new step type name>.js
<new step type name>Template.<extension for your new step type>
}}}

Follow the instructions in the comments of the files to properly modify them.


===6. How to get the new step to display data in the grading tool===

You will need to modify the renderGradingView() function in this file

<New step type name>Node.js

Follow the instructions in the comments of the function to properly modify it.