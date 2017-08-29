## What is it?
Initially designed by [Mitch](https://github.com/mitchharpur) for the UI and by [James Strachan]() for the addon, the Forge wizard is a component widget designed to work with Forge backend. 

Forge backend runs a JVM container for generating boosters. Within this container you can define add-on. Based on a plugin architecture, each plugins can define a wizard.

Add-on can be reused. For example, the [fabric8-generator-addon]() reuses part of the [launchpas-add](). Both addons use the BoosterCatalogServiceFactory to define which templates apps are available.

## Class Diagram
This is what the class diagram (thanks Mitch) looks like: see [SVG version](https://www.dropbox.com/scl/fi/wunnecvt4td66rvs04ful/space-wizard-a.svg?dl=0&oref=wn&r=AAYYPLQnyGzUZHQCX3kW6ew818ISzYsiNNPwGW91e5P7btjPRt1G_FG0mtmWTFhifg9RNcFZtoFEO2TYrxG98HGKv2Cyy0IDqisk8uqqG5E7eDC_EEaJu7pEFWCMPsClQYEw4XnTdLqimZrP0RHaegvQnTClb1rIBuELKPM7WF7c-w&sm=1).

## How does it work at runtime?
The idea of the App Wizard is to have a generic Forge UI. 
In theory you could change the Forge API without needed to change the generic UI. In practice though, it is very often needed to scrub some values returned by the backend to format them differently to the UI.

Forge is a well suited CLI tools, it also comes with a front end version. Each step of the wizard and each input of those steps are defined in the server side add-on.
(We might in the future refactor that implementation to offer a more hybrid version ie: more validation client side, one REST endpoint to provide a server side `validate` with an `execute`).

All forge UI (validation and next step) are defined in the add-on. There is Java annotation like @UISingleSelection on each step's field. All field are dynamic in forge. A forge addon is a client front end, where you specify your config.

For example, in the [step1 of import wizard](https://github.com/fabric8io/fabric8-generator/blob/master/src/main/java/io/fabric8/forge/generator/github/GithubImportPickOrganisationStep.java#L42)
we have one input field, select box.

In [step2](https://github.com/fabric8io/fabric8-generator/blob/master/src/main/java/io/fabric8/forge/generator/github/GithubImportPickRepositoriesStep.java#L46)
one input field of type multi-select.

The steps are configured [here](https://github.com/fabric8io/fabric8-generator/blob/91a82e9a28185a44cbdf42de1082dbacda0704ce/src/main/java/io/fabric8/forge/generator/git/ImportGit.java#L40-L44)

Each step uses a command pattern with 2/3 methods: `validate`, `next` and `execute`.

## Where does it find booster?
BoosterCatalog is located in github: https://github.com/openshiftio/booster-catalog

There is a entry point https://github.com/openshiftio/booster-catalog/blob/master/metadata.json to define mission/categories. 

For each of them you have a yml file to describe the booster and define where it is located. 

For example, for the RAST http mission, in the vert.x runtime: https://github.com/openshiftio/booster-catalog/blob/master/rest-http/vert.x/vertx-http-booster.yaml