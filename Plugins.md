# Excel CS Export
`kingtable.xlsx.js`
Plugin for **client side** export to Excel (xlsx). It is sufficient to add the plugin to page scripts: export menu will have automatically a new entry.

![Export to xlsx](https://robertoprevato.github.io/demos/kingtable/images/xlsx-export.gif)

### Dependencies:
* [https://github.com/SheetJS/js-xlsx](https://github.com/SheetJS/js-xlsx)

---
**Polyfill**: only for browsers that do not implement native `Blob` object
* [https://github.com/eligrey/Blob.js](https://github.com/eligrey/Blob.js/)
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
Additional options in xlsx plugin.

### excelWorkbookName
Workbook name for exported .xlsx.
* type: string
* default: "data"

### excelCellPadding
Cell width padding.
* type: number
* default: 0

### excelCellMinWidth
Cell minimum width. Cells are sized automatically, depending on their content; this option allows to also define a minimum width for all cells.
* type: number
* default: 0

### excelAllStrings
Whether all values should be exported as strings; instead of converting JavaScript dates to Excel dates, and keeping Numbers as such.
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