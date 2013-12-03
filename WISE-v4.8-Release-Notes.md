= Version 4.8 =
Release dates: <br/>
Stable: early 2014
RC1: early 2014

== Goals ==
Merge "VLE" and "PORTAL" projects into one "WISE" project
Developer will be able to start developing quickly: work with hsqldb, simpler git workflow, etc
Reduce memory footprint by merging the two projects

== Unresolved Issues ==
# Use one import.sql file for HSQLDB and Mysql

== Major additions/changes ==
# Major additions go here

== Minor additions/changes ==
# Minor additions go here

====Updating instructions (for people upgrading from v4.6)====

Run these queries in your database:
<pre>
INSERT INTO portal (id,settings,sendmail_on_exception,OPTLOCK) VALUES (1,'{isLoginAllowed:true}',1,0);
</pre>