# Tutorial essays

Tutorials, essays on various topics.

- [markdown](https://en.wikipedia.org/wiki/Markdown) based

- with a reasonable support for [TeX](https://en.wikipedia.org/wiki/TeX) mathematical notation

- with [QTikZ](https://man.archlinux.org/man/extra/qtikz/qtikz.1.en) support for simple math diagrams

If you need to write a real document (with table of contents, automatically numbered figures, etc),
this simple solution won't do, you'll need proper LaTeX installed etc.

This markdown based setup suffices for simple essays with an odd math notation or a diagram that you
are still willing to manage manually.

## Prerequisites

Giving instructions for Ubuntu.

- some version of the classic build tool [make](https://www.gnu.org/software/make/)

- [pandoc](https://pandoc.org/) for converting `.md`  files to `.pdf` files

  - e.g. `sudo apt install pandoc texlive`

- `eps2svg`

  - e.g. `sudo apt install geg` (or perhaps `ghostscript`)

- [qtikz](https://man.archlinux.org/man/extra/qtikz/qtikz.1.en)

  - e.g. `sudo apt install qtikz`

- an editor like [MS VS Code](https://www.microsoft.com/en-us/thesource-developer/Event/591/download-vs-code)


## Quick trial

Invoke `make` in this root folder, it should produce `README.pdf`.

- You should see some basic formatting (bold, italic, list, note, table), 

- some inline and block math notation,

- and a geometry diagram.

> Any folder you copy this `Makefile` to will have the rules
> to generate `FILENAME.pdf` out of every `FILENAME.md` file.

> While you want to add `.md` files to source control, you
> (probably) won't add the generated `.pdf` files to source control.

## Quick tutorial

... on how to write tutorials. A tutorial on tutorials, if you will.

### Markdown

Header styles H1, H2, H3 ... styles are produced with linesd starting with `#`, `##`, `###`, respectively.
For instance, the chapter header _Markdown_ above is a H3 style. There is no point using
more header styles.

Here is a markdown list

- with a **bold** 

- and an _italic_

bullet point.

Here is a markdown table:

| Header 1  | Header 2  |
|-----------|-----------|
| content 1 | content 2 |
| content 3 | content 4 |

> And this is a note.

### Mathematical notation

Here is an inline TeX notation $e^{i\pi} + 1 = 0$. For a block math notation, go like this:

\begin{align}
\sin(\alpha) = \cos(90-\alpha) \\
\cos(\alpha) = \sin(90-\alpha)
\end{align}

> Unfortunately, this won't render nicely in, say, MS VC, but will
> show up nicely in the generated PDF document. If you nest it
> within two lines with a single `$` character in them, then it will
> render nicely in MS VC, but then those `$` signs will show up
> in the rendered PDF document as well.

> - So you may want to use those nesting `$` lines while editing
>   in MS VS Code to get fast feed-back,
> - ... and then drop those before building with `make`.

### Math diagrams

Using qtikz.

- Decide on good file name for the new diagram, e.g. `qtikz-sample`.

- Create a new file with `qtikz` editor, e.g. `qtikz-example.tikz`

  - do add such `.tikz` files to source control

- When done with a diagram, export it as an EPS file, naming it
  like `qtikz-example.eps`

  - you _may_ want to add such files to source control

- Embed a reference to the diagram within your tutorial
  with the markdown notation `![QTikZ example](./qtikz-sample.svg)`

  - where the text within the hard brackets is the figure label

  - and the file reference to an SVG file is within parentheses

- Invoke `make`

  - this will generate `qtikz-example.svg` out of `qtikz-example.eps`

  - and it will also render your `.md` file to `.pdf` with the referenced
    diagram embedded.

> Once an SVG file is generated for the first time, MS VS Code also
> shows it in its preview pane. You probably don't want to add
> generated `.svg` files to source control.


![QTikZ example](./qtikz-sample.svg)


## References

- https://en.wikipedia.org/wiki/Markdown

- https://en.wikipedia.org/wiki/TeX

- https://man.archlinux.org/man/extra/qtikz/qtikz.1.en

- https://tikz.dev/

- https://pandoc.org/

- https://www.gnu.org/software/make/

- https://www.microsoft.com/en-us/thesource-developer/Event/591/download-vs-code

