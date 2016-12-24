# Quick start

Install the library by running the following command:

`go get github.com/bunsenapp/go-selenium`

Import the library into your application

`import github.com/bunsenapp/go-selenium`

Initiate the driver and required capabilities:
```
caps := goselenium.Capabilities{}
caps.SetBrowser(goselenium.FirefoxBrowser())
d, err := goselenium.NewSeleniumWebDriver("http://localhost:4444/wd/hub/", caps)
```

Create a new Selenium session
```
session, err := d.CreateSession()
if err != nil {
    fmt.Println("An error occurred!")
}
```