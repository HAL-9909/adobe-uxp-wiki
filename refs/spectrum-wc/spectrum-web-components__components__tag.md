---
title: "sp-tag"
type: component-reference
module: spectrum-wc
source: "https://opensource.adobe.com/spectrum-web-components/components/tag/"
summary: "When looking to leverage the Tag` base class as a type and/or for extension purposes, do so via:"
tags: ["spectrum-web-components", "components", "tag"]
confidence: high
---

# sp-tag
             NPM 1.11.2

                         View Storybook

                                               Try it on Stackblitz

                    Overview   API
## Description
   #  Section titled Description      `` elements represent a category to which the content they are a part of belongs. They can represent keywords or people, and are grouped to describe an item or a search request.


### Usage
   #  Section titled Usage

 `yarn add @spectrum-web-components/tags
    Import the side effectful registration of  ` via:

 `import '@spectrum-web-components/tags/sp-tag.js';
    When looking to leverage the  Tag` base class as a type and/or for extension purposes, do so via:

 `import { Tag } from '@spectrum-web-components/tags';

## Sizes
   #  Section titled Sizes        Small
       Tag 1
       Tag 2
       Tag 3
           Medium
       Tag 1
       Tag 2
       Tag 3
           Large
       Tag 1
       Tag 2
       Tag 3

### Deletable
   #  Section titled Deletable      Use the  deletable` attribute to signify `` elements that can be removed. The tags will only be focusable and deletable when they have the `deletable` and non-disabled attribute. When the clear button within the `` is clicked, a `delete` event will be dispatched.

    Default    `
         Tag 1
         Tag 2
         Tag 3
           With Avatars

        Tag 1
           < sp-avatar
             slot   =  " avatar "
             label   =  " Tag 1 "
             src   = https://picsum.photos/500/500
         >


        Tag 2
           < sp-avatar
             slot   =  " avatar "
             label   =  " Tag 1 "
             src   = https://picsum.photos/500/500
         >


        Tag 3
           < sp-avatar
             slot   =  " avatar "
             label   =  " Tag 1 "
             src   = https://picsum.photos/500/500
         >

           With Icons

        Tag 1


        Tag 2


        Tag 3


## API

### Attributes and Properties
   #  Section titled Attributes and Properties             Property     Attribute     Type     Default     Description            deletable`     `deletable`     `boolean`     `false`             `disabled`     `disabled`     `boolean`     `false`             `readonly`     `readonly`     `boolean`     `false`
### Slots
   #  Section titled Slots             Name     Description           `default slot`     text content for labeling the tag         `avatar`     an avatar element to display within the Tag         `icon`     an icon element to display within the Tag
### Events
   #  Section titled Events             Name     Type     Description           `delete`     `Event`     ``
