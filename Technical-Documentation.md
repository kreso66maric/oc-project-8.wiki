# Documentation

## MVC

Application was build using web technologies **HTML5**, **CSS3**, **JavaScript** and it uses **todoMVC** famework and **Jasmine** framework for unit tests.
It is designed around *Model*-*View*-*Controller* (**MVC**) framework.
**MVC** is an architectural pattern that separates an application into three main logical components: *Model*, *View*, and *Controller*.

![MVC diagram example mage](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/asp-net-mvc-architecture.png)

## Main Components

* **Model**: Includes all the data and it's related logic
* **View**: Presents data to the user or handles user information
* **Controller**: An interface between *Model* and *View* component

## Other Components

* `app.js` Main application module
* `store.js` The database management of the app, it uses the browser local storage
* `template.js` Used to build the interface to html
* `helper.js` This is a library of methods use globally by other modules
* `model.js` Updates the local database via the `store.js`
* `view.js` Renders the view to the user and captures events and changes in the UI
* `controller.js` Communicates between the view and model

## Dependencies used for this project

* `todomvc-app-css`
* `todomvc-common`
* `jasmine-core`

## Jasmine

<p align="left">
  <img width="100" height="100" src="https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/jasmine-image.png">
</p>

Open source testing framework for JavaScript. It aims to run on any JavaScript enabled platform. It is easy to read and write. It provides a set of built-in matchers, matchers simply return a Boolean value: true if the expectation is matched or false if the expectation doesn't match.

Jasmine comes with an inbuilt test runner, so it can run browser tests by including a simple `SpecRunner.html` file.

* Supports asynchronous testing
* Makes use of "spies" for implementing test doubles
* Supports testing of front-end code through a front-end extension of Jasmine called Jasmine-jQuery
* For more information check their official [documentation](https://jasmine.github.io/pages/getting_started.html)

## FAQ

* Q: How do I start the app?
    * A: In terminal navigate to app's root folder and run the command `npm install`. Now you can open `index.html` in any browser you like.

* Q: How to run the tests?
    * A: In the app's root folder open `test` folder and double click on `SpecRunner.html`. This will give you visual presentation of tests to see if they pass or not.



