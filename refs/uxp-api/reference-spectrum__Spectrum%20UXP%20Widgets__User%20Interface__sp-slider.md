---
title: "sp slider"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-slider/"
summary: "Renders a slider with optional associated label. !Sliders"
tags: ["reference-spectrum", "Spectrum UXP Widgets", "User Interface", "sp-slider", "Spectrum", "clipboard"]
confidence: high
---

# reference-spectrum › Spectrum UXP Widgets › User Interface › sp-slider
Renders a slider with optional associated label.
![Sliders](https://developer.adobe.com/photoshop/uxp/2022/static/sp-slider-b033deaf150d3edbe8c37afc09fff24b.png)
 **See** :
  *
  *

 **Example**


        Slider Label

## Variants and states
There are several different variants for sliders.
### Disabled
Indicates that the slider is disabled.


### Filled
Fills one side of the slider track. Which side is specified with `fill-offset`.


### Custom unit
You can specify a custom unit for the slider value -- such as "%".


### Hiding the value
You can hide the slider value.


## Responding to events
You can respond to changes on the slider using the `change` and `input` events.

    document.querySelector(".yourSlider").addEventListener("input", evt => {
        console.log(`New value: ${evt.target.value}`);
    })
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-slider.md)
