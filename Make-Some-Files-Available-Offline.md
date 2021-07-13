Make sure to make changes to cached file name (and path) in `codetmp/sw.js` if the file is included as a cache. Otherwise that specific file won't be accessible when going offline.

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

Don't forget to increase cache version.
```js
let cacheVersion = '7.2782';
```