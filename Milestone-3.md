<div align="center">
   <img src="https://i.imgur.com/YMPxU7F.png" width="150" />
   <p><b>Milestone 3</b></p>
   <p>Proposed level of achievement: <strong>Apollo 11</strong></p>
</div>

# Deployments
Front-end: https://github.com/cheehongw/functional_expressionism

Back-end: https://github.com/cheehongw/functional_expressionism-API

The prototype of the website can be found at: https://tinfood-dev.vercel.app

# System design
This section will describe how the overall system was designed, while the subsequent sections will outline the designs of each subcomponent in the system, their details and the rationales for structuring the system in the way it is designed.

## Front-end design
<img src="https://i.imgur.com/beQnhx2.jpg" />

### Landing page
There is no need for visitors to login to use our website, although there are extended features we intend to implement for logged in users.
Visitors can choose between the two features available.

We 
### Stall Information
This feature remains the core of our website. It provides the information visitors want when they visit the website.

1. **Locations Listing page**
    * List of locations in NUS

2. **Stall Listing page**
    * List of stalls at a particular location
    * Clicking on the stall will bring up a floating preview card of the stall
		* preview card shows stall information such as opening hours, price range, halal info etc.
		* click again to enter menu listing page

3. **Stall-front page**

   * Landing page associated with the stall 
	    * Display Ratings, comments and description of the stall
	    * Scroll down to view menu of the stall

### Dish suggestion

This page aims to serve suggestions to the user when they have no idea what to each. It offers a Tinder-like layout for users to choose among a set of options presented to them. Users can: 
* Swipe right/ Click on the right arrow if the user like the recommended dish.
* Swipe left/ Click on the left arrow if the user disliked the recommended dish.
* The cards swiped right will reappear until the user settle on one single choice.

There are 2 modes for the user to choose from
1. **Random**: recommend 7 totally random dish for the user.
2. **Our top picks**: recommend 7 best dish for the user according to a weightage system.


### Login/Signup page

Clicking on the login button on the header bar will direct users to a login/signup page. 

Here, users can sign up with their own username and password or with their Google account.

### User Dashboard

The profile page for a logged in user. A user can control their account from this page.

1. **Control account credentials**
   * Change profile pic/ display name/ password
   * Delete account

2. **User interactions(⚠️ unimplemented)**
   * Shows stall visit history
   * Show comments and reviews made by user in timeline

In the first sign in after signing up, the user will get redirected to a One-time setup page to customize their avatar and username.

