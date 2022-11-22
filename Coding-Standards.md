This document is designed to give you a reference point for starting with Standards. As our use of Power Apps evolves, these standards should evolve too.
Power Apps Canvas apps use a declarative language that relies on a graph to update values. This differs from an imperial language as there is no “one place” for all the code. Code is distributed throughout the application on controls, screens and components. As such, you MUST be organised in your approach before going into battle. Trying to explain and understand where everything is after you have completed your work can be troublesome. These standards are meant to provide you with techniques to help you post-build. However, the standards are not a replacement for proper planning and organisation.
# The Zen of Power Apps coding – borrowed from PEP20 
* Beautiful is better than ugly. 
* Explicit is better than implicit.
* Simple is better than complex.
* Complex is better than complicated.
* Flat is better than nested. Unless it makes sense to nest.
* Sparse is better than dense.
* Readability counts.
* Special cases aren't special enough to break the rules. Although practicality beats purity.
* Errors should never pass silently. Unless explicitly silenced.
* In the face of ambiguity, refuse the temptation to guess.
* If the implementation is hard to explain, it's a bad idea.
* If the implementation is easy to explain, it may be a good idea.

# Basics
While rules are meant to be broken, there is a minimum that you should endeavour to stick to when creating an app. At the very least, you should try to adhere to the naming conventions below, a documentation screen and basic code commenting.
If in doubt, please refer to the Zen of Power Apps coding when applying the rules. 

## Naming conventions
Naming conventions are fundamental when designing professional canvas apps. They make a considerable difference when returning to previous work and navigating your current workload. 

**Standard naming conventions for controls should be as follows.**

<img width="704" alt="image" src="https://user-images.githubusercontent.com/55260385/203296069-60b2a348-f2fb-45af-95bf-9dcad6f4da72.png">

### Notes on the functional group
When choosing a naming for a functional group, think about the underlying data or concept that the controls act upon. For example, if a gallery has the data source of the Contact table, you may choose if there is only one contact gallery in your app to name it gal Contacts with, say, the full name field displayed in a label, and this might be the only label control in that gallery. So what to call it? lblFullName seems like a great idea; I would suggest going simple and just using lblContact unless the gallery starts to become complex and display many labels, then it’s time to refractor. 

## Enhanced naming for complex workloads
Quite often when reviewing work we find the screen name added to the end of the control name, this is done to assist in navigating the control screen or if duplicate controls are on many screens. If an app is well architected, there should be no need for screen specific names in addition to the above. Naming of things within the app should be a consideration at inception.  That said, this is not always possible and you may find you have the need to extend the naming convention to include the screen name. Please note that the use of an underscore here is valid and should ONLY be used in this situation to denote screen location.

If you are required to extend the names with the screen name, please use the following pattern.
For the screen ‘Main Screen’ the convention would be as follows

<img width="565" alt="image" src="https://user-images.githubusercontent.com/55260385/203296716-30d5d48c-d676-4877-b2ee-6cf5ff0550a3.png">

Authors note: I find this complex as **screen names should always be human-readable**, and a screen name should have spaces where needed. The net result is the need to shorten or abbreviate the screen name. So that you know, I really hate this approach :)

# Basic Naming types
Below is a list of common naming for the three-letter abbreviations on controls. PLEASE, where possible, stick to this common approach.

