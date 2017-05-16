# Table of Contents
* [Release Schedule](#release-schedule)<br/>
* [Download](#download)<br/>
* [General Notes](#general-notes)<br/>
* [Major Goals](#major-goals)<br/>
* [Major Changes](#major-changes)<br/>
* [Minor Changes](#minor-changes)<br/>
* [Updating Instructions](#updating-instructions)

# Release Schedule 

v5.3.1 Released May 5, 2017 [[Announcement|https://groups.google.com/forum/#!topic/wise-dev/8YBomj01Irw]]<br/>

# Download 

[[Downloads are available at wise5.org|http://wise5.org]]

# General Notes 

In this release, the Authoring Tool got a makeover and now looks and behaves similar to the Student and Teacher tools.

This release requires Tomcat 8.0.x and and java 7+ to work with WebSockets. WISE@Berkeley is using Tomcat 8.5.x with java 1.8+ (as of May 2017)

[[WISE5 Goals|https://docs.google.com/document/d/1N0Yj3KJH4sKELc9ZgXv6IgFWR3d_A3o9cOEv4xFVags/edit]] and 
[[WISE5 Design Doc and Notes|https://github.com/WISE-Community/WISE/wiki/WISE5-Design-Documentation-and-Notes]] 

# Major Goals
1. Redesign AT, make it easier for people to use
2. Add xAPI support and more event logging to AT and CM
3. CM grade-by-student view design improvement
4. Add support for outside scoring systems besides CRater (python/R)

# Major Changes
## Student VLE 
- Updated the node numbering for projects so that it handles numbering steps in a branch path better

## Classroom Monitor

## Authoring Tool
- Redesigned to match look and feel of student and teacher tools
- Modified WISELink so authors can link to a component inside a node. #827
- Improved branch authoring by adding default values and fixing bugs related to constraints.

# Minor Changes
## Student VLE 
- Added the latest component state timestamp to the student status #814
- Concept Map Component: Removed the 'Reset' and 'Add to Notebook' buttons in the grading view
- Draw Component: Implemented importing Concept Map work as a background image to a Draw component
- Added the submit counter to the student work for some components. Also added the max submit field for those components.

## Classroom Monitor/Grading Tool
- We now calculate the project max score by adding up the scores for a single path instead of all the paths. Made changes to make sure the max score for a student and the max score for a project only look at active nodes and components. #824

## Authoring Tool
- Indent steps in branch paths #820

## Portal
- Retrieve latest global WISE version and recent commits to GitHub asynchronously. #807, #830
- Permission changes: only users with admin_role can give/revoke admin_roles. Nobody can revoke admin user's role or change admin user's password.
- Protect inputs from dependency injection in forgot account forms for teachers and students

## Misc. 
- Updated dependencies: Spring 4.3.4->4.3.8, SpringSecurity 4.2.0->4.2.2, Hibernate 5.0.10->5.0.12
- Added OpenResponse E2E tests. Added more to CM E2E tests.
- Traditional Chinese translations by @ntnuwise and Frank
- Added Greek (locale "el") language support

# Updating Instructions 
(for people upgrading from v5.4)

1. Edit wise.properties. Open wise.properties, and <br/>
  1a. delete "hibernate.dialect=org.wise.util.MySQL5MyISAMDialect" <br/>
  1b. add "hibernate.dialect.storage_engine=myisam" <br/>
  1c. add "c3p0.initialPoolSize=10" <br/>

See wise_sample.properties for example.
```
(in wise.properties, if using MySQL):
...
#hibernate.dialect=org.wise.util.MySQL5MyISAMDialect  <- comment out or delete line
hibernate.dialect.storage_engine=myisam               <- add this line
...

(in wise.properties, if using MySQL or HSQLDB):
...
c3p0.initialPoolSize=10        <- add this line
...
```