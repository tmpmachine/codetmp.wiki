# Create a File
Create a new file on current path.
```js
fetch('/codetmp/files', {
  method: 'POST',
  body: JSON.stringify({
    name:'app.data',
    content: 'Hello world',
  }),
});
```

You can create file on a specific path by specifying `path` key on request body.
```js
fetch('/codetmp/files', {
  method: 'POST',
  body: JSON.stringify({
    name:'app.data',
    content: 'Hello world',
    path: 'data/',
  }),
});
```