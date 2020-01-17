# Overview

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
* Does not use HTTP/2 for ll of its resources
* Includes front-end JavaScript libraries with known security volnerabilities
* Browser errors were logged to the console


## SEO
**SEO**: Passed audits (7)

**Improvements**:
* Does not have a `<meta name="viewport">` tag with *width* and *initial-scale*
* Image elements do not have *alt* attributes


# Network performance

![Audit network performance image](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/performance-network-02.png)
