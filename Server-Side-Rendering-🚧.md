_**[<< Back to Home](https://github.com/FGAUTREAULT/cheatsheets-angular/wiki)**_

Here is a page to talk about Angular Universal & Server Side Rendering.

This feature serves as an example and will not be merged along the core project neither maintained.
> _Link to feature_

# Server Side Rendering
## Terminology
### Rendering
* <kbd>SSR</kbd>: Server-Side Rendering - rendering a client-side or universal app to HTML on the server.
* <kbd>CSR</kbd>: Client-Side Rendering - rendering an app in a browser, generally using the DOM.
* <kbd>Rehydration</kbd>: “booting up” JavaScript views on the client such that they reuse the server-rendered HTML’s DOM tree and data.
* <kbd>Prerendering</kbd>: running a client-side application at build time to capture its initial state as static HTML. 

### Performance
* <kbd>TTFB</kbd>: Time to First Byte - seen as the time between clicking a link and the first bit of content coming in.
* <kbd>FP</kbd>: First Paint - the first time any pixel gets becomes visible to the user.
* <kbd>FCP</kbd>: First Contentful Paint - the time when requested content (article body, etc) becomes visible.
* <kbd>TTI</kbd>: Time To Interactive - the time at which a page becomes interactive (events wired up, etc).

Read more details about the theory on this excellent article by [Google Fundamentals](https://developers.google.com/web/updates/2019/02/rendering-on-the-web).

There is a lot to cover here so this page is still in progress. 🚧

## Basics
                                  TTFB     FCP               FP                   DCL            TTI         Loaded
![Basic metrics Explanation](https://www.holisticseo.digital/wp-content/uploads/2020/08/performance-metrics.svg)

## Different Techniques
![Different SSR Techniques](https://developers.google.com/web/updates/images/2019/02/rendering-on-the-web/infographic.png)

### Server Rendering
Server rendering generally produces a fast First Paint (FP) and First Contentful Paint (FCP). Running page logic and rendering on the server makes it possible to avoid sending lots of JavaScript to the client, which helps achieve a fast Time to Interactive (TTI). This makes sense, since with server rendering you’re really just sending text and links to the user’s browser. However, there is one primary drawback to this approach: generating pages on the server takes time, which can often result in a slower Time to First Byte (TTFB).

### Static SSR
### SSR with rehydration
### CSR with prerendering
### Full CSR

# Angular Universal
A normal Angular application executes in the browser, rendering pages in the DOM in response to user actions. Angular Universal executes on the server, generating static application pages that later get bootstrapped on the client. This means that the application generally renders more quickly, giving users a chance to view the application layout before it becomes fully interactive.
> _https://angular.io/guide/universal#universal-tutorial_

## Why use server-side rendering?
There are three main reasons to create a Universal version of your app.
* Facilitate web crawlers through search engine optimization (SEO)
* Improve performance on mobile and low-powered devices
* Show the first page quickly with a first-contentful paint (FCP)

## Universal Server Web
Any web server technology can serve a Universal app as long as it can call Universal's renderModule() function.
> _https://angular.io/api/platform-server/renderModule_

The renderModule() function takes as inputs a template HTML page (usually index.html), an Angular module containing components, and a route that determines which components to display. The route comes from the client's request to the server.

Each request results in the appropriate view for the requested route. The renderModule() function renders the view within the <app> tag of the template, creating a finished HTML page for the client.

Finally, the server returns the rendered page to the client.

## Demo repository
> _https://github.com/robwormald/ng-universal-demo/_