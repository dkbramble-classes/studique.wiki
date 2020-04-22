## Abstract

Studique is a proof-of-concept application whose goal is to provide a common space for any type of question related to a college campus and its activities. It condenses the location where information can be found while providing a space where both simple and complex needs can be addressed. Students can ask or search and respond to any question asked by their peers. Studique was built using React to provide a smooth frontend user experience while providing the ability to integrate with a Google Firebase backend. The Firebase Realtime Database stores each question card and all its associated metadata, and Firebase Authentication tracks login states of current users and handles the majority of user creation.

## Introduction

Anyone is able to interact with Studique. Prospecting students or curious parents are able to search and view any question that was asked on that campus’ deployment of Studique. This allows free access to information, but only a student or faculty with a valid school email will be able to create a profile and interact with the question cards. Students can search for questions based on keywords and can create a question if one doesn’t currently exist. When a student creates a question, they can access it easily by visiting their profile page which provides a display name, profile picture, and a list of questions they have asked. 

All of a student’s user information and question state is stored and managed in Google’s Firebase. Firebase Authentication handles user creation, authentication, and tracks the login state of each accessing user. As users interact with and create questions, the realtime database stores metadata about each user for associated question cards. Each question card is sent dynamically via a Firebase Function to a third party full-text search software called Algolia. When a user searches for a question or returns to their profile, each question card in Algolia is pulled and sorted by the specified parameters. This workflow can be visualized in the following diagram (Figure 1).

<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Final%20Report/pic1.jpg" border="10">
</kbd>

_Figure 1: System organization of the Studique application_

## Studique

### Front End Application

The front end components were designed in React. React was chosen because it’s currently one of the most popular front end languages and reportedly has a shorter ramp-up time than Angular. It’s designed as a single page app with the application pulling in various other pages as components and the navigation bar. React Routing Dom handles the routing of the application and database hooks are used to retrieve data. We pass data as needed into various components to display the information. React’s native state is used to keep track of state and state changes.

### UI Design

We had initially not put a lot of thought into the UI design when coming up with components and ideas, but a couple of us were eager to create some designs once we started assigning front end components. 

The mocks from the feasibility study helped a lot to provide ideas and discussion points for how pages or components should look. When we were assigned components, we would do some additional research for how those types of components looked on other websites and make our own examples from there. For instance, the question cards were based off of looking at posts on Facebook, then looking at Tweets and Reddit posts. They were ultimately designed similar to Reddit posts after some diagrams and drawings that we discussed during various weekly meetings.

React is set up to create multiple different components and pass only the information necessary from one component to the next. With this in mind, it was much easier to break up work and assign different components to different people each sprint. Examples of broken up components would be the AlgoliaSearch component that returns multiple question card components in the view of a scrollable list on a page, the navbar is its own component within the application, and the sign in and sign out pop ups are also their own components. We separated these from pages within our application. Pages included the front page, the question form page and profile page. Below are some examples of the designs we created:


<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Final%20Report/pic2.png" border="10">
</kbd>

_Figure 2: Front page design_

<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Final%20Report/pic3.png" border="10">
</kbd>

_Figure 3: Results page design_

As for the color theme, we took a free theme from startbootstrap.com and based our colors and fonts off of this Grayscale design. Then, with each added page, we made sure to use the same colors and fonts to make the website look consistent. 

### Search Functionality

One of Studique’s core functions was the ability to search for existing questions and answers. Because searching is something that users would be doing frequently on the site, we wanted to ensure we had accurate and useful search functionality. Due to time constraints, we decided on using the third-party service Algolia to provide robust full-text search functionality so that we could focus on providing a quality user experience.

Algolia is a separate database that syncs with Firebase to improve accurate and responsive search results (see Figure 1). Algolia provides extensive features such as dynamic sorting, ranking, relevance optimizations, and modifiable searchable attributes that allow for customization and easy integration with Studique. Algolia’s InstantSearch functionality is used whenever a search query is passed to the results page. A user can search through the search bar on the home screen or on the navbar. The search term is passed to the Algolia database, which then returns results based on our configurations and the data that it syncs with Firebase. 

