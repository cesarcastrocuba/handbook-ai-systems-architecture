# Figures

Keep original images under manuscript/images/ and use a path relative to the chapter. Chapter
diagrams follow the second half of this page.

```markdown
![A short caption.](../images/my-figure.svg){#fig-my-figure fig-alt="Describe the relationship shown, not the file name." width="90%"}

See @fig-my-figure.
```

Use an explicit fig- identifier, a meaningful caption and alt text. Keep labels unique across the
book. SVG is suitable for diagrams; PNG and JPEG suit raster images. Use local files: builds are
reproducible and do not fetch remote images. For Word compatibility, keep SVGs simple (basic shapes,
paths and text); avoid scripts, foreignObject, external fonts/styles/images, and interactive SVG.
Complex SVG features may render differently in Word and LibreOffice. Prefer PNG when a diagram
cannot be expressed portably. Size the figure with a relative width; keep text readable in print.

HTML provides a native List of Figures; PDF has its own list and DOCX has a native field with cached
linked titles. Word can update that field for page numbers. book.md keeps the caption and omits the
image binary, so the Markdown edition remains a single file. Inspect every edition before release.

## Chapter diagrams

Chapter diagrams are structure-only Graphviz sources in `assets/diagrams/src/*.dot`: nodes, labels,
edges, clusters and at most one `class="focal"` node, without colours, fonts or sizes. DiagramForge
draws them in the `transparent` house style to `assets/diagrams/rendered/*.png` and records the hashes
in `assets/diagrams/render-manifest.json`:

```bash
python -m diagramforge.graphviz --root .          # render every source
python -m diagramforge.graphviz --root . --check  # verify the manifest without Graphviz
```
