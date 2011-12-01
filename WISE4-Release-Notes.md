== Introduction ==
This document shows WISE4 release notes and tasks that the server admins must do to upgrade from on version to the next.

If you have questions about this page, email us here: http://groups.google.com/group/wise4-dev
== Version 4.5 ==
Release dates:\\

==== Major additions/changes ====
  # new step type: Flash
  # Step tagging feature (https://groups.google.com/d/topic/wise4-dev/Zwyqmni-f2k/discussion)
  # Navigation bar icons that change depending on student work

==== Minor additions/changes ====
  #

====Updating instructions (for people upgrading from v4.4)====

== Version 4.4 ==
Release dates:\\
Stable: Nov. 30, 2011 (announcement: https://groups.google.com/d/topic/wise4-dev/Bhf2AbT9aZU/discussion) \\
RC1: Sep. 30, 2011 (announcement: https://groups.google.com/d/topic/wise4-dev/2hOIXS0ejaI/discussion)

==== Major additions/changes ====
  # XMPP Support https://groups.google.com/d/topic/wise4-dev/-raTdIrVtFM/discussion
  # Teacher Classroom monitor: pause-all-screens, show student progress https://groups.google.com/d/topic/educoder/caQOPCPetQA/discussion
  # Minify scripts using closure and Makefiles
  # Better support for IE 6,7,8,9 using Chrome Frame Plugin https://groups.google.com/d/topic/wise4-dev/B2qBVhSxj1w/discussion
  # Created Researcher Tools section for Excel Exports
  # Implemented Custom Excel Export
  # Implemented VLE statistics logging
  # Implemented SURGE step
  # Saving non-english student work.  https://github.com/WISE-Community/WISE-VLE/issues/33
  # Automated integration testing framework.  Separate project: https://github.com/WISE-Community/WISE-Tests
  # Nightly builds of vlewrapper.war and webapp.war on wise4.org site https://github.com/WISE-Community/WISE/issues/278
  # WISE Draw enhancements: can hide specific drawing tools per step, more intuitive flipbook functionality
  # Change project directory layout to better match maven project layout.
  # Teacher Portal overhaul and redesign
  ## Brand new visual style and graphics
  ## Significant UI improvements
  ## New project library - searchable and filterable on multiple fields; projects grouped by family (copies); favorites; pagination; etc.
  ## Enhanced classroom run management - searchable and filterable; pagination; improved UI
  ## Redesigned grading interface and student management tool
  ## *Messaging and run announcements have been disabled for this release (will be re-enabled in future releases)
  # WISE homepage redesign
  ## New visual style, project explorer
  ## Public project library
  ## Feature overviews and info pages detailing WISE classroom experience, research, technology, etc.


==== Minor additions/changes ====
  # Update jQuery from 1.4.4 to 1.6.1 https://groups.google.com/d/topic/wise4-dev/b7C9R264uNA/discussion
  # vle/grading tool startup improvement: look at which nodes are referenced in the sequence before adding to setup component dependency
  # Open response autograde&sort using gradingrubrics in gradingtool
  # Added Challenge Question functionality to Match & Sequence step
  # Added Autoscore functionality to multiple choice items in AssessmentListNode.  https://github.com/WISE-Community/WISE-VLE/issues/15
  # Match & Sequence step UI improvements
  # Multiple Choice step UI improvements
  # Table step improvements
  # Added teacher scores and teacher comments to excel export
  # Ordered the projects in the Authoring Tool drop down
  # Changed linkTo node referencing to use node identifier instead of node position. https://github.com/WISE-Community/WISE/issues/272
  # Do not copy jsp files to WEB-INF/classes/jsp.  https://github.com/WISE-Community/WISE/issues/277
  # Add link to export work for archived runs: https://github.com/WISE-Community/WISE-VLE/issues/12

====Updating instructions (for people upgrading from v4.3)====

1. Run these queries to update your database
{{{
#create a table for the vle statistics
CREATE TABLE `vle_database`.`vle_statistics` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `timestamp` datetime DEFAULT NULL,
  `data` text DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8

# adds index to annotation.runId column in vle_database
ALTER TABLE `vle_database`.`annotation` 
ADD INDEX `runIDindex` (`runId` ASC) ;

# adds student attendance table to sail_database
CREATE  TABLE `sail_database`.`student_attendance` (
  `id` BIGINT NOT NULL AUTO_INCREMENT ,
  `workgroupId` BIGINT NULL ,
  `runId` BIGINT NULL ,
  `loginTimestamp` DATETIME NULL ,
  `presentUserIds` VARCHAR(255) NULL ,
  `absentUserIds` VARCHAR(255) NULL ,
  PRIMARY KEY (`id`) ,
  INDEX `workgroupId` (`workgroupId` ASC) ,
  INDEX `runId` (`runId` ASC) ,
  CONSTRAINT `workgroupId`
    FOREIGN KEY (`workgroupId` )
    REFERENCES `sail_database`.`wiseworkgroups` (`id` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `runId`
    FOREIGN KEY (`runId` )
    REFERENCES `sail_database`.`runs` (`id` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM;

# changes charset from latin-1 to utf-8. this will allow saving of non-english text
# see https://github.com/WISE-Community/WISE-VLE/issues/33
ALTER SCHEMA vle_database DEFAULT CHARACTER SET utf8 ;
ALTER TABLE vle_database.annotation CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.annotation_comment CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.annotation_flag CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.annotation_score CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.ideaBasket CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.journal CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.node CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.peerreviewgate CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.peerreviewwork CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.stepwork CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.stepwork_al CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.stepwork_branch CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.stepwork_bs CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.stepwork_cache CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.stepwork_challenge CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.stepwork_fillin CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.stepwork_html CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.stepwork_matchsequence CONVERT TO CHARACTER SET utf8 ;
ALTER TABLE vle_database.stepwork_or CONVERT TO CHARACTER SET utf8 ;
}}}

2. Set UTF-8 characterEncoding property in vlewrapper/WEB-INF/classes/hibernate.cfg.xml. 
{{{
...
        <property name="connection.characterEncoding">UTF-8</property> 
...
}}}

3. Enable XMPP in portal.properties
{{{
isXMPPEnabled=false   # [true/false] set this to true iff you've set up the XMPP server (per WISE instructions).
xmppServerBaseUrl=http://localhost:5285    # [url or leave empty] url of the xmpp server that responds to REST requests. e.g. http://localhost:5285
}}}

==Version 4.3==
Release date: May 18, 2011. Announcement: https://groups.google.com/d/topic/wise4-dev/ifqLPyZnKP0


====Major additions/changes====

* Implemented Table Step
* Implemented CarGraph Step
* Implemented Seasons Step
* Implemented Idea Basket Step
* Smart Filter
* Internationalization of VLE
* Added !ReCaptcha functionality to Portal
* Added the hourly logging of portal statistics
* Made base href for steps point to the step folder instead of the assets folder


====Minor additions/changes====

* added hints forceShow option
* notifies existing account(s) when user tries to create account with similar info
* improvements to templateNode
* admin can allow/disallow users from logging in (useful when doing server maintenance)
* owner can remove shared teachers from run/project
* fixed portal threading issues when creating accounts and adding projects
* added "how did you hear about us" field to teacher account form
* improved FF4.0 support
* implemented show flagged work select box for students
* bug fixes


====Updating instructions (for people upgrading from v4.2)====
1. Run these queries to add new columns to the sail_database.portal table.  Make sure that sail_database.portal table has a row with (id,sendmail_on_exception,settings)=(0,1,"{\"isLoginAllowed\":true}") after running these queries.
{{{
#add settings column to sail_database.portal
ALTER TABLE `sail_database`.`portal` ADD COLUMN `settings` TEXT AFTER portalname;
# insert a row in sail_database.portal table for this portal.  If you already have row 0 in sail_database.portal, update its settings field with this value: "{\"isLoginAllowed\":true}"
INSERT INTO sail_database.portal (id,settings,OPTLOCK) VALUES (0,"{\"isLoginAllowed\":true}",0);
#add a column to sail_database.teacher_user_details
ALTER TABLE `sail_database`.`teacher_user_details` ADD COLUMN `howDidYouHearAboutUs` VARCHAR(255) DEFAULT NULL AFTER `isEmailValid`;
#add two columns to user_details
ALTER TABLE `sail_database`.`user_details` ADD COLUMN `recent_failed_login_time` DATETIME DEFAULT NULL AFTER `OPTLOCK`, ADD COLUMN `recent_number_of_failed_login_attempts` INT DEFAULT 0 AFTER `recent_failed_login_time`;
#add the table for portal statistics
CREATE TABLE  `sail_database`.`portal_statistics` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `timestamp` datetime DEFAULT NULL,
  `totalNumberStudents` int(11) DEFAULT NULL,
  `totalNumberStudentLogins` int(11) DEFAULT NULL,
  `totalNumberTeachers` int(11) DEFAULT NULL,
  `totalNumberTeacherLogins` int(11) DEFAULT NULL,
  `totalNumberRuns` int(11) DEFAULT NULL,
  `totalNumberProjectsRun` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8
#add the totalNumberProjects column to the portal statistics table
ALTER TABLE `sail_database`.`portal_statistics` ADD COLUMN `totalNumberProjects` INTEGER DEFAULT NULL AFTER `totalNumberTeacherLogins`;
}}}

2. Acquire public and private keys if you want your portal to utilize !ReCaptcha to prevent spam. WISE4 will still work without using !ReCaptcha.

* Go to <a href="http://www.google.com/recaptcha">http://www.google.com/recaptcha</a> (you will need to log in with a google account)
* Enter your domain
* Check "Enable this key on all domains (global key)" if you plan to use these keys on multiple domains
* Click "Create Key"
* Copy down the public and private keys that have been generated for you
* Open up your portal.properties file
* Set these properties accordingly
{{{
recaptcha_public_key=
recaptcha_private_key=
}}}



==Version 4.2==
Release date: March 24, 2011. Announcement: https://groups.google.com/forum/#!topic/wise4-dev/6XbtAasPXRY

====Major additions/changes====

* Improved student VLE startup time by calculating step file dependencies at beginning
* New step: Graph Prediction - ties into later graph sensor step
* New tool: Student File Uploader
* Import student file to step (svgdraw)
* New Step: PeerReviewAssessmentList
* Translation to Traditional Chinese underway


====Minor additions/changes====

* Sensor/Probe graphing improvement
* Removed remotely-hosted YUI dependencies from homepage, create account page, add run page
* Improved Chrome support
* Drawingtool reset button
* IdeaBasket Add New Idea working in Chrome
* IdeaBasket gradingtool export
* IdeaManager and StudentFileUploader settings configurable via authoring tool and run edit page.
* Teachers can now specify curriculum standards and goals via authoring tool
* Bug Fixes


====Updating instructions (for people upgrading from v4.1)====
1. Create a new folder for storing student uploads in CATALINA_HOME/webapps.
{{{
   # replace CATALINA_HOME with absolute path to tomcat install directory
   mkdir CATALINA_HOME/webapps/studentuploads
}}}
2. Add following new mappings in portal.properties
{{{
# replace CATALINA_HOME with absolute path to tomcat install directory
# replace localhost:8080 as necessary
portal_baseurl=http://localhost:8080/webapp     # hosted webapp location, viewable by browser. ex: if it's running locally http://localhost:8080/webapp
studentuploads_base_dir=CATALINA_HOME/webapps/studentuploads   # absolute server path to the studentuploads folder that you created.
studentuploads_base_www=http://localhost:8080/studentuploads  # hosted studentuploads location, viewable by browser. ex: if it's running locally http://localhost:8080/studentuploads
send_email_enabled=true    # send_email_enabled  - [true/false] set to false if and only if you DO NOT want any email sent from this portal.
}}}
3. Run these queries to add new columns to the sail_database.project_metadata table
{{{
#add tools and standards columns to sail_database.project_metadata
ALTER TABLE `sail_database`.`project_metadata` ADD COLUMN `tools` varchar(255) AFTER `tech_reqs`;
ALTER TABLE `sail_database`.`project_metadata` ADD COLUMN `standards` text AFTER `lesson_plan`;
}}}


==Version 4.1==
Release date: February 11, 2011. Announcement: https://groups.google.com/forum/#!topic/wise4-dev/ENNeXon_TBw

====Major additions/changes====

* Idea Manager
* Explanation Builder
* GradingTool: load latest & load all modes
* Hints


====Minor additions/changes====

* Bug fix: new announcements from teacher will force show for students on next login http://code.google.com/p/wise4/issues/detail?id=119
* Admin tool enhancements: http://code.google.com/p/wise4/issues/detail?id=103
* Fixed student VLE navigation scrollbar
* Compatibility checker page for school IT administrators
* More stable drawing tool: protect loading and saving from corruption


====Updating instructions (for people upgrading from v4.0 or 3.1.x)====
If you are upgrading to v4.1 from a previous version (e.g. v4.0 or 3.1.x):
In "Updating WISE4" section http://code.google.com/p/wise4/wiki/StableWISEDeploymentModel, step 6
After copying over ~/backup/hibernate.cfg.xml to vlewrapper/WEB-INF/classes/hibernate.cfg.xml, add
{{{
  		<mapping class="vle.domain.ideabasket.IdeaBasket" />
}}}
To the vlewrapper/WEB-INF/classes/hibernate.cfg.xml file.

This will add the new table for the IdeaManager tool.


==Version 4.0==
Release date: January 6, 2011. Announcement: https://groups.google.com/forum/#!topic/wise4-dev/X8_-mASAH6Y

====Major addition/changes====

* step plugin architecture
* project sync: overrides project A with project B. In authoring tool, if the project is a copy of another project, there will be a "update project" button. Clicking on this will backup the project and override it with the contents of the parent
* IE 7/8 support for student VLE and gradingtool
* Compatibility checker improvements including check to see if a resource (.swf/.jar) is being blocked.
* Session Timeout handling for Student VLE, Authoring Tool, and Grading Tool


====Minor additions/changes====
* bug fixes
* code optimizations
* cleaner UI in authoring tool and homepage
