# Sprint 1 Report
Prepared By: Luke Bassett, Dane Bramble, Jesse David, Kelly Hancox
## Intended Progress

Team Studique’s first sprint started off this first sprint by creating the groundwork for the back end and working on the front and sign up pages. 

For Luke, the goal of this sprint was to provide a base structure for the firebase environment and initial Webhooks. This included creating initial test data in the Firebase database, creating test functions in the Firebase console and testing output from those functions in the application. 

Dane’s goal of the sprint was to create the initial home page with some basic functionality and to learn and implement Algolia to determine if it was something that was easily applicable to the project.

Jesse spent this sprint working on the sign in and sign up pages.  He made them both dynamic components that will be able to be used as pop-ups throughout Studique later on in the project.

Kelly’s plan for this sprint was to integrate the official styles for the project and make all of the initial placeholder pages.

## Progress Reflection

Luke is so far enjoying the project and working with the members of his team. The project didn’t hit any major bumps in development through architecture restrictions or Firebase related issues that haven’t been a short fix. Every member of the team has been flexible with their schedules and workloads of the project while staying in continuous communication about progress for their current ticket. The team has been able to improve their technical expertise on web development, as Luke specifically hasn’t had any experience with Javascript, Firebase, or React. The team has been able to put together a framework for the frontpage, sign-up, and sign-in pages as well as create a foundational backend through the setup of the Firebase deployment CI and basic Firebase functions. 

Dane believes that the team has done a great job of completing the tasks assigned to them, and thinks that the team communicates well with each other. They have had to learn some lessons about agreeing on universal development processes such as using npm or yarn to start-up projects, but otherwise, they had a good start to the project. So far in the project, they have limited search functionality working, the Firebase database set up, a more concrete idea for the visual design, and some drafts for the home and sign up pages.

Jesse is proud of all of the work that has been accomplished by this team throughout sprint one.  The amount of collaboration and communication was effective and each team member has brought a unique perspective to this project.  The largest lesson Jesse has learned is to break his large tickets into smaller ones to better reflect the progress that he is making throughout the sprint.  The initial page of this project has been created as well as sign up and sign in components for those two pages.  Dane achieved limited search functionality by using Algolia and Luke made beneficial progress with the Firebase database.

In Kelly’s perspective, she feels something that went particularly well was that the team finished what they had set out to do. Thus far, many of the lessons that have been learned have been technical skills. The team is quickly getting up to speed with running npm and VS code. There is still work to be done with the .gitignore file. Echoing what her team members mentioned, the team has made a good dent in the beginning work of the UI and the database. The team will begin to connect those two components in the second sprint and then plan to integrate the search function in the third sprint.


## Problems Encountered

For Luke, a few of the Firebase features were hard to create a foundation to implement. Many Firebase features contain decent documentation that helps to set up and run Node.js code. However, some of the initialized project files contained nuances that the documentation didn’t explain. All of these were able to be solved through enough searching on the internet, but it was a challenge to link aspects of the project to Firebase. Despite this, the goals for the sprint were still completed to provide a baseline connection to Firebase and figure out any set-up bugs before large feature development.

The only technical challenges encountered for Dane were learning about the possible features that Algolia provides as well as learning about node, npm, and react in general. Having gained some experience with these issues, Dane does not foresee any substantial changes made to effort estimation. This is because Algolia should provide any features the team might need with searching, and the other challenges have been dealt with through the set up of the project.

Jesse struggled at getting his styling files to work with his React JS components.  He attempted to use the global styling file that the team had agreed to use but that file did not have all of the stylings he needed so he attempted to fix it using another style file specific to that component.  Because of this, Jesse’s work took him all the way up until the end of the sprint.  However, now that he has learned how to properly use his styling sheets he does not expect this issue to impact his effort estimation. 

Kelly finished what she was supposed to do fairly quickly, but also inadvertently messed up the node modules when she added them in the .gitignore. This is still an existing problem that has been impacting each team member, but is expected to be resolved upon the next meeting. 

