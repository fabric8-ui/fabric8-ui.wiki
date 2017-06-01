# HTML & CSS Guidelines

Fabric8-UI follows the code guidelines as laid out on [http://codeguide.co](http://codeguide.co).

### HTML Callouts
- all of the HTML files are written into their respective component directories, per Angular spec. Each HTML file is written to be inserted into the main `<body>` element.

### CSS Callouts
- all of the CSS is written in LESS and processed by [webpack](https://webpack.js.org). Each component has it's own LESS file (per Angular guidelines) and references LESS files in the `assets/stylesheets` directory the LESS `@import (reference):` model.
- the shared LESS files are broken down as follows:
~~~~  
  /assets
    /stylesheets
      _base.less
      _fabric8-ui-mixins.less
      _fabric8-ui-variables.less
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