## What is it?
Initially designed by [Mitch](https://github.com/mitchharpur) for the UI and by [James Strachan]() for the addon, the Forge wizard is a component widget designed to work with Forge backend. 

Forge backend runs a JVM container for generating boosters. Within this container you can define add-on. Based on a plugin architecture, each plugins can define a wizard.

Add-on can be reused. For example, the [fabric8-generator-addon]() reuses part of the [launchpas-add](). Both addons use the BoosterCatalogServiceFactory to define which templates apps are available.

## Class Diagram
This is what the class diagram (thanks Mitch) looks like
![](https://www.dropbox.com/s/g1novzgpt4bcuty/Screenshot%202017-08-28%2016.48.27.png?dl=0)

For more details, see [SVG version](https://www.dropbox.com/scl/fi/wunnecvt4td66rvs04ful/space-wizard-a.svg?dl=0&oref=wn&r=AAYYPLQnyGzUZHQCX3kW6ew818ISzYsiNNPwGW91e5P7btjPRt1G_FG0mtmWTFhifg9RNcFZtoFEO2TYrxG98HGKv2Cyy0IDqisk8uqqG5E7eDC_EEaJu7pEFWCMPsClQYEw4XnTdLqimZrP0RHaegvQnTClb1rIBuELKPM7WF7c-w&sm=1).

## How does it work at runtime?
but i think the idea is to have a generic forge UI. it's a discussion that keeps comings (Aslask brought the topic several time). Forge is a well suited CLI tools but not best fit for web
so basically all forge UI is defined in the add-on
there is Java annotation like @UISingleSelection on each step's field
All field are dynamic in forge
a forge addon is a client front end, where you specify your config

the steps are confirued on the add-on
configured
let me show you the addon-config
so this is step1 of import wizard:
https://github.com/fabric8io/fabric8-generator/blob/master/src/main/java/io/fabric8/forge/generator/github/GithubImportPickOrganisationStep.java#L42
we have one input field, select box
this is step2:
https://github.com/fabric8io/fabric8-generator/blob/master/src/main/java/io/fabric8/forge/generator/github/GithubImportPickRepositoriesStep.java#L46
one input filed of type multi-select
the steps are confugured here:

https://github.com/fabric8io/fabric8-generator/blob/91a82e9a28185a44cbdf42de1082dbacda0704ce/src/main/java/io/fabric8/forge/generator/git/ImportGit.java#L40-L44

each step uses a command pattern
with 2 methods: validate and execute
execute return a result