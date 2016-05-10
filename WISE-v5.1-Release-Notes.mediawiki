== Release Schedule ==

== Download ==

== Notes ==
[[WISE5 Goals|https://docs.google.com/document/d/1N0Yj3KJH4sKELc9ZgXv6IgFWR3d_A3o9cOEv4xFVags/edit]] Read WISE5's goals.

[[WISE5 Design Doc and Notes|https://github.com/WISE-Community/WISE/wiki/WISE5-Design-Documentation-and-Notes]] Read this to get an overview of what's new in WISE5.

[[List of Issues for v5.0|https://github.com/WISE-Community/WISE/issues?q=milestone%3A%22v5.0+Major+Release%22]] List of issues for WISE5.

This release requires Tomcat 8.0.x and and java 7+ to work with WebSockets. WISE@Berkeley is using Tomcat 8.0.28 with java 1.7.0_95 (as of Feb. 2016)

== Major additions/changes ==

== Minor additions/changes ==


==Updating instructions (for people upgrading from v5.0)==

1. Run queries to update database
<pre>
ALTER TABLE notebookitems ADD COLUMN `localNotebookItemId` varchar(30) NULL DEFAULT NULL AFTER `type`;
</pre>