Based on our experience, Algolia’s results have been consistently accurate and we have never had an issue with response times. We have not tested the limits of the service due to needing significantly more data, but it is built for integration with production-level applications such as Twitch and Slack so we do not foresee any issues with performance. As for security, no authentication data is synced with Algolia and the only data that is stored in its database is the data that can be publicly queried within the website.

### Database Implementation

A central aspect of having students ask questions is having a container to store those questions. Google’s Firebase provides a realtime database to store nested metadata for each question card. The Firebase SDK provides a Node.js interface that communicates with the Firebase database that’s specified in a configuration data structure. 

Firebase Realtime Database is similar to a Python dictionary. It allows for a nested data structure of different data types based on a given key. The following figure is a sample visual representation of one of the question cards:

<img width="600" height="432" src="https://github.com/dkbramble/studique/blob/wiki-assets/Final%20Report/pic4.png" border="5">

_Figure 4: Firebase Database representation of a single card_

Each question card key is randomly generated and completely unique. Each nested key is specified based on question card creation or updates within the application. Various user fields, like “uid” and “UserPhoto”, are used to store local user data instead of accessing the user’s Firebase user object for added security. The title, body, and tags keys are all based on user input upon creation of the question card. The creation date is used for sorting, and comments are updated when uploaded by another user. Lastly, a list of users in the upvote and downvote fields are created to ensure the same user can vote multiple times on the same question, which helps make sorting by rating more reliable.

Upon question card creation or update, a Firebase Function automatically forwards the card to Algolia. This allows for near real-time synchronization for sorting, as described in the section above. Only necessary fields for sorting are sent to Algolia, both for data privacy and performance cost. The function also only sends the updated card, it doesn’t have to resend the entire database upon every change. 

### User Management

User creation and authentication are both handled through Firebase. Firebase SDK has an authenticator tool that automatically handles secure authentication, which is difficult to build from the ground up. Firebase also handles user states, so the application can track those who are still logged in vs. those who are accessing information without a signup. This allows us to set restrictions on viewing and access permissions for the question cards. The Firebase user object also contains user metadata, such as display name, or profile picture link. The user's metadata is easily accessible and can be modified within the program to provide features like updating profile picture or display name. 

### Profile Page and Management

The profile page was created to be a central point for users to locate and edit their personal information as well as view any questions they may have asked on the platform.  Users will be able to upload a profile picture to Studique.  In the background, the picture will be stored in Google Firebase and compressed into a smaller form factor using a proprietary Firebase Function.  In order to display the questions that a user has asked, the question list React component is called and filtered using the user's ID.  In the future, the profile page could allow users to delete questions they accidentally create, have a bio, and specify question tags that they would be interested in following and answering.

### Repository Organization and Management

The main code repository is in a public GitHub repository. As for Github management, we struggled to communicate about our pull requests diligently the first few weeks. It improved until the middle of the semester when we decided that anyone who came across the pull request and approved it would also be in charge of merging the branch. 

In regards to the repository organization, we had originally planned to organize the repository under folders by component. However, after the first few weeks, a couple of us naturally began organizing it by the type of file and we decided if that was more natural, then we made it a task to change them all over and switched to this way of organization. This worked well for the duration of the semester. Figure 5 shows how the code is organized.


<img width="600" height="432" src="https://github.com/dkbramble/studique/blob/wiki-assets/Final%20Report/pic5.png" border="10">

_Figure 5: Code repository tree_

## Software Engineering Code of Ethics and Professional Practice

### Principle 2: Client and employer

**2.02.** Not knowingly use software that is obtained or retained either illegally or unethically.

Most of the software that we used during the creation of Studique was free for commercial use. We did enable billing for an upgraded version of Firebase in order to use some Firebase Functions, but every piece of software we used was obtained legally and ethically.

### Principle 3: Product

**3.02.** Ensure proper and achievable goals and objectives for any project on which they work or propose.

