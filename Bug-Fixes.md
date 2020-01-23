Two bugs were found in the project code. First bug was a spelling mistake in defining a function and it was easily spotted in developer console.
Second bug was in a function that generated IDs for each item as they were created. ID creation was relaying on generating random number which could result in duplicate IDs.

## Bug 1

**Original code**

Method call would return an undefined error in the console

![Bug fix example original](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/bug-fix-01.png)


**Fixed Code**

![Bug fix example fixed](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/bug-fx-02.png)


## Bug 2

**Original Code**

Function that produced IDs for each item as they were created. Original code was creating IDs by random number, which could result in duplicate IDs.

![Bug fix example original](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/bug-fix-03.png)

**Fixed Code**

In this fix UTC time is introduced adding `newId = new Date().getTime();`.
This method returns the numeric value corresponding to the time for the specified date according to the universal time. `getTime()` method is the number of milliseconds since 1 January 1970.

![Bug fix example fixed](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/bug-fix-04.png)


## Bug 3

**Original Code**

The `<input>` element was missing *id* to match the `<label>` *for* attribute.

![Bug fix toggle all fixed](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/bug-fix-05.png)

**Fixed Code**

![Bug fix toggle all fixed](https://github.com/kreso66maric/oc-project-8/blob/master/wiki_img/bug-fix-06.png)

Added `id="toggle-all"` to the `<input>` element.