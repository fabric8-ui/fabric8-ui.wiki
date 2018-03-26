The discussion is about introducing a redux store in our architecture has been raised several time. For good reasons. The [Epic: UI performance](https://github.com/openshiftio/openshift.io/issues/2500) tracks the different issues on that matter. In an Angular application, most problems comes from how you implement the service layer (ie: the data layer) which is really the functional heart of the application. 

Originated in the React world, based on the Flux design pattern, Redux is made available to angular application via several libraries: for the most popular [ngrx](https://github.com/ngrx/store) (ngrx/store, ngrx/effects...) or others like [angular2-redux](https://github.com/InfomediaLtd/angular2-redux) or [mobx-angular](https://github.com/mobxjs/mobx-angular).
 
# WHAT is ngrx
Before we dive into the nuts and bolts of what makes ngrx work, let's first take a high-level look at the core concepts it uses. 

## Redux: core concepts
Redux is simple. Based on Flux design pattern, it really has 3 core concept: store, action, reducers.
See the [core concepts summarised](https://redux.js.org/introduction/core-concepts).

> In a nutshell: **State** is represented by plain JS objects without setter (every time you update a new object, you build a new object and dispatch it). Changes are represented by **actions** that you dispatch. to ink both actions and state you use **reducers**. Reducers are pure functions which take an initial state and mutate state on each action.

## Ngrx: Redux for RxJS
Redux store is a combination of the Command and the Observable patterns. What we do with the store is, we send it a command object known as an action. With that pattern, the component which triggers the change is decoupled from the component which consumes the change. The consuming components have subscribed themselves to the store(similar to RxJs Observable).

A picture is worth a thousand words:

[[https://github.com/fabric8-ui/fabric8-ui/blob/master/design/ngrx_effects.png]]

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
* help debugging the application using [ngrx/store-devtools](https://github.com/ngrx/platform/blob/master/docs/store-devtools) and [Redux Devtools Extension](http://extension.remotedev.io/) in debug mode. One can track the store objects, actions, and mutations. One can also go back to a previous state to see the changes in the application up to a certain defined point.
* help to find the bugs because of it's one directional flow of events and data.
* reduce the number of complex logic to deal with data in the components, thus components become easy to write and test. 
* ease up the implementation of socket or SSE based architecture for the live updates.
* Besides, a refactor will certainly help get rid of dead code and simplify the code.

# HOW we want to implement it

## How it was implemented in Planner
* how to handle progressive migration to store for components? do we want all components using store? 

As it was a huge refactor for the planner, we created a separate path and was slowly migrating components from ```components``` to ```componets_ngrx```. We had our regular feature updates and bug fixing going on in ```components``` directory, and the team working on ngrx were porting those updates to the components in ```components_ngrx``` along with migrating new components in there. Thus we managed to drop a lot of dead code in ```components_ngrx```. This way you also have a reference handy from the non-ngrx old components all the time. 
The goal is to remove ```components``` directory entirely once we make sure that we ported everything successfully.
Another reason doing this way was, we wanted to reduce the size of data that will be stored in the state object. Thus we had new models and mappers, which map the service model to UI model and vice versa. 

* Do we re-write all the components? 

No. Components with a direct relationship with services should be considered first.

## How to offer it as a platform

We need to agree on a model structure for the central store.
See Sudipta quick drawing:

[[https://github.com/fabric8-ui/fabric8-ui/blob/master/design/ngrx_store.jpg]]

Here is a proposal:
```
{
  fabric8-ui: {
    userContext: {
      loggedInUser: {}
      feature-flag: {},
      menu: {}
    }
    spaceContext: {
      currentEntity: { /* visited user*/},
      currentSpace: {},
      recentSpaces: []
    }
  },
  fabric8-planner: {
    listPage: {},
    detailPage: {} 
  }
}
```

To "share" a store, the smart component needs to watch it (with correct path), the action with the correct payload need to be shared too.

## Use cases in Platform

One example of implementation for the flow: create a new space from wizard.
See [ngrx branch](https://github.com/corinnekrych/fabric8-ui/tree/ngrx).

## Step by step guide
Extracted from [Sudipata's ngrx presentation](https://docs.google.com/presentation/d/1DJnvKyMcKaSUFt12U6TxuD7l9BkZhoPRH_INrKIpU_U/edit#slide=id.g2f6e3f398f_0_71) , let's take an example implementing Planner List view.
#### Step 1: boiler plate
* Create your State + initialState
```
export interface IterationUIState {
  modalLoading: boolean;
  error: string;
  success: string;
}

export const initialUIState: IterationUIState = {
  modalLoading: false,
  error: '',
  success: ''
}
```
* Define your Actions
in `iteration.actions.ts`
```
export class GetSuccess implements Action {
  payload : IterationUI[];
  constructor(payload: IterationUI[]){
    this.payload = payload;
  };
  readonly type = GET_SUCCESS;
}
```
* Create your reducer:
```
export const iterationUiReducer: ActionReducer<IterationUIState> =
  ( s = initialUIState, action: Action) => {
    const state = cloneDeep(s);
    switch( action.type ) {
      case IterationActions.UPDATE_SUCCESS:
      case IterationActions.ADD_SUCCESS:
        state.error = '';
        state.modalLoading = false;
        return state;

      case IterationActions.UPDATE:
      case IterationActions.ADD:
        state.error = '';
        state.modalLoading = true;
        return state;

...
    }
  }
```
#### Step 2: Inject store (and reducer) in your ngModule
in `planner-list.module.ts`
```
import { StoreModule } from '@ngrx/store';
@NgModule({
   imports: [
      ...,
      StoreModule.forFeature('listPage', {
	  ...,
         iterations: iterationReducer,
      }, {
      initialState: {
	  ...,
         iterations:[],
      }
  })
]
```
#### Step 3: Inject store into your smart components
in `iteration-panel.component.ts`
```
import { Store } from '@ngrx/store';
private iterations: IterationUI[] = []; 
private iterationCount: number = 0;
constructor(
   ...,
   private store: Store<AppState>
) {}
```
#### Step 4: Smart components read data from the store
still in `iteration-panel.component.ts`, this is where we subscribe to the store:
```
ngOnInit(): void {
   this.store
     .select('listPage')
     .select('iterations')
     .subscribe((iterations) => {
       this.iterations = iterations;
       this.iterationCount = this.iterations.length;
     })
 }
```
#### Step 5: Smart components dispatch an event to the store
in `planer-panel.component.ts` the parent component of `iteration-panel.component.ts`, we'll trigger the dispatch to fetch the list of iteration:

```
import { Store } from '@ngrx/store';

constructor(
   ...,
   private store: Store<AppState>
) {}

ngOnInit(): void {
   this.store.dispatch(new IterationActions.Get());
   ...
}
```
#### Step 6: Side effects to handle async 
Because the world is not pure, your app is not only managing a local store...
```
@Effect() getIterations$: Observable<Action> = this.actions$
   .ofType(IterationActions.GET)
   .switchMap(action => {
     return this.iterationService.getIterations()
          .map(iterations =>
             (new IterationActions.GetSuccess(iterations)))
          .catch(() =>
             Observable.of(new IterationActions.GetError()))
   });
```
#### Note on error handling

TODO