| **Control**                                 | **Abbreviation** | **Comment**                                                                                                                                                |
|---------------------------------------------|:------------------:|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Combo box                                   | cbx              |                                                                                                                                                            |
| Components                                  | cmp              | The SOURCE of the component in a library should be prefixed with src and then the name of the component, see below for more information on components      |
| Data Table                                  | tbl              |  Slimlar to galleries should user the name of the datasource as part of the table name.                                                                    |
| Date picker                                 | dtp              |                                                                                                                                                            |
| Drop down                                   | dpn              |                                                                                                                                                            |
| Form                                        | frm              |                                                                                                                                                            |
| Gallery                                     | gal              | Please try to name galleries with a reference to the data source to which they pertain. It makes for far easier identification the type of data in an app. |
| Html text                                   | htm              |                                                                                                                                                            |
| Icon                                        | icn              |                                                                                                                                                            |
| Image                                       | img              |                                                                                                                                                            |
| Label                                       | lbl              |                                                                                                                                                            |
| Power Platform Component framework controls | pcf              |                                                                                                                                                            |
| Shapes                                      | shp              | Shapes of any kind, including layout. Please be descriptive of their use and intent.                                                                       |
| Slider                                      | sdr              |                                                                                                                                                            |
| Text input                                  | txt              |                                                                                                                                                            |
| timer                                       | tmr              |                                                                                                                                                            |
| **LAYOUT ELEMENTS**                         |  |                                                                                                                                            |
| Group                                       | grp              |                                                                                                                                                            |
| Container                                   | cnt              |                                                                                                                                                            |
| Horizontal container                        | hzn              |                                                                                                                                                            |
| Vertical container                          | vrt              |                                                                                                                                                            |

## Distinct names
All Controls in Power Apps MUST be given Distinct names, as such, you should think carefully about applying simple names to your apps, as this can become problematic later when a control with a simple name say “lblTitle” on the home page, is then on subsequent pages with an extended page specific name such as “lblEditTitle”, lblSaveTitle” and so on. It would better on the Home page to have “lblHomeTitle” to keep naming consistent.

## Screens
The naming of screens is unique in Power Platform concept; these are read aloud when if an end user requires a screen reader. As such meaningful and human-readable names to screens should be added. It is ALWAYS recommended to test out screen names with a screen reader before sending an app to production. 

Screen names should try and communicate the function of a screen

# Commenting Code
Essential to any maintainable app, code comments should be planned and discussed as part of any workload. Referring back to the first part of this document, the nature of canvas apps and their declarative nature an app, commenting practices must be agreed upon with developers and the organisation who will adopt your work. 

You will always thank someone for commenting code!

## Self Documenting code
With proper naming of variables and controls with the addition of proper comments, self-documenting code is possible within power apps. While 3rd party external parsers are available, there is currently no substitute for a structured commenting standard within Power Apps.

Self-documenting code is further enhanced with the use of the WITH() function, which can be used to break down complex formulas and create human-readable formulas.

TK-EXAMPLE TO COME

## Commenting Standard
At the App level, comments should be placed in the On Start function of the app, so as to explain the location of documentation within the app itself and synopsis of the application function. Though this is an important location for documentation, please keep it brief so as not to encumber developers using the on-app start to store settings data.

A documentation screen is advisable for all but the simplest of apps. For apps requiring a large amount of documentation, you should consider surfacing this information either with a PDF reader or via links to a location storing the information if the docs run to many pages.
While the On Visible property of a screen should contain any oddities of that screen’s operation, the documentation screen should try to speak to the code design methods employed within the workload. For example, if you have built the app around a central coding concept, and have controls that speak to that concept, their linkages, via Variable or Select calls, should be noted. With so many ways of achieving the same goals within power apps, it’s imperative that the thinking of the makers is communicated.

Screens that differ from the design thinking (unless simple success or navigation screens) should be documented; however, it is preferred that an attempt be made to re-architect these screens to fit the design thinking within the wider app; unless performance gains were achieved.

### Helpful tips for documenting code
* Speak to where “stuff” lives within your app if a Boolean variable is triggering a toggle, please name the toggles triggered by this event in a comment.
* Block comments, achieved with /* and */ are advises at the start of blocks of functionality to explain their purpose. Please do not use  trailing *,”,=,_ or any other characters to show these sections off, they are frustrating to maintain and make the overall code harder to read

* Block comments should follow the below layout, if you need to highlight a comment of significance please, insert and mark the comment as IMPORTANT after the first /* comment. 
`/* IMPORTANT (if important)`
`TITLE IN CAPITAL LETTERS`
`Explanation in lower case`
`Key points (a bullet pointed list with hyphens as the bullets, this can be used to pull doc strings from power apps)`
`- Key point 1`
`- Key point 2`
`- Etc`
`*/`
