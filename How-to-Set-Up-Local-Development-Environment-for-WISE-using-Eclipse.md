== Introduction ==
It is strongly recommended that you've stepped through the "Stable Deployment Model" (https://github.com/WISE-Community/WISE/wiki/How-to-Setup-WISE:-Stable-Deployment-Model) to familiarize yourself with WISE concepts and project layout before setting up your local development environment.

If you have questions about this page, write to the WISE developer group: http://groups.google.com/group/wise4-dev

== JDK ==
You'll need the JDK for this section.  If you don't have it already, go download it.
For Windows users, you'll need to add C:\the path to JDK\bin\javaws to your System PATH.
Once you've installed Eclipse in the next section, add it to your "installed JRE's" (in Windows->Preferences->Java->Installed JRE).

== Get Eclipse ==
# Get "Eclipse IDE for Java EE Developers" here: http://www.eclipse.org/downloads/. (NOTE: At the time of this writing, Eclipse was at version 4.3, 'Kepler'. If you are using eclipse 3.6 or earlier, you may need to run "mvn eclipse:eclipse" AFTER checking out the sourcecode below. The easiest thing to do is to download the latest Eclipse)
# You might want to increase max heap size available to Eclipse by editing the eclipse.ini file: http://wiki.eclipse.org/FAQ_How_do_I_increase_the_heap_size_available_to_Eclipse%3F.  Here are some recommended minimum settings:
<pre>
...
-XX:MaxPermSize=512m
...
-Xmx1024m
</pre>

== Install M2E-WTP plugin for Eclipse ==
NOTE: if you already have m2e plugin installed, you will get a conflict. Uninstall m2e plugin first, then proceed with the m2e-wtp plugin installation as described below.

# Add m2eclipse repository.  In eclipse: Help->Install New Software.
# In "Work with:" textbox, type  http://download.eclipse.org/m2e-wtp/releases/juno/  and hit "add..."
# In the popup, type "m2e-wtp" for the "Name" field, keep the location as http://download.eclipse.org/m2e-wtp/releases/juno/, hit OK
# Select "m2e Connector for mavenarchiver pom properties", "m2e - Maven integration for eclipse" and "m2e-wtp Maven integration for wtp (incubation)" and hit Next, next, finish.  You'll need to accept the license.
# Restart Eclipse when prompted.

== Install EGit plugin for Eclipse ==
# Add EGit repository to Eclipse.  In Eclipse: Help->Install New Software.
# In "Work with:" textbox, type http://download.eclipse.org/egit/updates  and hit "add...". NOTE: If you are using Eclipse Indigo, this might produce "Duplicate Location" errors.  In that case, use this link: http://download.eclipse.org/releases/indigo. First verify that Indigo is your version of Eclipse. Expand the 'Collaboration' tab, click check box next to 'Eclipse Egit'.  Skip the following step.
# In the popup, type "EGit", keep the location as http://download.eclipse.org/egit/updates, hit OK
# Wait for the "EGit" option to display. Then select it and hit Next, next, finish.  You'll need to accept the license.
# Restart Eclipse when prompted.

== Get Tomcat 7 ==
# Download Core (.zip or .tar.gz) from here: http://tomcat.apache.org/download-70.cgi
# Unzip/Untar it. From here onward, we will refer to the unzipped/untarred directory as $CATALINA_HOME.
# Allocate appropriate memory for Tomcat to use. Add the line below in $CATALINA_HOME/bin/catalina.sh (or catalina.bat if you're on Windows) and edit as appropriate:
<pre>
  # *unix:
  JAVA_OPTS="$JAVA_OPTS -Xms128m -Xmx256m -XX:PermSize=128m -XX:MaxPermSize=256m"
  # windows:
  set JAVA_OPTS=%JAVA_OPTS% -Xms128m -Xmx256m -XX:PermSize=128m -XX:MaxPermSize=256m
</pre>

Add the line near the beginning of the file. Make sure that it is placed before <pre>"exec $_RUNJDB ... $JAVA_OPTS ..."</pre>  is called in the file.

== Create Folders for Curriculum and Student Uploads ==
Create a curriculum and studentuploads directory in $CATALINA_HOME/webapps. This is where the curriculum (ie authored content) and files uploaded by students will go.
<pre>
  $ cd $CATALINA_HOME/webapps 
  $ mkdir curriculum studentuploads
</pre>

