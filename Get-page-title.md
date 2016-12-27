To get the page title call the below method. As ever, if you call this without a valid session a 'session not set' error will be returned.

`resp, err := driver.Title()`

if this call succeeds, resp will be of the following type: https://godoc.org/github.com/BunsenApp/go-selenium#TitleResponse