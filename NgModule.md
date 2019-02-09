# Feature Module
It is good idea to bundle common functionality in a module. In angular we can create functionality specific module.
It help us to keep root module cleaner and shorter. We import feature module to use it in our application.
Suggestion: Do not export commonly used module from feature module, export only what you need in other part pf the app.
Like from feature module we will not export BrowserModule or CommonModule, we will keep them in RootModule, we will export the component, directive and pipes from feature module.

# Types of Feature Modules 
* **Domain feature modules** : Domain feature modules deliver a user experience dedicated to a particular application domain like editing a customer or placing an order.They typically have a top component that acts as the feature root and private, supporting sub-components descend from it. Only the top component is exported.Domain feature modules are typically imported exactly once by a larger feature module. Domain feature modules rarely have providers. When they do, the lifetime of the provided services should be the same as the lifetime of the module.
* **Routed feature modules** : Routed feature modules are domain feature modules whose top components are the targets of router navigation routes.All lazy-loaded modules are routed feature modules by definition.A lazy-loaded routed feature module should not be imported by any module. Doing so would trigger an eager load, defeating the purpose of lazy loading.
* Routing modules: A routing module provides routing configuration for another module and separates routing concerns from its companion module
* Service feature modules.
* Widget feature modules.