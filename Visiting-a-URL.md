In order to visit a URL, you need to call the below method with a standard HTTP/HTTPS url. Failing to do so will result in a communication error being thrown.

```
resp, err := driver.Go("https://www.google.com")
```

The following struct will be returned from this call: https://godoc.org/github.com/BunsenApp/go-selenium#GoResponse