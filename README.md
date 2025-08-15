# Marp Product Documentation

This repository contains a **Marp (Markdown Presentation)** deck for product documentation. It includes:
- Your email in the slides
- A custom theme (`themes/custom.css`) and `theme: custom` in front matter
- Page numbers (`paginate: true` with footer showing `$page/$total`)
- A slide with a **background image** (`images/bg.png`)
- Custom styling via **Marp directives** (`_backgroundColor`, `_color`, `_class`)
- **Math equations** for algorithmic complexity
- **Code blocks** with syntax highlighting

## Raw GitHub URL
Once pushed to GitHub as `marp-product-docs`, the raw URL will be:

```
https://raw.githubusercontent.com/aryanpatil97/marp-product-docs/main/slides.md
```

## Export examples (using Marp CLI)

```bash
# HTML for web
marp slides.md -o dist/slides.html --allow-local-files

# PDF
marp slides.md --pdf --allow-local-files -o dist/slides.pdf

# PowerPoint
marp slides.md --pptx -o dist/slides.pptx
```
