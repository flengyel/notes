# Logic

## The Unbearable Notation of Logic

Florian Lengyel. Version 11, 29 November 2026.

- [Read the paper (PDF)](The-Unbearable-Notation-of-Logic_v11.pdf).
- [LaTeX source](The-Unbearable-Notation-of-Logic_v11.tex).

Version 11 gives the substitution under a quantifier and the algebra laws
for adjoining constant names. It explains when sheaf semantics agrees with
classical Morleyization and how nested quotation distinguishes the code of
a term from the code of the numeral for its value.

Earlier versions

- Version 10, 26 September 2026. [PDF](The-Unbearable-Notation-of-Logic_v10.pdf) · [LaTeX source](The-Unbearable-Notation-of-Logic_v10.tex).
- Version 8, 19 September 2026. [PDF](The-Unbearable-Notation-of-Logic_v8.pdf) · [LaTeX source](The-Unbearable-Notation-of-Logic_v8.tex).

## Building the paper

From this directory, run:

```sh
pdflatex -interaction=nonstopmode -halt-on-error The-Unbearable-Notation-of-Logic_v11.tex
pdflatex -interaction=nonstopmode -halt-on-error The-Unbearable-Notation-of-Logic_v11.tex
pdflatex -interaction=nonstopmode -halt-on-error The-Unbearable-Notation-of-Logic_v11.tex
```

The bibliography and diagrams are included in the source. The repository's
[CC BY 4.0 license](../LICENSE) applies to this paper.
