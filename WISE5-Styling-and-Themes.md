WISE5 uses [Angular Material](https://material.angularjs.org/) as the basis for its page layouts, visual styles, and most user interface components. Angular Material is an implementation of [Material Design](https://www.google.com/design/spec/material-design/) for AngularJS (the application framework that WISE5 is built upon).

## CSS Framework
CSS styles are written using SASS (http://sass-lang.com/). CSS files are compiled with gulp (http://gulpjs.com/).

gulp requires Node.js (NodeJS.org) and its package manager npm to be installed.  There are various ways to install Node.js, including using the downloadable installer on the website or via Homebrew (http://brew.sh/) on a Mac, for example (http://blog.teamtreehouse.com/install-node-js-npm-mac).

To install gulp globally, run `npm install -g gulp --save-dev` from the command line in your WISE installation directory.

See `Gulpfile.js` (in the 'wise5' directory) for dependencies. To install dependencies for your WISE installation, run the following for each:
`npm install [library-name] --save-dev`

You can use Browsersync (http://www.browsersync.io/) to see changes in your browser without reloading the page.

## WISE style and theming structure

### VLE Theming
