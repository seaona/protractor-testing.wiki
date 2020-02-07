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
