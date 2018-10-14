HyperMD Plugins (aka. PowerPacks)


- [How to Use?](#how-to-use)
- [**Plugin List**](#plugin-list)
  - [Math Renderer](#math-renderer) -- Render Math TeX formulas
  - [Emoji](#emoji) -- Provide better emoji icon, dict and more
  - [Code Renderer](#code-renderer) -- Turn code-blocks into diagrams, charts, debugger and more!
- [More...](#more)

-----

## How to Use?

Easy! Load plugins before creating your editor.

- **for webpack / parcel bundlers**: `import "hypermd-xxx"` after importing "hypermd"
- **for requirejs and AMD loaders**: add `"hypermd-xxx"` to your dependencies 
- **for plain browser env**: add related HTML tags after HyperMD's

Note:

1. **Some plugins might require further configuring** (they are marked with 🔧).
2. **For RequireJS**, don't forget to configure related packages' entry filename. *Example*:

```js
requirejs.config({ packages: [
  { name: "hypermd-katex", main: "index.js" },
  { name: "katex", main: "dist/katex.min.js" },
]})
```

---------------

## Plugin List

| ⭐ | **Highly Recommended**  |
|:----|:----|
| 🧓 | **Support Plain Browser Env**:  You can even use it without module loader or requirejs |
| 🔧 | **Need Configuring**: Please visit its homepage, or read its README. |

### Math Renderer

- **[hypermd-katex](https://github.com/HyperMD/hypermd-katex)** 🧓⭐ -- Use KaTeX to render TeX formulars. [(demo)](https://hypermd.github.io/hypermd-katex/example/)
- **[hypermd-mathjax](https://github.com/HyperMD/hypermd-mathjax)** 🧓🔧 -- Use MathJax to render TeX formulars. [(demo)](https://hypermd.github.io/hypermd-mathjax/example/)

### Emoji

- **[hypermd-emojione](https://github.com/HyperMD/hypermd-emojione)** 🧓 -- Use emojione to display and lookup emojis. [(demo)](https://hypermd.github.io/hypermd-emojione/example/)
- **[hypermd-twemoji](https://github.com/HyperMD/hypermd-twemoji)** 🧓 -- Use twemoji to display emojis. [(demo)](https://hypermd.github.io/hypermd-twemoji/example/)

### Code Renderer

- **[hypermd-mermaid](https://github.com/HyperMD/hypermd-mermaid)** 🧓🔧⭐ -- Use [mermaid](https://mermaidjs.github.io/) to render 'mermaid' code blocks into charts and diagrams! [(demo)](https://hypermd.github.io/hypermd-mermaid/example/)
- **[hypermd-flowchart](https://github.com/HyperMD/hypermd-flowchart)** 🧓 -- Use [flowchart.js](https://flowchart.js.org/) to render 'flowchart' code blocks! [(demo)](https://hypermd.github.io/hypermd-flowchart/example/)

## More

Your awesome plugins are not listed here? Feel free to edit this page!

Also, don't miss other fantastic plugins in this universe. [Search more plugins on GitHub](https://github.com/search?q=topic%3Ahypermd-plugin&type=Repositories)