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

# Angular Universal
## Demo repository
> _https://github.com/robwormald/ng-universal-demo/_