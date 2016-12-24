Within Selenium, every action you take is executed against a session. A session has a set of capabilities assigned to it which tells Selenium what browser to use, what browser version to use, what proxy to use and so on. Creating a session should be the first thing you do prior to executing any other command. Failing to create a session will result in a 'session not set' error being thrown.

# Capabilities

## Browsers

Selenium has support for a large variety of browsers. Within go-selenium, these each have their own function which will return an instance of that browser. 

**Chrome**

`goselenium.ChromeBrowser()`

**Firefox**

`goselenium.FirefoxBrowser()`