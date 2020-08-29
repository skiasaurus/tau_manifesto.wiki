French requires a non-breaking space before colons, semicolons,
exclamation points, question marks, and footnote symbols (i.e., the numbers
printed in superscript in the running text), as well as between
guillemets and the text they enclose. When using LaTeX and its variants to
prepare French-language documents, one typically employs the `babel` package to
handle typographical idiosyncrasies like these automatically; but, unfortunately,
Softcover doesn't support the loading of arbitrary packages,
which means that we have to approximate `babel`'s behavior manually.

We do this as follows: in all
of the above cases **except the colon**, use `\ns`, a specially-defined (in
`latex_styles/custom.sty`) command, to create a narrow
non-breaking space; colons instead take a full-width non-breaking space,
created with `~`. Note that `\ns` should always be immediately followed by a
(regular) space; this will be ignored by LaTeX as whitespace.

Example (compile using XeLaTeX, not regular LaTeX):

````
\documentclass{article}
\newcommand{\ns}{ } % Makes a narrow non-breaking space (U+202F)

\begin{document}
Lorem\ns ; ipsum\ns ! dolor\ns ? sit~:
«\ns amet\ns \footnote{This is a footnote.}\ns ».
\end{document}
````