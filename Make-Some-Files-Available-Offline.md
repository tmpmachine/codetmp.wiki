Register file path that need to be available in offline mode in `codetmp/sw.js`.

```javascript
self.addEventListener('install', function(event) {
  
  // files listed below will be cached for offline browsing
  let urls = [
    '/',
    '/css/style.css',
    '/assets/ace/ace.js',
    '/assets/ace/theme-codetmp.js',
  ..
```

Don't forget to increase `cacheVersion`.
```js
let cacheVersion = '7.2782';
```