== Introduction ==
It is strongly recommended that you've stepped through the "Stable Deployment Model" (https://github.com/WISE-Community/WISE/wiki/How-to-Setup-WISE:-Stable-Deployment-Model) to familiarize yourself with WISE concepts and project layout before setting up your local development environment.

If you'd like to contribute to the open source effort or ask questions to developers about programming or about this page, email us here: http://groups.google.com/group/wise4-dev

== JDK ==
You'll need the JDK for this section.  If you don't have it already, go download it.
For Windows users, you'll need to add C:\the path to JDK\bin\javaws to your System PATH.
Once you've installed Eclipse in the next section, add it to your "installed JRE's" (in Windows->Preferences->Java->Installed JRE).


== Get Eclipse ==
  # Get eclipse 3.7, "Eclipse IDE for Java EE Developers, 210 MB" here: http://www.eclipse.org/downloads/
  # You might want to increase max heap size available to Eclipse: http://wiki.eclipse.org/FAQ_How_do_I_increase_the_heap_size_available_to_Eclipse%3F.  Recommended minimum settings in eclipse.ini:
{{{
...
-XX:MaxPermSize=512m
...
-Xmx1024m
}}}


== Create and edit ~/.m2/settings.xml ==
${user.home}/.m2/settings.xml is where you specify settings specific to your local environment, like location of tomcat, username/password to connect to your db, etc.  If you don't have a ${user.home}/.m2/settings.xml, you'll need to create one.  (to learn more about settings.xml, go here: http://maven.apache.org/settings.html).  Make necessary changes to the file.
{{{
 <settings>
   <servers>
       <server> 
         <username>continuum</username> 
         <id>telscenter-repo-external_free</id> 
         <filePermissions>664</filePermissions> 
         <directoryPermissions>775</directoryPermissions> 
       </server> 
       <server>
           <id>myserver</id>
           <username>user</username>
           <password>pass</password>
       </server>
   </servers>

   <profiles>
       <profile>
           <id>databaseConfig</id>
           <activation>
               <activeByDefault />
           </activation>
           <properties>
               <jdbc.isServerMode></jdbc.isServerMode>
               <jdbc.host>localhost</jdbc.host>
               <jdbc.port>9001</jdbc.port>
                <db.directory>${user.home}/tomcat/db</db.directory>
                <db.prefix>sail_database</db.prefix>
               <jdbc.url>
                    jdbc:mysql://localhost:3306/sail_database
                </jdbc.url>
               <jdbc.driverClassName>
                   com.mysql.jdbc.Driver
               </jdbc.driverClassName>
               <jdbc.username>wise4user</jdbc.username>
               <jdbc.password>wise4pass</jdbc.password>
               <hibernate.dialect>
                   org.hibernate.dialect.MySQLMyISAMDialect
               </hibernate.dialect>
               <db.vendor>mysql</db.vendor>
           </properties>
       </profile>
       <profile>
           <id>portalConfig</id>
           <activation>
               <activeByDefault />
           </activation>
           <properties>

               <context.config.class>
org.telscenter.sail.webapp.spring.impl.SpringConfigurationImpl
               </context.config.class>
               <maven.war.webapp.webappDirectory>
                    /usr/local/tomcat/7.0.22/webapps/webapp
               </maven.war.webapp.webappDirectory>
               <maven.war.vlewrapper.webappDirectory>
                    /usr/local/tomcat/7.0.22/webapps/vlewrapper
               </maven.war.vlewrapper.webappDirectory>
            </properties>
       </profile>
   </profiles>

   <activeProfiles>
       <activeProfile>databaseConfig</activeProfile>
       <activeProfile>portalConfig</activeProfile>
   </activeProfiles>

</settings>
}}}

== Install M2Eclipse plugin for Eclipse ==
    # Add m2eclipse repository.  In eclipse: Help->Install New Software.
    # In "Work with:" textbox, type  http://m2eclipse.sonatype.org/sites/m2e  and hit "add..."
    # In the popup, type "M2Eclipse", keep the location as  http://m2eclipse.sonatype.org/sites/m2e, hit OK
    # Wait for the "Maven Integration for Eclipse" option to display. Then select it and hit Next, next, finish.  You'll need to accept the license.
    # Restart Eclipse when prompted.

(if you have problems installing M2Eclipse, see this page: http://m2eclipse.sonatype.org/installing-m2eclipse.html and http://judygichoya.posterous.com/maven-installation-into-eclipse-1)

== Install EGit plugin for Eclipse ==
    # Add m2eclipse repository.  In eclipse: Help->Install New Software.
    # In "Work with:" textbox, type http://download.eclipse.org/egit/updates  and hit "add..."
## This might produce "Duplicate Location" errors.  In that case, use this link: http://download.eclipse.org/releases/indigo  
 (First verify that Indigo is your version of Eclipse.)  Expand the 'Collaboration' tab, click check box next to 'Eclipse Egit'.  Skip the following step.
    # In the popup, type "EGit", keep the location as http://download.eclipse.org/egit/updates, hit OK
    # Wait for the "EGit" option to display. Then select it and hit Next, next, finish.  You'll need to accept the license.
    # Restart Eclipse when prompted.


== Get Tomcat 7 ==
  # Download Core (.zip or .tar.gz) from here: http://tomcat.apache.org/download-70.cgi
  # Unzip/Untar it
  # Allocate appropriate memory for Tomcat to use. Add the line below in /path_to_downloaded_tomcat_directory/bin/catalina.sh and edit as appropriate. Add the line before {{{"exec $_RUNJDB ... $JAVA_OPTS ..."}}}  is called in the file.
{{{
  JAVA_OPTS="$JAVA_OPTS -Xms128m -Xmx256m -XX:PermSize=128m -XX:MaxPermSize=256m"
}}}


== Add Tomcat 7 Server to Eclipse ==
  # In Eclipse, open the "Servers" tab (should be near the bottom).
  # Right click in the blank space within the tab pane and click on "New"->"Server..."
  # Open the "Apache" folder, and select "Tomcat v7.0 Server".  Click Next.
  # Specify the Tomcat installation directory.  This is the root folder of the unzipped/untar'ed tomcat folder from above. Click Finish.  Now the Tomcat server should show up in the Servers tab in Eclipse.
  # Double click on the Tomcat server in the Servers tab. This will bring up the server settings.
  # For "Server Locations", select "Use Tomcat installation (takes control of Tomcat installation).
  # For "Deploy path:", you should see "wtpwebapps".  Change this to "webapps".
  # Save the file.
  # Now edit the context.xml file to allow vlewrapper-to-webapp-to-curriculum cross-context communication. In the Project Explorer tab, you should see a folder called "Servers".  Expand it, expand "Tomcat v7.0 Server at localhost-config" folder, and edit the context.xml file inside it.  (You might want to understand the advantages/disadvantages of using your Tomcat installation on Eclipse: http://wiki.eclipse.org/WTP_Tomcat_FAQ#What_are_the_advantages_and_disadvantages_of_using_the_server_instance_from_my_Tomcat_installation.3F)
{{{
# add crossContext="true"
<Context crossContext="true">   
}}}



== Checkout source files ==
  # In Eclipse, go to Window->Open Perspective->Other..., and select "Git Repository Exploring".
  # In the "Git Repositories" tab, click on the icon to "Clone a Git Repository and add a clone to this view".  This will popup a window titled "Clone Git Repository".
  # In the popup, fill in https://YOUR_GITHUB_ACCOUNT@github.com/WISE-Community/WISE-VLE.git for URI.  The rest of the form should be filled out automatically.  You may want to save the password also.
  # Click Next until the end, and click Finish.  You can enable Gerrit Code Review if prompted in any of the pages.  When this is done, you should see WISE-VLE repository in the Git Repositories tab.
  # Right click on WISE-VLE, and click on "Import Projects"...Click on "Import Existing Projects", and Click Finish.  This will import the project to your Eclipse workspace and start the build of the project.
  # Repeat the steps above for the WISE-Portal project.  The url to use is https://YOUR_GITHUB_ACCOUNT@github.com/WISE-Community/WISE-Portal.git

== Create and edit portal.properties ==
In the Portal project, copy src/main/resources/portal_sample.properties to src/main/resources/portal.properties and edit portal.properties to match your settings. See comments within file for details. 

*Note: Be sure to change curriculum_base_dir to point to the absolute path to your $CATALINA_HOME/webapps/curriculum directory.*

== Add projects to server ==
  # In eclipse's Server tab, right click on the "Tomcat 7.0" and click on "Add and Remove...".  Add the projects.  Click Finish.


== Start the server ==
  # In Eclipse's Server tab, click on the Green "Play" icon, or right click on the "Tomcat 7.0" and click Start.


== Check that it works ==
  # Open your browser and go to http://localhost:8080/vlewrapper/view.html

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

== Troubleshooting: java.lang.ClassNotFoundException: net.sf.sail.webapp.spring.impl.CustomContextLoaderListener  ==

When you see an error in the log like this:
{{{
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
}}}

This is a problem in the webapp project (WISE-Portal). Resources (such as .class files and jar files) are not being published correctly to Tomcat. Follow these steps:

1. Stop tomcat.

2. Open your terminal, and in your WISE-Portal project checkout directory, run this series of commands:
{{{mvn clean; mvn compile; mvn resources:resources}}}

3. Go back to Eclipse and refresh the webapp project.

4. Republish webapp and restart tomcat.


== Troubleshooting: portal.properties ==
If you see an error like this in your log:
{{{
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
}}}
This means that you do not have portal.properties in WISE-Portal project. Go create one and edit it.

== Increase heap size for Tomcat == 
  # In Eclipse's Run Configurations Window (Run->Run Configurations...), specify a larger heap size limit for Tomcat in the VM arguments section, for example, by adding 
{{{
-Xms256m -Xmx512m -XX:PermSize=256m -XX:MaxPermSize=512m
}}}


