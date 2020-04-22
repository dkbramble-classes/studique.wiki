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


### UI Design

<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Final%20Report/pic2.png" border="10">
</kbd>

_Figure 2: Front page design_

<kbd>
<img src="https://github.com/dkbramble/studique/blob/wiki-assets/Final%20Report/pic3.png" border="10">
</kbd>

_Figure 3: Results page design_
### Search Functionality

### Front End Application

### Database Implementation

<img width="600" height="432" src="https://github.com/dkbramble/studique/blob/wiki-assets/Final%20Report/pic4.png" border="5">


_Figure 4: Firebase Database representation of a single card_

### Front End Application

### User Management

### Front End Application

### Profile Page and Management

### Repository Organization and Management

<img width="600" height="432" src="https://github.com/dkbramble/studique/blob/wiki-assets/Final%20Report/pic5.png" border="10">

_Figure 5: Code repository tree_

## Software Engineering Code of Ethics and Professional Practice

## Areas of Technical Growth

## Teamwork Reflection

## Conclusion

### Major Challenges Encountered

### Keys to Success

### Future Work
