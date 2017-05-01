This page describes all exception raised by KingTable library. Exceptions thrown by KingTable library contain a link to this page. This approach allows to provide a better description and detailed instructions written comfortably in the GitHub wiki.

## 1
Missing implementation of Promise. The KingTable library requires either the ES6 Promise objects to be implemented by the browser, or a polyfill to be loaded.

**How to resolve:**
For browsers that do not implement native Promise objects yet, download a ES6 compatible polyfill. The KingTable library has been tested with: [https://github.com/stefanpenner/es6-promise](https://github.com/stefanpenner/es6-promise).

Example of fallback:
```html
  <script>
    (function () {
      if (!window.Promise) {
        var head = document.getElementsByTagName("head")[0];
        var a = document.createElement("script");
        a.type = "text/javascript";
        a.src = "scripts/libs/polyfills/es6-promise.min.js";
        head.appendChild(a);
      }
    })();
  </script>
```

## 2
Missing implementation of i18n. This error code is currently **unused**, since KingTable contains inner logic for client side localization.

## 3
KingTable initialization error: `data` is not an array. The KingTable was initialized with a `data` option, but this is not an instance of Array.

**How to resolve:**
When instantiating a KingTable passing a collection (fixed table), data must be an array of items to be displayed.

## 4
Cannot determine id property of displayed objects.

**How to resolve:**
Specify the name of the property that is used to identify the table items, using the `getIdProperty` option.

```js
  // among the options parameter of KingTable constructor:
  getIdProperty: function () {
    return "name_of_property";
  }
```

## 5
An AJAX request is required to fetch table items, but `url` is not configured.

**How to resolve:**
When instantiating the KingTable, specify the `url` option (url from which items must be fetched, default by HTTP POST request).

Example:
```js
   url: "/api/v1/employees"
```

## 6
Returned object is not a catalog. The response object returned by resolution of `getFetchPromise` Promise (an AJAX call by default) is not in a shape handled by KingTable library. When receiving an AJAX response, it expects either an array of items (fixed mode), or an object with the following structure:

```js
{
  items: [array], // array of items that respect the given filters (set of paginated results)
  total: [number] // the total count of items that respect the given filters, except pagination
}
```

**How to resolve:**
When returning a paginated set of results using AJAX, server side code should return a JSON object with this structure: { "items": _Array_, "total": _Number_ }.

## 7
Missing total items count in response object. The response object returned by resolution of `getFetchPromise` Promise (an AJAX call by default) is not in a shape handled by KingTable library. When receiving an AJAX response, it expects either an array of items (fixed mode), or an object with the following structure:

```js
{
  items: [array], // array of items that respect the given filters (set of paginated results)
  total: [number] // the total count of items that respect the given filters, except pagination
}
```

This exception can be thrown also if "total" returned by server is not a number (for example, if it is a string).

**How to resolve:**
When returning a paginated set of results using AJAX, make sure that response object contains the total number of items, in a "total" property, as integer number.

## 8
Missing view configuration: `builder` option is undefined or falsy.

**How to resolve:**
Make sure that the table `builder` option is a valid string, matching one of configured `KingTable.builders`.

## 9
Missing views configuration: `KingTable.builders` is undefined or falsy.

**How to resolve:**
Make sure that the `KingTable.builders` property is not altered.

## 10
Missing view handler: configured `builder` option does not match any value in `KingTable.builders`.

**How to resolve:**
Make sure that the table `builder` option matches the name of a builder in `KingTable.builders`.

## 11
Missing search properties. A text search must be performed, but there is no information about what properties should be searched (array of strings). For example this may happen if `getSearchProperties` table function is overridden and it's not returning an array of strings.

**How to resolve:**
Make sure that the array of properties names are fed to the FiltersManager. Check table `getSearchProperties` function.

## 12
LiveFilter feature not implemented.

**How to resolve:**
No action; avoid to call `setLiveFilter` function.

## 13
`getTableData` function was specified, but it is not returning a Promise or Promise-like object.

**How to resolve:**
Edit the `getTableData` function to return a Promise, or a compatible object. For example:

```js
  getTableData: function() {
    return new Promise(function (resolve, reject) {
      // TODO: implement your logic to fetch table specific data (an AJAX request?)
      resolve({
        types: ["A", "B", "C", "D", "E"],
        statuses: ["1", "2", "3", "4", "5"]
      })
    });
  }
```
