```javascript
// get file
let file = await fileManager.get({fid:'2515', type: 'files'})

// made some changes
file.content = '';

// store file
fileManager.update(file, 'files')
```