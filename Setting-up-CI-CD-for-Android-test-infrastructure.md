This page capture the learnings while I research how to set up CI/CD for Android test infrastructure

# The first step is to implement the autotests. One option is to use Allure TestOps using Kaspresso.
1. Test Management System: Test results sharing and test runs and controls are very important features, e.g. selective reruns of tests, specifically initiating a Jenkins launch with the specific tests.
2. Ease integration with CI/CD 
3. Kaspresso is similar as Espresso? Espresso is a Java automated UI testing framework that is installed with the app's source code. It is "grey box" testing framework. With Espresso, you can write user interface tests (black box) but it has the same access to the internals of the application that any other unit/integration tests (white box) have, hence why it is called "grey-box".

## Espresso Framework
### Benefits of Espresso
* Better performance
* Supports mocking which allows for better ability to cover a wider array of use-cases and allows you to mock out slow operations (REST API calls, database calls, etc...)
* Some tests can be run in a simulated environment so instead of having to run tests on an Emulator or Real Android Device, tests can be run on a JVM

### Limitations of Espresso
* Having access to the internals has many advantages, but the risk is that because you have the ability to alter the app, you're changing the app in a way that doesn't accurately represent how users will actually use an app
* Requires the source code to write tests. Which is fine if Android developers are writing tests. Might be a problem for QA engineers.
* Requires knowledge of Android development to write tests
* Can only write tests in Android supported languages (Java, Kotlin)

## Kaspresso
Kaspresso is a flexible and convenient framework for UI automation. The framework provides a wrapper for Espresso called UI Automator. We choose this framework because of the following advantages:
* Good readability of the test code
* Solution for flaky tests
* Advanced logging
* Working with AdbServer.
* Ability to record video and take screenshots
Kaspresso also has a variety of additional features, such as disabling Wi-Fi and data networks to test the application offline, emulating calls and SMS, and much more. The full list is [here](https://github.com/KasperskyLab/Kaspresso/blob/master/docs/Wiki/Working_with_Android_OS.ru.md).

# CI/CD implementation
GitLab CI is a pipeline tool to run test builds. It need to be integrated with the TestOps tool, which stores test data and results.

# Glossary
* ADB - Android Debug Bridge (adb) is a versatile command-line tool that lets you communicate with a device. The adb command facilitates a variety of device actions, such as installing and debugging apps. Adb provides access to a Unix shell that you can use to run a variety of commands on a device. It is a client-server program that includes three components: A **client**, which sends commands. The client runs on your development machine. A **daemon** (adbd), which runs command on a device. The daemon runs as a background process on each device. A **server**, which manages communication between the client and the daemon. The server runs as a background process on your development machine.

* Reference - We use the image jangrewe/gitlab-ci-android because it already contains the Android SDK and other libraries for building Android apps. 
* Reference - [Setting up CI/CD for Android test infrastructure](https://medium.com/kasperskymedia/setting-up-ci-cd-for-android-test-infrastructure-203d05107896)
