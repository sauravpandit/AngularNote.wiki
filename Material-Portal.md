Material portal helps developer to deliver dynamic content in DOM.
Portal: A Portal is a piece of UI that can be dynamically rendered to an open slot on the page.
PortalOutlet: This is open slot where we will render our component.
Both Portal and Portaloutlet has attach() and detach() methods for displaying and removing content.

Portal has two subclass **ComponentPortal** and **TemplatePortal**
Poratlout has BasePortaloutlet and DOMPortalOutlet

Directives: CdkPortal and CdkPortalOutlet
CdkPortal: It create a portal instance from template.
CdkPortalOutlet: It is where we will attach the portal
`<ng-template [cdkPortalOutlet]="selectedPortal"></ng-template>`

Remember if we want portal to be attach on portaloutlet then we can not do it inside AfterViewInit.
If we want component to be attach from AfterViewInit. Then we have to create our DOMPortalOutlet inside AfterViewInit and then we can use attach method to attach component.
Here is an example
https://stackblitz.com/edit/angular-td7gc2

