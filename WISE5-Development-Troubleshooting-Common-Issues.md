Behavior:<br/>
VLE does not load. The URL flickers. In the network tab, you see files loaded repeatedly.

Places to look:<br/>
1. app.js. Make sure that the order of the elements in the list for require (in define([angular,... ) are the same as the order of the elements in the list in function(angular... 