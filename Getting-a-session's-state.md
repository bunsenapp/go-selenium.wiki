A session's state (whether it has an error, is failing etc) can be retrieved by executing the below code snippet. 

`resp, err := driver.SessionStatus()`

This call will return the following struct: https://godoc.org/github.com/BunsenApp/go-selenium#SessionStatusResponse