## 1. Basics
`C` Stands for `Command` for OSX and `Ctrl` for Windows and Linux.
### Build and Clean
* `C-b` - building the project

* `C-Shift-b` - clean all auxiliary files

### View and Sync
* `C-l,v` - view the PDF file

* `C-l,j` or `C-Shift-Click` - forward sync with the PDF file

## 2. Project Setup

There are two ways to set up a project.  

1. Create a Sublime project and edit project
```
{
  "folders": [
    {
      "path": ".",
      "file_exclude_patterns": [
        "*.pdf", "*.aux", "*.dvi", "*.lis", "*.blg", "*.bbl", "*.toc",
        "*.idx", "*.ind", "*.ilg", "*.thm", "*.out", "*.fdb_latexmk",
        "*.fls", "*.synctex.gz", "*.nav", "*.snm"
        ]
    }
  ],
  "settings": {
    "TEXroot": "main.tex"
  }
}
```
 You should change the folder path and the name of the main file.

2. Add the following line to each of the sub files
```
%!TEX root = main.tex
```

## 3. LaTeX Commands
### AutoCompletion 
* `C-l, x` - the command will suggest you list of values to be inserted, depends on the preceding LaTeX command. Curly braces will be suitably added if necessary.
 * \include or \input - provide a list of *.tex files
 * \bibliography - provide a list of *.bib files
 * \ref - search over the whole project for available labels
 * \cite - search over the bib files for citations
 * If the cursor is at an empty line, this command will close any unclosed environment.

## 4. AutoMatch Pairs
The following is activated when `auto_match_enabled` is `true`.

* The following pairs are auto matched: (), [], {}, &#92;(&#92;), &#92;[&#92;], &#92;{&#92;}, and $$.
* Single and double quotation marks are replaced by the LaTeX quotation pairs, e.g., 'foo' becomes \`foo' and "foo" becomes ``foo''.
* In Math mode, 
 * two ('s consecutively will become \left(\right)
 * two ['s become \left[\right]
 * two {'s become \left\{\right\}

_Note: AutoMatch will create fields. The cursor will move to the end of the pair by pressing `tab`._

## 5. Math Commands