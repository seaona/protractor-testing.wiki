## Introduction
* **Protractor** is a Node.js program. 
* Protractor uses **Selenium WebDriver** to drive browsers and simulate user's interaction with AngularJs application running in a browser. Protractor is a wrapper on top of Selenium WebDriver API.
* Protractor uses **Jasmine** (a behavior driven development framework for testing JS code) for its test syntax.

## Testcase Structure
### Spec file
It is a testcase file.

* **describe("A test suite", function (){** : a test scenario. It is a function
* **it("Should show something", function(){** : it = testcase. It is a function
* **expect(someText).toEqual(someText);}})** : a validation. Every testcase should have at least 1 validation

### Config file
We need to define:

* **browserName**: firefox/chrome
* **framework**: jasmine
* **specs**: testcases that we want to launch. If we want all: `"e2e/*.specs.js"`
* **directConnect**: if set true, we do not need to start selenium server manually, selenium server will be started automatically and your test will be run when you execute the protractor test.
* **baseUrl**: This is a common way to parameterize your tests - execute the same tests against different environments. This though requires not hardcoding absolute URLs in your tests. E.g. instead of using browser.get("https://dev.app.com") use **browser.get(browser.params.baseUrl)** and having baseUrl coming from an environment-specific configuration. Using **browser.getCurrentUrl()** and extract the environment information from a current URL.

Example of config file:

`exports.config = {`
  `directConnect: true,`
  
`// Capabilities to be passed to the webdriver instance.`
`  capabilities: {`
    `'browserName': 'firefox'`
  `},`

     `baseUrl: "http://localhost:4200",`

  `// Framework to use. Jasmine is recommended.`
  `framework: 'jasmine2',`

  `// Spec patterns are relative to the current working directory when`
  `// protractor is called.`
  `specs: ['calculatorTestcase.js'],`

  `// Options to be passed to Jasmine.`
  `jasmineNodeOpts: {`
    `defaultTimeoutInterval: 30000`
  `}`
`};`

### Other Commands

* **Sleep:** for showing the window several ms `browser.sleep("5000"); `
* **Maximize:** for maximizing window size `browser.manage().window().maximize();`

### Locators
* **Inputs:** `element(by.model("first")).sendKeys("4");`
* **Buttons:** `element(by.buttonText("Go!")).click();`
* **Drop-down lists:** `element.all(by.options("name")).get(3).click();` 