== Add Tomcat 7 Server to Eclipse ==
# In Eclipse, open the "Servers" tab (should be near the bottom). (If you don't see it, you can open it by going to "Window"->"Show View"->"Other..." then click the down arrow next to the "Server" folder and then select "Servers" and click "OK")
# Right click in the blank space within the tab pane and click on "New"->"Server..."
# Open the "Apache" folder, and select "Tomcat v7.0 Server".  Click Next.
# Specify the Tomcat installation directory.  This is the root folder of the unzipped/untar'ed tomcat folder from above. Click Finish.  Now the Tomcat server should show up in the Servers tab in Eclipse.
# Double click on the Tomcat server in the Servers tab. This will bring up the server settings.
# For "Server Locations", select "Use Tomcat installation (takes control of Tomcat installation).
# For "Deploy path:", you should see "wtpwebapps".  Change this to "webapps".
# Save the file.
# Now edit the context.xml file to allow vlewrapper-to-webapp-to-curriculum cross-context communication. In the Project Explorer tab, you should see a folder called "Servers".  Expand it, expand "Tomcat v7.0 Server at localhost-config" folder, and edit the context.xml file inside it.  (You might want to understand the advantages/disadvantages of using your Tomcat installation on Eclipse: http://wiki.eclipse.org/WTP_Tomcat_FAQ#What_are_the_advantages_and_disadvantages_of_using_the_server_instance_from_my_Tomcat_installation.3F)
<pre>
# add crossContext="true"
<Context crossContext="true">   
</pre>


== Checkout source files ==
# In Eclipse, go to Window->Open Perspective->Other..., and select "Git Repository Exploring".
# In the "Git Repositories" tab, click on the icon to "Clone a Git Repository and add a clone to this view".  This will popup a window titled "Clone Git Repository".
# In the popup, fill in https://YOUR_GITHUB_ACCOUNT@github.com/WISE-Community/WISE-VLE.git for URI.  The rest of the form should be filled out automatically.  You may want to save the password also.
# Click Next until the end, and click Finish.  You can enable Gerrit Code Review if prompted in any of the pages.  When this is done, you should see WISE-VLE repository in the Git Repositories tab.
# Right click on WISE-VLE, and click on "Import Projects"...Click on "Import Existing Projects", and Click Finish.  This will import the project to your Eclipse workspace and start the build of the project.
# Repeat the steps above for the WISE-Portal project.  The url to use is https://YOUR_GITHUB_ACCOUNT@github.com/WISE-Community/WISE-Portal.git

NOTE: during the build process, Eclipse will download maven dependencies and might hang with the message "Refreshing Maven Model" because of the large amount of dependencies that the WISE-Portal project has. If it does, do the following: close Eclipse, right click on the WISE-Portal project->Maven->Update Maven Dependencies.

== Create and edit portal.properties ==
In the Portal project, copy src/main/resources/portal_sample.properties to src/main/resources/portal.properties and edit portal.properties to match your settings. See comments within file for details. 

Note 1: Be sure to change curriculum_base_dir to point to the absolute path to your $CATALINA_HOME/webapps/curriculum directory.
Note 2: If you want to specify your own database username/password/schema name, be sure to specify them in this file and note them for later step.

== Create and edit vle.properties ==
In the VLE project, copy src/main/resources/vle_sample.properties to src/main/resources/vle.properties and edit vle.properties to match your settings. See comments within file for details. 

Note 1: Be sure to change vlewrapperBaseDir to point to the absolute path to your $CATALINA_HOME/webapps/vlewrapper directory.
Note 2: If you want to specify your own database username/password/schema name, be sure to specify them in this file and note them for later step.

== Add projects to server ==
In eclipse's Server tab, right click on the "Tomcat 7.0" and click on "Add and Remove...".  Add the "webapp" and "vlewrapper" projects.  Click Finish.

== Install MySQL and create users and schema ==
1. Download and install MySQL Community Server from here http://www.mysql.com/downloads/mysql/
2. For Mac, make sure to install the MySQLStartupItem so that MySQL starts up automatically when your computer starts
3. Create new user and databases in MySQL. For this example, we'll create a new mysql user username/password=wise4user/wise4pass.  databases are "vle_database" (for vlewrapper) and "sail_database" (for webapp). Be sure to use the same username/password/database names as the ones that you specified in the steps above.
<pre>
   # log in as root
   $ mysql -u root -p     
   # create new user wise4user, password wise4pass
   mysql> create user 'wise4user'@'localhost' identified by 'wise4pass';
   # create new databases
   mysql> create database sail_database default character set=utf8;
   mysql> create database vle_database default character set=utf8;
   # give wise4user access to the new databases
   mysql> grant all privileges on sail_database.* to 'wise4user'@'localhost' identified by 'wise4pass';
   mysql> grant all privileges on vle_database.* to 'wise4user'@'localhost' identified by 'wise4pass'; 
   mysql> flush privileges;  
   mysql> exit;
