FSLDOM's API closely matches that of the actual DOM, but requires significantly fewer characters.

- `document.getElementById()` -> `fD.byId()`,
- `document.getElementsByClassName()` -> `fD.byClass()`
- `document.getElementsByTagName()` -> `fD.byTag()`
- `document.querySelector()` -> `fD.query()`
- `document.querySelectorAll()` -> `fD.queryAll()`

`byId` and `querySelector` work exactly the same as they're real DOM counterparts.

`byClass`, `byTag`, and `queryAll` take the same parameters as their counterparts, but return a slightly different result. While the real DOM methods always return a [Node List](https://developer.mozilla.org/en-US/docs/Web/API/NodeList), the FSLDOM methods return a standard JavaScript arrray.