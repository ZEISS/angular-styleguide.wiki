# Best practises

#### Motivation for this styleguide

The goal of this style guide is to offer best practises for further usage in zdi angular projects.

#### New features of angular 16:
  * ##### [Lazy loading](https://angular.io/guide/lazy-loading-ngmodules)

    Lazy loading is the process of loading components, modules, or other assets of a website as they're required.
    Since Angular creates a SPA (Single Page Application), all of its components are loaded at once. 
    This means that a lot of unnecessary libraries or modules might be loaded as well.

    For a small application this would be okay. But as the application grows the load time will increase if everything is loaded at once. 
    Lazy loading allows Angular to load components and modules as and when they're needed.

    How does it work
    Splitting the application into smaller script files and load only the required ones.
    
    Requirements
    Splitting the script bundle: Need to define these chunks to load, it can be organized in modules or since Angular 15 with standalone components.
    When to load: The application needs to identify when a script is considered as needed, it can be done within the Router configuration.
    Loading strategies
    Now we have the pieces to load and the information when it is needed, but there is still room to fine tune the loading by defining a strategy.
    
    Lazy (On-demand)
    Only loads a module when needed. 
    This stategy will provide the least download size as the application will only load the required modules, 
    however the loading will precede the application response when a module is needed for the first time.

    ![image](https://github.com/ZEISS/angular-styleguide/assets/20627884/5be2efe2-fa2e-4b4d-be93-54309f9beef3)

    After main.js and the currently used home component the loading of the other modules are only loaded because of user interactions (navigation).

    Preload
    After the application is ready it continues to load the rest of the modules in the background.
    All modules will be fetched by the default angular implementation (ending up with the same total download size as eager loading) but the additional script load time will not add loading time to user interactions.

    ![image](https://github.com/ZEISS/angular-styleguide/assets/20627884/80136a62-3ec8-4138-a083-301e270c99ed)

    Custom preload implementation
    export declare abstract class PreloadingStrategy {
       abstract preload(route: Route, fn: () => Observable<any>): Observable<any>;
    }
    There is still room between the all (preload all) or nothing (on-demand) sides to create a more fine-grained custom implementation, for example if we are aware of the modules will be needed (or not needed), for example by the roles of the current user, or to cherry pick the modules we are want to preload while keeping others on-demand only. Also there are 3rd party implementations to choose from, like ngx-hover-preload and ngx-quicklink.

    ##### [OnPush strategy](https://blog.angular-university.io/onpush-change-detection-how-it-works/)

    First to fully understand the how OnPush change detection works I'ts recommended to read how angulars change detection works in general.

    [About angulars change detection](https://blog.angular-university.io/how-does-angular-2-change-detection-really-work/)

    Angular implements two strategies that control change detection behavior on the level of individual components. 
    
    Those strategies are defined as Default and OnPush:
    
    ` export enum ChangeDetectionStrategy {
      OnPush = 0,
      Default = 1
    }`

    Angular uses these strategies to determine whether a child component should be checked while running change detection for a parent component.
    A strategy defined for a component impacts all child directives since they are checked as part of checking the host component. 
    A defined strategy cannot be overridden in runtime.

    Reference:
    https://zdi-wiki.zeiss.com/display/PIWEB/OnPush+strategy


  * ##### [Signals](https://angular.io/guide/signals)

    Angular Signals is a system that granularly tracks how and where your state is used throughout an application, allowing the framework to optimize rendering updates.
	
    A signal is a wrapper around a value that can notify interested consumers when that value changes. Signals can contain any value, from simple primitives to complex data structures.
    A signal's value is always read through a getter function, which allows Angular to track where the signal is used.

    Signals may be either writable or read-only.

    Reference:
    https://zdi-wiki.zeiss.com/display/PIWEB/Signals

  * ##### [Standalone Components](https://angular.io/guide/standalone-components)

    A standalone component is a type of component which is not part of any Angular module.
    Prior to Angular 16, usually when you would create a component, you’d pass it inside the declarations array of a module.
    If you would not do that, Angular would complain about it and not compile. 
    However, as of Angular 14, you can create a component that is not part of any ngModule, and that component is known as a standalone component.

    Besides standalone components, you can also create:

    Standalone directives
    Standalone pipes
    You can use a standalone component with:

    Module-based components
    Other standalone components
    Loading routes
    Lazy loading

    Reference:
    https://zdi-wiki.zeiss.com/display/PIWEB/Standalone+Components

  * ##### [Typesafe forms](https://angular.io/guide/typed-forms)

    Forms are an integral part of a web application. Practically every application comes with forms to be filled in by the users.
    Reactive forms in Angular are a convenient way to manage your forms and react to changes made by the user.
    
    Reference:
    https://zdi-wiki.zeiss.com/display/PIWEB/Typesafe+Forms

  * ##### [Zone.js in Angular](https://angular.io/guide/change-detection-zone-pollution)

    Zone.js is a signaling mechanism that Angular uses to detect when an application state might have changed. 
    It captures asynchronous operations like setTimeout, network requests, and event listeners.

    The reason Angular uses Zone.js is to know when it needs to trigger change detection. 
    Without this in place, we would have to manually trigger change detection whenever needed.

    Angular provides a service called NgZone. 
    This service creates a zone named angular to automatically trigger change detection when a sync or async function is executed.

    Reference:
    https://zdi-wiki.zeiss.com/display/PIWEB/Zone.js+in+Angular
