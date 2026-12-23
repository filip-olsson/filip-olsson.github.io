# Personal page of Filip Olsson

All the text is in `index.html`.

## Change something

1. Click `index.html` in the list of files, then the pencil at the top right.
2. Make the change.
3. Click **Commit changes**, then **Commit changes** again. The page updates within about ten minutes.

## Add a publication

Copy one block, paste it at the top of the list under Publications, and change the text:

```html
<li>
  <a href="https://doi.org/...">Title of the article</a>
  <details>
    <summary><span>With Co-author, <i>Journal</i>, 2027</span> <b>Abstract</b></summary>
    <p>The abstract.</p>
  </details>
</li>
```

## Papers under review

These are described by topic instead of title, so that a reviewer who searches for the title does not end up here. The label to the right is the `<span>` at the top of each block:

```html
<li>
  <span>Under review</span>
  Topic of the paper
  <details>
    <summary><span>With Co-author</span> <b>Summary</b></summary>
    <p>Some background, what the paper does, and the results.</p>
  </details>
</li>
```

For a revise and resubmit, use `<span class="rr">R&R</span>` instead. When you submit a working paper, move it here and replace its title. When a paper is accepted, delete it here and add it under Publications with its real title and abstract. The CV follows the same rule.

## Grants

The amount is the `<span>` at the end of each block. To add one to a smaller grant, write it after the name:

```html
<li>Name of the foundation, 2025 <span>SEK 20,000 (€1,800)</span></li>
```

## Change the research themes

Each block from `<article>` to `</article>` is one theme, with a heading and a short text. Delete a block to remove a theme, or copy one to add another.

## Change the CV or the photo

Click **Add file**, then **Upload files**, and drag in the new file. The names have to stay the same:

- `Filip_Olsson_CV.pdf`
- `photo.jpg` (upright, at least 460 pixels wide)

## The other files

`style.css` decides how the page looks, `icon.png` is the small picture in the browser tab, and the three `source` files are the typefaces.
