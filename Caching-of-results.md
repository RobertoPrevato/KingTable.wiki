The KingTable library implements two strategies to enable caching of table results:
* it defaults to HTTP GET method when fetching results from server side and implements code to generate alphabetically sorted [query strings](https://en.wikipedia.org/wiki/Query_string) of filters parameters (for example `?page=4&size=30&sortBy=name&timestamp=2017-05-07T00%3A50%3A06.001Z`)
* it implements a Least Recently Used (LRU) caching mechanism, to reduce the amount of AJAX requests even when HTTP POST is used and even when the server is not using `Cache-Control` header

Following documentation describe the concepts behind this design decision.

## Introduction
In modern web applications, data is commonly fetched when it becomes necessary to build HTML views. Following diagram illustrates an example where views are built depending on URL (can be "#/hash", browser history, query string, whatever) as users navigate between an `items list view` and `item details view`, in an administrative interface.

[![Simple implementation](https://robertoprevato.github.io/demos/kingtable/images/simple-implementation.png)](https://robertoprevato.github.io/demos/kingtable/images/simple-implementation.png)

Displaying views depending on URL is a best practice, as it enables users to restore context upon page refresh, using bookmarks, sharing links, using the browser back and forth buttons. For example, displaying item details depending on `click` events would degrade application usability, as it wouldn't support restoring context on page load.

A working implementation may look like this:
1. User navigates to a products list page
2. The client does a web request to fetch items list; when response comes, it displays the table of items
3. User clicks on a link to an item's details view. 
4. The client does a web request to fetch item details; when response comes, it displays the details view
5. User navigates back to items' list page;
6. The client does a web request to fetch items list; when response comes, it displays the table of items

When users navigate frequently between documents lists (table view) and item details, HTML controls may be rebuilt frequently, causing data to be fetched more often than necessary. If data is not supposed to change every few seconds, why a client should download data to build the interface every few seconds?

### A better approach
A better approach consists of making the client cache the response of certain requests and check whether it has cached data with the same filters, before actually contacting the server for following, equivalent requests.

[![Table detail](https://robertoprevato.github.io/demos/kingtable/images/table-cache-detail.png)](https://robertoprevato.github.io/demos/kingtable/images/table-cache-detail.png)

Two more elements come into play:
* definition of `recent`: how to tell if a resource is _recent_?
* definition of `same`: how to tell if a resource is the _same as before_?

## The standard way to do it
The standard way to deal with this problem is using HTTP GET (the client does AJAX requests using GET method, the server handles them), and having the server returning responses with [`Cache-Control`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control) information and proper configuration.

The definition of `recent` comes from the server side, in form of `Cache-Control` response header: the server tells the client how long the response data should be used.
An example of "Cache-Control" header that describes a content that should be used at most 15 minutes (900 seconds) looks like this:
```js
 "Cache-Control": "max-age: 900"
```

It's like when you buy yoghurt: it has an expiration date printed on its package, the producer is giving clients a recommended deadline. It's then up to consumer to take action and use this information. You may ignore the expiration date and eat the yoghurt after it, or buy another yoghurt before the first expires.
The only difference is that when we navigate the web we have an intermediary (client, the browser) that takes care of expiration times for us; so to be more precise is like if we asked someone else to buy yoghurt and administer the fridge for us.

The definition of `same` is taken from URL: if the URL is exactly the same as one used before, then it's supposed to refer to the same resource. This is true only for resources that can be cached, because a method at the same URL may very well return ever changing responses, for example `/api/current-time`.

Browsers are implemented to handle this response header transparently, so programmers only need to use HTTP GET and use `Cache-Control` headers, to obtain caching quite easily: no change is required on code that creates AJAX requests, as browser handles them.

[![HTTP GET and Cache-Control](http://i3.ytimg.com/vi/quRT5_IzP-0/maxresdefault.jpg)](https://youtu.be/quRT5_IzP-0)
<!--
> Note: Together with `Cache-Control`, it's possible to use other headers to control cache. For example the `ETag` header, which allows to specify a "key" that describes the state of an object. If server returns an `ETag` together with a `Cache-Control` header, the client will send back this `ETag` to the server, once cached object reaches its expiration. Server side logic can then use this `ETag` to determine if the object existing on the client is still actual (unchanged) and if so, return HTTP Status 304 (Unchanged) to client - saving bandwidth and eventually other resources, if the response object requires computation power.
-->
This only works (and actually makes sense, in practice) using HTTP GET method and transmitting all filters criteria inside the URL. The usual way to do so is using a query string.

### What if HTTP GET cannot be used?
Sometimes using HTTP GET is not an option.

* using GET for sensitive data is considered a bad idea, for good reasons (server logs, browsers history, possibility of leaking in URL Referrer)
* when passing filters inside URL, whether parameters should be considered _sensitive information_ is controversial and subject to interpretation: for example, in banking systems even a transaction ID is considered to be sensitive and search string may be very well considered sensitive information in many circumstances (users may be searching for words that should be kept private and not appear in HTTP logs on the server or in browsers logs)

However, since the objectives are:
1. to display a list of items (read only operation on the server side)
2. to transmit filters criteria through HTTP POST, to secure them
3. to cache results for a limited span of time, to reduce the number of AJAX requests

HTML5 Web Storage API (`localStorage` and `sessionStorage`) can be used to implement custom caching logic on the client side.

This approach requires to:
* define when filters are the same as previous request (key definition)
* define the meaning of 'recent' (expiration policy)
* wrap methods that fetch data, to use cached data when possible (instead of generating AJAX requests)
* logic to store the last _n_ responses by key (Least Recently Used resources), to avoid 

### LRU Caching mechanism in KingTable library
(WIP)

***

### Icons credits
[http://www.flaticon.com/](http://www.flaticon.com/).

| Icon        | Author           |
|-------------|------------------|
| server      | popcorn art - http://www.flaticon.com/authors/popcorns-arts |
| girl        | Freepik - http://www.freepik.com |
| clock       | Prosymbols - http://www.flaticon.com/authors/prosymbols |
