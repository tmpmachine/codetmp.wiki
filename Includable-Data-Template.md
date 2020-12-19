Code below will replace this tag with `data.json` file content. Works with both single and double quote. Do not use extra spaces.

```html
<file src="data.json"></file>
<file src='response.json'></file>
```

Below snippet is also valid. You can include other file anywhere on your code.
```html
<script>
  let gameData = <file src="data.json"></file>;
</script>
```