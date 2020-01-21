<p align="center">
  <img width="270" height="200" src="https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/lighthouse-img.png">
</p>


Performance audit was made using developer tools **lighthouse** audit.
This is an automated tool for improving the quality of web pages.
Further testing will include network performance and possible optimizations.

### Audits made for following apps

* To do list app (Our app)
* [ToDoListMe](http://todolistme.net/) (Competitors app)

# Audits

# Overview

Audit performance for our app is looking good overall.
Main improvements could be made
in accessibility and SEO categories. Below is a closer look for each of them
and proposed improvements.

![Audit performance for to do list app](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/performance-01.png)

## Metrics

![Audit metrics for to do list app](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/performance-metrics-02.png)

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

![Audit network performance](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/performance-network-01.png)