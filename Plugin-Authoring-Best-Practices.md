# Errors

When throwing errors, you __must__ include the `.position` of the rule or declaration. Example:

```js
if (declaration.name !== 'something') {
  var err = new Error('this declaration name isn\'t "something"')
  err.position = declaration.position
  throw err
}
```