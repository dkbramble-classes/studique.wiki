## Team Studique
Luke Bassett, Dane Bramble, Jesse David, Kelly Hancox

## Overview
Team Studique is building an intuitive, feature-rich web application that allows students and teachers to ask questions and post answers. By utilizing the React framework and Google Firebase, we can give users a powerful tool for finding answers to campus-related questions quickly and reliably.

## Languages
The core of Studique will be written in the React JavaScript framework. React will be used to build the front end view as well as handle base interactions and routing. Javascript libraries such as JQuery may be used to handle simple user interactions such as hiding posts or simple sorting. Additional Node.js code will be used for hooks that will link the React front end with the Firebase database.

## Frameworks, Libraries, and APIs
For this project, the entire backend will be managed using Google Firebase.  By choosing this we will have many tools at our fingertips without having to worry about programming our own API or authentication system. Using React JS will give the group experience with a very popular javascript framework while also ensuring that there is plenty of documentation for us to go through when we get stuck. We are also using the Algolia API to provide full-text search engine functionality so users can find answers quickly and easily. We chose Algolia due to its functionality with Google Firebase.

## Code Repository Organization
The code for this project will be hosted on a public GitHub repository. The node modules and frontend React code will be held here. There are two common file structures for React, grouping by feature and grouping by filetype. We decided to group by feature within the src folder and a picture of the beginning of our workspace is below (Figure 1).

<img width="293" height="696" src="https://github.com/dkbramble/studique/blob/wiki-assets/Feasibility%20Study/File-tree.png">

_Figure 1: Project Tree Structure_

## Preliminary Database Structure
The database will rely on two main tables: users and questions. The users table will track various information and permissions. The questions table will host data for the questions, corresponding comments, user interactions, and other metadata. The questions table will rely on a sub-table that will store details regarding the comments/answers of other users. The questions table will also rely on the users table to track the UserID of the individuals who asked/answered questions. 

_UserProfiles(UserID, Username, Email, Bio, Permissions)_

_QuestionDetails(Question ID, Question Text, UserID, Username, (CommentDetails(Comment ID, Question ID, Comment Text, User ID)), “Like” Count, Tags)_

## System Organization
The overall system organization of Studique is rather simple, with the complexities coming from the execution and design of the front end experience. A user (either a student or faculty) will use a computer to interact with the React front end. Google Firebase will act as both the database and server for the project and will work with the React front end and the Node.js webhooks to handle routing and data management (Figure 2).

