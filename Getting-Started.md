FSLDOM is available in two formats:
- as an ES6 module that can be included via an import statement
- as an [IIFE](https://developer.mozilla.org/en-US/docs/Glossary/IIFE) which creates a global variable `fD`

Each format is available as minified and uncompressed bundles. The minified versions are recommended for production.

## Installation Options
1) Link directly to FSLDOM (hosted on [Netlify's ADN](https://www.netlify.com/products/edge/))
```js
  import fD from 'https://fsldom.dev/2.0.0/fsldom-es.min.js';
```
```html
  <script src="https://fsldom.dev/2.0.0/fsldom.min.js"></script>
```
2) [Download FSLDOM](https://fsldom.dev) and reference it locally
```js
  import fD from './local/path/to/fsldom-es.min.js';
```
```html
  <script src="local/path/to/fsldom.min.js"></script>
```
