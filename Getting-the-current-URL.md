It is easy to get what URL a certain session is currently on, simply call the below method:

`resp, err := driver.CurrentURL()`

which will yield the following struct if successful:

```
type CurrentURLResponse struct {
    State string
    URL   string
}
```