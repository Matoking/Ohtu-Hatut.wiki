#### Team members
- Tuomo Oila
- Janne Pulkkinen
- Iina Lumme
- Pyry Mäkinen
- Noora-Sofia Kansikas

#### Client meeting #1

This was practically the first time our team met up apart from the time we formed up to be a team. Two people in the team knew each other, the rest didn't at all. We had no clue of each other's capabilities or anything.

Anyway, we started by brainstorming ideas for user stories. A lot of our features were related to the users being able to register and login. Other than that, it was fairly general stuff regarding the [original vision of the product by the customer](https://github.com/mluukkai/ohtu2016/wiki/miniprojekti-speksi) – being able to add various types of references and export them to a Bibtex file and such. We also had an idea to be able to for users being able to make lists containing multiple references.

The customer decided for us to start from being able to add at least 4 types of references and add reference lists. That was to be pretty much it for the first sprint.

Then we discussed about the framework and language to be used. Four out of five of us were familiar with Ruby on Rails, but we decided against that as one person not being familiar with either Ruby or Rails wouldn't be very nice for that person. The four of us were either a bit familiar with Spring Web MVC framework or familiar enough with Web server programming in general to be confident enough to be able to use it, so we decided to use that (or more specifically Spring Boot). Even if you are not familiar with it from before, you can still get into it a lot easier than into another language (everyone knew Java), and you can always program software logic and such.

One of our team members had set up a Discord chat channel for us so we were to use that for communicating. We decided that it would be fine and enough to work remotely, so no meet-ups were arranged. Off we went then.

--------------------

#### Retrospective for the 1st sprint:

We arranged a retrospective for the first sprint for 10 minutes before the second client meeting.
We did the retrospective in the style (or something like that at least) of [Start, Stop, Continue, More of, Less of Wheel](http://retrospectivewiki.org/index.php?title=Start,_Stop,_Continue,_More_of,_Less_of_Wheel).

Things we came up with:

**Start:**
- At the first week we didn't do any validations (for example check for numbers), so we should probably check that.
- We did write tests, but we wrote them quite a bit later after having done a feature, so we should start doing them around the same time as coding features.
- The same goes for comments. Write them at the same time.

**Continue:**
- Communicating. Overall it was pretty good.

**More of:**
- Communicating. While it was overall fairly good, people didn't really communicate optimally when they started to work on a certain feature. We managed to avoid any clashes (that two people would've started to work on the same thing)regarding that, but it's certainly something that could've been done better. So more communicating still and more clearly telling what people start to work on.
- Estimating story points. We kind of did it, but we did it at a pretty late point in the sprint. That was pretty much of no use obviously. Putting some more effort to it and doing it earlier could be good.

In general we were pretty happy with what we had managed to do. We might've used a bit more time than what the goal (defined by the teacher responsible for the course) was - only about 4 hours per person per sprint - but with the first sprint there was a lot of setting up and such to do, so it was fine. People getting familiar with Spring again took some time too.

One thing that kind of sucked were the easyB acceptance tests and their usage with Travis. It caused a bit of headache trying to get it working nicely with Spring Boot. The last release of EasyB Maven Plugin was about 5 years ago so no wonder really. But oh well, we got it to work in the end with some tricks.

There was also a bit of pain with how the inheritance works with Spring MVC. There wasn't any obvious, simple way to get the references to the controller methods as instances of their correct subclass nicely, so at least for now the solution was a bit messy one: multiple controller methods and repositories to get the different types of references. Views we managed pretty nicely though, having to create only one for all kind of references as it should be, and without having it contain the info on every kind of reference specifically (for example with one div containing fields for books, another div containing fields for manuals, etc etc). The solution to that was a fairly simple one: each subclass (type) of Reference has its field names as strings, and there's a method to get the field's value by the field's name. This way it's simple to get the fields of each type of reference to the views.

#### Client meeting #2

Everything went well. We had managed to get all of the user stories of the first sprint done and all the required documentation related stuff. We had also written quite extensive tests for everything. The client was happy. We were happy. 

For the next sprint the client asked us to make it possible for users to export the references in a reference list to a Bibtex file. Other than that there was a couple of smaller stories to do (being able to see the reference lists created and being able to add a reference the type of inproceedings). If we had enough extra time, we were to make it possible for users to add optional fields for references. For now we hadn't really done that.

The client also asked us to see if we can implement something for seeing the code coverage.

----------------------------

#### Retrospective for the 2nd sprint:

We didn't really have much to say other than that the communication worked a lot better this time so continue doing it the same way. We had also written tests around the same time as coding features and we had also added comments.

#### Client meeting #3

Mostly everything went well. That is, at the client meeting we realized the database at the moment wasn't persistent. When setting up the project at the beginning, it was forgotten to set the project to use Heroku's postgreSQL database in production so it used the default H2 in-memory database. Oh well, no problem, we'd configure that properly in the next sprint.

One of us had been sick during the previous sprint and still at the time of the client meeting, but we got everything including the extras (optional fields for references) done regardless of that. We also implemented Bootstrap to make the app look a bit nicer.

For the next sprint the client gave us some miscellaneous stuff to do, such as being able to delete, edit and view single references. The client also asked us to format scandinavian letters properly in the Bibtex file, since that was something we didn't do yet with the library we used for the job.

----------------------------

#### Retrospective for the 3rd sprint:

Everything worked well and we were very satisfied again. We had also managed to do a major refactor making it possible to handle the reference creation, editing and removing with only one controller method for each type of HTTP request irrelevant of the reference's correct type, instead of having to continue creating methods for each type of reference and for each HTTP request separately. It's still not the prettiest solution in the sense that now any time a new reference subclass is added, the information on that reference's type has to be added to at least a couple of places. But it's still a whole lot better than the first solution, making it possible to add new reference subclasses without having to create new controller methods for their different functions. It reduces the copy paste code a lot!

The solution was basically just to take all the references to the controller methods as instances of the Reference superclass, and then, since the instance now (due to a previous addition) had its type as an instance variable, create a new reference of the correct subclass (defined by the type variable). It's a shame this solution wasn't realized earlier, but done was done, and it's good that we got it fixed. This refactoring happened after we noticed that making references editable and removable would've increased the amount of boilerplate code a lot, making the seemingly easy and short tasks more complicated due to refactoring we had to make before working on the actual task.

#### Client meeting #4

This was to be our last client meeting, with one more sprint to remain. The last sprint would end in a demo in which each team shows what they've done during their mini project.

The client was very happy about how we had managed to do almost every story assigned over the various sprints so far. For this client meeting we missed one single story, but otherwise we got everything done, with pretty much everything also extensively tested.

At this point the stuff left in our product backlog was mostly things related to registering and being able to log in and out. We discussed this with the client and we agreed that maybe it's best to not do that, as it might take some time to fix up everything (for example, tying lists and references to users so they don't get deleted if one person removes them, etc etc). It's not that big a job really (though certainly a bit bigger than in Rails for example), but for this starting week we also had to reserve some time for possible pull requests (related to another assignment in the course), so we thought that it's better to do something else. So with the client we had an idea to make searching of the references possible. We also had a couple of smaller features to do still – setting the reference Bibtex key to be unique and making reference lists editable and removable.

