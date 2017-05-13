## Excel CS Export
`kingtable.xlsx.js`
Plugin for **client side** export to Excel (xlsx) feature. It is sufficient to load the plugin: export menu will have automatically a new entry.

![Export to xlsx](https://robertoprevato.github.io/demos/kingtable/images/xlsx-export.gif)

### Dependencies:
* [https://github.com/SheetJS/js-xlsx js-xlsx](https://github.com/SheetJS/js-xlsx)

---
**Polyfill**: only for browsers that do not implement native `Blob` object
* [https://github.com/eligrey/Blob.js/Blob.js](https://github.com/eligrey/Blob.js/)
---

Example:
```html
  <!-- Excel export -->
  <script src="scripts/xlsx.core.min.js" async></script>
  <script src="scripts/blob.js" async></script>

  <script src="scripts/kingtable.js"></script>
  <script src="scripts/kingtable.xlsx.js"></script>
```

## Options
Additional options in XLSX plugin.

### excelWorkbookName
Workbook name for exported .xlsx.
* type: string
* default: "data"

### excelCellPadding
Cell width padding.
* type: number
* default: 0

### excelCellMinWidth
Cell minimum width.
* type: number
* default: 0

### excelAllStrings
Cell minimum width.
* type: boolean
* default: false

```js
KingTable.defaults.excelWorkbookName = "data";
KingTable.defaults.excelCellPadding = 0;
KingTable.defaults.excelCellMinWidth = 0;
KingTable.defaults.excelAllStrings = false;
```

## Regional
Extra regional key: 
```js
regional.en.exportFormats.xlsx // en: "Excel (.xlsx)"
```

## Future improvements
I am planning to make it possible, to export a bigger number of items, compared to currently displayed ones (currently it only supports exporting the items that are visible on page).

I am also planning to create examples of server side export to Excel (maybe in C# or Python, maybe both).