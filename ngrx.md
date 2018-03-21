The discussion about introducing a redux store in our architecture has been raised several time. For good reasons. The [Epic: UI performance](https://github.com/openshiftio/openshift.io/issues/2500) tracks the different issues on that matter. In an Angular application, most problems comes from how you implement the service layer (ie: the data layer) which is really the functional heart of the application. 

Originated in the React world, based on the Flux design pattern, Redux is made available to angular application via several libraries: for the most popular [ngrx](https://github.com/ngrx/store) (ngrx/store, ngrx/effects...) or others like [angular2-redux](https://github.com/InfomediaLtd/angular2-redux).
 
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
* There are multiple independent actors (generally, the server and the end-user) that may mutate that data
For example, changing space in fabric8-ui will impact multiples components.

> Store-architecture provide a solution to handle complex component intercommunication scenario.

## Pitfalls in our architecture
Our architecture is built on top of angular framework. We use module and dynamic loaded modules with angular router. The interaction between parent/child components are dealt with @input/@output and pass though the hierarchy but for more cross-cutting concerns like a user logged in, a switch of space which affect most components, the platform is actually leaking a more robust way to handle those changes. Common pitfalls:

* broadcast event co, we will easily end up with event soup scenarios, where the events chain themselves in unexpected ways, and it becomes hard to reason about the application.
* make sure our component subscribe to the right provider instance. All feature module should DI correctly. Even more error-prone when using dynamically loaded module with angular router.
* many components subscribing to the same service resulting in multiple http call. Note angular HTTP doing direct http call
=> observable error in subscribe => break other subscriber
=> swallow errors => break the chain


Each module should use DI to inject the broadcaster as a service. with cold observables resulting in multiple extraneous http call (with high impact on performances)
 
One Way Data Flow in React and Angular

Stores and Performance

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