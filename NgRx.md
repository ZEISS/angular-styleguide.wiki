An introduction to this topic can be found [here](https://ngrx.io/docs).

## Motivation

Our main reasons for using NgRx are:

* seperation of components and business logic
* single global state of the application
    * difficult to maintain distributed states 
    * easier access to information
    * clear dependencies
* based on [RxJS](https://rxjs.dev/) 
    * good integration in Angular
    * reactive programming
* immutability for change detection
    * better performance
    * reduction of side effects
* the use of actions to update the state is beneficial for
    * organizing your code
    * allows event based pattern

## Benefits

* caching for selectors
* better [debugging](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl=de)
* better performance
* provides best practices and pattern
* cleaner code
* use of [Redux Dev Tools](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl=de)