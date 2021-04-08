Easily include file content with reserved `<file>` tag.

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