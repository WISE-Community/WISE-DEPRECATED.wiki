== Release Schedule ==
Release date: March 6, 2015

== Download ==
You can download WISE 4.10 here: http://wise4.org

== Notes ==
This release requires Tomcat 8.0.x and and java 7+ to work with WebSockets. WISE@Berkeley is using Tomcat 8.0.9 with java 1.7.0_65 (as of Aug. 2014)

== Issues ==
# See here: https://github.com/WISE-Community/WISE/issues?q=milestone%3A%22v5.0+Major+Release%22

== Major additions/changes ==

== Minor additions/changes ==
# Merge student data size limitation levels into one
# More translations into Hebrew, and Traditional Chinese
# Refactoring and code cleanup
# bug fixes

==Updating instructions (for people upgrading from v4.10)==

1. Add new key/value pairs to wise.properties (see wise_sample.properties for example)
<pre>
student_max_work_size=512000
</pre>
You can then remove "student_max_work_size_default", "student_max_work_size_large", and "nodes_with_large_student_work" keys.