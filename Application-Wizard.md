## What is it?
Application wizard (also called Forge wizard) is a module designed to work with Forge backend. 

Forge backend runs a JVM container for generating boosters. Within this container you can define add-on. Based on a plugin architecture, each plugins can define a wizard.

Add-on can be reused. For example, the [fabric8-generator-addon](https://github.com/fabric8io/fabric8-generator) reuses part of the [launchpas-add](https://github.com/fabric8-launch/launchpad-addon). Both addons use the BoosterCatalogServiceFactory to define which templates apps are available.

## Application wizard and launchpad

### Backends

Atm, the backends are separate code base sharing the booster catalog. (OSiO uses a sub-set of booster catalog).
There is an ongoing effort lead by Georges Gastaldi to merge the backends.

Fabric8-ui uses:
* [generator-backend](https://github.com/fabric8io/generator-backend) a swarm based REST backend (initially forked from [launchpad-backend](https://github.com/fabric8-launch/launchpad-backend) ).
* [fabric8-generator](https://github.com/fabric8io/fabric8-generator) a Forge addon used by generator-backend. this is where the wizard flow: import repository and quickstart are defined.

Launchpad-frontend uses:
* [launchpad-backend](https://github.com/fabric8-launch/launchpad-backend) a swarm based REST backend.
* [launchpad-addon](https://github.com/fabric8-launch/launchpad-addon)
* [launchpad-missioncontrol](https://github.com/fabric8-launch/launchpad-missioncontrol)
See documentation on [launchpad install](https://docs.google.com/document/d/1ajbaW1hTxq_cbx1PRuROA3InRI_6dJS97u5HRksMUSQ/edit#
).

### UI
For the UI, the [launchpad-frontend](https://github.com/fabric8-launch/launchpad-frontend) and the [fabric8-ui wizard](https://github.com/fabric8-ui/fabric8-ui/blob/master/src/app/space/forge-wizard/) are also separate UI but share components in [ngx-forge](https://github.com/fabric8-launch/ngx-forge).

For more information on launchpad, refer to the wiki and asciidoc in [this repo](https://github.com/fabric8-launch/appdev-documentation ).

## How does Fabric8 App wizard work?

Forge is a well suited CLI tools, it also comes with a front end version. Each step of the wizard and each input of those steps are defined in the server side add-on. 

All forge UI (validation and next step) are defined in the add-on. There is Java annotation like @UISingleSelection on each step's field. All fields are dynamic in forge. A forge addon is a client front end, where you specify your config.

For example, in the [step1 of import wizard](https://github.com/fabric8io/fabric8-generator/blob/master/src/main/java/io/fabric8/forge/generator/github/GithubImportPickOrganisationStep.java#L42)
we have one input field, select box.

In [step2](https://github.com/fabric8io/fabric8-generator/blob/master/src/main/java/io/fabric8/forge/generator/github/GithubImportPickRepositoriesStep.java#L46)
one input field of type multi-select.

The steps are configured [here](https://github.com/fabric8io/fabric8-generator/blob/91a82e9a28185a44cbdf42de1082dbacda0704ce/src/main/java/io/fabric8/forge/generator/git/ImportGit.java#L40-L44)

Each step uses a command pattern with 2/3 methods: `validate`, `next` and `execute`.

In theory, you could change the Forge API without needed to change the generic UI. 

In practice though, for performance concerns, we embrace an hybrid implementation:
- UI (re)defined the component used for each steps - can ignore some filed return by server, can add more, can also add more client side steps if neeeded),
- more validation client side, 
- `next` REST endpoint to fetch server side

## Development environment

* to work on UI only
Target a remote Forge, auth, Wit backends. See [how to run local ui with prod forge](https://github.com/fabric8-ui/fabric8-ui/wiki/How-to...#how-to-run-local-ui-with-prod-forge).

* to work on forge backend locally. See [how to run local ui with local forge](https://github.com/fabric8-ui/fabric8-ui/wiki/How-to...#how-to-run-local-ui-with-local-forge).

* to work on [ngx-forge] component from [fabri8-ui], see [how to work on dependent module from fabric8-ui](https://github.com/fabric8-ui/fabric8-ui/wiki/How-to...#how-to-work-on-dependent-module-from-fabric8-ui)

## Where does it find booster?
BoosterCatalog is located in github: https://github.com/openshiftio/booster-catalog

There is a entry point https://github.com/openshiftio/booster-catalog/blob/master/metadata.json to define mission/categories. 

For each of them you have a yml file to describe the booster and define where it is located. 

For example, for the RAST http mission, in the vert.x runtime: https://github.com/openshiftio/booster-catalog/blob/master/rest-http/vert.x/vertx-http-booster.yaml