You can custom you `/post` page with a `_index.md`.

Place the `_index.md` in `content/post`.

For example, paste below in `_index.md`:

```markdown
---
title: archives
---

Archives for all articles.

```

These will be rendered as:

```html
<h2 class="ui header">
  {{ .Title }} <!-- title: archives -->
  <div class="ui grey sub header">{{ .Content }}</div> <!-- Archives for all articles. -->
</h2>
```
