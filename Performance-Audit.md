<p align="center">
  <img width="270" height="200" src="https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/lighthouse-img.png">
</p>


Performance audit was made using developer tools **lighthouse** audit.
This is an automated tool for improving the quality of web pages.
Further testing will include network performance and possible optimisations.

### Audits made for following apps

* To do list app (Our app)
* [ToDoListMe](http://todolistme.net/) (Competitors app)

# To do list app

## Overview

Audit performance for our app is looking good overall.
Main improvements could be made
in accessibility and SEO categories. Below is a closer look for each of them
and proposed improvements.

![Audit performance for to do list app](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/performance-01.png)

## Metrics

![Audit metrics for to do list app](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/metrics-01.png)

# Improvements to consider

## Performance
**Performance**: Passed audits (20)

**Improvements**:
* Minimize main-thread work
* Reduce JavaScript execution time - (1.8s)
* Avoid chaining critical requests
* Keep request counts low and transfer sizes small

## Accessibility
**Accessibility**: Passed audits (5)

**Improvements**:
* Form elements do not have associated labels
    * `<input class="new-todo" placeholder="What needs to be done?" autofocus="">`

## Best practises
**Best practises**: Passed audits (13)

**Improvements**:
* Does not use HTTP/2 for all of its resources
* Browser errors were logged to the console

## SEO
**SEO**: Passed audits (6)

**Improvements**:
* Does not have a `<meta name="viewport">` tag with *width* or *initial-scale*
* Document does not have a meta description


# Network performance

<p align="left">
  <img width="270" height="200" src="https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/performance-network-01.png">
</p>

# To do list me

## Overview

Audit results for competitor app are somewhat poor. All categories are quite low, lowest being the accessibility.
Below is a closer look for each of them and proposed improvements.

![Audit performance image](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/performance-02.png)

## Metrics

![Audit metrics image](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/performance-metrics-02.png)

# Improvements to consider

## Performance
**Performance**: Passed audits (14)

**Improvements**:
* Serve images in next-gen formats
    * Image formats like JPEG 2000, JPEG XR and WebP often provide better compression than PNG or JPEG
    * `Texture.png` takes 370ms to download. To improve site speed, a CSS background would improve this greatly
* Preconnect to required origins
* Minify JavaScript


## Accessibility
**Accessibility**: Passed audits (6)

**Improvements**:
* Background and foreground colors do not have a sufficient contrast ratio
* id attributes on the page are not unique
* `<frame>` or `<iframe>` elements fo not have a title
* Image elements do not have *alt* attributes
* Form elements do not have associated labels
* `<html>` element does not have a *lang* attribute


## Best practises
**Best practises**: Passed audits (11)

**Improvements**:
* Does not use HTTPS
* Does not use HTTP/2 for all of its resources
* Includes front-end JavaScript libraries with known security vulnerabilities
* Browser errors were logged to the console


## SEO
**SEO**: Passed audits (7)

**Improvements**:
* Does not have a `<meta name="viewport">` tag with *width* and *initial-scale*
* Image elements do not have *alt* attributes


# Network performance

<p align="left">
  <img width="270" height="200" src="https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/performance-network-02.png">
</p>


# App Comparison

||To do list|To do list me|
|---|---|---|
|**Rendering**| 187ms| 204ms|
|**Speed index**| 1.9s| 4.7s|
|**Time to interactive**| 1.9s| 7.9s|

## Summary

## To do list (Our app)

* **Pros**:
    * Simple design
    * Easy to understand and get started with
    * Low memory consumption
    * Fast page load
    * Based on MVC model

* **Cons**:
    * Limited functionality
    * Not connected with a server for data storage
    * There is no customisation


## To do list me (Competitor app)

* **Pros**:
    * Has many functionalities
    * Data can be stored both locally and remotely after registration
    * Some customisation option

* **Cons**:
    * Slow loading time
    * Google Ads delay loading the page
    * Memory consumption


# Possible app updates

## Here are some future functionalities to consider:
* Connection to the server for more permanent data storage
* Sorting items by importance
* Rearranging todo items in the list

## Performance recommendations

* Consider to reduce image sizing and compression for faster download times and less data consumption.
* JavaScript files can be minified to reduce size and parse time.

