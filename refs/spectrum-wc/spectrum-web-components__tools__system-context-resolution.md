---
title: "system-context-resolution"
type: component-reference
module: spectrum-wc
source: "https://opensource.adobe.com/spectrum-web-components/tools/system-context-resolution/"
summary: "Note: This is a private Beta API and is subject to changes."
tags: ["spectrum-web-components", "tools", "system-context-resolution"]
confidence: high
---

# system-context-resolution
             NPM 1.11.2

                             Overview
## Overview
   #  Section titled Overview      The `SystemResolutionController` is a  reactive controller  that resolves and tracks the Spectrum design system variant context from parent `` elements in the DOM tree. It provides a standardized way for components to detect which Spectrum design system is in use (Spectrum, Spectrum 2, or Express) and react to changes dynamically.


### Features
   #  Section titled Features       - **Automatic system detection**: Resolves system context from parent `` elements
 - **Reactive updates**: Automatically updates when the theme system changes
 - **Event-based communication**: Uses custom events to query and subscribe to system context
 - **Cleanup management**: Automatically unsubscribes when component disconnects
 - **Type-safe**: Provides TypeScript types for system variants
     **Note**: This is a private Beta API and is subject to changes.


### Usage
   #  Section titled Usage

 ` yarn   add  @spectrum-web-components/reactive-controllers    Import the  SystemResolutionController` via:

 ` import   {
  SystemResolutionController ,
  systemResolverUpdatedSymbol ,
 }   from   '@spectrum-web-components/reactive-controllers/src/SystemContextResolution.js'  ;
 import   type   {  SystemVariant  }   from   '@spectrum-web-components/theme'  ;
### Examples
   #  Section titled Examples
#### Basic usage
   #  Section titled Basic usage      A simple component that displays the current design system variant.

   import   {  LitElement ,  html  }   from   'lit'  ;
 import   {  SystemResolutionController  }   from   '@spectrum-web-components/reactive-controllers/src/SystemContextResolution.js'  ;
 import   type   {  SystemVariant  }   from   '@spectrum-web-components/theme'  ;

 class   SystemAwareComponent   extends   LitElement   {
   private  systemResolver  =   new   SystemResolutionController  (  this  )  ;

   render  (  )   {
     const  system  =   this  . systemResolver . system ;

     return  html  `
      Current design system:    ${ system }
      `   ;
   }
 }

customElements .  define  (  'system-aware-component'  ,  SystemAwareComponent )  ;     Usage with  `:

 `


#### Reacting to system changes
   #  Section titled Reacting to system changes      Detect system changes using the symbol and apply system-specific styles or load resources dynamically.

   import   {  LitElement ,  html ,  css  }   from   'lit'  ;
 import   {  property  }   from   'lit/decorators.js'  ;
 import   {
  SystemResolutionController ,
  systemResolverUpdatedSymbol ,
 }   from   '@spectrum-web-components/reactive-controllers/src/SystemContextResolution.js'  ;
 import   type   {  SystemVariant  }   from   '@spectrum-web-components/theme'  ;

 class   AdaptiveComponent   extends   LitElement   {
   private  systemResolver  =   new   SystemResolutionController  (  this  )  ;

    @  property   (  {  type :  String ,  reflect :   true   }  )
   private  currentSystem :  SystemVariant  =   'spectrum'  ;

   static  styles  =  css  `
    :host {
      display: block;
      padding: 16px;
    }

    :host([current-system='express']) {
      /* Express-specific styles */
      border-left: 3px solid blue;
    }

    :host([current-system='spectrum-two']) {
      /* Spectrum 2-specific styles */
      border-left: 3px solid green;
    }
    `   ;

   protected  override  update  ( changes :  Map   )  :   void   {
     if   ( changes .  has  ( systemResolverUpdatedSymbol )  )   {
       this  . currentSystem  =   this  . systemResolver . system ;
       console  .  log  (  'System context changed to:'  ,   this  . currentSystem )  ;

       // Perform system-specific logic
       this  .  handleSystemChange  (  this  . currentSystem )  ;
     }
     super  .  update  ( changes )  ;
   }

   private   handleSystemChange  ( system :  SystemVariant )  :   void   {
     // Implement system-specific behavior
     switch   ( system )   {
       case   'express'  :
         // Load Express-specific resources
         break  ;
       case   'spectrum-two'  :
         // Load Spectrum 2-specific resources
         break  ;
       case   'spectrum'  :
       default  :
         // Load Spectrum resources
         break  ;
     }
   }

   render  (  )   {
     return  html  `

        Adaptive Component
        Currently using:    ${  this  . currentSystem }

      `   ;
   }
 }

customElements .  define  (  'adaptive-component'  ,  AdaptiveComponent )  ;
#### Conditional rendering based on system
   #  Section titled Conditional rendering based on system      Render completely different UI layouts based on the active design system variant.

   import   {  LitElement ,  html  }   from   'lit'  ;
 import   {  SystemResolutionController  }   from   '@spectrum-web-components/reactive-controllers/src/SystemContextResolution.js'  ;

 class   SystemSpecificContent   extends   LitElement   {
   private  systemResolver  =   new   SystemResolutionController  (  this  )  ;

   renderExpressContent  (  )   {
     return  html  `

        Optimized for high-density enterprise workflows
        Express Action

      `   ;
   }

   renderSpectrum2Content  (  )   {
     return  html  `

        Modern Spectrum 2 design
        Spectrum 2 Action

      `   ;
   }

   renderSpectrumContent  (  )   {
     return  html  `

        Classic Spectrum design
        Standard Action

      `   ;
   }

   render  (  )   {
     switch   (  this  . systemResolver . system )   {
       case   'express'  :
         return   this  .  renderExpressContent  (  )  ;
       case   'spectrum-two'  :
         return   this  .  renderSpectrum2Content  (  )  ;
       case   'spectrum'  :
       default  :
         return   this  .  renderSpectrumContent  (  )  ;
     }
   }
 }

customElements .  define  (  'system-specific-content'  ,  SystemSpecificContent )  ;
#### Loading system-specific assets
   #  Section titled Loading system-specific assets      Load different icon sets or images based on the system variant for consistent visual design.

   import   {  LitElement ,  html  }   from   'lit'  ;
 import   {  property  }   from   'lit/decorators.js'  ;
 import   {  SystemResolutionController  }   from   '@spectrum-web-components/reactive-controllers/src/SystemContextResolution.js'  ;
 import   type   {  SystemVariant  }   from   '@spectrum-web-components/theme'  ;

 class   IconLoader   extends   LitElement   {
   private  systemResolver  =   new   SystemResolutionController  (  this  )  ;

    @  property   (  {  type :  String  }  )
  iconName  =   ''  ;

   private   getIconPath  ( system :  SystemVariant )  :   string   {
     return    `  /assets/icons/   ${ system }   /   ${  this  . iconName }   .svg  `   ;
   }

   render  (  )   {
     const  iconSrc  =   this  .  getIconPath  (  this  . systemResolver . system )  ;

     return  html  `
      <img
        src=   ${ iconSrc }
        alt=   ${  this  . iconName }
        aria-label="Icon for    ${  this  . iconName }    in    ${  this  . systemResolver
           . system }    design system"
      />
      `   ;
   }
 }

customElements .  define  (  'icon-loader'  ,  IconLoader )  ;     Usage:


#### Nested theme contexts
   #  Section titled Nested theme contexts      Components automatically resolve to their nearest parent  `, allowing different system variants in nested contexts.

 `


### Accessibility
   #  Section titled Accessibility      When using  SystemResolutionController` to adapt UI based on design systems, consider these accessibility best practices:


