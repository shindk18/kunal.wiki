
** 1. Aync Pipes in Angular?**

    **Description:**

       1. The async pipe subscribes to an Observable or Promise and returns the latest value it has emitted. 
       2. When a new value is emitted, the async pipe marks the component to be checked for changes. 
       3. When the component gets destroyed, the async pipe unsubscribes automatically to avoid potential memory leaks. 
       4. When the reference of the expression changes, the async pipe automatically unsubscribes from the old Observable or Promise and subscribes to 
          the new one.

    **Advantages**

       1. For observables, it automatically calls subscribe and unsubscribe.
       2. Async Pipe makes the rendering of data from observable and promise easier.
       3. For promises, it automatically calls the then method.

-------------------------------------------------------------------------------------------------------------------------------------------------------

** 2. App_Initializer?**

     **Description:**

        1. The provided functions are injected at application startup and executed during app initialization. 
        2. If any of these functions return a Promise or an Observable, initialization does not complete until the Promise is resolved or the 
           Observable is completed.

     **Usage:**

        1. You can, for example, create a factory function that loads language data or an external configuration, and provide that function to the 
           APP_INITIALIZER token. The function is executed during the application bootstrap process, and the needed data is available on startup.

     **Example:**

           Create app-init.service.ts under the folder src/app.

import { Injectable }  from '@angular/core';
 
@Injectable()
export class AppInitService {
 
    constructor() {
    }
    
    Init() {
 
        return new Promise<void>((resolve, reject) => {
            console.log("AppInitService.init() called");
            ////do your initialisation stuff here  
            setTimeout(() => {
                console.log('AppInitService Finished');
                resolve();
            }, 6000);
 
        });
    }
}
 
This is a simple service, which has one method Init. The method returns a Promise.


return new Promise<void>((resolve, reject) => {
 
Inside the method, we have set up a timer that waits for 6000 milliseconds and then calls the resolve

Open the app.module.ts


import { BrowserModule } from '@angular/platform-browser';
import { NgModule, APP_INITIALIZER } from '@angular/core';
import { HttpClientModule } from '@angular/common/http';
 
import { AppRoutingModule } from './app-routing.module';
 
import { AppComponent } from './app.component';
import { AboutUsComponent } from './about-us.component';
import { HomeComponent } from './home.component';
import { ContactUsComponent } from './contact-us.component';
 
import { AppInitService } from './app-init.service';
 
export function initializeApp1(appInitService: AppInitService) {
  return (): Promise<any> => { 
    return appInitService.Init();
  }
}
 
@NgModule({
  declarations: [
    AppComponent, AboutUsComponent,HomeComponent,ContactUsComponent
  ],
  imports: [
    HttpClientModule,
    BrowserModule,
    AppRoutingModule,
  ],
  providers: [ 
    AppInitService,
    { provide: APP_INITIALIZER,useFactory: initializeApp1, deps: [AppInitService], multi: true}
  ],
  bootstrap: [AppComponent]
})
export class AppModule { }
 
First, we need to import APP_INITIALIZER from the @angular/core

import { NgModule, APP_INITIALIZER } from '@angular/core';
 
We need to execute the appInitService.Init(). We cannot do it directly from the provider. We need to create a function that invokes the appInitService.Init() and returns a Promise. We do that in the initializeApp1 function.


import { AppInitService } from './app-init.service';
 
export function initializeApp1(appInitService: AppInitService) {
  return (): Promise<any> => { 
    return appInitService.Init();
  }
}
 
Finally,. use the APP_INITIALIZER token to provide the initializeApp1


  providers: [ 
    AppInitService,
    { provide: APP_INITIALIZER,useFactory: initializeApp1, deps: [AppInitService], multi: true}
  ],
 
The useFactory is used because initializeApp1 is a function and not a class. The Angular Injector executes this function, which in turn calls the appInitService.Init().

The Angular-Dependency injection injects dependencies to classes & components, but not to functions. But our initializeApp1 is a function and needs AppInitService to be injected as the argument. We do that by using the deps: flag and letting angular know that it needs to create an instance of AppInitService and inject it to the initializeApp1 function.

The multi: true create the multi-provider DI token. This means that you can provide an array of providers for a DI token.

If multi: false (which is the default) is set and use a token more than once, the last to register will override all the previous tokens. i.e you can have only one provider for token.

If multi: true is set, then the new providers are added to the previously registered providers making it more than one provider for a token. The angular will execute all of them when the token is invoked.

Run the app & Open the Chrome developer console. You will see that the messages from the service appear first, before the “Angular running in development mode” message.

How to use APP_INITIALIZER in Angular
If you return reject from the service, the angular app will not start.

The Observables are not yet supported in APP_INITIALIZER

-------------------------------------------------------------------------------------------------------------------------------------------------------

 **3. Types of loading in Angular?**

     1. Eager Loading
     2. Lazy Loading
     3. Pre-Loading

        1. Eager Loading:

           **Description:**

              Feature modules under Eager Loading would be loaded before the application starts. This is the default module-loading strategy.

           **Usage:**

             Case 1: Small size applications. In this case, it’s not expensive to load all modules before the application starts, and the application 
                    will be faster and more responsive to process requests.

             Case 2: Core modules and feature modules that are required to start the application. These modules could contain components of the initial 
                     page, interceptors (for authentication, authorization, and error handling, etc.), error response components, top-level routing, 
                     and localization, etc.

                     We just have to eagerly load these modules to make the application function properly despite the application size.

        2. Pre-Loading:

           **Description:**

             Feature Modules under Pre-Loading would be loaded automatically after the application starts.
          
           ** Usage:**

           

