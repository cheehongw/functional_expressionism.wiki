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