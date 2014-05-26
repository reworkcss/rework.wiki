To avoid using jsdom, it'd be great if rework had, via a plugin or in the core, the ability to retrieve a stylesheet by the use of a selector.

If we had
```css
body > a {color:red}
a {font-weight:bold}
a.test {font-style:italic}
```
querying
```js
rework.query("body>a.test");  // or similar
```
would return all three of the above mentioned styles.