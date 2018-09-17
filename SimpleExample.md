Given this JSON string:

```
[
  {
    "name": "tap",
    "price": 49.99,
    "quantity": 10,
    "active": true,
    "owner": null,
    "since": "2018-09-07"
  },
  {
    "name": "sink",
    "price": 99.99,
    "quantity": 100,
    "active": false,
    "owner": null,
    "since": "2018-09-02"
  }
]
```

The following code ...

```
Tranquil.parse(json)
  .read(
    "name, price, quantity",
    "quantity = 10 and name like 'ta' and owner is null "
  )
```

... will return:

```
{
  "name": "tap",
  "price": 49.99,
  "quantity": 10
}
```