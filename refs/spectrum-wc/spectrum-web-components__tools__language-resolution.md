---
title: "language-resolution"
type: component-reference
module: spectrum-wc
source: "https://opensource.adobe.com/spectrum-web-components/tools/language-resolution/"
summary: "class LocalizedGreeting extends LitElement {"
tags: ["spectrum-web-components", "tools", "language-resolution"]
confidence: high
---

# language-resolution
             NPM 1.11.2

                             Overview
## Overview
   #  Section titled Overview      The `LanguageResolutionController` is a Lit reactive controller that automatically resolves and tracks the language/locale context of a web component. It detects language changes up the DOM tree, including across shadow DOM boundaries, making it essential for internationalized applications.


### Usage
   #  Section titled Usage

 ` yarn   add  @spectrum-web-components/reactive-controllers    Import the  LanguageResolutionController` via:

 ` import   {  LanguageResolutionController  }   from   '@spectrum-web-components/reactive-controllers/src/LanguageResolution.js'  ;
### Key features
   #  Section titled Key features       - **Automatic language detection**: Resolves  lang` attribute from DOM tree
 - **Locale change tracking**: Triggers updates when language context changes
 - **Shadow DOM support**: Works across shadow boundaries via event bubbling
 - **Fallback handling**: Uses `navigator.language` or defaults to `en-US`
 - **Validation**: Ensures locale is supported by `Intl` APIs

### When to use
   #  Section titled When to use      Use `LanguageResolutionController` when your component needs to:

   - Format numbers based on locale
 - Format dates and times according to locale conventions
 - Display localized content or messages
 - Determine text direction (RTL/LTR)
 - Apply locale-specific formatting rules

### Examples
   #  Section titled Examples
#### Automatic language detection
   #  Section titled Automatic language detection     The controller automatically detects the language from the DOM tree without requiring manual configuration:

 ` import   {  LitElement ,  html  }   from   'lit'  ;
 import   {  LanguageResolutionController  }   from   '@spectrum-web-components/reactive-controllers/src/LanguageResolution.js'  ;

 class   LocalizedGreeting   extends   LitElement   {
   private  languageResolver  =   new   LanguageResolutionController  (  this  )  ;

   render  (  )   {
     const  greetings  =   {
      en :   'Hello'  ,
      es :   'Hola'  ,
      fr :   'Bonjour'  ,
      de :   'Guten Tag'  ,
      ja :   'こんにちは'  ,
     }  ;

     // Get base language code (e.g., 'en' from 'en-US')
     const  lang  =   this  . languageResolver . language .  split  (  '-'  )  [  0  ]  ;
     const  greeting  =  greetings [ lang ]   ||  greetings [  'en'  ]  ;

     return  html  `

           ${ greeting }   , World!
        (   ${  this  . languageResolver . language }   )

      `   ;
   }
 }

customElements .  define  (  'localized-greeting'  ,  LocalizedGreeting )  ;     Usage:


#### Locale change tracking
   #  Section titled Locale change tracking      The controller automatically re-renders components when the language context changes:

   import   {  LitElement ,  html  }   from   'lit'  ;
 import   {
  LanguageResolutionController ,
  languageResolverUpdatedSymbol ,
 }   from   '@spectrum-web-components/reactive-controllers/src/LanguageResolution.js'  ;

 class   LanguageTracker   extends   LitElement   {
   private  languageResolver  =   new   LanguageResolutionController  (  this  )  ;
   private  updateCount  =   0  ;

   protected   updated  ( changedProperties :  Map   )  :   void   {
     super  .  updated  ( changedProperties )  ;

     // Detect when language has changed
     if   ( changedProperties .  has  ( languageResolverUpdatedSymbol )  )   {
       this  . updateCount ++  ;
       console  .  log  (  'Language changed to:'  ,   this  . languageResolver . language )  ;
     }
   }

   render  (  )   {
     return  html  `


          Current language:
          **   ${  this  . languageResolver . language }   **

        Change count:    ${  this  . updateCount }

      `   ;
   }
 }

customElements .  define  (  'language-tracker'  ,  LanguageTracker )  ;
#### Supports shadow DOM
   #  Section titled Supports shadow DOM      The controller works across shadow DOM boundaries using event bubbling:

   import   {  LitElement ,  html  }   from   'lit'  ;
 import   {  LanguageResolutionController  }   from   '@spectrum-web-components/reactive-controllers/src/LanguageResolution.js'  ;

 // Component with shadow DOM
 class   LocalizedCard   extends   LitElement   {
   private  languageResolver  =   new   LanguageResolutionController  (  this  )  ;

   render  (  )   {
     const  lang  =   this  . languageResolver . language ;

     return  html  `

        Language:    ${ lang }


      `   ;
   }
 }

customElements .  define  (  'localized-card'  ,  LocalizedCard )  ;
#### Bubbles up DOM tree
   #  Section titled Bubbles up DOM tree      The controller searches up through parent elements to find language context:


### How it works
   #  Section titled How it works      The controller follows this resolution process:

   - **On connection**: Dispatches  sp-language-context` event that bubbles up the DOM
 - **Theme provider response**: `` or other context providers respond with their `lang` value
 - **Callback registration**: Provider calls the callback with language and unsubscribe function
 - **Validation**: Language is validated using `Intl.DateTimeFormat.supportedLocalesOf()`
 - **Fallback**: If validation fails, falls back to `document.documentElement.lang`, `navigator.language`, or `en-US`
 - **Updates**: When language changes, triggers a component update via `requestUpdate()`

### Related components
   #  Section titled Related components     Components in Spectrum Web Components that use `LanguageResolutionController`:

   -  ``  - Number input with locale formatting
 -  ``  - Slider with localized values
 -  ``  - Meter with formatted values
 -  ``  - Progress with formatted percentage
 -  ``  - Color picker with locale support
 -  ``  - Color slider with formatted values
 -  ``  - Color area with locale support

### Resources
   #  Section titled Resources       -  Intl.NumberFormat - MDN
 -  Intl.DateTimeFormat - MDN
 -  Language tags (BCP 47)
 -  WCAG - Language of Page
