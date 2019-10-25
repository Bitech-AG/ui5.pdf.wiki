A viewer already exists in [OpenUI5] (https://openui5.hana.ondemand.com/#/entity/sap.m.PDFViewer). This renders the PDF into an iframe and adds a few more controls. With this type of integration you can not influence the presentation of the PDF.

Nabisoft offers another viewer in UI5Lab [Nabi Mobile] (https://ui5lab.io/browser/index.html#/Samples/nabi.m). This variant also uses Mozilla's PDF.js. Here is also working with an IFrame. Only here is not the PDF itself but a viewer of Mozilla included. This can also be changed and expanded. However, you are no longer moving in UI5.

And last but not least, there is the viewer from Wouter Lemaire [
PDF library] (https://ui5lab.io/browser/index.html#/Samples/ui5lab.wl.pdf). This also uses the PDF.js for rendering. However, he only renders a page. When switching to the next page, the next page overwrites the contents of the Canvas. In our version we have kept more of the original.