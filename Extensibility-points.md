The KingTable library offers several extensibility points, to simplify the programmer's life. Following paragraphs describe them.

## KingTable.Schemas.DefaultByName
`KingTable.Schemas.DefaultByName` allows to define default `columns` properties by property name.

### Example:
It's necessary to display items with decimal amount and currency in several tables, and it's desirable to display the currency close to the formatted amount, and not in a separated column.
```js
    { amount: 10.45, currency: "PLN" },
    { amount: 100.50, currency: "EUR" },
    { amount: 54.45, currency: "PLN" },
    { amount: 22.30, currency: "EUR" },
    { amount: 65.45, currency: "PLN" },
    { amount: 70.45, currency: "DKK" },
    { amount: 80.45, currency: "DKK" }
```

**Solution**:
Using `KingTable.Schemas.DefaultByName`.

```js
  // extend schemas with default configuration by property name
  KingTable.Schemas.DefaultByName.amount = {
    format: function (value, item) {
      // NB: internally it utilizes the Intl.NumberFormat HTML5 API to format
      // numbers (it could be unavailable in certain browsers)
      return KingTable.NumberUtils.format(value) + " " + item.currency;
    }
  };

  var table = new KingTable({
    // option to feed data (data: collection or url: "url")
    element: document.getElementById("container"),
    columns: {
      currency: { secret: true } // hide currency property, to not display it twice
    }
  });
```

## KingTable.Schemas.DefaultByType
`KingTable.Schemas.DefaultByType` allows to define default `columns` properties by property type.
> TODO