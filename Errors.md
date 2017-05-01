This page describes all exception raised by KingTable library. Exceptions thrown by KingTable library contain a link to this page. This approach allows to provide a better descriptions written comfortably in the GitHub wiki, rather than trying to guess which combination of words.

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
Returned object is not a catalog. The HTTP response obtained from the given url is not in a shape handled by KingTable library. When receiving an AJAX response, it expects the following structure, if results are paginated server side:

```js
{
  items: [array], // array of items that respect the given filters (set of paginated results)
  total: [number] // the total count of items that respect the given filters, except pagination
}
```

**How to resolve:**
Two options:
* if you can edit the server side code from which table items are fetched (...)
* if you cannot edit the server side code from which table items are fetched (...)
