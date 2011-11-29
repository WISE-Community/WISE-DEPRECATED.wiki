Resources for WISE4 administrators such as first time getting started, user management, etc.

= Mailinglist =

If you'd like to contribute to the open source effort or ask questions to developers about programming or about this page, email us here: http://groups.google.com/group/wise4-dev

= First time getting started =

== Log in as admin and change the password ==

  # Log in as admin. username/password is admin/pass.  You should see the admin homepage.
  # Change password to something else. Under "User Management", click on "list all teachers". Find the admin user, and click on "Change Password" next to it. This should bring up the window to let you change the password.
  # Remember your new password.

== Add a project to the WISE library ==

  # Download a sample Platetectonics project from this page: http://wise4.org. Do not change the zip filename.
  # Log in as admin.  You should see the admin homepage.
  # Click on "import a project" link under the "project management" section. You will use this to add the Platetectonics project to WISE4.
  # For "Project Name", enter "Plate Tectonics", and for "Project Zip File", click "browse..." and select the zip file you downloaded in step 1.
  # Hit "save", and note the success message, along with the new project id. This confirms that the project is now available for teachers to preview.
  # To preview the project, go back to the admin portal. Click on "Manage All Projects" link under the "Project Management" section. The new project should be listed here.
  # In the "Existing Tags" column for the new projet, add a "library" tag. In the "Create A New Tag" input box, type  "library" and click on the create button.  This will make this project accessible in the Project Library page for other non-admin users. If you would also like project to show up in the main home, add an additional "public" tag. (note: if you are using a pre v4.0 release, you will also need to add a "tels" tag).
  # Click on the "Preview" link under "Other Actions" column. This will start the VLE and load the project.
  # Alternatively, go back to the main home page (not the admin home page) and click on "Preview a Project" button. The new project should be listed there because you added the "library" tag above. Click on the "Preview Project" link to preview the project. This method is suitable for people who do not have admin privileges.

== Adding a new step type to your instance of WISE4 ==
WISE4 comes with many step types created by developers around the world, all of which are open source and can be installed and used on your instance of WISE4. This section will show you how to add a CarGraph step to WISE4.

1) download the cargraph sourcecode from here http://code.google.com/p/wise4/source/browse/#svn%2Ftrunk%2Fnode

and put it into 
{{{
CATALINA_HOME/webapps/vlewrapper/vle/node
}}}

so you'd end up with
{{{
CATALINA_HOME/webapps/vlewrapper/vle/node/cargraph
...
CATALINA_HOME/webapps/vlewrapper/vle/node/cargraph/CarGraphNode.js
CATALINA_HOME/webapps/vlewrapper/vle/node/cargraph/authorview_cargraph.js
...
etc.
}}}

2) add CarGraphNode def in tomcat_dir/webapps/vlewrapper/vle/node/setupNodes.js:
(remember to add a comma before or after this block to make valid JSON)
{{{
                 {
                         nodeName:"CarGraphNode",
                         nodeSetupPath:"vle/node/cargraph/setup.js"
                 }
}}}

3) Using FF4 or Chrome 11, clear browser cache.  http://www.wikihow.com/Clear-Your-Browser's-Cache

4) Log in as teacher and launch the authoring tool. create new project or open an existing project.

5) Add a new step.  In the "Add a New Step" dialog, "CarGraph" should now be an option in the "Select Step Type" dropdown.



== Teacher Information Sheet ==
  # Go to http://your_ip_address_here:8080/webapp/pages/gettingstarted.html.  This page is also linked from the homepage and the WISE4 footer. This page helps teachers get started using WISE and will introduce how to create teacher/student accounts and set up runs.