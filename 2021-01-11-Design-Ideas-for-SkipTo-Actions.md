# Agenda
* Nicholas Hoyt
* Jon Gunderson

## Problem Statement

The SkipTo script/tool was originally intended to be an assistive technology that allows keyboard users to skip to various parts of a web page, going beyond the functionality of the "Skip to main content" link that preceded it.

An initial problem that arose, once SkipTo began to see greater adoption and usage, is related to the fact that the default SkipTo configuration, which filters landmarks and headings, causes only the most commonly used and useful items to be placed in the menu. One reason for making this the default is to avoid the problem of listing too many landmarks or headings when there are an abundance of either on the page. Another, perhaps more important, reason is to prioritize the filtered list of landmarks, making "Main" the first choice, since it is the most common use case.

In order to make it clearer to the user that the list of landmarks and/or headings was incomplete in many cases, the idea of using "Action" links was implemented, with the labels of the actions being "Show all landmarks/headings" and "Show selected landmarks/headings". Each of those link labels also included the number that would be shown in either case.

The current and larger problem we now have is that the functionality of SkipTo is bifurcated, with two purposes and two different audiences. The initial purpose and audience, as stated above, was to assist keyboard users (possibly screen reader users) to quickly find and skip to the most important places they would typically want to go to on the page.

The new purpose and audience, as stated below under Purpose, arises from being able to show all landmarks and headings, which allows developers and designers to get an overview of the structure of the page, and to learn more about the effective use of headings and landmarks for all users.

The two purposes and audience constituencies are not necessarily discrete. In many cases the ability to show all landmarks and/or headings can be useful to the keyboard-only user as well. On the other hand, the law of diminishing returns comes into play for keyboard-only users when there are many landmarks or headings on a page.

## Purpose

The purpose of actions is to allow people to learn more about the landmark and heading structure of a page.

## Ideas

* Place one menuitem at beginning that toggles between filtered and all for both headings and landmarks.
  * Checkbox after the group label, with the label "show all"
* Place one menuitem at the beginning of the list of landmarks and and another at the beginning of the list of headings to toggle between filtered and all.
  * Toggle menuitem for showing all, just one of the menu item in the list of menuitems.
  * Checkbox in tab order order after menu, so three tab stops, checkbox would still be in group label. 
* The importance of the toggles being at the beginning is for users to understand the current contents of the lists of landmarks and headings.
* Show in the group labels for landmarks and headings the number of items, _m_ of _n_ (e.g. "Landmarks (3 of 5)" ).
  * When all landmarks or headings are shown, rather than use numbers the word "all" could be used instead.
  * Return to using the labels "all" versus "selected"?

## Questions for current design
* Is "all" better than "_m_ of _n_" when all items are shown?
* Is toggle checkbox hidden or disabled when "filter" and "all" items are the same?
* Is moving actions to checkboxes inside the the group labels better than having the Actions Group at the end of the menu as in the current implementation?

## Decision
* Adding _m_ of _n_ to group labels

## Thoughts from EWH on 12 January
* Make it an assistive technology, not a developer tool
* Allow users to configure landmarks and headings listed using cookies
  * For a page
  * For a domain or sub-domain
* Configuration Option
  * User selects heading levels and which landmarks to extract the 
  * Maximum number items
* Provide a CDN for including in pages (Keith Hays)
* Automatically finding a list of N items 


## Questions based on new direction
* Do we keep the '(m of n)' indicator? It does provide information that some users may find useful.
* If we add a user configuration feature (saves cookies), how does that interact with default configuration?
* Are there config. options that would be better placed directly into the user interface (e.g. 'Show more')?
* Is there a need to limit the number of items in the lists (landmarks and headings)?


 