At the beginning of the project, our team planned out exactly what our minimum viable product would be as well as the stretch goals we would like to accomplish. Our feasibility report, frequent sprint meetings, and detailed Zenhub tickets ensured that goals were clearly defined and achievable throughout the project.

**3.05.** Ensure that an appropriate method is used for any project on which they work or propose to work.

During the creation of our project, we decided on a Scrum software development methodology as well as GitFlow for branch management and code review. Through these methods, we ensured that our collaboration would go smoothly and would be similar to the industry standard.

### Principle 4: Judgement

**4.01.** Temper all technical judgments by the need to support and maintain human values.

To help maintain human values such as privacy, we allowed users the option to change their display name and picture. In addition, users’ account information is properly protected through the use of Firebase Authentication.

### Principle 5: Management

**5.12.** Not punish anyone for expressing ethical concerns about a project.

While there were not many ethical concerns that surrounded our project, our team was very open to input from the other team members and was focused on handling all used software ethically. 

### Principle 7: Colleagues

**7.04.** Review the work of others in an objective, candid, and properly-documented way.

We used the GitFlow branching as well as ZenHub to track and review the progress made by others. By each code commit requiring at least one review, we ensured that any concerns found during the review process would be objective and properly documented on GitHub.

**7.05.** Give a fair hearing to the opinions, concerns, or complaints of a colleague.

Through weekly sprint meetings, frequent communication, and a welcoming mentality, we ensured that each person would have the opportunity to voice any opinions or concerns of a colleague. In addition, the several peer reviews we filled out over the course of the semester provided the means to speak anonymously about a colleague in case there was an issue.

### Principle 8: Self

**8.01.** Further their knowledge of developments in the analysis, specification, design, development, maintenance, and testing of software and related documents, together with the management of the development process.

We furthered our knowledge on several aspects of the software development process through learning to test code with Jest and the React Testing Library,  prototyping through wireframes, development through GitFlow branch management, and analysis and specification through ZenHub and Scrum. Many of these were brand new experiences for us and were a learning opportunity over the course of the semester.

## Areas of Technical Growth

### Luke

Starting Studique, I had no prior web development experience besides minor exposure to Node.js. Due to my lack of experience, joining this team to develop a ground-up web application seemed daunting but exciting. Over the course of this project, I was exposed to various components of Firebase. I primarily focused on handling backend integration - managing Firebase data and supplying information for the pages to display. The Firebase SDK is fairly well documented and I was able to learn the functions and structure for Firebase Storage, Authentication, Database, and Hosting. 

Also, through providing information for the others on the frontend, I became more familiar with React. Specifically, React Hooks became a necessary tool to help control the flow of information to and from each page that I became very familiar with through Dane’s implementation. I didn’t work much with the direct visual application besides minor adjustments, but even working the backend I was able to gain valuable web application experience through working with an incredible team. 

### Dane

Going into this project, I had very little experience with React, Firebase, and web development as a whole. I did have some light experience with JavaScript, but very little experience with other JavaScript frameworks. I was excited for the opportunity to learn about React and to gain more experience with agile development. While I did have some experience with Scrum and GitFlow, this was my first time using them on a project that I was on from the beginning of its lifespan. 

Through my work on this project, I was able to gain valuable experience with React, Jest, and web development. I enjoyed front end development more than I expected to, which is good since I may be doing more of it at my job in the future.  I was also responsible for managing most of the Sprint reporting tasks and ticket creation. Through this, I believe that I have improved my technical writing skills and have a deeper understanding of the work that project managers and other similar roles perform.

### Jesse

At the beginning of this project, I had minimal experience using React.  However, I did have experience with Javascript and other Javascript frameworks such as VueJS.  It was great learning the process of collaborating and working with this group.  Each member had great input on the direction of the project and through good discussion was able to come up with the best solution for any problem we had when building Studique.  Throughout this project I was pushed to improve my communication skills and my code review skills.  By working on this project I have gained relevant experience that I am excited to take into my career.

### Kelly

