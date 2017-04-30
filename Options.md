Following is a list of options offered by KingTable library, including events and callback methods.

## getTableData
Type: function, returning a Promise (or object that quacks like a Promise)
Allows to define a function that returns data required to render the table itself.
This is commonly necessary, for example, when an AJAX request is required to fetch filters information (e.g. an array of possible types for a `select` element, a minimum value for a selectable date, etc).
By default, the result of the AJAX request is cached in the `localStorage`.
* Extensibility point.

## storeTableData
Type: boolean
Whether to store the result of the `getTableData` function in the storage returned by `getDataStorage` function (default HTML5 `localStorage`).

> TODO