#### User stories, tasks and acceptance tests of the fourth Sprint:

 * ![Done](http://goo.gl/SvgE1H) **As a user I want to be able to add references with the letters 'ä', 'ö' and 'å' properly for the bibtex to show them correctly**
  * ~~Investigate whether JBibTeX supports this or edit reference export service to support this (eg. with a simple replace(?) )~~

 Tests:
  * ~~Formatted BibTeX file contains correctly formatted letters~~

 * ![Done](http://goo.gl/SvgE1H) **As a user I want the reference keys to be unique so that I don't need to remember what keys I have put in previously**
  * ~~Force the key to be unique (for example add `@Column(unique = true annotation` to the attribute)~~ 
  * ~~Add a check for the uniqueness of the key in the controller method handling the creation of a reference~~ 
  * ~~Add a check for the uniqueness of the key in the controller method handling the editing of a reference~~ 
  * ~~Return an error message showing the key is not unique if user is trying to put in a key that has already been used~~ 

 Tests:
  * ~~User sees the error message if they try to give a key that has already been used~~ 
  * ~~A new reference with a key that has already been used, does not get saved into the database~~ 
  * ~~An edited reference with a key that is in use on another reference, does not get saved into the database~~

 * ![Done](http://goo.gl/SvgE1H) **As a user I want to be able to search for references in the page of the references so I can find a reference easily if there are many of them**
  * ~~**Either** add browser side functionality for searching the references~~
    * ~~Implement RESTful API for references~~
    * ~~Get the references as JSON on the page of the references~~
    * ~~Implement the functionality to search them by their fields and show the results~~
  * ..**Or**: Add a button to the view and create server side functionality to search for references
    * Add textfield and button to view
    * Add a controller method for search
    * Add functionality to search references by their fields and return them in the controller method
    * Show the results in the view

 Tests:
  * User finds the appropriate references when searcing by their attributes

* ![Done](http://goo.gl/SvgE1H) **As a user I want to be able to edit (rename) reference lists and delete them so I can keep them up-to-date**
  * ~~Add edit view for the reference list~~
  * ~~Add controller method for POST request for the list controller for editing~~
  * ~~Add delete button to the reference list view~~
  * ~~Add controller method for DELETE request for the list controller~~

 Tests:
  * ~~Editing a reference list saves the edited list with the new values~~
  * ~~Deleting a list removes the list~~
  * ~~Deleting a list does not delete any references the list has~~
  * ~~After deleting a list users can not see the list's name in the page of the reference lists~~
  * ~~After editing a list users can see the new name on the page of the reference lists~~
  * ~~After editing a list users can see the new name at the list's page~~

**Burndown:**
 * [here](https://github.com/Matoking/Ohtu-Hatut/blob/master/documentation/burndown-sprint-4.pdf)