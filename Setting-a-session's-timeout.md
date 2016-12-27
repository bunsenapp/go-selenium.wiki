Each session within Selenium has a number of timeouts:

* **script** - Determines when to interrupt a script that is being evaluated.
* **page load** - Timeout limit to interrupt the navigation of the browsing context.
* **implicit** - Gives the timeout of when to abort locating an element.

These can all be set within the go-selenium library by calling the `SetSessionTimeout` function. This function accepts a type implementing the `Timeout` interface. There are a number of helper functions within the library to enable you to set the timeouts correctly. Every parameter passed in should be defined in seconds. If a session has not been created, an 'invalid session id' error will be returned.

***Script Timeout***

```
resp, err := driver.SetTimeout(SessionScriptTimeout(5)) // Sets the script timeout to 5 seconds.
```

***Page Load Timeout***

```
resp, err := driver.SetTimeout(SessionPageLoadTimeout(5)) // Sets the page load timeout to 5 seconds.
```

***Implicit Wait Timeout***

```
resp, err := driver.SetTimeout(SessionImplicitWaitTimeout(5)) // Sets the implicit wait timeout to 5 seconds.
```

***Response***

If successful, the below struct will be returned for each of the SetTimeout calls.

```
type SetSessionTimeoutResponse struct {
    State string
}
```