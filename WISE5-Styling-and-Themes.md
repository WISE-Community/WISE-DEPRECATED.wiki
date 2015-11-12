WISE5 uses [Angular Material](https://material.angularjs.org/) as the basis for its page layouts, visual styles, and most user interface components. Angular Material is an implementation of [Material Design](https://www.google.com/design/spec/material-design/) for AngularJS (the application framework that WISE5 is built upon).

## CSS Framework
CSS styles are written using SASS (http://sass-lang.com/). CSS files are compiled with Gulp (http://gulpjs.com/).

gulp requires Node.js (NodeJS.org) and its package manager npm to be installed.  There are various ways to install Node.js, including using the downloadable installer on the website or via Homebrew (http://brew.sh/) on a Mac, for example (http://blog.teamtreehouse.com/install-node-js-npm-mac).

To install Gulp globally, run `npm install -g gulp` from the command line.

See `Gulpfile.js` (in the 'wise5' directory) for dependencies. To install dependencies for your WISE installation, navigate to your run: `npm install`.

Once everything is installed, navigate to src/main/webapp/wise5 and run `gulp` from the command line. Gulp will watch the *.scss files for changes and automatically recompile the WISE5 css whenever a change is detected.

You can use Browsersync (http://www.browsersync.io/) to see changes in your browser without reloading the page.

## WISE style and theming structure

### VLE Theming
