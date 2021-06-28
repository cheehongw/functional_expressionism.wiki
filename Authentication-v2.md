# Authentication :key:
The authentication system is done using Firebase Authentication. Although Google has done a great job in abstracting most of the authentication work, there are a lot of issues to solve to implement an authentication system.

Authentication v1 Overview
--------------------------
These are the things we have accomplished in the first version of authentication:

* Firebase: Set up the authentication system and removing the security rules temporarily on Firebase to experiment a few of our ideas. The default configuration of Firebase does not allow any read or write request if the request is not authenticated.
* Sign-in & Sign-up: Create a simple form using React to test the Firebase key. Unfortunately, due to a problem in the code (as shown below), it burned a lot of time and hence we are only successful in signing up an user and letting the user sign in successfully. There are no restrictions in the e-mail or password provided by the user.
* Routing: Primitive routing between sign in and sign up.


