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

When users navigate frequently between documents lists (table view) and item details, HTML controls may be rebuilt frequently, causing data to be fetched more often than necessary; that is, more often than it's likely to change. If data is not supposed to change every few seconds, why a client should download data to build the interface every few seconds?

### A better approach
A better approach consists of caching the response of requests, when possible, and use cached data for following requests having equivalent parameters; thus reducing the number of web requests reaching the server.

[![Table detail](https://robertoprevato.github.io/demos/kingtable/images/table-cache-detail.png)](https://robertoprevato.github.io/demos/kingtable/images/table-cache-detail.png)

Two more elements come into play:
* definition of `recent`: how to tell if a resource is _recent_?
* definition of `same`: how to tell if a resource is the _same as before_?

## The standard way to do it
The standard way to deal with this problem is using HTTP GET and making the server return responses with [`Cache-Control`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control) header and proper configuration.

The definition of `recent` comes from the `Cache-Control` response header: the server tells how long the response data should be used.
An example of "Cache-Control" header that describes a content that should be used at most 15 minutes (900 seconds) looks like this:
```js
 "Cache-Control": "max-age: 900"
```

It's like when one buys yoghurt: it has an expiration date printed on its package, the producer is giving clients a recommended deadline. It's then up to the consumer to take action and use this information. One may ignore the expiration date and eat the yoghurt after it, or buy another yoghurt before the first expires.

The definition of `same` is taken from URL: if the URL is exactly the same as one used before, then it's supposed to refer to the same resource. This is true only for resources that can be cached, because a method at the same URL may very well return ever changing responses, for example `/api/current-time`.

Browsers are implemented to handle this response header transparently, so programmers only need to use HTTP GET and use `Cache-Control` headers, to obtain caching quite easily: no change is required on code that creates AJAX requests.

[![HTTP GET and Cache-Control](http://i3.ytimg.com/vi/quRT5_IzP-0/maxresdefault.jpg)](https://youtu.be/quRT5_IzP-0)

This only works (and actually makes sense, in practice) using [HTTP GET¹](#note-1) method and transmitting all filters criteria inside the URL. The usual way to do so is using a query string.

If using HTTP GET is possible, this is the recommended way to cache results on the client side and improve user experience.

### What if HTTP GET cannot be used?
Sometimes using HTTP GET is not an option.

* using GET for sensitive data is considered a bad idea, for good reasons (server logs, browsers history, possibility of leaking in URL Referrer)
* when passing filters inside URL, whether parameters should be considered _sensitive information_ is sometimes controversial and subject to interpretation: for example, in banking systems even a transaction ID may be considered sensitive and search string may be very well considered confidential information in some circumstances (users may be searching for words that should not appear in HTTP logs on the server or in browsers history)

However, when the objectives are:
1. to do a read only operation on the server side
2. to transmit filters criteria through HTTP POST, to secure them in request body
3. to cache results for a limited span of time, to save resources and improve users' experience

nothing forbids to create alternative solutions that define when a request may reuse the response of a previous request and the meaning of 'recent' (expiration policy).

### LRU Caching mechanism in KingTable library
As mentioned previously, a client side caching mechanism has been implemented for the KingTable library, using storages from HTML5 Web Storage API (`localStorage` and `sessionStorage`) or [compatible objects²](#note-2). Before generating AJAX requests with a given set of parameters, cache is scanned for response data that was obtained with equivalent parameters. If no data is found, an AJAX request is generated; and its response data is cached for following requests. Cached objects include not only the response data, but also expiration time (so they can be discarded and removed if they're old) and request input parameters. For every given request the last _n_ most recent responses are cached (Least Recently Used resources), to cap cache size and to make caching useful.

Caching mechanism is configurable, so users of the library can disable it, specify max age of cached items, maximum number of cached items (LRU size), and even the storage to cache items. `sessionStorage` is used by default, so cache is automatically removed when the [browser is closed³](#note-3). A custom implementation of storage can be otherwise used to cache items in page memory, only as long as page stays open and is not reloaded, which can be a good option in SPA.

_Following code shows how to use in-memory custom storage included in KingTable library_
```js
// To configure KingTable to use in-memory store globally:
KingTable.prototype.getDataStore = function () { return KingTable.stores.memory; }

// To configure a single instance of KingTable to use in-memory store:
var instance = new KingTable({ ... }, {
   getDataStore: function () {
     return KingTable.stores.memory;
   }
});
```
_[Source code of in-memory storage.](https://github.com/RobertoPrevato/KingTable/blob/master/source/code/scripts/data/memstore.js)_

## And that's all!
Easy caching that works in any circumstance and can be configured as needed!

***
Notes
<div style="font-size:12px">
 <p>
 <a name="note-1">1.</a> The HTTP1.1 (in the past) and HTTP/2 specifications, say that HTTP POST requests containing a `Cache-Control` <em>may</em> be cached. HTTP/2 specification actually says that HTTP POST responses can be cached when a `Content-Location` header is specified as well, but only for following GET requests. In practice, this is not how browsers are implemented. Tests using latest Chrome, Firefox and Opera reveals how cache is **not** used when using HTTP POST, even if a `Cache-Control` header is sent from server to client, and even with `Content-Location`, even when following requests to the same URL are done with GET.
 </p>
 <p>
 <a name="note-2">2.</a> The principle of duck typing has been applied, so any object implementing the interface of storage objects works (<em>getItem, setItem, removeItem, clear</em>). Alex Martelli (2000): <em>"don't check whether it IS-a duck: check whether it QUACKS-like-a duck, WALKS-like-a duck, etc, etc, depending on exactly what subset of duck-like behaviour you need to play your language-games with."</em>.
 </p>
 <p>
 <a name="note-3">3.</a> Web Storage API is safe from attacks coming from other websites, as every cache is only readable from the same web domain, however the sessionStorage should be cleared automatically upon user's log out (the user could leave the browser open after logging out, potentially exposing cache data to other users using the same browser)</em>.
 </p>
</div>

***

Useful links

[mnot’s blog - Caching POST (24/09/2012)](https://www.mnot.net/blog/2012/09/24/caching_POST)

[ebay tech blog - Caching HTTP POST Requests and Responses (08/20/2012)](http://www.ebaytechblog.com/2012/08/20/caching-http-post-requests-and-responses/)

[Wikipedia - Duck typing](https://en.wikipedia.org/wiki/Duck_typing)

***

Icons credits
[http://www.flaticon.com/](http://www.flaticon.com).

| Icon        | Author           |
|-------------|------------------|
| clock       | Prosymbols - http://www.flaticon.com/authors/prosymbols |
| girl        | Freepik - http://www.freepik.com |
| server      | popcorn art - http://www.flaticon.com/authors/popcorns-arts |