</pre>    

== Create tables and insert initial data ==
Create tables for sail_database and vle_database schemas by reading in the webapp/src/main/resources/tels/wise4-createtables.sql database schema file. Insert default values into sail_database by reading in the webapp/src/main/resources/tels/wise4-initial-data.sql file. Finally read in vlewrapper/src/main/resources/vle-createtables-mysql.sql file.
<pre>
  $ cd path_to_webapp_checkout_dir/src/main/resources/tels/
  # replace db name and db_username as needed below to create tables for sail_database
  # and load it with initial values.
  $ mysql sail_database -u wise4user -p < wise4-createtables.sql
  $ mysql sail_database -u wise4user -p < wise4-initial-data.sql
  $ cd path_to_vlewrapper_checkout_dir/src/main/resources/
  # replace db name and db_username as needed below to create tables for vle_database.
  $ mysql vle_database -u wise4user -p < vle-createtables-mysql.sql
</pre>

== Start the server ==
In Eclipse's Server tab, click on the Green "Play" icon, or right click on the "Tomcat 7.0" and click Start.


== Check that it works ==
Open your browser and go to http://localhost:8080/webapp/index.html

== Pulling updates from remote repository ==
To pull in changes from the remote repository into your checkout, follow these steps:

# In Eclipse, right click on the project (e.g. vlewrapper, webapp) 
# Select "Team..."->"Pull" 

== Extra Resources ==
=== How to enable memory monitor on Eclipse ===
# Start Eclipse
# Click on the Eclipse menu
# Click Preferences...
# Go to the General tab
# Click the checkbox next to “Show heap space”

=== Changing Logging output Levels in Tomcat ===
For Tomcat v7.0, change conf/logging.properties.
For individual webapp, change its WEB-INF/classes/logging.properties.

see: http://tomcat.apache.org/tomcat-7.0-doc/logging.html

=== Useful Videos ===
Become a Javascript Console Power-User http://www.youtube.com/watch?v=4mf_yNLlgic

== Troubleshooting: General Solution (try this first) ==
Sometimes the maven dependencies do not get picked up by eclipse, for various reasons. 

Run these commands:
<pre>
cd git_checkout_of_vlewrapper;
mvn clean compile -Dwtpversion=2.0 eclipse:clean eclipse:eclipse

cd git_checkout_of_webapp;
mvn clean compile -Dwtpversion=2.0 eclipse:clean eclipse:eclipse
</pre>
then refresh both webapp and vlewrapper, clean published files on tomcat (Servers tab->right click on tomcat->Clean...), and try again.


== Troubleshooting: java.lang.ClassNotFoundException: net.sf.sail.webapp.spring.impl.CustomContextLoaderListener  ==

When you see an error in the log like this:
<pre>
SEVERE: Error configuring application listener of class net.sf.sail.webapp.spring.impl.CustomContextLoaderListener
java.lang.ClassNotFoundException: net.sf.sail.webapp.spring.impl.CustomContextLoaderListener
				  at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1678)
				  at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1523)
				  at org.apache.catalina.core.DefaultInstanceManager.loadClass(DefaultInstanceManager.java:525)
				  at org.apache.catalina.core.DefaultInstanceManager.loadClassMaybePrivileged(DefaultInstanceManager.java:507)
				  at org.apache.catalina.core.DefaultInstanceManager.newInstance(DefaultInstanceManager.java:126)
				  at org.apache.catalina.core.StandardContext.listenerStart(StandardContext.java:4660)
				  at org.apache.catalina.core.StandardContext$1.call(StandardContext.java:5226)
				  at org.apache.catalina.core.StandardContext$1.call(StandardContext.java:5221)
				  at java.util.concurrent.FutureTask$Sync.innerRun(FutureTask.java:303)
				  at java.util.concurrent.FutureTask.run(FutureTask.java:138)
				  at java.util.concurrent.ThreadPoolExecutor$Worker.runTask(ThreadPoolExecutor.java:886)
				  at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:908)
				  at java.lang.Thread.run(Thread.java:680)
