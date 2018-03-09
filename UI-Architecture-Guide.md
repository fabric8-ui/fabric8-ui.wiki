> NOTE: This document is a work in progress

# UI Architecture Guide

## Overview:
![UI Architecture](https://github.com/fabric8-ui/fabric8-ui/blob/master/design/ui-integration-arch3.png)

### Components
* UI Platform (fabric8-ui)
  * Navigation
  * Dashboard (home/space)
  * Spaces/Area
  * Collaborators
  * App Wizard (create/import)
  * Codebases/Workspaces
  * Pipelines
  * Deployments
* External 
  * Planner (fabric8-planner)
  * Analytics Recommender (fabric8-stack-analysis)
* Shared
  * base
  * fabric8-wit
  * login-client
  * widgets

## Bundle and Build
The application we are building is complex and developed by multiple teams. As such we need a structure to build it that is used in commonality across the different components and teams. We use several tools to help us. 

### Pipelines
#### CICO pipeline
The [saas hearder](https://github.com/openshiftio/saasherder) uses [openshiftio-cico-jobs](https://github.com/openshiftio/openshiftio-cico-jobs/blob/master/devtools-ci-index.yaml) to set up the pipeline. That will then read in [cico_run_tests.sh](https://github.com/fabric8-ui/fabric8-ui/blob/master/cico_run_tests.sh) for the PR build or [cico_build_deploy.sh](https://github.com/fabric8-ui/fabric8-ui/blob/master/cico_build_deploy.sh) for the merge to master and promote to prod-preview build. 

To promote to prod, the SHA hash needs to be manually copied from the [devtools-fabric8-ui-npm-publish-build-master](https://ci.centos.org/view/Devtools/job/devtools-fabric8-ui-npm-publish-build-master/) build and replace the hash in [dsaas-services](https://github.com/openshiftio/saas-openshiftio/blob/master/dsaas-services/fabric8-ui.yaml).

#### fabric8.ci pipeline

## Platform Service Bus:

## 


## Technology stack:
* Angular
* TypeScript
* HTML
* LESS
* Webpack
* PatternFly 3 (Bootstrap 3)
* NPM

_NOTE: The technologies listed without version numbers are intentional - assume they are the latest or ready to be upgraded to the latest._

## UI Framework

### Angular
The use of [Angular](https://angular.io/) follows the style and structure of the Angular tutorial

### TypeScript
[TypeScript](https://www.typescriptlang.org/) is the default language for Angular

### NPM
[NPM](https://www.npmjs.com/) provides the scripting for building and running the application

### Webpack
[Webpack](https://webpack.js.org/) is used for bundling the application primarily. 
> At its core, webpack is a static module bundler for modern JavaScript applications. When webpack processes your application, it recursively builds a dependency graph that includes every module your application needs, then packages all of those modules into one or more bundles.

### Gulp
[Gulp](http://gulpjs.com/0) is used to copy files and transpile some files in the library components.

### HTML
fabric8-ui follows the fabric8 code guidelines as laid out on [code-guidelines.md](https://github.com/fabric8-ui/fabric8-ux/blob/master/src/docs/guides/code-guidelines.md).

#### HTML Callouts
- all of the HTML files are written into their respective component directories, per Angular spec. Each HTML file is written to be inserted into the main `<body>` element.

### LESS
The choice of [LESS](http://lesscss.org/) is to align with PatternFly. Our LESS structure follows the code guidelines as laid out on [code-guidelines.md](https://github.com/fabric8-ui/fabric8-ux/blob/master/src/docs/guides/code-guidelines.md).

- all of the CSS is written in LESS and processed using a combination of [webpack](https://webpack.js.org) and [gulp](http://gulpjs.com). Each component has it's own LESS file (per Angular guidelines) and references `osio.less` from the `assets/stylesheets` directory using the `@import (reference):` model. All `.less` files are checked against our [Stylelint configuration](https://github.com/fabric8-ui/fabric8-ui/blob/master/.stylelintrc) - any errors will cause the build to fail.
- the shared LESS files are broken down as follows:
~~~~  
  /assets
    /stylesheets
      fabric8-ui-global-overrides.less
      /shared
        _animations.less
        _backgrounds.less
        _cards.less
        _feature-flags.less
        _forms.less
        _formulas.less
        _icons.less
        _layout.less
        _mixins.less
        _overrides.less
        _scrollbars.less
        _typography.less
        _utilities.less
        _variables.less
        osio.less
~~~~
- `osio.less` imports `patternfly.less` as a reference, with each .less file preceded with an underscore imported according to their priority.

### PatternFly
[PatternFly](https://www.patternfly.org/) provides common and approved styles and widgets

