To refresh the current page, call the following function:

`resp, err := driver.Refresh()`

if it does not error, it will return the following response

```
type RefreshResponse struct {
    State string
}
```