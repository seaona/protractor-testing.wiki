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
* **directConnect=true**: we do not need to start selenium server manually, selenium server will be started automatically and your test will be run when you execute the protractor test.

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
