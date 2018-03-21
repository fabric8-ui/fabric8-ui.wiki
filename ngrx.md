The discussion about introducing a redux store in our architecture has been raised several time. For good reasons. The [Epic: UI performance](https://github.com/openshiftio/openshift.io/issues/2500) tracks the different issues on that matter. In an Angular application, most problems comes from how you implement the service layer (ie: the data layer) which is really the functional heart of the application. 

Originated in the React world, based on the Flux design pattern, Redux is made available to angular application via several libraries: for the most popular [ngrx](https://github.com/ngrx/store) (ngrx/store, ngrx/effects...) or others like [angular2-redux](https://github.com/InfomediaLtd/angular2-redux) or [mobx-angular](https://github.com/mobxjs/mobx-angular).
 
# WHAT is ngrx
Before we dive into the nuts and bolts of what makes ngrx work, let's first take a high-level look at the core concepts it uses. 

## Redux: core concepts
Redux is simple. Based on Flux design pattern, it really has 3 core concept: store, action, reducers.
See the [core concepts summarised](https://redux.js.org/introduction/core-concepts).

> In a nutshell: **State** is represented by plain JS objects without setter (every time you update a new object, you build a new object and dispatch it). Changes are represented by **actions** that you dispatch. to ink both actions and state you use **reducers**. Reducers are pure functions which takes an initial state and accumulates state on each action.

## Ngrx: Redux for RxJS
Redux store is a combination of the Command and the Observable patterns. What we do with the store is, we send it a command object known as an action. With that pattern, the component which triggers the change is decoupled from the component which consumes the change. The consuming components have subscribed themselves to the store(similar to RxJs Observable).

TODO: more on effect/middleware

# WHY we want to use it

## When to use it?
A store-like architecture is recommended if:
* You have a piece of data that needs to be used in multiple places in your app, and passing it via component parameters feels awkward.
* There are multiple independent actors (generally, the server and the end-user) that may mutate that data.

> Store-architecture provide a solution to handle complex component intercommunication scenario.

## Benefits for our architecture
Our architecture is built on top of angular framework. As best practice in Angular app, the interactions between parent/child components are dealt with @input/@output usage (ie: parameter in component passed though the hierarchy) but for more cross-cutting concerns like a user logged in, a switch of space which affect most UI components, the platform relies on plain RxJs and the Angular Dependency Injection system.

A more structured and enforced way of dealing with state management (ie: with central store) will help us build a more robust platform.

Common pitfalls:

* dispatch event of event of events may end up with event soup scenarios, and it becomes hard to reason about the application.
* dependency injection mismatch. Make sure our component subscribe to the right provider instance. All feature modules should DI correctly. Even more [error-prone when using dynamically loaded module](http://corinnekrych.blogspot.fr/2017/06/dirty-secrets-on-dependency-injection_25.html) with angular router.
* many components subscribing to the same service resulting in multiple http call. Http cold observable pattern.
* correctly deal with Observable errors: shallow error pattern to avoid break the stream, [subject throwing error](https://medium.com/@benlesh/on-the-subject-of-subjects-in-rxjs-2b08b7198b93) will close the stream preventing other subscribers from receiving event.

Although, `ngrx` will not solve all the problems (after all stores are streams themselves, we'll still use RXJS), it will certainly:
* alleviate the issue with multiple http calls by providing a cached store that components could query upon without a need to trigger an http call. 
* help debugging the application. TODO @sudipto do you know more on [ngrx/store-devtools](https://github.com/fabric8-ui/fabric8-planner/blob/master/package.json#L88) and how to use it?
* Besides, a refactor will certainly help get rid of dead code and simplify the code.

TODO @sudipto Do you want to add more here?

# HOW we want to implement it

## Use cases in Planner

## Use cases in Platform
## How to offer it as a platform
#### Configuring Store Actions
#### Reducers structure
#### Projecting data
While building out your @ngrx/store application, many of your components will require slices of state output from multiple reducers. 
This is where you can combine streams with RXJS operators.

#### Side effects

#### Smart / Dumb or Which component is responsible to dispatch enet
**Smart**, or **Container** components should be your root level, routable components. These components generally have direct access to store or a derivative. Smart components handle view events and the dispatching of actions, whether through a service or directly. Smart components also handle the logic behind events emitted up from child components within the same view.

**Dumb**, or **Child** components are generally for presentation only, relying exclusively on @Input parameters, acting on the received data in an appropriate manner. When relevant events occur in dumb components, they are emitted up to be handled by a parent smart component. Dumb components will make up the majority of your application, as they should be small, focused, and reusable.