<kbd>
[[https://github.com/dkbramble/studique/blob/wiki-assets/Feasibility%20Study/Sys-Org.png]]
</kbd>

_Figure 2: System Organization of Studique_

## Non-Trivial Requirements
### Web Application Front End
**Front Page**

Just like Stack Overflow, we want to encourage users to first look for questions that have already been asked instead of duplicating questions. For this reason, we want to create a Google-like front page for students and professors to access the website.
<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Feasibility%20Study/wireframe1.png" border="10">
</kbd>

_Figure 3: Front Page Wireframe_

**Question List/ Home screen**

After students search for a question or a keyword, they can arrive at one of two outcomes below. The first is if they find questions, then they will be presented with the questions in a list format, without the answers or responses available on them. At the end of the screen is the Ask A Question button. 

The second outcome is that no questions are found through the search and the users are simply given the option to ask a new one.

<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Feasibility%20Study/wireframe2.png" border="1">
</kbd>

_Figure 4: Question List Wireframe_

<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Feasibility%20Study/wireframe3.png" border="1">
</kbd>

_Figure 5: No Question Found Wireframe_

**Ask a Question**

The Ask a Question card expands into something like creating a Facebook post where users can tag classes and other tags onto the question and submit it. 

<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Feasibility%20Study/wireframe4.png" border="1">
</kbd>

_Figure 6: Ask a Question Wireframe_

**Question Card**

The question card expands when either the “Respond” or “+2 answers” links are clicked. It will expand so the user can see any answers and add to the answers with a response.

<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Feasibility%20Study/wireframe5.png" border="1">
</kbd>

_Figure 7: Question Card Wireframe_

**Profile page**

The profile page will simply show statistics for the user. As a stretch goal, it will include the questions that this user has asked. 

<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Feasibility%20Study/wireframe6.png" border="1">
</kbd>

_Figure 8: Profile Page Wireframe_

**Login/Sign up page**

For many institutions, the login page will actually be the school’s login page. However, for this prototype, we are creating a simple login and sign up screen to add users to the database. 

<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Feasibility%20Study/wireframe7.png" border="1">
</kbd>

_Figure 9: Log In Wireframe_

<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Feasibility%20Study/wireframe8.png" border="1">
</kbd>

_Figure 9: Sign Up Wireframe_

### User Creation / Authentication
Built-in Firebase features for user creation, validation, and authentication will be used to manage new and returning users. Studique aims to provide a space in which users from the same universities can interact, which require user management that Firebase natively provides. Firebase also provides options for logging in using Google and social media accounts, which can be used for ease and for organizing individual university spaces. A filter will be placed so that only emails that belong to the university can create an account and interact with the student body and faculty.

### Firebase Compatibility
The primary features we require from Firebase are the use of its hosting services and database integration. The built-in database system will allow us to store user and question card information based on User ID created during authentication. Hooks will be used to retrieve and potentially manipulate data from the database before forwarding to the frontend application, which will be hosted also using Firebase. 

### Search Functions
One of the core requirements of this application is to allow a user to search for answers. For the sake of time, we decided to use the free pricing plan for Algolia due to its guaranteed functionality with Google Firebase. If our needs grow beyond the features provided by Algolia, then we will move to Apache Solr for our search solution.

## Division of Labor
In its simplest form, the front end code will mainly be worked on by Dane, Kelly, and Jesse, while the backend/database related programming will be done by Luke. More specifically, Dane will spend most of his time working on implementing a search feature that will allow students and professors to search for questions.  When he is not working on that, he will be helping Luke by writing hooks for the database and any additional front-end work that Kelly and Jesse do not get done.  Luke will spend most of his time focusing on good database design and query implementation.  He also will be working on utilizing other firebase features such as authentication within Studique.  Kelly will be focusing on frontend development.  To start, Kelly will be working on the front/main page of Studique as well as the question cards.  Jesse will also be working on frontend development and he will be starting his work with the login and sign up pages. Since none of us have worked with many of these tools/libraries before, there was no preference for how the work was divided among us.

## Work Policies
We will primarily be employing the use of a development branch in git during product creation. We will only use master as a release branch of sprint completion or production builds of Studique. The development branch is required to have a minimum of one collaborator to approve pull requests to the repository, though more can be specified if needed for larger commits. Group members are expected to create feature branches that will be merged into the development branches. The group will also use Visual Studio Code as our IDE and project environment for development. 

Integration will be done continuously as features are completed and tested. ZenHub issues will specify branch names that should be created for clarity of the workflow. As features are completed, pull requests will be created for continuous peer review. Additionally, a minimum of weekly meetings will be held with the group to discuss the progress and problems of the current sprint. 

## Test Plan
To ensure a high-quality web application both for our front-end and our database, we will be using unit, system tests, and user tests.  To implement unit and system tests, we will use Jest tests which is a form of javascript unit testing.  On top of this, we will all test different user scenarios as well as have random users interact with our application.

## Deliverables and Milestones
### Sprint 1
Creation of the Firebase Database.                                                                               

Continuous integration of Firebase Database with the GitHub repository.

Initialize base webhook to test data retrieval.

Re-create official HTML designs as templates for consistent visual design, create logo.

Create all placeholder pages.

Base creation of the login page.

Base creation of the sign-up page.

Create the basic search function without linking in initial data.

Create a rough draft of the home / main search bar.

### Sprint 2
**Our team expects the components of Sprint 2 to change as we progress through Sprint 1.**

Make all placeholder pages link to one another [routing].

Create the Question Card form.

Create and manage Firebase User Permission Table.

Initialize hooks for search-based queries.

Completion of the home page and search bar.

Create a rough draft of the profile page.
