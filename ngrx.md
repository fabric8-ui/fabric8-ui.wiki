In Angular the service layer could be implemented in several options
* plain RxJS and Observable. Using reactive programming to notify other dependant UI components on data changes.
* store

## Redux: core concepts
Redux is simple. Based on Flux design pattern, it really has 3 core concept: store, action, reducers.
See the [core concepts summarised](https://redux.js.org/introduction/core-concepts).

> In a nutshell: **State** is represented by plain JS objects without setter (every time you update a new object, you build a new object and dispatch it). Changes are represented by **actions** that you dispatch. to ink both actions and state you use **reducers**. Reducers are pure functions which takes an initial state and accumulates state on each action.

## When to use it?
A store-like architecture is recommended if:
* You have a piece of data that needs to be used in multiple places in your app, and passing it via props makes your components break the single-responsibility principle (i.e. makes their interface make less sense)
But also there is this scenario:
* There are multiple independent actors (generally, the server and the end-user) that may mutate that data

provides a solution for more complex component interaction scenarios. 
=> to solve component our components use service with cold observables resulting in
One Way Data Flow in React and Angular

Stores and Performance