To delete a session, call the below method. You will need an active session associated with your web driver instance in order to do this; not having one will result in a 'session not set' error being thrown. 

`resp, err := driver.DeleteSession()`

This call will yield the following struct

```
type DeleteSessionResponse struct {
    State     string
    SessionID string
}
```