Navigation for both non signed in and signed in users is handled by the [React Router library](https://reactrouter.com/).

The page is designed using [Material-UI](https://material-ui.com/) and the library to support the card swiping in the I'm feeling lucky page is from the [react-tinder-card library](https://www.npmjs.com/package/react-tinder-card)

## Back-end design

On the backend side, the NodeJS server exposes a set of API endpoints, using ExpressJS to handle routing. Internally, the application follows a layered design, separating the HTTP layer from the service layer and the mongoDB clusters.

![Backend Architecture](https://www.coreycleary.me/_next/static/media/Express-REST-API-Struc.aa7ecaa0c41dbb7344c70665a5f5e259.png)

### HTTP Layer

Within the HTTP layer contains routers and controllers, each with their own purpose.

Type| What it does
----|-------------
Routers| Defines the API endpoints/routes an external caller can use to query the application, and routes each HTTP request to the appropriate controller.
Controllers| Receives the HTTP request object from the Routers, pull out request parameters and passes them as relevant calls to services.

Due to the lack of experience and time in meeting milestone 2, we have merged the controllers with the services in the early stage of our implementation. After milestone 3, we have separated the concerns between new controllers and services.

### Business Logic Layer

The business logic layer is ideally free from any HTTP/ express logic, and are functions/files that exist outside the HTTP context of our application. The business logic layer contains the logic of fetching and modeling data, and manipulating the data if need be. This now-useful data will then be returned to the controller, for the controller to send out as a HTTP response.

Type| What it does
----|-------------
Services| Performs the task of fetching data from the database and manipulating the fetched data to a more useful form
Models| Defines the data structures and objects used in our application. This determines the logical structure of our database and how data is related across collections.

#### Services

In the early stages of our development, it seemed unnecessary to us to abstract out the service aspect from the controllers. However, the usefulness of separating the services and controllers became apparent when it came to testing:

> ![unit-testing](https://github.com/cheehongw/functional_expressionism-API/blob/main/doc/unit%20testing.png?raw=true)
>just run `node services/getLikeStatus.js` !

For example, unit tests can be performed easily on a service function as seen above, since we can just run the js file of the function itself and `console.log()` the output. If we had combined the controllers and services, we would need to run the whole application and send mock HTTP requests to localhost (as we did previously 😔) to `console.log()` the output, which is time consuming and tedious.

Moreover, by separating concerns, we can pinpoint where the errors occurred without having to second-guess whether it was a HTTP problem or a mongoose problem. Being able to perform unit tests easily made developing with mongoose much less stressful and improved morale considerably.

#### Models
> ![model diagram](https://github.com/cheehongw/functional_expressionism-API/blob/main/doc/model%20diagram.png)
> Model Diagram

As it stands, our application contains 5 data models, which encapsulate the 5 types of data that we have: `Location`, `Stall`, `Dish`, `Likes` and `Ratings`, and how they relate to each other, as seen in the diagram above. For example, there is a one-to-many relationship from locations to stalls and from stalls to dishes. In a non-relational database, this relationship is modeled by having each dish reference one stall, and each stall referencing one location.  

The diagram also gives an idea of what fields are available in each model.

Initially, we intended to have a `user` model that contains a `likes` and `ratedItems` field to model the relation between liked/rated items and a user. However, deep nesting is difficult to work with using mongoose/mongoDB, and might not be the right mindset to have when using a non-relational database. As such, we have a `Likes` and `Ratings` model with relevant fields to represent a "Like" and a "Rating", even though such things might be unnecessary in a relational database.

# Software Engineering Practices
This section outlines the tools that the team is currently employing that adheres to some of the industry best practices.

## Git Version Control
Git is used for version control, with the repositories being hosted on Github. The development process makes use of one single branch. Despite this, the workload allocated to both members is not related to one another thus there is low chances of conflict.

Issues are raised in the repository to organize the priority of work and clearer allocation.

To manage our code properly, we utilised branching in Git. We have two working branches, Development and Production. By working on the development branch rather than the production, and pulling from the development branch, we avoid any unintended code updates to our remote production branch. The production branch does not have any error in the code and should preferably be stable.

## Work assignment
Code assignments are given on the Issue tab of the Github repository. Issues are raised and assigned to the two team members such that there is little overlap between the two, hence compartmentalize the work and improve performance. 

## Code Linting
ESLint is used to ensure that the code written adheres to the industry standard linting practices. The linting convention used is the AirBnB standard, with the default linting rules for the React components. This should help standardise the codebase, ensuring that code is neat and readable, boosting the debugging progress. Prettier is also used to take care of the code formatting

## Continuous Deployment using Vercel
We use Vercel to help deploy the newest features and bug fixes of the development branch as soon as possible. From there we performed manual testing of the features implemented and did some user testing to make alterations to the features implemented. Once the development build is build ready, we release it to the production build. Developers are able to see the changes via email.

# Quality Assurance
For Quality Assurance, we have chosen to utilise unit and manual testing. We center our testing approach to ensure that new code pushed to deployment will not break existing features.

## Integration Testing (front-end)

<table>
    <thead>
        <tr>
            <th>Test ID</th>
            <th>User story</th>
            <th>Testing Objective</th>
            <th>Steps taken</th>
            <th>Expected results</th>
            <th>Pass/Fail</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4>L1 Name</td>
            <td rowspan=2>L2 Name A</td>
            <td>L3 Name A</td>
        </tr>
        <tr>
            <td>L3 Name B</td>
        </tr>
        <tr>
            <td rowspan=2>L2 Name B</td>
            <td>L3 Name C</td>
        </tr>
        <tr>
            <td>L3 Name D</td>
        </tr>
    </tbody>
</table>

## User acceptance testing
After the prototype of Tinfood is ready, acceptance testing was conducted. The sample size for the acceptance testing is around 20, mainly composed of NUS students.
You can view the form (and feel free to give us feedback too) at this [link](https://forms.gle/oFEbWjLRP16mHkHV8)

# Software Security Measures

# Responses to Milestone Evaluations
We have compiled a list of suggestions from the previous milestone reviews we want to respond. We are grateful for the time spent by the other groups and our advisor to review our project. While there are a lot of interesting features suggested to enhance the user experience of our application, we do not have enough time to implement all of it. Although we did not respond to the reviews previously, we did take all of those into consideration when we discuss the goals in Milestone 3.

**Suggestion:** The team can do system testing and come out with different kind of test cases to ensure the prototype work as intended. Also, the team can share the website link to NUS chat group to let students/staff to test out and get feedback on the user experience. 

Response: System testing are carried out on the front-end side manually. Indeed, before we merge the production branch with the development one, we try to "use" every feature of the application and try to think of ways that can mess up the frontend or backend code. For the user experience, we asked our friends in NUS to give insights on how to improve the UI and how the optimal algorithm to suggest the best dish for an user would be, or how many dishes are enough to help an undecisive user decide on the dish they want today.

**Problem:** Some core features have issues such as unable to change username, delete account not working as intended(When signing using google account).

Response: We are aware of this issue. To delete a user, we need to reauthenticate the user. This is documented in this [link](https://firebase.google.com/docs/auth/web/manage-users#re-authenticate_a_user). We have to prompt the user to re-provide their sign-in credentials. Compared to email and password login in which the user only needs to retype their current password and we have enough credentials to allow account deletion, Firebase does not have any concrete documentation on how to get the credentials for reauthentication for users signed in with Firebase. Two possible solutions are either to adapt this outdated solution on [Stack Overflow](https://stackoverflow.com/questions/49564571/delete-google-or-facebook-user-from-firebase), or to create a Cloud function to support this operation. Both methods require heavy refractoring of the current code so we ultimately decided not to waste more time into resolving this issue to spend time on more important objectives.

**Suggestion:** The testing documentation is great. You may wish to add an objective for each test as well as images (screenshots) to show proof that the test cases passed.

Response: Thanks for the kind words! We did include the objectives for the testing this time. Images/Screenshots to show proof that the test cases passed are impossible on front-end components as there are a lot of testing criteria (especially when it comes to authentication), hence an addition of screenshots would make the document too lengthy.

**Suggestion:** For README, the information is sufficient but too scattered because there are too many links to direct to. We need to open many tabs to view the information. For video, we think that the backend code is too small to see.

Response: We are going to include everything in a single README page this time! We will try to rerecord the video when we are done with the documentation.

Response to all the reviews not included here: Again, thank you for your time spent in reviewing our project! We have made alterations to our product and README in accordance to the reviews given.

# Project Log 




