**NOTICE: These instructions require an installation of IntelliJ IDEA Ultimate Edition**, since it makes use of the Maven, Spring, Hibernate, and Tomcat modules.

**ADVISORY: You can find additional general advice on this topic mixed in with the content of [the page for setting up a WISE development environment with Eclipse](https://github.com/WISE-Community/WISE/wiki/How-to-Setup-WISE:-Local-Development-Environment-using-Eclipse).**

# Getting Started

Install IntelliJ Ultimate Edition, a Java Development Kit (JDK), Tomcat (to some directory henceforth referred to as `&TOMCAT`), and a Git client of some sort.

# Doing Some Groundwork

Create the directories `&TOMCAT/webapps/{curriculum,studentuploads,vlewrapper,webapp}`.  Then, create some directory (`&DIR`) for your WISE project to lie within.  Using Git, clone `https://github.com/WISE-Community/WISE-VLE.git` and `https://github.com/WISE-Community/WISE-Portal.git` into `&DIR`.

Set up your properties files, as seen [here](https://github.com/WISE-Community/WISE/wiki/How-to-Setup-WISE:-Local-Development-Environment-using-Eclipse#create-and-edit-portalproperties) and [here](https://github.com/WISE-Community/WISE/wiki/How-to-Setup-WISE:-Local-Development-Environment-using-Eclipse#create-and-edit-vleproperties).  Then, set up your MySQL database, as seen [here](https://github.com/WISE-Community/WISE/wiki/How-to-Setup-WISE:-Local-Development-Environment-using-Eclipse#install-mysql-and-create-users-and-schema) and [here](https://github.com/WISE-Community/WISE/wiki/How-to-Setup-WISE:-Local-Development-Environment-using-Eclipse#create-tables-and-insert-initial-data).

# Configuring IntelliJ

Open IntelliJ and go to `File -> New Project` in the menu strip.  Select "Java Module" and choose `&DIR` as the project's location.  Click "Next" and then "Finish", not checking any checkboxes for framework supports.  Once the project is created, feel free to delete the `src` folder that IntelliJ automatically creates for you at the root of the project.

Next, for both the `WISE-VLE` and `WISE-Portal` repository directories, find the `pom.xml` file in its root, right-click it, and select "Add as Maven project".

With that, the project is entirely configured for development, except for telling IntelliJ how to run it.  To do so, we'll need to create a run configuration.  Go to "Run" in the menu strip and select "Edit Configurations".  Click the plus to create a new run configuration, and select the "Tomcat Server" configuration type.  When given a choice between a local or remote configuration, choose local.

You'll also need to configure Tomcat for use in IntelliJ, if you haven't already done so.  To do that, select "Configure" next to the "Application server" dropdown.  Fill in "Tomcat home" and "Tomcat base directory" both as `&TOMCAT`.  Then, use the plus to add the Tomcat libraries into the configuration (make sure that all of the `.jar` files in `&TOMCAT/lib` are listed).  Then, click "Okay" to save your application server configuration, and select it from the "Application server" dropdown when you return to the run configuration's settings window.

At this point, it's just a matter of tweaking some run configuration settings.  First, change "Startup page" to `http://localhost:8080/webapp/index.html`.  Next, in "Before launch", click the plus, select "Artifact" and add the two exploded artifacts (`webapp`, `vlewrapper`).  Then, go to the "Deployment" tab and add the two exploded artifacts there, as well.  Set the `webapp` application context to `/webapp` and the `vlewrapper` application context to `/vlewrapper`.  Lastly, add two "External Source" dependencies: one for `&TOMCAT/webapps/curriculum` (at context `/curriculum`), and one for `&TOMCAT/webapps/studentuploads` (at context `/studentuploads`).

To see the fruits of your labor, just execute the run config to launch the server.