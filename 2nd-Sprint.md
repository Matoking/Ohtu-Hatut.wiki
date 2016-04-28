#### User stories, tasks and acceptance tests of the 2. Sprint:

* As a user I want to view my reference lists so that I can view the reference lists I have
  * Add an HTTP GET method to show all the lists in ReferenceListController
  * Create the html view for the lists (show each one's name and set a link to the lists's page)
  * Write tests

 Tests:
  * User can not see any reference lists if none are created
  * User can see the names of all the references lists that are created
  * User can click on the names of those lists to get to the reference list's page

* As a user I want to export all references in Bibtex to use in my latex document
  * Create a controller
  * Parse a reference list to Bibtex file format
  * Let user download the created file

 Tests:
  * User can choose a non-empty reference list to be exported into Bibtex file
  * User can not choose an empty reference list to be exported into Bibtex file
  * User can download the file

* As a user I want to be able to add references the type of 'inproceedings'
  * Add HTTP GET and POST methods to the Reference controller
  * Add link to the html view *reference_choose* 
  * Create a domain object for the reference type
  * Create a repository class to interface with the database

 Tests:
  * User can add the reference type with valid, non-empty required values
  * User can not create references with a invalid, empty values
  * User gets error message if they try to give invalid, empty values


**Extra:**
* As a user I want to add optional fields to references
  * Add new fieldtypes to Reference class
  * Add referencetype's optional fields
  * Refactor views
  * Add new fieldtypes to ReferenceFormatService

 Tests:
  * User can add optional fields to references
  * Reference is saved when mandatory fields are not empty but optional fields can be empty


**Burndown:**
 * [here](https://github.com/Matoking/Ohtu-Hatut/blob/master/documentation/Burndown-sprint-2.pdf)