> NOTE: This document is a work in progress

# UI Architecture Guide
## Technology stack:
* Angular
* TypeScript
* HTML
* LESS
* Webpack
* PatternFly 3 (Bootstrap 3)
* NPM

_NOTE: The technologies listed without version number are intentionally, assume they are latest or ready to be upgraded to the latest._

### Angular
The use of [Angular](https://angular.io/) follows the style and structure of the Angular tutorial

### TypeScript
[TypeScript](https://www.typescriptlang.org/) is the default language for Angular

### HTML
fabric8-ui follows the fabric8 code guidelines as laid out on [code-guidelines.md](https://github.com/fabric8io/fabric8-ux/blob/master/code-guidelines.md).

#### HTML Callouts
- all of the HTML files are written into their respective component directories, per Angular spec. Each HTML file is written to be inserted into the main `<body>` element.

### LESS
The choice of [LESS](http://lesscss.org/) is to align with PatternFly.

- all of the CSS is written in LESS and processed using a combination of [webpack](https://webpack.js.org) and [gulp](http://gulpjs.com). Each component has it's own LESS file (per Angular guidelines) and references `_base.less` from the `assets/stylesheets` directory using the `@import (reference):` model.
- the shared LESS files are broken down as follows:
~~~~  
  /assets
    /stylesheets
      _base.less
      _icons.less
      fabric8-ui-global-overrides.less
      /shared
        _custom-components.less
        _custom-mixins.less
        _custom-variables.less
        _layout-variables.less
        _overrides.less
        _custom-components.less
        _utilities.less
        main.less
~~~~
- `main.less` imports `patternfly.min.css` and `patternfly-additions.min.css` as direct CSS files, as the `patternfly.less` files are referenced (but not included in the build) through the component files.

### PatternFly
[PatternFly](https://www.patternfly.org/) provides common and approved styles and widgets

### Webpack
[Webpack](https://webpack.js.org/) is used for bundling the application

### NPM
[NPM](https://www.npmjs.com/) provides the scripting for building and running the application

### Gulp
[Gulp](http://gulpjs.com/0) is used to copy files and transpile some files

## Bundle and Build