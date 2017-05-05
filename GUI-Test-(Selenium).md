## Intro ##
Changelog provides a web interface where you can quickly see and filter events based on criticality, time-range, categories and description. To test it this web interface we utilized manual testing, as well as automated testing with the help of Selenium.

## Manual testing ##
Changelog uses a simple REST API to receive events. I used the HttpRequester plugin for Firefox on my local machine to POST a few events as example data to the server.

![send event to server using rest api](https://cloud.githubusercontent.com/assets/13985353/25730390/9c4e5762-313c-11e7-9465-dff0324fb854.png)

Thanks to these requests now we have two events listed on the web interface:

![changelog interface](https://cloud.githubusercontent.com/assets/13985353/25730669/1a7ed970-313f-11e7-80cb-61ea0023c7cd.PNG)

If I decide to see events only with Criticality=4, I can check the corresponding box and the list is almost immediately filtered:

![changelog interface, filtered list](https://cloud.githubusercontent.com/assets/13985353/25730718/900071ae-313f-11e7-89a2-fdb06ccc2f26.PNG)

This testing approach isn't very effective.

## Selenium ##

### What is Selenium ###
Selenium is a browser automation tool, more precisely, Selenium Webdriver is. It is actually a collection of language-specific bindings (supports JavaScript, Java, C#, Ruby, Python, ...) that can drive a browser if a driver implementation is present. WebDriver is the interface against which tests are written, it accepts the commands, and sends them to the browser-specific implementation (e.g. chromedriver, geckodrive). The implementation usually launches and connects to a real browser.

### Why we chose Selenium ###
Manual tests are tiresome, and we wanted to integrate the tests to Travis. Selenium supports many languages and platforms and (supposedly) integrates well, thanks to its popularity. 

### Setup ###

Writing the tests in JavaScript seemed like the most obvious choice as we already made use of npm and jasmine as a testing framework. Both Selenium WebDriver and chromedriver are available as npm packages.