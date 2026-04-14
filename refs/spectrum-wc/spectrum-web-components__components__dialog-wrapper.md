---
title: "sp-dialog-wrapper"
type: component-reference
module: spectrum-wc
source: "https://opensource.adobe.com/spectrum-web-components/components/dialog-wrapper/"
summary: "The dialog wrapper consists of several key parts:"
tags: ["spectrum-web-components", "components", "dialog-wrapper"]
confidence: high
---

# sp-dialog-wrapper
             NPM 1.11.2

                         View Storybook

                                               Try it on Stackblitz

                    Overview   API
## Overview
   #  Section titled Overview      `sp-dialog-wrapper` supplies an attribute-based interface for the managed customization of an sp-dialog element and the light DOM supplied to it. This is paired it with an `underlay` attribute that opts-in to the use of an  `sp-underlay`  element between your page content and the  `sp-dialog`  that opens over it.


### Usage
   #  Section titled Usage

 ` yarn   add  @spectrum-web-components/dialog    Import the side effectful registration of  ` via:

 ` import   '@spectrum-web-components/dialog/sp-dialog-wrapper.js'  ;
### Anatomy
   #  Section titled Anatomy      The dialog wrapper is a high-level component that combines the   sp-dialog-base`  functionality and the  `sp-dialog`  layout and stylingwith an attribute-based API.

 The dialog wrapper consists of several key parts:

   - A headline used as the dialog title (via the `headline` attribute)
 - Content (via default slot)
 - Optional hero content (via the `hero` attribute)
 - Optional footer content (via the `footer` attribute)
 - Optional underlay (via the `underlay` attribute)
 - Optional buttons (via the `confirm-label`, `cancel-label`, and `secondary-label` attributes)
 - Optional dismiss button (via the `dismissable` attribute and the `dismiss-label` attribute)
   `
     < sp-dialog-wrapper
     slot   =  " click-content "
     headline   =  " Dialog title "
     hero   =  " data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAgAAAAIAQMAAAD+wSzIAAAABlBMVEX///+/v7+jQ3Y5AAAADklEQVQI12P4AIX8EAgALgAD/aNpbtEAAAAASUVORK5CYII "
     confirm-label   =  " Confirm "
     cancel-label   =  " Cancel "
     secondary-label   =  " Secondary "
     underlay
     footer   =  " Content for footer "
   >
    Content of the dialog

       Toggle Dialog

### Options
   #  Section titled Options
#### Sizes
   #  Section titled Sizes      The dialog wrapper supports different sizes via the  size` attribute: `s`, `m`, `l`.

    Small    `
     < sp-dialog-wrapper
     size   =  " s "
     slot   =  " click-content "
     headline   =  " Dialog title "
     dismissable
     dismiss-label   =  " Close "
     underlay
     footer   =  " Content for footer "
   >
    Content of the dialog

       Toggle Dialog
           Medium
     < sp-dialog-wrapper
     size   =  " m "
     slot   =  " click-content "
     headline   =  " Dialog title "
     dismissable
     dismiss-label   =  " Close "
     underlay
     footer   =  " Content for footer "
   >
    Content of the dialog

       Toggle Dialog
           Large
     < sp-dialog-wrapper
     size   =  " l "
     slot   =  " click-content "
     headline   =  " Dialog title "
     dismissable
     dismiss-label   =  " Close "
     underlay
     footer   =  " Content for footer "
   >
    Content of the dialog

       Toggle Dialog

#### Underlay
   #  Section titled Underlay      The  underlay` attribute can be used to add an underlay element between the page content and the dialog.

    With underlay    `
     < sp-dialog-wrapper
     slot   =  " click-content "
     headline   =  " Dialog title "
     dismissable
     dismiss-label   =  " Close "
     underlay
     footer   =  " Content for footer "
   >
    Content of the dialog

       Toggle Dialog
           Without underlay
     < sp-dialog-wrapper
     slot   =  " click-content "
     headline   =  " Dialog title "
     dismissable
     dismiss-label   =  " Close "
     footer   =  " Content for footer "
   >
    Content of the dialog

       Toggle Dialog

#### Dismissable
   #  Section titled Dismissable      The  dismissable` attribute can be used to add an underlay element between the page content and the dialog.

    Dismissable    `
     < sp-dialog-wrapper
     slot   =  " click-content "
     headline   =  " Dialog title "
     dismissable
     dismiss-label   =  " Close "
     underlay
     footer   =  " Content for footer "
   >
    Content of the dialog

       Toggle Dialog
           Not dismissable
     < sp-dialog-wrapper
     slot   =  " click-content "
     headline   =  " Dialog title "
     underlay
     footer   =  " Content for footer "
   >
    Content of the dialog

       Toggle Dialog

#### Mode
   #  Section titled Mode      The dialog wrapper supports different display modes:

    Fullscreen
     < sp-dialog-wrapper
     slot   =  " click-content "
     headline   =  " Dialog title "
     cancel-label   =  " Cancel "
     underlay
     footer   =  " Content for footer "
     mode   =  " fullscreen "
   >
    Content of the dialog

       Toggle Dialog
           Fullscreen Takeover
     < sp-dialog-wrapper
     slot   =  " click-content "
     headline   =  " Dialog title "
     cancel-label   =  " Cancel "
     underlay
     footer   =  " Content for footer "
     mode   =  " fullscreenTakeover "
   >
    Content of the dialog

       Toggle Dialog

### Accessibility
   #  Section titled Accessibility
#### Include a headline
   #  Section titled Include a headline      An sp-dialog-wrapper element leverages the headline attribute/property to label the dialog content for screen readers. The headline-visibility attribute will accept a value of "none" to suppress the headline visually.


#### Manage focus
   #  Section titled Manage focus     The dialog wrapper component ensures proper focus management by:

   - Moving focus into the dialog when opened
 - Trapping tab order within the dialog while open
 - Returning focus to the trigger element when closed
   The  receives-focus` attribute can be used to control whether the dialog should receive focus when it is opened. Leverage the `type="modal"` and `receives-focus="auto"` settings in the Overlay API to ensure that focus is thrown into the dialog content when opened and that the tab order will be trapped within it while open.

 The `receives-focus` attribute on `overlay-trigger` has three possible values:

   - `auto` (default): Focus will automatically move to the first focusable element in the dialog
 - `true`: Forces focus to move to the overlay content
 - `false`: Prevents focus from moving to the overlay
   For accessible dialogs, always use `receives-focus="auto"` or `receives-focus="true"` to ensure keyboard users can interact with the dialog content.

 `
     < sp-dialog-wrapper
     slot   =  " click-content "
     headline   =  " Dialog title "
     dismissable
     dismiss-label   =  " Close "
     underlay
     footer   =  " Content for footer "
     mode   =  " fullscreenTakeover "
   >
    Content of the dialog

       Toggle Dialog

## API

### Attributes and Properties
   #  Section titled Attributes and Properties             Property     Attribute     Type     Default     Description            cancelLabel`     `cancel-label`     `string`     `''`             `confirmLabel`     `confirm-label`     `string`     `''`             `dismissLabel`     `dismiss-label`     `string`     `'Close'`             `dismissable`     `dismissable`     `boolean`     `false`             `error`     `error`     `boolean`     `false`             `footer`     `footer`     `string`     `''`             `headline`     `headline`     `string`     `''`             `headlineVisibility`     `headline-visibility`     `'none' | undefined`     ``             `hero`     `hero`     `string`     `''`             `heroLabel`     `hero-label`     `string`     `''`             `mode`     `mode`     `'fullscreen' | 'fullscreenTakeover' | undefined`     ``             `noDivider`     `no-divider`     `boolean`     `false`             `open`     `open`     `boolean`     `false`             `responsive`     `responsive`     `boolean`     `false`     When set to true, fills screens smaller than 350px high and 400px wide with the full dialog.         `secondaryLabel`     `secondary-label`     `string`     `''`             `size`     `size`     `'s' | 'm' | 'l' | undefined`     ``             `underlay`     `underlay`     `boolean`     `false`
### Slots
   #  Section titled Slots             Name     Description           `default slot`     content for the dialog
### Events
   #  Section titled Events             Name     Type     Description           `cancel`     `Event`     `Announces that the "cancel" button has been clicked.`         `close`     `Event`     `Announces that the dialog has been closed.`         `confirm`     `Event`     `Announces that the "confirm" button has been clicked.`         `secondary`     `Event`     `Announces that the "secondary" button has been clicked.`         `undefined`     `TransitionEvent`     ``