Nov 9, 2011 6:23:11 PM org.apache.catalina.core.StandardContext listenerStart
SEVERE: Error configuring application listener of class net.sf.sail.webapp.presentation.web.listeners.PasSessionListener
java.lang.ClassNotFoundException: net.sf.sail.webapp.presentation.web.listeners.PasSessionListener
				  at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1678)
				  at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1523)
				  at org.apache.catalina.core.DefaultInstanceManager.loadClass(DefaultInstanceManager.java:525)
				  at org.apache.catalina.core.DefaultInstanceManager.loadClassMaybePrivileged(DefaultInstanceManager.java:507)
				  at org.apache.catalina.core.DefaultInstanceManager.newInstance(DefaultInstanceManager.java:126)
				  at org.apache.catalina.core.StandardContext.listenerStart(StandardContext.java:4660)
				  at org.apache.catalina.core.StandardContext$1.call(StandardContext.java:5226)
				  at org.apache.catalina.core.StandardContext$1.call(StandardContext.java:5221)
				  at java.util.concurrent.FutureTask$Sync.innerRun(FutureTask.java:303)
				  at java.util.concurrent.FutureTask.run(FutureTask.java:138)
				  at java.util.concurrent.ThreadPoolExecutor$Worker.runTask(ThreadPoolExecutor.java:886)
				  at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:908)
				  at java.lang.Thread.run(Thread.java:680)
Nov 9, 2011 6:23:11 PM org.apache.catalina.core.StandardContext listenerStart
SEVERE: Skipped installing application listeners due to previous error(s)
Nov 9, 2011 6:23:11 PM org.apache.catalina.core.StandardContext startInternal
SEVERE: Error listenerStart
Nov 9, 2011 6:23:11 PM org.apache.catalina.core.StandardContext startInternal
SEVERE: Context [/webapp] startup failed due to previous errors
</pre>

This is a problem in the webapp project (WISE-Portal). Resources (such as .class files and jar files) are not being published correctly to Tomcat. Follow these steps:

1. Stop tomcat.

2. Open your terminal, and in your WISE-Portal project checkout directory, run this series of commands:
<pre>mvn clean; mvn compile; mvn resources:resources</pre>

3. Go back to Eclipse and refresh the webapp project.

4. Republish webapp and restart tomcat.


== Troubleshooting: portal.properties ==
If you see an error like this in your log:
<pre>
Nov 9, 2011 6:26:14 PM org.apache.catalina.core.StandardContext listenerStart
SEVERE: Exception sending context initialized event to listener instance of class net.sf.sail.webapp.spring.impl.CustomContextLoaderListener
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'filterChainProxy' defined in class path resource [configurations/applicationContexts/pas/acegiSecurity.xml]: Invocation of init method failed; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'authenticationProcessingFilter' defined in class path resource [configurations/applicationContexts/tels/overrides.xml]: Cannot resolve reference to bean 'portalproperties' while setting bean property 'portalProperties'; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'portalproperties': Invocation of init method failed; nested exception is java.io.FileNotFoundException: class path resource [portal.properties] cannot be opened because it does not exist
							 at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1338)
							 at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:473)
							 at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory$1.run(AbstractAutowireCapableBeanFactory.java:409)
							 at java.security.AccessController.doPrivileged(Native Method)
							 at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:380)
							 at org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:264)
							 at org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:222)
							 at org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:261)
							 at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:185)
							 at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:164)
							 at org.springframework.beans.factory.support.DefaultListableBeanFactory.preInstantiateSingletons(DefaultListableBeanFactory.java:429)
							 at org.springframework.context.support.AbstractApplicationContext.finishBeanFactoryInitialization(AbstractApplicationContext.java:728)
							 at org.springframework.context.support.AbstractApplicationContext.refresh(AbstractApplicationContext.java:380)
							 at net.sf.sail.webapp.spring.impl.CustomContextLoader.createWebApplicationContext(CustomContextLoader.java:105)
							 at org.springframework.web.context.ContextLoader.initWebApplicationContext(ContextLoader.java:199)
							 at org.springframework.web.context.ContextLoaderListener.contextInitialized(ContextLoaderListener.java:45)
							 at org.apache.catalina.core.StandardContext.listenerStart(StandardContext.java:4723)
							 at org.apache.catalina.core.StandardContext$1.call(StandardContext.java:5226)
							 at org.apache.catalina.core.StandardContext$1.call(StandardContext.java:5221)
							 at java.util.concurrent.FutureTask$Sync.innerRun(FutureTask.java:303)
							 at java.util.concurrent.FutureTask.run(FutureTask.java:138)
							 at java.util.concurrent.ThreadPoolExecutor$Worker.runTask(ThreadPoolExecutor.java:886)
							 at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:908)
							 at java.lang.Thread.run(Thread.java:680)
