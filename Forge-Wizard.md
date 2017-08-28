## What is it?
Initially designed by [Mitch](https://github.com/mitchharpur) for the UI and by [James Strachan]() for the addon, the Forge wizard is a component widget designed to work with Forge backend. 

Forge backend runs a JVM container for generating boosters. Within this container you can define add-on. Based on a plugin architecture, each plugins can define a wizard.

Add-on can be reused. For example, the [fabric8-generator-addon]() reuses part of the [launchpas-add](). Both addons use the BoosterCatalogServiceFactory to define which templates apps are available.

## Class Diagram

## How does it work at runtime?
but i think the idea is to have a generic forge UI. it's a discussion that keeps comings (Aslask brought the topic several time). Forge is a well suited CLI tools but not best fit for web
4:34 PM
so basically all forge UI is defined in the add-on
4:35 PM
there is Java annnotation liek @UISingleSelection on each step's field
4:35 PM
All field are dynamic in forge
4:36 PM
a forge addon is a client fromt end, where you specify your config

dlabrecq
4:36 PM
The fields/content may be dynamic, but we still know what steps we will show, right?

corinnekrych
4:37 PM
no
4:37 PM
not in the JS front end
4:37 PM
the steps are confirued on the add-on
4:37 PM
configured
4:38 PM
the more we talked about it the more i wonder if it really help to try to reuse patternfly wizard
4:38 PM
I think to were right from the start :))
4:39 PM
Having said that, James Strachen talked about refactoring/redesigning Forge add-on and adds more validation/configuration on JS side
4:39 PM
but that's to come later... not sure when, not sure who wants to drive the effort

dlabrecq
4:39 PM
I'm not familiar with the configuration, but it would help to understand that. I imagine there are still a limited number of steps that can be displayed? 

corinnekrych
4:40 PM
let me show you the addon-config
4:41 PM
so this is step1 of import wizard:
4:41 PM
https://github.com/fabric8io/fabric8-generator/blob/master/src/main/java/io/fabric8/forge/generator/github/GithubImportPickOrganisationStep.java#L42
4:41 PM
we have one input field, select box
4:41 PM
this is step2:
4:42 PM
https://github.com/fabric8io/fabric8-generator/blob/master/src/main/java/io/fabric8/forge/generator/github/GithubImportPickRepositoriesStep.java#L46
4:42 PM
one input filed of type multi-select
4:42 PM
the steps are confugured here:
4:44 PM
https://github.com/fabric8io/fabric8-generator/blob/91a82e9a28185a44cbdf42de1082dbacda0704ce/src/main/java/io/fabric8/forge/generator/git/ImportGit.java#L40-L44
4:45 PM
each step uses a command pattern
4:45 PM
with 2 methods: validate and execute
4:46 PM
execute return a result
4:51 PM
Does it help?

dlabrecq
4:51 PM
Yes, that helps. It appears that there are 5-6 possible steps that we support.

corinnekrych
4:52 PM
(I need to run an errand) but carry on the discussion I'll reply asynchronous

dlabrecq
5:04 PM
Looking at app-generator-step-view.component.html, again. That's just using an ngFor to add steps. 
I believe we could still do something similar to add pfng-wizard-step components as needed. The AppGeneratorStepViewComponent appears to be adding predefined steps (1-5) already.
We could add the 5 supported steps upfront, similar to AppGeneratorStepViewComponent, and hide/show steps as necessary. The field content for each step could still be added dynamically.