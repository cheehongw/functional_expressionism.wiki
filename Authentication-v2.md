# Authentication :key:
The authentication system is done using Firebase Authentication. Although Google has done a great job in abstracting most of the authentication work, there are a lot of issues to solve to implement an authentication system.

Authentication v1 Overview
--------------------------
These are the things we have accomplished in the first version of authentication:

* Firebase: Set up the authentication system and removing the security rules temporarily on Firebase to experiment a few of our ideas. The default configuration of Firebase does not allow any read or write request if the request is not authenticated.
* Sign-in & Sign-up: Create a simple form using React to test the Firebase key. Unfortunately, due to a problem in the code (as shown below), it burned a lot of time and hence we are only successful in signing up an user and letting the user sign in successfully. There are no restrictions in the e-mail or password provided by the user.

The problem that we ran into (due to the somewhat naive code) is that the state updates may be asynchronous, meaning we should not rely on their values for calculating the next state. So we have a form and its supporting code:
```javascript
const [email, setEmail] = useState("");
const [password, setPassword] = useState("");

const signUpWithEmailAndPassword = () => {
    firebase.auth().createUserWithEmailAndPassword(email, password)
      .then((userCredential) => {...}
}
  .catch((error) => {
    var errorCode = error.code;
    var errorMessage = error.message;
}
```

```html
<form onSubmit={signUpWithEmailAndPassword}>
    <input type="text" placeholder="Enter Email" name="email" onChange={setEmail}>
    <input type="password" placeholder="Enter Password" name="psw" onChange={setPassword}>
    <button type="submit" class="signup">Sign Up</button>
</form>
```


