The KingTable library implements a Least Recently Used (LRU) caching mechanism, to reduce the amount of AJAX requests and improve users' experience.
Following diagrams illustrate the concepts behind this design decision and how it is implemented.

## Abstract
In modern web applications, HTML controls are commonly built depending on users' interaction and data is fetched as it becomes necessary to create specific HTML views. Following diagram illustrates an example of a common scenario, where specific HTML views are built depending on URL (could be "#/hash", browser history, query string, whatever) as a user navigates between an `items list view` and `item details view`, in an administrative interface. Displaying specific views depending on URL is a best practice, as it allows users to restore context upon page refresh, using bookmarks, sharing links or using the browser back and forth buttons. For example, displaying item details depending on `click` event instead of page URL would degrade application usability, as it wouldn't support to restore context on page load.

### Direct approach
A direct approach is as follows:
![Direct implementation](https://robertoprevato.github.io/demos/kingtable/images/simple-implementation.png)

1. User navigates to a products list page
2. A table must be rendered, so the client performs AJAX request to fetch items list; when response comes, it displays the table of items
3. User clicks on a link to an item's details view. 
4. An item details view must be rendered, so the client performs AJAX request to fetch item details; when response comes, it displays the details view
5. User navigates back to items' list page;
6. A table must be rendered, so the client performs AJAX request to fetch items list; when response comes, it displays the table of items

When users navigate frequently between documents lists (table view) and item details, HTML controls may be rebuilt frequently, making this implementation slightly inefficient. If data is not supposed to change every few seconds, why client should download data to build the interface every few seconds?

> Ehi, can't I just use HTTP GET and `cache-control` header!?

One could use HTTP GET and `cache-control` header to cache contents on the client side, but this would pose some other challenges that are not of easy resolution. {...} TODO: continue

### A better approach
A better approach is as follows:
![Better implementation](https://robertoprevato.github.io/demos/kingtable/images/better-implementation.png)

1. User navigates to a products list page
2. A table must be rendered, so the client:
3. first checks if is there recent data with same 
filters available? If so, it uses it directly, otherwise it performs AJAX request to fetch items list; when response comes, it caches the response and displays the table of items
4. There is no recent data, so data is fetched with an AJAX call
5. User clicks on a link to an item's details view
6. An item details view must be rendered, so the client performs AJAX request to fetch item details; when response comes, it displays the details view
7. User navigates back to items' list page;
8. A table must be rendered, so the client performs AJAX request to fetch items list; when response comes, it displays the table of items

Of course, the same principle can be applied to item details view, but here for the sake of simplicity, the caching logic is displayed only for the table control. The KingTable library takes care of the tables, only.

### Closer look to caching
HTML5 Web Storage API (`localStorage` and `sessionStorage`) are a good fit to implement caching on the client side, allowing to implement even complex expiration policies.
![Table detail](https://robertoprevato.github.io/demos/kingtable/images/table-cache-detail.png)

---
![LRU Caching](https://robertoprevato.github.io/demos/kingtable/images/lru-caching-01.png)

<!--
1. A user visits a page;
2. The client (browser) downloads static files from web server and builds the web interface. While building the interface, JavaScript logic triggers AJAX requests to fetch data to build portions of the page
-->