----------------------------
#### The last sprint

We didn't really have a proper retrospective for the last sprint since we were busy preparing for the final demo, but anyway, we got everything done again. Well, apart from tests for the javascript functions (searching references at the references page and on the reference list page on the selection dropdown), but those were tested manually quite extensively. 

Regarding the story about being able to search for the references, we had a slight disagreement on what the client had meant. One person thought the idea was to make them searchable on a reference list's page to make it easier to add references to the list if there are a lot of references in the database, while another thought the idea was to make them searchable on the page of all the references to be able to look up if a given reference is already in the database. Well, we ended up doing both then. For the first one there was a jQuery plugin which made it really simple (makes the select element searchable), and for the second one we looped through the references with AngularJS and filtered the shown references by text input given by the user. Doing this broke some tests due to Selenium not understanding the Javascript by default, and there was unfortunately no time to fix that anymore so a couple of tests were commented out. They were tested manually to make sure the references page still worked properly. The search ability for the references being both on the references page and on a single reference list's page is pretty cool and works really nicely.

----------------------------

#### Project successes and shortcomings

What went well
- Despite most of the team being inexperienced with Spring Boot, we managed to create a working application during the first week and consistently improve it until the end.
- Good communication with team members. Apart from one case, there were no conflicts with two team members starting to work on the same feature at the same time.
- Very good test coverage. Every feature was bundled with unit tests before being pushed into production, making later refactoring very easy to test confidently.
- Good code quality. Code was readable, well commented where needed, and pull requests and commits were named clearly. It was easy to start working on any feature even if there was no prior experience about that feature or its implementation.
- Team spirit and team work in general. Team members supported and encouraged each other, and team members stepped up to do any things they saw were still missing when needed.

What could've been done better
- Spring Boot framework had issues with tests not running transactionally out-of-the-box and easyB tests requiring a hack to work with the test suite and Travis. Making both of these work took a lot of trial and error to implement and ended up wasting a lot of time better spent working on the actual application. Doing more research before choosing a web framework could have probably avoided this issue.
- Although the combination of having the user stories in the project's wiki in Github and then telling on Discord chat what you are starting to do worked most of the time, at one time two team members started working on the same task because the first team member didn't notice a message on the chat. Using something like Trello could have been a good choice instead of the Github wiki, so you could easily see what tasks and stories have been started.
- Having at least a little bit of programming together in the same space might've been good. Working remotely worked mostly really well, but some pair programming might've good especially for the one person who was mostly unfamiliar with Web server programming from before. Speaking of that, maybe there could've been just slightly more discussion at the start whether or not it's a fair choice to go with a Web app, though overall it still was probably a good choice (considering the client's original vision of having the app work anywhere, and this being an excellent opportunity to get more practice in Web techniques).

----------------------------

#### Course feedback

What we learned
- Working on a software project in a team. Lectures about Scrum and course tasks about Git both helped with this.
- Reading and understanding code written by somebody else than yourself.
- Importance of refactoring often

What we would've wanted to learn
- We felt that the mini project was very good at teaching various concepts of agile software development, and that felt plenty enough, so we don't have really anything to say here.

What felt pointless
- EasyB tests. They did give a nice report about the stories, but that didn't feel important enough to justify the longer time to write them (due to debugging being a lot harder and IDE support in general not being as good as to normal Selenium tests) and the time spent to get them working properly. For the purpose of learning the concept of story acceptance tests, it might've been enough to have some of them for the first week done and just leave it at that.