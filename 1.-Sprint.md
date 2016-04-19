#### User stories, tasks and acceptance tests of the 1. Sprint:

* As a user I want to add reference lists so that I can manage my references
  * Create controller
  * Create a domain object class to contain a list of references
  * Create a repository to interface with the database
  * Create an html page to add lists
  * Write tests for the controller and the objects

 Tests:
  
  * ~~User can create a new reference list with a valid name~~
  * ~~User cannot create a list without giving a name~~

* As a user I want to add a reference to a reference list so that I can have reference lists with multiple references (4 different types, optionally more)
  * Create a controller
  * Create an abstract superclass for the different types of references to inherit from
  * Create domain object classes for the 4 most commonly used types of references
  * Create a repository to interface with the database
  * Create an html page to add references
  * Write tests for the controller and the objects

  Tests:
  
   * ~~User can create a new reference with valid information~~
   * ~~User cannot create a reference without giving required information~~
   * ~~User cannot create a reference with false information~~
   * ~~User can add a reference to a reference list once~~

* As a user I want to view my reference list so that I can view any references I have
  * Create a controller
  * Create an html page to view the references in a reference list
  * Write tests for the controller

  Tests:
  
   * ~~User can view the created reference list~~

#### Burndown
 
 * [here](https://github.com/Matoking/Ohtu-Hatut/blob/master/documentation/burndown-sprint-1.pdf)