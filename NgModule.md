# Feature Module
It is good idea to bundle common functionality in a module. In angular we can create functionality specific module.
It help us to keep root module cleaner and shorter. We import feature module to use it in our application.
Suggestion: Do not export commonly used module from feature module, export only what you need in other part pf the app.
Like from feature module we will not export BrowserModule or CommonModule, we will keep them in RootModule, we will export the component, directive and pipes from feature module.

# Types of Feature Modules 
* Domain feature modules.
* Routed feature modules.
* Routing modules.
* Service feature modules.
* Widget feature modules.