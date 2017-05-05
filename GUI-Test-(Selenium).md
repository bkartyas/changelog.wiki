## Intro ##
Changelog provides a web interface where you can quickly see and filter events based on criticality, time-range, categories and description. To test it this web interface we utilized manual testing as well as automated testing with the help of Selenium.

## Manual testing ##


## Selenium ##

### What is Selenium ###
Selenium is a browser automation tool, more precisely, Selenium Webdriver is. It is actually a collection of language-specific bindings (supports Java, C#, Ruby, Python, ...) that can drive a browser if a driver implementation is present. WebDriver is the interface against which tests are written, it accepts the commands, and sends them to the browser-specific implementation (e.g. chromedriver, geckodrive). The implementation usually launches and connects to a real browser.

### Why we chose Selenium ###
It supports many languages and platforms and (supposedly) integrates well, thanks to its popularity. We wanted to run the browser tests not just locally but also on Travis.

### Setup ###
