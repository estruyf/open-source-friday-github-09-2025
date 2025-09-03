---
theme: unnamed
layout: intro
image: https://cdn.prod.website-files.com/5e9996a6531fea7d1003b18e/671d126b8181dd03367e1626_Main%20Stage-optimized.webp
---

# Present like a pro: <b>code</b>, <b>demo</b>, and <b>slides</b> — all in VS Code, Cursor, Windsurf, ...

## <b>Demo Time &mdash; Elio Struyf</b>

---

# What typically <b>goes wrong</b> during sessions?

- Too many distractions:
  - Notifications
  - Applications
  - Hover panels
  - Tabs
- Context switching
- Opening the wrong file, typos, etc.
- Forgetting the next step
- Etc...

---

# Some things can be <b class="good">fixed with settings</b>

```json
{
  // Use a light theme
  "workbench.colorTheme": "Demo Time Light",
  // Font size
  "editor.fontSize": 20,
  "terminal.integrated.fontSize": 25,
  // Cursor style
  "editor.cursorStyle": "block",
  "editor.cursorBlinking": "expand",
  "workbench.colorCustomizations": {
    "editorCursor.foreground": "#FF0000"
  },
  // Disable hover panels
  "editor.hover.enabled": false
}
```
