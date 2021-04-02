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
     ├── modules
       ├── home
           ├── [+] components
           ├── [+] pages
           ├── home-routing.module.ts
           └── home.module.ts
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
# Progressive WEB Apps
# Service Workers

LNO