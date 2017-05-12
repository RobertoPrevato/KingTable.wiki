## Excel CS Export
Plugin for **client side** export to Excel (xlsx) feature.

![Export to xlsx](https://robertoprevato.github.io/demos/kingtable/images/xlsx-export.gif)

Dependencies:
* [https://github.com/SheetJS/js-xlsx js-xlsx](https://github.com/SheetJS/js-xlsx)
* [https://github.com/eligrey/Blob.js/ Blob.js](https://github.com/eligrey/Blob.js/)

Example:
```html
  <!-- Excel export -->
  <script src="scripts/xlsx.core.min.js"></script>
  <script src="scripts/blob.js"></script>

  <script src="scripts/kingtable.js"></script>
  <script src="scripts/kingtable.xlsx.js"></script>
```

## Options
TODO: description.
```js
KingTable.defaults.excelWorkbookName = "data";
KingTable.defaults.excelCellPadding = 0;
KingTable.defaults.excelCellMinWidth = 0;
KingTable.defaults.excelAllStrings = false;
```
