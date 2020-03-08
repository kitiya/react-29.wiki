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
    fetch(url)
      .then(response => response.json())
      .then(users => { this.setState({myUsers: users}) });
}
```