I was very excited to learn about React because I work as a web developer in an Angular application and always wanted to compare the two, so this sounded like a great opportunity. Taking this class in tandem with my web application elective, I learned a lot about web development during this semester. Specifically from this project, I finally understood how a single page app functioned and gained a lot of experience with understanding state. State management in Angular isn’t as obvious to me because it uses two-way data binding, but I started to understand it more in React than I did before. I also understood routing more and realized that I’ve been taking Angular’s conditional rendering for granted!

I also did not have exposure to this GitFlow work style before, but I rather liked it. In my internship, we create release branches off of the master branch to make releases, but I actually prefer this style because one branch is basically like a release branch. Nor did I have exposure to managing the code repository by file type and now I think if I encounter this, it will feel less foreign to me!

Working with the team as we sectioned off in specialty was also like a small scale version of working at a larger company. We could rely on each other and work with each other when we were working on a project and I think this was a mirror of what a smaller startup-type company might look like. I liked that a lot because we all had rapport with each other. This was certainly a valuable experience.

## Teamwork Reflection

Our team had weekly meetings that were often done on an as-needed basis. Since Studique was a startup application, any design decisions were done as a team instead of with a client or sponsor. We had bi-weekly check-ins with our instructor to ensure our project was on task and had proper direction. Our team was often flexible, sometimes doing pair programming on issues that overlapped primary features. There was never a time someone wasn’t available to help another within a day or two. Our SMS group chat and slack channel allowed us to be in communication when needed. Dane worked primarily on state management, page linking, and sorting. Jesse focused on user-centered UI elements, including sign-in and sign-up popups and profile pictures. Kelly created the question cards and result page UI elements. Luke managed the backend information forwarding and Firebase integration. 

## Conclusion

Overall, we accomplished a great deal while gaining new and valuable experiences in the process. Utilizing Google Firebase and Algolia, we were able to develop an effective and visually appealing web application that functioned very well considering the time that we had to work on it. While we all started out with minimal experience with React and web development, we still developed a product that we are proud of. All of us worked well as a team despite not working together before on a project this size and are happy with the semester as a whole.

### Major Challenges Encountered

The most challenging issue we had to overcome was our overall lack of initial knowledge on React, web development, and the databases Firebase and Algolia. While we did preliminary research beforehand for the feasibility report, there were many unexpected learning opportunities that we had to adapt to. This included obstacles such as syncing Firebase and Algolia, state management, image storage, and asynchronous components. None of these obstacles blocked us completely, however, and we were able to gain valuable experiences during the process of overcoming them.

The other challenge we had to overcome was the estimation and distribution of work. This was especially challenging due to our lack of knowledge as mentioned above, which forced us to communicate frequently with each other on our progress so we could shift priorities if needed. In hindsight, we believe that we did a good job of this, as most of our burndown charts except for one particularly challenging week showed a good balance of work that was manageable but not too little.

### Keys to Success

Our team feels that GVSU prepared us well for this capstone project, as the curriculum encourages quick learning as well as agile development and repository development. We think that the major key to our success was our communication. We talked frequently via SMS, had weekly meetings either in person or through Google Hangouts, and would often ask each other for help on problems. This helped us gain a better understanding of what needed to be accomplished on the project. It also allowed us to help out where needed or shift workloads if someone was having a busier than normal week. Since we did not have a sponsor, we also appreciated our meetings with Professor Engelsma where he gave us valuable feedback and steered us in the right direction when needed.

### Future Work

We are not currently planning on continuing or supporting Studique beyond this semester. However, we do have many ideas for possible additions and further work that could improve the overall user experience and functionality if we did decide to grow the product in the future. Some additions that would improve Studique would be adding pictures to questions and comments, more searching and filtering options, user ranking and popularity, classroom specific questions, and more control over question management for professors. Depending on our ambition with features, we might also want to switch state management from React Hooks to Redux to better manage the complexities of a production-level application. These are just some potential features that we thought of, and many of them would need to be implemented before we would be able to confidently release Studique as a full-fledged commercial product.
