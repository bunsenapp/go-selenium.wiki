Call the below method:

`resp, err := driver.CurrentURL()`

which will yield the following struct if successful:

```
type CurrentURLResponse struct {
    State string
    URL   string
}
```