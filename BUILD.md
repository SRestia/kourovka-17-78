# Rebuilding the paper

From the paper directory run the following twice with pdfLaTeX.

~~~sh
pdflatex -no-shell-escape -halt-on-error macedonska-17-78.tex
~~~

The proof is a group-theoretic argument using the archived answer to 17.79. The English and Chinese texts specify the classical input and verify the remaining deductions. To check the distributed files before rebuilding, run `sha256sum -c SHA256SUMS.txt` at the repository root.
