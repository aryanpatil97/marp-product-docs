---
marp: true
title: AwesomeApp — Product Documentation
author: Technical Writer
theme: custom
paginate: true
header: "**AwesomeApp Docs**"
footer: "Contact: 23f1000968@ds.study.iitm.ac.in — Page $page of $total"
---

<!-- _class: lead -->

# Contact

23f1000968@ds.study.iitm.ac.in

---

![bg cover](images/bg.png)

# Overview

This product documentation is authored in **Marp** and kept in version control for easy maintenance and export (HTML/PDF/PPTX).

- Source of truth: `slides.md`
- Export with Marp CLI
- Hosted on GitHub Pages if needed

Note: Background image applied via `![bg cover](...)` to satisfy the requirement.

---

<!-- _class: lead -->
<!-- _backgroundColor: #0b132b -->
<!-- _color: #e2e8f0 -->

# Custom Styling via Directives

Directives can style a single slide without changing the whole theme:

- `_backgroundColor` sets slide background
- `_color` sets text color
- `_class: lead` increases typographic scale

Note: These are **Marp directives** embedded as HTML comments.

---

## Code Samples

```python
def fib(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a
```

```javascript
export const sum = (a, b) => a + b;
console.log(sum(2, 3));
```

```css
:root { --accent: #2563eb; }
pre code { font-size: 0.9em; }
```

Note: Code blocks are highlighted automatically by Marp.

---

## Mathematical Equations (Algorithmic Complexity)

Inline: $O(n \log n)$

Block:

$$
T(n) = 2T\left(\frac{n}{2}\right) + O(n) \Rightarrow O(n \log n)
$$

Note: Use `$...$` for inline and `$$...$$` for block math.

---

## Tables & Lists

| Component | Status | Owner |
| --- | --- | --- |
| API | Stable | Platform Team |
| Web UI | Beta | Frontend Team |

- Versioned docs under Git
  - Branch per release
- CI step to export HTML/PDF for distribution

Note: Keep slides minimal and scannable.
