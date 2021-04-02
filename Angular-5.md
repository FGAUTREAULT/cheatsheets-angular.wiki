_**[<< Back to Home](https://github.com/FGAUTREAULT/cheatsheets-angular/wiki)**_

This will be the first version for this repo to have a core base project and migrate & refactor along the way with angular versions.
> _https://v5.angular.io/guide/architecture_

As material UI is optional in Angular 5 here is the version used: 
> _https://v5.material.angular.io/_

So far repo should look like: 💻
<pre>
├── main
    └── v5xx_Angular_Base_Project
├── releases
    └── v5xx_Angular_Base_Project
├── develop
    └── v5xx_Angular_Base_Project
└── features
    ├── v5xx_Angular_Universal_SSR
    └── v5xx_PWA_Service_Worker
</pre>

In this particular version we are going to explore: **Progressive WEB Apps & Service Workers** 👀 💻
This feature serves as an example and will not be merged along the core project neither maintained.
> _Link to feature_

FGA
# Angular v5 project structure
<pre>
├── app
     ├── feature1
       ├── [+] sub-feature
       ├── [+] shared
       ├── feature1.component.ts|html|css|spec.ts
       ├── feature1-routing.module.ts
       └── feature1.module.ts
     ├── feature2
       ├── feature2.component.ts|html|css|spec.ts
       ├── feature2-routing.module.ts
       └── feature2.module.ts
     ├── core
       ├── [+] authentication
       ├── [+] footer
       ├── [+] guards
       ├── [+] http
       ├── [+] interceptors
       ├── [+] mocks
       ├── [+] services
       ├── [+] header
       ├── core.module.ts
       ├── ensureModuleLoadedOnceGuard.ts
       └── logger.service.ts
     ├── shared
          ├── [+] components
          ├── [+] directives
          ├── [+] pipes
          └── [+] model
     └──[+] configs
└── assets
     └── scss
          ├── [+] partials
          ├── _base.scss
          └── styles.scss
</pre>

Angular define opinionated project structure in its style guide.
> _https://v5.angular.io/guide/styleguide#overall-structural-guidelines_

## Files
* Rule of one: 1 single component, service, etc. per file - easier to read, maintain, and avoid collisions with teams in source control.
* Separation of concerns: separate components, services, etc. in single file - easier to maintain and scale.
* Small functions: small functions are easier to read, test, maintain and reuse.
* Keep files ts|html|css|spec in the same folder to easily locate them.

## LIFT
Do structure the app such that you can Locate code quickly, Identify the code at a glance, keep the Flattest structure you can, and Try to be DRY
* Locate: maintain descriptive and clear folder structure and file to work efficiently.
* Identify: name files to instantly know its content.
* Flat: create folder only if a new one is required for readability.
* Try-DRY: Don't Repeat Yourself but don't sacrifice redeability.

## Folders
* App Module: Every app requires at least one root NgModule. Should import the Core module ([only once!](https://v5.angular.io/guide/styleguide#prevent-re-import-of-the-core-module))
* Core: Container core application services singletons and component structure navigation (header/footer/etc.)
* Shared: Do declare all components, directives, and pipes in the SharedModule. Do export all symbols from the SharedModule that other feature modules need to use. Beware they are not singleton use. Import the SharedModule into any module where you need to use shared modules or components. Beware the bigger the shared module the bigger the imports.
* Feature: The LIFT guidelines are all covered.
* Lazy loaded feature: The folder makes it easy to identify and isolate the feature content, with its own routing, module and components. Beware directly importing and using a module will load it immediately when the intention is to load it on demand.

# Progressive WEB Apps
# Service Workers

LNO