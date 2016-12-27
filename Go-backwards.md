To go backward's in the browser's navigation history, call the following function:

`resp, err := driver.Back()`

if successful, this will yield the following struct

```
type BackResponse struct {
    State string
}
```