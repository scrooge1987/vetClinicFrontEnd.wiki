# What is an NgModule?

From the Angular documentation we know that an NgModule is a class marked by the @[NgModule](https://angular.io/api/core/NgModule) decorator. @NgModule takes a metadata object that describes how to compile a component's template and how to create an injector at runtime. It identifies the module's own components, directives, and pipes, making some of them public, through the exports property, so that external components can use them. @NgModule can also add service providers to the application dependency injectors.

So how can it help us? Well, modules are a great way to organize an application and extend it with capabilities from external libraries.
 NgModules consolidate components, directives, and pipes into cohesive blocks of functionality, each focused on a feature area, application business domain, workflow, or common collection of utilities.

NgModule metadata does the following:

* Declares which components, directives, and pipes belong to the module
* Makes some of those components, directives, and pipes public so that other module's component templates can use them
* Imports other modules with the components, directives, and pipes that components in the current module need
* Provides services that other application components can use

Every Angular application has at least one module, the root module. The root module is all you need in an application with few components. As the application grows, you refactor the root module into feature modules that represent collections of related functionality. The root module is all you need in an application with few components.

As your application grows, you can organize code relevant for a specific feature. This helps apply clear boundaries for features. With feature modules, you can keep code related to a specific functionality or feature separate from other code. Delineating areas of your application helps with collaboration between developers and teams, separating directives, and managing the size of the root module. If you want to know more, check [this link](https://angular.io/guide/feature-modules).

OK, let's imagine we have our feature modules, why do we need to transform them into lazy-loading? The next section is about that.

# Lazy-loading feature modules

By default, NgModules are eagerly loaded, which means that as soon as the application loads, so do all the NgModules, whether or not they are immediately necessary. For large applications with lots of routes, consider lazy loading — a design pattern that loads NgModules as needed. Lazy loading helps keep initial bundle sizes smaller, which in turn helps decrease load times.

## How to create it?

Here we take our ready UserProfile module as an example of creation. 

❗ **_Important note: author already has an application with enabled routing. In order to create a new app choose the destination folder and run the following command in your terminal_**:
```PowerShell
ng new here-is-your-app-name --routing
```

To create a new lazy-loading feature module, enter the following command in the terminal, where `userProfile` is the name of the feature module. The path for loading the `userProfile` feature modules is also `userProfile` because it is specified with the `--route` option:
```PowerShell
ng generate module userProfile --route userProfile --module app.module
```
This creates a `userProfile` folder having the new lazy-loadable feature module `UserProfileModule` defined in the `user-profile.module.ts` file and the routing module `UserProfileRoutingModule` defined in the `user-profile-routing.module.ts` file. The command automatically declares the `UserProfileComponent` and imports `UserProfileRoutingModule` inside the new feature module.

Because the new module is meant to be lazy-loaded, the command does NOT add a reference to the new feature module in the application's root module file, `app.module.ts`. Instead, it adds the declared route, `userProfile` to the `routes` array declared in the module provided as the `--module` option.

``` TypeScript
const routes: Routes = [
  {
    path: 'user-profile',
    loadChildren: () => import('./userProfile/user-profile.module').then(m => m.UserProfileModule)
  }
];
```
❗ **_Important note: your code may differ from the above_**