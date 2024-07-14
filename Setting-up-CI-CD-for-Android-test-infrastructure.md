This page capture the learnings while I research how to set up CI/CD for Android test infrastructure

# The first step is to implement the autotests. One option is to use Allure TestOps using Kaspresso.
1. Test Management System: Test results sharing and test runs and controls are very important features, e.g. selective reruns of tests, specifically initiating a Jenkins launch with the specific tests.
2. Ease integration with CI/CD 
3. Kaspresso is similar as Espresso? Espresso is a Java automated UI testing framework that is installed with the app's source code. It is "grey box" testing framework. With Espresso, you can write user interface tests (black box) but it has the same access to the internals of the application that any other unit/integration tests (white box) have, hence why it is called "grey-box".

# Espresso Framework
## Benefits of Espresso
* Better performance
* Supports mocking which allows for better ability to cover a wider array of use-cases and allows you to mock out slow operations (REST API calls, database calls, etc...)
* Some tests can be run in a simulated environment so instead of having to run tests on an Emulator or Real Android Device, tests can be run on a JVM
* Good integration with Android development tools

## Limitations of Espresso
* Having access to the internals has many advantages, but the risk is that because you have the ability to alter the app, you're changing the app in a way that doesn't accurately represent how users will actually use an app
* Requires the source code to write tests. Which is fine if Android developers are writing tests. Might be a problem for QA engineers.
* Requires knowledge of Android development to write tests
* Can only write tests in Android supported languages (Java, Kotlin)

# Kaspresso
Kaspresso is a flexible and convenient framework for UI automation. The framework provides a wrapper for Espresso called UI Automator. We choose this framework because of the following advantages:
* Good readability of the test code
* Solution for flaky tests
* Advanced logging
* Working with AdbServer.