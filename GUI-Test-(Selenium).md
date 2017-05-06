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

## Testing with Selenium ##

### What is Selenium ###
Selenium is a browser automation tool, more precisely, Selenium Webdriver is. It is actually a collection of language-specific bindings (supports JavaScript, Java, C#, Ruby, Python, ...) that can drive a browser if a driver implementation is present. WebDriver is the interface against which tests are written, it accepts the commands, and sends them to the browser-specific implementation (e.g. chromedriver, geckodrive). The implementation usually launches and connects to a real browser.

### Why Selenium ###
Manual tests are tiresome, and we wanted to integrate the tests to Travis. Selenium supports many languages and platforms and (supposedly) integrates well, thanks to its popularity. 

### Setup ###

Writing the tests in JavaScript seemed like the most obvious choice as we already made use of npm and jasmine as a testing framework. Both Selenium Webdriver and chromedriver are available as npm packages. To run the tests we also had to install the jasmine command line tool and 

### Asynchronicity ###
Webdriver's interface asynchronous, so most of its methods (click, findElement, get, etc.) return 'Thenable' javascript promises. As I wasn't very well-versed in javascript (let alone asynchronous javascript) this was a source of confusion many times.
 
### Testing navigation ###
These 2 simple tests were meant to show that we can successfully build a Chrome webdriver and navigate first to google.com, and then to the already running changelog service's website.

### Testing dashboard view ###

#### Prerequisites
To send HTTP requests, I needed the ajax-request npm package.

#### Test case
The dashboard view is periodically refreshed, so new events should appear in the table eventually. To test this, I sent a HTTP request containing the new event to the API, waited for a few seconds, then inspected the HTML DOM hoping to find the row that contains the event previously sent. To ensure some kind of uniqueness, I appended the unix timestamp at the end of the description. The comparison was made against that.

I used the Webdriver's findElement method and an XPATH string to locate the cell I wanted to see. The problem was that the locator mechanism inside findElement works in a way that it must return an element or else it throws an error. However, jasmine has no way of knowing about asynchronously thrown errors (see [issue](https://github.com/jasmine/jasmine/issues/529) about this problem), so it turned out to be impossible to implement this test correctly, at least 
in jasmine.

## Integration with Travis ##
Since there is no display for a browser to launch in on a CI server, we either need to run a headless browser (like phantomjs) instead of Chrome or launch an in-memory display server like Xvfb (see more on this [here](http://elementalselenium.com/tips/38-headless)). We chose the latter.