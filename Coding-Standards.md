
# Introduction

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

![Three consonants from the name of the control in lower case (Ideally the first three, however where there are lots of similar abbreviations its advised to change these to give visual disparity), followed by an identifier of the functional group, followed by the specific function if there is an action attached to the control. controlFunctionGroupSpesificFunction a simple label control could be lblLeaveRequest for a submit button on a leave request form, a good control name would be. btnLeaveRequestSubmit](https://user-images.githubusercontent.com/55260385/204061561-82ff181b-7eb5-4f3b-98a9-8ef7f3517696.png "Linted (coloured) examples of control names")

[Also see Collections and Datasouces Naming below.](https://github.com/PowerAppster/PowerAppsPumpkinFramework/wiki/Coding-Standards#naming-of-collections-and-data-sources)

### Notes on the functional group

When choosing a naming for a functional group, think about the underlying data or concept that the controls act upon. For example, if a gallery has the data source of the Contact table, you may choose if there is only one contact gallery in your app to name it gal Contacts with, say, the full name field displayed in a label, and this might be the only label control in that gallery. So what to call it? lblFullName seems like a great idea; I would suggest going simple and just using lblContact unless the gallery starts to become complex and display many labels, then it’s time to refractor.

## Enhanced naming for complex workloads

Quite often when reviewing work we find the screen name added to the end of the control name, this is done to assist in navigating the control screen or if duplicate controls are on many screens. If an app is well architected, there should be no need for screen specific names in addition to the above. Naming of things within the app should be a consideration at inception.  That said, this is not always possible and you may find you have the need to extend the naming convention to include the screen name. Please note that the use of an underscore here is valid and should ONLY be used in this situation to denote screen location.

If you are required to extend the names with the screen name, please use the following pattern.
For the screen ‘Main Screen’ the convention would be as follows

![btnFunctionGroupSpesificFunction_Screen](https://user-images.githubusercontent.com/55260385/203296716-30d5d48c-d676-4877-b2ee-6cf5ff0550a3.png, "Linted example of screen names")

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
* Block comments, achieved with /*and*/ are advises at the start of blocks of functionality to explain their purpose. Please do not use  trailing *,”,=,_ or any other characters to show these sections off, they are frustrating to maintain and make the overall code harder to read

* Block comments should follow the below layout, if you need to highlight a comment of significance please, insert and mark the comment as IMPORTANT after the first /* comment.

![commented example of the code](https://user-images.githubusercontent.com/55260385/203353809-885f8053-e31f-4cee-bebb-16386f03b1fb.png")

* Doc strings can be created from block comments using a 3rd party tool from [GitHub - sebastian-muthwill/powerapps-docstring: PowerApps-docstring is a console based, pipeline ready application that automatically generates user and technical documentation for Power Apps.](https://github.com/sebastian-muthwill/powerapps-docstring)

* Documentation for Collections is paramount. While PowerApps provides functionality for identifying Variable locations within the maker experience, no such feature exists at this time for Collections. The consumption of collections can be observed by commenting out the source of the collection on the Collect() or ClearCollect() statement. Unfortunately, the declarative nature of powerapps can make finding the location of these collections difficult. It is always recommended that you provide the location of Collect style statements in the OnVisible function of a screen. If collections are used across many screens, it is also advisable to mark them as such.

## Maintaining documentatione

If documentation is not updated and maintained, it is useless and can be more costly to developers than no documentation at all! In communicating estimates for work to be carried out, you should always factor in time to maintain the documentation; fixes without comments or documentation will cost more in the long run.

## External documentation locations

While there are many options for storing documentation externally, this standards document strongly suggests that the location be Azure DevOps in the form of Wiki Markdown files. These files can be linked to Work Items within DevOps and are an excellent way of tying all the threads of a project together.

If the IT department you are working with does not support DevOps alternate arrangements should be made.

# Collections and Data

The naming and use of Collections and Data sources, along with variables, are the most likely cause of bugs and errors in a canvas app workload. Therefore, the naming and use of both these items should be tightly controlled and have been thought to use applied at design time.

## Naming of Collections and Data Sources

Though the naming of Data Sources may be outside of you control, the naming of data sources you are responsible for making should follow the Data Verse method of naming convention, where by the pluralised name for the data contained be the name of the data source.

The Names of collections on the other hand are always controlled by the maker. There are no excuses for poor collection naming within an app.

The naming of collections should follow this pattern, col in lower case should prefix all collections no matter their use. The name of the data source should then follow and if required be suffixed with the collections use.

## Exceptions

Test Collections should always be prefixed with colTest_Datasource to delineate collections designed for testing. Please ensure that all test collections are removed from an app prior to going into production.

## Use of Collections

Data within a Canvas app can be thought of in various ways. There are often setting, type and categorical data that will, theoretically, be smaller in size than the main transactional set of data, think here of orders as the main transaction and order type as a category. You should always assess any data source for its ability to grow beyond delegation limits before collection the data. The general rule of thumb is if a data set is 2.5x below the 2000 records limit AND that the number of records is likely to remain at that level for the foreseeable future then it MAY be a viable candidate for collection.

When collecting data, data should be filtered, if possible, to limit the records needed to the specific needs of the use case the app is addressing.
Having collections over 500 rows in size does slow down the performance of an app, especially on mobile devices. It is highly advisable to try and limit yourself to this 500 record limit.

If using Microsoft Dataverse as a data source, the use of Views is highly recommended put as much processing as possible on the data layer, making full use of the advanced filtering available.

For more complex data gathering solutions, Microsoft Power Automate Flows can also be used to run complex data requests using API calls and server side filtering to limit the impact on canvas performance. Flow can also be used to call Server side Stored Procedures (SPROCS) on SQL and TSQL servers.

**NOTE**: please read carefully the section on delegation and testing for delegation when collecting or filtering data. It is imperative that these tests are made to prevent serious flaws in the applications you make.

## Debugging and testing

Though Power Apps comes with debugging tools, collection views and other features, keeping an eye on the data that is critical to your workload can be challenging. If consuming datasets with a large number of columns, scrolling back and forth can make you miss information, causes data blindness and makes for a generally stressful build.

It is therefore recommended that you provide yourself with tools to help you debug and test workloads. There can be places off canvas in a debug panel or on a separate screen.

Collection and data debugging, and testing should be done with extreme care. It is highly recommended that data fields in your chosen datasource be checked off by an independent tester.

See delegation testing for more information on collection and data testing.

# Design thinking

Where possible, there should be one and only one way to do something in an app. This refers primarily to code implementations, yet can also be applied to the general design of how controls interact within the. For example, if there are many places in an app to update a specific record, the app should be constructed in such a way that there is ONE place where this happens, ideally a screen but could also be a component. With context parsed to the screen or component to provide any specific actions relevant to the source of the request. This is unless there is good design reasons to split data set submits to different screens.

The perfect example of this is a simple success screen. The function of this said success screen is to purely information the use to the status of their action. As such, it would wasteful not to allow the screen to be used as a failure or error screen too. Many actions can link to the success screen, with the type of submission, status and others parsed in via a multidimensional variable (record).

## Context Encapsulation

Encapsulated code is one of the four tenants of object oriented coding. It is where code execution is contained within a function or object, this is specifically important in canvas apps for variables. The advantage here is that code cannot ‘escape’ and cross contaminate variables on other screens. You can also find this encapsulated feature in the With function. With allows you to create function like variables that only exist inside that With() block and subsequent nested with blocks.

### Screen Context

Context  variables  differ from global variables in their scope. A local variable in canvas apps used to mean a variable scoped to the screen in which it was created using the UpdateContext() function. This is no longer the case with other variables now also having defined scope, however in this variable use case we well look at variables within a screen. Note global variables are sometime referred to as Set variables as the function to define these is Set().
