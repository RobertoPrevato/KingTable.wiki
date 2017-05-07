The KingTable library implements two strategies to enable caching of table results:
* it defaults to HTTP GET method when fetching results from server side and implements code to generate alphabetically sorted [query strings](https://en.wikipedia.org/wiki/Query_string) of filters parameters (for example `?page=4&size=30&sortBy=name&timestamp=2017-05-07T00%3A50%3A06.001Z`)
* it implements a Least Recently Used (LRU) caching mechanism, to reduce the amount of AJAX requests even when HTTP POST is used and even when the server is not using `Cache-Control` header

Following diagrams and documentation describe the concepts behind this design decision. The beginning of the introduction may be obvious for many, but it's necessary to give context for less obvious things.

## Abstract
In modern web applications, HTML controls are commonly built depending on users' interaction and clients fetch data as it becomes necessary to create specific HTML views. Following diagram illustrates an example of a common scenario, where HTML views are built depending on URL (can be "#/hash", browser history, query string, whatever) as a user navigates between an `items list view` and `item details view`, in an administrative interface.

![Simple implementation](https://robertoprevato.github.io/demos/kingtable/images/simple-implementation.png)

Displaying views depending on URL is a best practice, as it enables users to restore context upon page refresh, using bookmarks, sharing links or using the browser back and forth buttons. For example, displaying item details depending on `click` events instead of page URL would degrade application usability, as it wouldn't support restoring context on page load.

A working implementation may look like this:
1. User navigates to a products list page
2. The client does a web request to fetch items list; when response comes, it displays the table of items
3. User clicks on a link to an item's details view. 
4. The client does a web request to fetch item details; when response comes, it displays the details view
5. User navigates back to items' list page;
6. The client does a web request to fetch items list; when response comes, it displays the table of items

When users navigate frequently between documents lists (table view) and item details, HTML controls may be rebuilt frequently, causing data to be fetched more often than necessary. If data is not supposed to change every few seconds, why a client should download data to build the interface every few seconds?

### A better approach
Following diagram illustrates a better approach:
![Better implementation](https://robertoprevato.github.io/demos/kingtable/images/better-implementation.png)

1. User navigates to a products list page
2. A table must be rendered, so the client:
3. Checks if there is _recent_ data with _same 
filters_ available.
4. There is no recent data, so data is fetched with an AJAX call
5. User clicks on a link to an item's details view
6. The client does a web request to fetch item details
7. When response comes, the client displays the details view
8. User goes back to table page
9. The client has recent data with same filters, so it uses it and displays a table immediately - the user is happy

The same principle applies to item details view, but here is shown only for the table control, for the sake of simplicity.

The objective is to obtain this situation:

![Table detail](https://robertoprevato.github.io/demos/kingtable/images/table-cache-detail.png)

Two more elements come into play:
* definition of `recent`: how to tell if a resource is recent?
* definition of `same`: how to tell if a resource is the same as before?

## The standard way to do it
The standard way to deal with this problem is using HTTP GET (the client does AJAX requests using GET method, the server handles them), and having the server returning responses with [`Cache-Control`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control) information and proper configuration.

The definition of `recent` comes from the server side in form of `Cache-Control` response header: the server tells the client how long the response data should be used.

An example of "Cache-Control" header that describes a content that should be used at most 15 minutes (900 seconds) looks like this:
```js
 "Cache-Control": "max-age: 900"
```

It's like when you buy yoghurt: it has an expiration date printed on its package, the producer is giving clients a recommended deadline. It's then up to consumer to take action and use this information. You may ignore the expiration date and eat the yoghurt after it, or buy another yoghurt before the first expires.
The only difference is that when we navigate the web we have an intermediary (client, the browser) that takes care of expiration times for us; so to be more precise is like if we sent a robot to purchase yoghurt and administer the fridge for us.

The definition of `same` is taken from URL: if the URL is exactly the same as one used before, then it's supposed to refer to the same resource. This is true only for resources that can be cached, because a method at the same URL may very well return ever changing responses, for example `/api/current-time`.

Browsers are implemented to take into consideration this response header and handle it, so programmers only need to use HTTP GET and use `Cache-Control` headers, to obtain caching quite easily. No change is required on code that creates AJAX requests, as browser handles them.

[![HTTP GET and Cache-Control](http://i3.ytimg.com/vi/quRT5_IzP-0/maxresdefault.jpg)](https://youtu.be/quRT5_IzP-0)

> Note: together with `Cache-Control`, it's possible to use also `ETag` header, which allows to specify a "key" that describes the state of an object. If server returns an `ETag` together with a `Cache-Control` header, the client will send back this `ETag` to the server, once cached object reaches its expiration. Server side logic can then use this `ETag` to determine if the object existing on the client is still actual (unchanged) and if so, return HTTP Status 304 (Unchanged) to client - saving bandwidth and eventually other resources, if the response object requires computation power.

This only works (and actually makes sense) using HTTP GET method and transmitting all filters criteria inside the URL. The usual way to do so is using a query string. Building query strings requires some attention, too, since things that are equivalent are not the _same_.

Following requests won't share the same cache, even if they look equivalent in what they represent:
```bash
https://example.com/api/products?page=1&size=30

https://example.com/api/products?size=30&page=1
```

### What if you can't use HTTP GET?
Sometimes using HTTP GET is not an option.

* using GET for sensitive data is considered a bad idea, for good reasons (server logs, browsers history, possibility of leaking in URL Referrer)
* when passing filters inside URL, whether parameters should be considered _sensitive information_ is controversial and subject to interpretation: for example, in banking systems even a transaction ID is considered to be sensitive and search string may be very well considered sensitive information in many circumstances (users may be searching for words that should be kept private and not appear in HTTP logs on the server or in browsers logs)

If the objectives are:
1. to display a list of items
2. to transmit filters criteria through HTTP POST, to secure them
3. to cache results for few minutes, to reduce the number of AJAX requests when fetching

HTML5 Web Storage API (`localStorage` and `sessionStorage`) are a good fit to implement caching on the client side, allowing to implement even complex expiration policies.

But it requires logic to:
* define when filters are the same as previous request
* define what means recent (checking timestamps and configuration)
* wrap methods that fetch data, to use cached data when possible

### Icons credits
Icons in above diagrams have been downloaded from [http://www.flaticon.com/](http://www.flaticon.com/).
----------------------
| Icon        | Author           |
|-------------|------------------|
| server      | http://www.freepik.com |
| girl        | http://www.freepik.com |
| clock       | http://www.flaticon.com/authors/prosymbols |
