Deleting a session within go-selenium is easy, simply execute the code snippet below. You will need an active session in order to do this; not having one will result in a 'session not set' error being thrown. 

`resp, err := driver.DeleteSession()`

This call will yield the following struct

```
type DeleteSessionResponse struct {
    State     string
    SessionID string
}
```