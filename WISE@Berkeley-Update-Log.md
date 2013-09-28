To contact us, please send an email to the [wise-berkeley@googlegroups.com](wise-berkeley@googlegroups.com) mailing list.

# Stuff We're Working On
* real-time classroom monitor tools
* authoring Doug Clark's starmap project
* new authoring tool
* branching and hinging authoring
* improving excel export
* improving grading tool loading

# Server Update History

### Friday September 27, 2013 4:00PM
* Fixed a bug in the excel export where it would display wrong values for the step visit count and step revision count
* Implemented the option for CRater/HENRY steps to require the student to submit and revise before they can exit the step
* Updated flot from 0.6 to 0.8.1
* Implemented aggregate all periods graph for the Multiple Choice step
* Made the Table step special exportable
* New Spanish and Dutch translations for VLE and Portal
* Added more translatable items, updated translation text for clarity
* OpenResponse step now submits work to CRater to grade step right away even if students don't see score or feedback
* Fixed a bug where CSS from other steps were affecting CSS on html step in WebKit browsers
* Fixed logout path when admin disables logins.
* Modified insertion of top menu links to be more flexible in how they are displayed by VLE themes
* Set VLE to replace default jQuery UI styles with custom styles defined by a theme on project load
* Modified tag map constraint messages to use custom terms for 'step' and 'activity' (as specified by project)
* Starmap Theme improvements
  * Created new top menu bar
  * Added loading graphic
  * Added lock icon for unvisitable steps
  * Disabled draggable nodes on starmap when viewing project in context of a run
  * Fixed node settings (position) import from project metadata


### Monday September 16, 2013 5:00PM
* New implementation of Classroom Monitor using WebSockets
* New VLE theme and project navigation mode: Starmap
* Implemented step and activity icon customization based on step status
* Added internationalization for step types and global tools in the VLE
  * Step types can now be translated on the web via the WISE translation tool: http://wise4.org/translate English and Spanish translations now available, Dutch translations in progress
* Excel export can now export student work into multiple columns for a single step using the new export columns functionality that is authorable in the step
* Added new branch mode: Hinging
  * Project authors can specify the number of branches students must complete from a set of branch paths before moving on in the project
  * Authors can also specify the order and number of choices to present students with when choosing which branch path to visit
  * Documentation and branch creation via the authoring tool forthcoming
* Added branching based on student answers to Match Sequence steps
* Added WISE-Local mode: Allows people to quickly install and initialize a local instance of WISE on their computers without much knowledge about server setup.

Full list: https://groups.google.com/d/msg/wise-berkeley/0EJNdUnNpgw/LDAhhT1jXL8J

### Friday April 19, 2013 4:00PM
* Integration with HENRY ETS auto-grading
* Added Comma-Separated Values (CSV) export option for researchers
* Added DB and HENRY settings to portal.properties
* [Bugfix] Admin had to type user's password in order to change user password
* [Bugfix] Session renew was not happening properly.

### Friday April 12, 2013 3:30PM
* Fixed starmap navigation for EPIGAME project
* Refactored tag map constraint code
* Updated minimum required Firefox version in the compatibility checker page