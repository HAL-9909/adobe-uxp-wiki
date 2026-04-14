---
title: "HTMLCanvasElement"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global Members/HTML Elements/HTMLCanvasElement/"
summary: "UXP HTMLCanvasElement supports only basic shapes for now. Also, refer the following interfaces 1. CanvasRenderingContext2D 2. CanvasGradient 3. Path2D"
tags: ["reference-js", "Global Members", "HTML Elements", "HTMLCanvasElement", "sp-button", "HTML"]
confidence: high
---

# reference-js › Global Members › HTML Elements › HTMLCanvasElement
UXP HTMLCanvasElement supports only basic shapes for now.
Also, refer the following interfaces
  1. [CanvasRenderingContext2D](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/CanvasRenderingContext2D/#module:global.canvasrenderingcontext2d)
  2. [CanvasGradient](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/CanvasGradient/#module:global.canvasgradient)
  3. [Path2D](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/Path2D/#module:global.path2d)
 **Since** : v7.0.0

## height : `number`
Get the height of the canvas element.
 **See** : [HTMLCanvasElement - height](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/height) for more details
## width : `number`
Get the width of the canvas element.
 **See** : [HTMLCanvasElement - width](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/width) for more details
## getContext(contextType)
Creates a 2D drawing context on the canvas.

Note: Only '2d' context is supported.
 **Returns** : `CanvasRenderingContext2D` \- A 2D rendering context (CanvasRenderingContext2D) object.
**See** : [HTMLCanvasElement - getContext()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/getContext) for more details
**Since** : v7.0.0
Param| Type| Description
---|---|---
contextType
|
`string`
|
A string containing the context identifier defining the drawing context associated to the canvas. Supports only '2d'.
 **Example**

    // 1. Provide the canvas tag in your HTML document.


        Canvas Height
        Canvas Width
        Get Context

    // 2. You can now get the width, height and context using JavaScript under  tag, as shown below.

      const canvas = document.getElementById("canvas");

      function show_height() {
        console.log("Canvas Height: "+ canvas.height);
      }

      function show_width() {
        console.log("Canvas Width: "+ canvas.width);
      }

      // Function to get the canvas context and draw a triangle using lines
      function getContext() {
         let context = canvas.getContext("2d"); // get's the canvas context

         // Draw a triangle. For more details on the below apis refer to interfaces such as CanvasRenderingContext2D, CanvasGradient. The details of the interfaces are shared as a link at the top of this documentation
         context.beginPath();
         context.moveTo(50,50);
         context.lineTo(100, 50);
         context.lineTo(100, 100);
         context.lineTo(50,50)
         context.closePath();
         context.stroke();
      }

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Global Members/HTML Elements/HTMLCanvasElement.md)
