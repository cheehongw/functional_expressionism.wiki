The problem that we ran into (due to the somewhat naive code) is that the state updates may be [asynchronous](https://reactjs.org/docs/state-and-lifecycle.html), meaning we should not rely on their values for calculating the next state. So we have a form for signing up and its supporting code (adapted from the React JS workshop code):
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

But this unfortunately always return an error `The email is badly formatted` by Firebase. This is because when we call
```javascript
firebase.auth().createUserWithEmailAndPassword(email, password)
```
the email state might not update yet, hence we are essentially calling
```javascript
firebase.auth().createUserWithEmailAndPassword("", password)
```
thus create the problem above. Our solution to handle this to allow the email to update is to use the React hook `useEffect` to wait for the email and password states to update before executing the `createUserWithEmailAndPassword` function

Possible Improvements
---------------------
* Allow users to sign in using Google account
* Block the creation of accounts with weak password and existing email address
* Allow every user to have an avatar and a unique username
* Send a verification email to the registered email, block any sign in attempt from any account with non-verified email address
* Implement a forget password system
* Sign in persistance (Remember me option)
* Allow users to change their username and avatar image
* Allow users to delete their account and change their password after signed in
* Create a profile page to display the user's username and avatar image
* For sign in attempts from non-verified users, send a verification email again to let them verified
* Redirect to the main page when the user is done signing in
* Redirect to the sign in page when the user is done signing up
* Block access to any page which requires the user to sign in to access
* Create a context of the current user for the other pages in the web app
* Hide the API key of Firebase to avoid possible exploitation 
* Revert the changes to the rules of Firebase to only allow read and write to authenticated request
* UI changes: apply Material UI to form and displaying errors (non-verified email address, invalid email/password)