#### User stories, tasks and acceptance tests of the 3. Sprint:

* ![Done](http://goo.gl/SvgE1H) **As a user I want to be able to look at an existing reference's info on its page**
  * ~~Add an HTTP GET method to show all the references in ReferenceController~~
  * ~~Create the html view for the references (show each one's name and set a link to the lists's page, also display links to edit/remove reference once those tasks are completed)~~
  * ~~Write tests~~

 ![Done](http://goo.gl/SvgE1H) Tests:
  * ~~User can see references and follow the link to the reference page~~
  * ~~User can see an empty list when no references exist~~

* ![Done](http://goo.gl/SvgE1H) **As a user I want to edit an existing reference to keep it up-to-date**
  * ~~Add an HTTP GET and POST methods to edit and save a reference~~
  * ~~Create the HTML view for the edit page (probably nearly same as the "create reference" page)~~
  * ~~Add link to edit reference to "show reference" and "list all references" pages~~
  * ~~Edit page shows an error if the requested reference does not exist~~

 ![Done](http://goo.gl/SvgE1H) Tests:
  * ~~User can create and then edit a reference~~
  * ~~User can't edit a valid reference to have non-valid values~~

* ![Done](http://goo.gl/SvgE1H) **I want the page to remember the previous information on references when there are updates**
  * ~~Edit necessary settings to make the database persistent~~

* ![Done](http://goo.gl/SvgE1H) **As a user I want to be able to delete an existing reference so that I can remove duplicates and unnecessary references**
  * ~~Add an HTTP POST/DELETE method to delete an existing reference~~
  * ~~Add link to "show reference" and "list all references" pages AND add a prompt (eg. in JavaScript or as a separate page) to verify removal~~
  * ~~Delete page shows an error if the requested reference does not exist~~

 ![Done](http://goo.gl/SvgE1H) Tests:
  * ~~User can create and then delete a reference~~
  * ~~User can't delete a reference that has already been deleted~~

* ![Done](http://goo.gl/SvgE1H) **As a user I want to be able to add references with the letters 'ä', 'ö' and 'å' and have BibTeX file show them correctly.**
  * ~~Investigate whether JBibTeX supports this or edit reference export service to support this (eg. with a simple replace(?) )~~

 ![Done](http://goo.gl/SvgE1H) Tests:
  * ~~Formatted BibTeX file contains correctly formatted letters~~


**Burndown:**
 * [here](https://github.com/Matoking/Ohtu-Hatut/blob/master/documentation/Ohtu-Hatut%20-%20Burndown-3_Sprint.pdf)