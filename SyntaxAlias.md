Tranquil supports aliasing projections so that you can rename the attributes returned by Tranquil.

The syntax is `<attribute name> as <alias>`. For example, given the following JSON:

```
{
  "name": "sink",
  "price": 99.99,
  "quantity": 100,
  "active": false,
  "owner": null,
  "since": "2018-09-02"
}
```

The projection: `name, quantity as numberOf` will return the following:

```
{
  "name": "sink",
  "numberOf": 100
}
```