# HTTP
### HTTP Request
* `GET`
* `POST`
* `PUT`
* `DELETE`

# HTTPS Response
* 1xx: Information
* 2xx: Success
* 3xx: Redirect
* 4xx: Client errors
* 5xx: Server errors

# JSON
* `JSON.parse(jsonString)`
* `JSON.stringnify(jsonObject)`

# AJAX

``` jsx
componentDidMount() {
  fetch(url) //return a promise (response)
    .then(response => response.json()) //return a promise (users)
    .then(users => { this.setState({myUsers: users}) });
}
```

# [Promise](https://javascript.info/promise-basics)
The Promise object represents the eventual completion (or failure) of an asynchronous operation, and its resulting value.

Essentially, a promise is a returned object to which you attach callbacks, instead of passing callbacks into a function.

### A promise constructor
```js
let promise = new Promise((resolve, reject) => {
  // the function is executed automatically when the promise is constructed

  // after 1 second signal that the job is done with the result "done"
  setTimeout(() => resolve("done"), 1000);
}
```

# Async Await

#### Simple example
``` js
// using promise
fetch("https://jsonplaceholder.typicode.com/users")
.then(response => response.json())
.then(console.log);

// using async/await
async function fetchData() {
  const response = await fetch("https://jsonplaceholder.typicode.com/users");
  const data = await response.json();
  console.log(data);
}

fetchData();
```

* [Lists and examples for new Javascript features](https://github.com/daumann/ECMAScript-new-features-list#lists-and-examples-for-new-javascript-features)



# API
* [API List](https://apilist.fun/)
* [Public API](https://public-apis.xyz/)
* [Watson speech to text API](https://www.ibm.com/cloud/watson-speech-to-text)
  * [ZTM coding challenge: speech recognition website using IBM Watson](https://github.com/zero-to-mastery/Coding_Challenge-3)
* [Face detection API](https://www.clarifai.com/)