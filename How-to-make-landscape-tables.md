To make tables on landscape pages, just make your call to `csas_table()` as usual and wrap the code chunk in these latex macros:

````latex
\begin{landscape}
```{r chunkname}
 csas_table(data)
```
\end{landscape}
````

This will work for any of the three documents.

If you have more than one landscape table in a row, wrap them all in the latex macro:

````latex
\begin{landscape}
```{r table-1}
 csas_table(data_1)
```
```{r table-2}
 csas_table(data_2)
```
```{r table-3}
 csas_table(data_3)
```
\end{landscape}
````


If you need to have the landscape table at the beginning of a section, your section header will appear on a different page. For example code like this:

````latex
# TABLES, GRAPHICS, REFERENCES, AND LABELS {#ref-labels}

## TABLES

\begin{landscape}
```{r chunkname}
 csas_table(data)
```
\end{landscape}
````

will produce the table on a landscape page with the headers on the preceding portrait page. This is undesirable. To make those headers appear on the landscape page immediately before the first table, you need to convert them from Markdown to latex and wrap them inside the latex landscape macros like this:

````latex
\begin{landscape}
\hypertarget{ref-labels}{%
\section{TABLES, GRAPHICS, REFERENCES, AND LABELS}\label{ref-labels}}

\hypertarget{tables}{%
\subsection{TABLES}\label{tables}}

```{r chunkname}
 csas_table(data)
```
\end{landscape}
````

To get the exact correct code to place there, you will need to compile you document using the previous configuration, where the headers appear on the wrong page, and look at the .tex file output. Copy and paste the header latex from there into this latex chunk. This is necessary because you will not know ahead of time what the reference names inside the `\hypertarget{}` commands are going to be. Those are assigned by code at compile time.

