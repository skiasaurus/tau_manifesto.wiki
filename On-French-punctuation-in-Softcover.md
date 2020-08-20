French requires a non-breaking space before colons, semicolons,
exclamation points, question marks, and footnote symbols (i.e., the numbers
printed in superscript in the running text), as well as between
guillemets and the text they enclose. When using LaTeX and its variants to
prepare French-language documents, one typically employs the `babel` package to
handle typographical idiosyncrasies like these automatically; but, unfortunately,
Softcover doesn't support the loading of arbitrary packages like `babel`,
which means that we have to approximate its behavior manually.

We do this as follows: in all
of the above instances EXCEPT THE COLON, use `\,` to create a narrow
non-breaking space; colons instead take a full-width non-breaking space,
created with `~`. Example (compile using XeLaTeX, not regular LaTeX):

````
\documentclass{article}

\begin{document}
Lorem\,; ipsum\,! dolor\,? sit~: «\,amet\,\footnote{This is a footnote.}\,».
\end{document}
````