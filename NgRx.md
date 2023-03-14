An introduction to this topic can be found [here](https://ngrx.io/docs).

## Motivation

Our main reasons for using NgRx are:

* seperation of components and business logic
* single global state of the application based on the [redux store](https://ngrx.io/guide/store)
    * difficult to maintain distributed states 
    * easier access to information
    * clear dependencies
* based on [RxJS](https://rxjs.dev/) 
    * good integration in Angular
    * [reactive programming](https://angular.io/guide/rx-library)
* [immutability](https://ngrx.io/guide/store/why#immutability-and-performance) for change detection
    * better performance
    * reduction of side effects
* the use of [actions](https://ngrx.io/guide/store/actions) to update the state is beneficial for
    * organizing your code
    * allows event based pattern

## Benefits

* caching for [selectors](https://redux.js.org/usage/deriving-data-selectors#createselector-overview)
* better [debugging](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl=de)
* better performance
* provides best practices and pattern
* cleaner code
* use of [Redux Dev Tools](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl=de)