As for estimation, Kelly’s stories this sprint were fairly light, so next sprint’s stories were given more attention and Kelly will be working on a couple of meatier stories. This will also aid in the effort to frontload the project.

Something Kelly believes she could have done a better job with this sprint was looking at other people’s pull requests and moving her Zenhub cards at the right times to have a more accurate burndown chart. 

## Projected Progress

Luke thought the balance of the project with his other classes and responsibilities was a busy but doable schedule. The velocity for this next sprint will remain largely the same. The tasks assigned were well estimated within the team’s current capabilities to commit time to the project. 

The velocity will remain close to the same for Dane, as he wants to maintain a decently large workload that is also manageable with his other classes. Based on the team’s planning for their future sprints, Dane believes that if they are able to maintain their current velocity then they should be able to produce a well-developed product on time.

Since the team decided to front-load as much of the work on the project as possible, Jesse’s first sprint went as expected.  There was a lot of work but he found it all manageable.  Each team member did a great job in completing all of their parts and Jesse expects everyone's velocity to stay the same for the time being.  For the next sprint, the page Jesse will be working is much larger than on the last sprint but much of what he learned over the last two weeks can be reapplied over this next sprint.

For Kelly, the velocity will remain the same. The team is trying to frontload the work, so everyone will be going into the next sprint full force. Kelly thinks that the tasks she picked up for the next sprint for routing and creating question cards will be more work than the last sprint even though they are estimated at the same points. This is expected to be a good move because her work last sprint was lighter than anticipated. The team also expects this sprint to help set them up for the rest of the sprints.

## Update of Burndown Chart 

<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Sprint%201/burndown.png" border="1">
</kbd>


While Team Studique wasn’t as close to the ideal as they’d like, other outside events prevented the team from finishing tickets as fast as they’d prefer. They also were not on top of closing tickets out as soon as the issues were completed, so this may not be reflected accurately in the burndown chart. Despite these issues, they were still able to finish all of the tickets on time. In the future, they will try to complete issues in a more timely manner and will close the tickets out as soon as they are complete. Team Studique will also try to split the tickets into smaller sizes so that they aren’t all being completed at the last second.

Issues Modified For Sprint 2
* Page Routing
* Complete Home Page
* Base Creation of Question Card
* Initialize hooks for search-based  queries

These tickets were given more detail and estimation points for the sprint.

Issues Created For Sprint 2

Issues were smaller in size this time in order to be more manageable, but involve work on:
* Navbar Components
* Firebase User Data
* Base Creation of Profile Page

## Teamwork Reflections

The communication and work effort of the team has been wonderful for Luke. Despite birthdays, job decisions, and taking time for family each of his team members has been able to do their part of the project and he believes there is a good foundation of trust between the team. Now that Sprint 1 and a large amount of research is done, Luke would like to see the burndown chart closer to the ideal trajectory on future sprints.

Dane believes that Gitflow and general team communication is going well, and as the team is working together to bring up and solve problems. So far there aren't any areas that the team needs to improve in, although that may change in the coming weeks.

Each team member has a very busy schedule for this semester and each member handled this sprint well. By finding ways to break tickets into smaller ones, Jesse believes that the burndown chart will show a much more accurate representation of the teams work throughout the next sprint.

For Kelly, it seems that the team’s Gitflow is working. Kelly believes that the team could have had more communication over merging pull requests over the week, but the team spoke about that on Wednesday. Otherwise, Kelly believes that the teamwork dynamic has been going well. The team was also asked to move out of their meeting space this week, so the team was able to work that out with another group. 

## Conclusion

Overall, the team finished the following items: a UI draft of the sign-up page, the front page, and the login page. They initialized the database and created continuous integration with the firebase server. They also established some uniform styles and created base files for future pages. During the second week of the sprint, they also planned out a rough idea of their future three sprints to get to a minimum viable product, so they are just getting started, but seem to be on track for now.  They are confident in their ability to develop this website and do not currently foresee any major issues in the future that would prevent them from reaching their goal.
