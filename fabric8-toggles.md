# Feature Toggles

## Purpose
The main motivation for doing feature toggling is to decouple the process for deploying code to production and releasing new features. This helps reducing risk, and allow us to easily manage which features to enable

Feature toggles decouple deployment of code from release of new features. For more insight, read [Martin Fowler's](https://martinfowler.com/bliki/FeatureToggle.html) and [Pete Hodgson's Feature flag, A/B testing article](https://martinfowler.com/articles/feature-toggles.html)

## Where is the code for the service?
The fabric8 feature toggles is based on [unleash](https://github.com/Unleash/unleash) upstream open source project. 
* [fabric8-toggles](https://github.com/fabric8-services/fabric8-toggles) is where the server and its DB run.
* [fabric8-toggles-service)[https://github.com/fabric8-services/fabric8-toggles-service] is the service used by fabric8-ui to turn on/off and roll out features.
* [fabric8-ui in feature-flag module]() is where the angular components and services for toggles are.

## Admin console
Admin consoles are available here:
* [Prod UI](http://admin-dsaas-production.09b5.dsaas.openshiftapps.com/toggles/)
* [Preview UI](http://admin-dsaas-preview.b6ff.rh-idev.openshiftapps.com/toggles/)
### How to login to prod-preview?
To login to toggles admin console, we use GitHub authentication and we provide some authorisation checking that your user is part of some organisation.
* You will be prompted to authenticate though GH.
* If not yet part of the organisation, contact some admins in mattermost #fabric8-platform and ask them to add you. you will need to be an internal user to be granted access. Once granted, try again.

### How lo logout?
Search for `Sign out` in the admin console. You will be logged out of fabric8-toggles admin ui but not logged out of GH. If you want to login with a different GH account, logout of GH.

## Usage
Which use case fits you?
### feature is a module accessible by routing
By exemple,