Caused by: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'authenticationProcessingFilter' defined in class path resource [configurations/applicationContexts/tels/overrides.xml]: Cannot resolve reference to bean 'portalproperties' while setting bean property 'portalProperties'; nested exception is org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'portalproperties': Invocation of init method failed; nested exception is java.io.FileNotFoundException: class path resource [portal.properties] cannot be opened because it does not exist
       at org.springframework.beans.factory.support.BeanDefinitionValueResolver.resolveReference(BeanDefinitionValueResolver.java:275)
       at org.springframework.beans.factory.support.BeanDefinitionValueResolver.resolveValueIfNecessary(BeanDefinitionValueResolver.java:104)
       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.applyPropertyValues(AbstractAutowireCapableBeanFactory.java:1245)
       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.populateBean(AbstractAutowireCapableBeanFactory.java:1010)
       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:472)
       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory$1.run(AbstractAutowireCapableBeanFactory.java:409)
       at java.security.AccessController.doPrivileged(Native Method)
       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:380)
       at org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:264)
       at org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:222)
       at org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:261)
       at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:185)
       at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:168)
       at org.springframework.context.support.AbstractApplicationContext.getBean(AbstractApplicationContext.java:884)
       at org.springframework.security.intercept.web.FIDSToFilterChainMapConverter.<init>(FIDSToFilterChainMapConverter.java:54)
       at org.springframework.security.util.FilterChainProxy.afterPropertiesSet(FilterChainProxy.java:119)
       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.invokeInitMethods(AbstractAutowireCapableBeanFactory.java:1369)
       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1335)
       ... 23 more
Caused by: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'portalproperties': Invocation of init method failed; nested exception is java.io.FileNotFoundException: class path resource [portal.properties] cannot be opened because it does not exist
       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1338)
       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:473)
       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory$1.run(AbstractAutowireCapableBeanFactory.java:409)
       at java.security.AccessController.doPrivileged(Native Method)
       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:380)
       at org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:264)
       at org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:222)
       at org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:261)
       at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:185)
       at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:164)
       at org.springframework.beans.factory.support.BeanDefinitionValueResolver.resolveReference(BeanDefinitionValueResolver.java:269)
       ... 40 more
Caused by: java.io.FileNotFoundException: class path resource [portal.properties] cannot be opened because it does not exist
       at org.springframework.core.io.ClassPathResource.getInputStream(ClassPathResource.java:143)
       at org.springframework.core.io.support.PropertiesLoaderSupport.loadProperties(PropertiesLoaderSupport.java:182)
       at org.springframework.core.io.support.PropertiesLoaderSupport.mergeProperties(PropertiesLoaderSupport.java:161)
       at org.springframework.beans.factory.config.PropertiesFactoryBean.createInstance(PropertiesFactoryBean.java:98)
       at org.springframework.beans.factory.config.PropertiesFactoryBean.afterPropertiesSet(PropertiesFactoryBean.java:69)
       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.invokeInitMethods(AbstractAutowireCapableBeanFactory.java:1369)
       at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1335)
       ... 50 more
Nov 9, 2011 6:26:14 PM org.apache.catalina.core.StandardContext startInternal
SEVERE: Error listenerStart
Nov 9, 2011 6:26:14 PM org.apache.catalina.core.StandardContext startInternal
SEVERE: Context [/webapp] startup failed due to previous errors
Nov 9, 2011 6:26:14 PM org.apache.catalina.core.ApplicationContext log
INFO: Closing Spring root WebApplicationContext
Nov 9, 2011 6:26:14 PM org.apache.catalina.core.ApplicationContext log
INFO: Shutting down log4j
Nov 9, 2011 6:26:14 PM org.apache.catalina.loader.WebappClassLoader clearReferencesJdbc
SEVERE: The web application [/webapp] registered the JDBC driver [com.mysql.jdbc.Driver] but failed to unregister it when the web application was stopped. To prevent a memory leak, the JDBC Driver has been forcibly unregistered.
Nov 9, 2011 6:26:14 PM org.apache.catalina.loader.WebappClassLoader clearReferencesThreads
SEVERE: The web application [/webapp] appears to have started a thread named [MySQL Statement Cancellation Timer] but has failed to stop it. This is very likely to create a memory leak.
Nov 9, 2011 6:26:14 PM org.apache.coyote.AbstractProtocol start
</pre>
This means that you do not have portal.properties in WISE-Portal project. Go create one and edit it.

== Increase heap size for Tomcat == 
# In Eclipse's Run Configurations Window (Run->Run Configurations...), specify a larger heap size limit for Tomcat in the VM arguments section, for example, by adding 
<pre>
-Xms256m -Xmx512m -XX:PermSize=256m -XX:MaxPermSize=512m
</pre>