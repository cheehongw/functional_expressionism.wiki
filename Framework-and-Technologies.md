We aim to develop a mobile-friendly web app by adhering to 
[progressive web application guidelines.](https://en.wikipedia.org/wiki/Progressive_web_application)

<img src="https://miro.medium.com/max/2800/0*QrGJeWvArCjF2BuV.jpg" width="300"/>

Our application will adopt the MERN stack to build and create our frontend and backend application, with the use of Firebase for authentication. 
Sticking to a full javascript stack allows us to make development easier and consistent.

## Frontend

### ReactJS
The frontend will be built on the industry standard ReactJS Framework, with pure React (create-react-app) being the flavour of choice. React will and send requests to the backend.

### Firebase
We will rely on firebase for the authentication service to provide the frontend application a secure and easy way to recognise the user. Firebase abstracts a lot of secure authentication work and provide a great documentation to use the platform.

## Backend

We are using NodeJS server with ExpressJS web framework to expose a set of frontend agnostic API endpoints. These endpoints can be used to query and send data to the mongoDB database. 

### Reason for frontend agnostic backend
The choice to separate the frontend and backend makes development more modular and easier to handle. Moreover, the backend API can still serve the NUS community if anyone decides to access a list of NUS foodstalls.