## Update Note
As of v7.3, this is the new format to structure component file for better reading and debugging across components.  

## File Directory
Save your component at `codetmp/js/components/` or related subdirectory.

## IIFE
```js
// Always `use strict` to makes it easier to write "secure" JavaScript.
"use strict"; 
(function() {

  // component's body goes here

})();
```

## Component Body Structure
CodeTMP use function factory to avoid trouble with `this` context.
```js

function FileTreeComponent() {

  // component scoped variables
  const SELF = {
    foo: 20,
    bar: "file-tree",
  };

  SELF.init = function() {

  };
  
  function someInnerMethod() {
  
  }
  
  return SELF;

}



let fileTree = new FileTreeComponent();
// pass component file name and component object
registerComponent('file-tree', fileTree);
// optional component initialization
fileTree.init(); 
```


## Loading The Component Files
Open `codetmp/index.js` and insert your component path in existing queue group or create a new one.
```js
componentLoader.load([
  // .
  // .
  // .

  /* Create a new queue group to load 
     component after some core features is ready. */
  {
    urls: [
      'js/components/file-tree.js',
    ],
    callback: function() {
      /* Optional callback after all listed urls above are loaded 
         either successful or failed, e.g. notify user for features
         availability.

         To minimize index.js file size, it's best to write a init function
         inside component file to make sure component successfully loaded. */
    },
  },

  // .
  // .
  // .
]);
```

## Make if Available Offline
Read more : [Make Some Files Available Offline](https://github.com/tmpmachine/codetmp/wiki/Make-Some-Files-Available-Offline).