#### Screen reader announcements
   #  Section titled Screen reader announcements     When the system context changes dynamically, consider announcing it:

 ` private   announceSystemChange  (  )  :   void   {
     const  announcement  =  document .  createElement  (  'div'  )  ;
    announcement .  setAttribute  (  'role'  ,   'status'  )  ;
    announcement .  setAttribute  (  'aria-live'  ,   'polite'  )  ;
    announcement . textContent  =    `  Design system updated to    ${  this  . systemResolver . system }   `   ;

     // Add to DOM temporarily
    document . body .  appendChild  ( announcement )  ;
     setTimeout  (  (  )   =>  announcement .  remove  (  )  ,   1000  )  ;
 }
#### ARIA attributes
   #  Section titled ARIA attributes       - Maintain proper ARIA attributes regardless of system variant.
 - Ensure labels and descriptions remain accurate after system changes.
 - Don't rely on visual styling alone to convey information.

#### Keyboard navigation
   #  Section titled Keyboard navigation       - Keyboard navigation patterns should remain consistent across system variants.
 - Focus indicators must be visible in all system themes.
 - Tab order should not change based on system variant.

#### Color contrast
   #  Section titled Color contrast      Different system variants may have different color palettes:

   - Verify that all system variants meet  WCAG 2.1 Level AA contrast requirements .
 - Test with system-specific color tokens.
 - Consider high contrast modes for each system variant.

### How it works
   #  Section titled How it works     The controller uses an event-based protocol to communicate with  ` elements:

   - When the host connects, it dispatches an `sp-system-context` event that bubbles up the DOM
 - The nearest `` element catches this event and calls the provided callback with the current system variant
 - The theme also provides an `unsubscribe` function for cleanup
 - When the system attribute changes on the theme, it notifies all subscribed components
 - When the host disconnects, the controller automatically unsubscribes

### Related components
   #  Section titled Related components     The `SystemResolutionController` works with:

   -  ``  - Provides the system context
 - All Spectrum Web Components that need to adapt to different design systems

### Best practices
   #  Section titled Best practices
#### Do:
   #  Section titled Do:       - Use the controller to adapt visual presentation to the current system
 - Maintain consistent functionality across all system variants
 - Test your component with all three system variants
 - Clean up properly (the controller handles this automatically)

#### Don't:
   #  Section titled Don't:       - Don't completely change component behavior based on system variant
 - Don't remove accessibility features in certain systems
 - Don't assume a default system - always check `systemResolver.system`
 - Don't query the system context manually - use the controller

### Resources
   #  Section titled Resources       -  Lit Reactive Controllers  - Learn more about reactive controllers
 -  Spectrum Design System  - Official Spectrum documentation
 -  Spectrum Theme Component  - Theme provider documentation
 -  Spectrum 2 Design System  - What's new in Spectrum 2
