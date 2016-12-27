The go-selenium library is built on the premise that you should be able to decide what to do should an error occurr. This library has custom error types to ensure it is as flexible as possible. Each of these error types implement the standard `error` interface meaning you are free to interact with them in the usual way. These types also pretty print important values should you wish to log or output them to the console. 

The `CommunicationError` type is special because it allows you to identify *why* the Selenium API returned an error. An example of doing this is below. For the full list, please check out the GoDocs. 

```
_, err := d.SomeAction()
switch err.(type) {
case goselenium.CommunicationError:
    // Identify the status and message. 
    comErr := err.(goselenium.CommunicationError)
    if comErr.Response.State == goselenium.NoSuchAlert {
        fmt.Println("Alert does not exist!")
    }
case goselenium.UnmarshallingError:
    fmt.Println("A JSON unmarshalling error occurred!")
case goselenium.MarshallingError:
    fmt.Println("An error occurred whilst marshalling the request body!")
case goselenium.SessionIDError:
    fmt.Println("Session id was not set!")
    // Create session and re-try.
}
```
