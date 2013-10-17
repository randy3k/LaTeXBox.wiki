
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

_Note: AutoMatch will create fields. The cursor will move to the end of the pair when pressing `tab`._

## 5. Math Commands

Math Commands are only valid in math environment, eg, $$, &#92;[ &#92;] or \begin{equation},
\end{equation}.
These Math Commands are similar to those of vim-latex plugin (if you know what I am talking about).

_Note: Math Commands will create fields. The cursor will move to next field when pressing `tab`._

###Math Symbols

Commands | Mappings
--------|-----------------
`_`, `_`      | `_{}`
`^`, `^`      | `^{}`
`.`, `.`, `.` | `\dots`
`` ` ``, `/`  | `\frac{}{}`
`` ` ``, `0`  | `\varnothing`
`` ` ``, `2`  | `\sqrt{}`
`` ` ``, `6`  | `\partial`
`` ` ``, `8`  | `\infity`

###Greak letters

Commands     | Mappings          | Commands     | Mappings          | Commands     | Mappings          |
--------     | ----------------- | --------     | ----------------- | --------     | ----------------- |
`` ` ``, `a` | `\alpha`          | `` ` ``, `l` | `\lambda`         | `` ` ``, `f` | `\phi`            |
`` ` ``, `b` | `\beta`           | `` ` ``, `m` | `\mu`             | `` ` ``, `c` | `\chi`            |
`` ` ``, `g` | `\gamma`          | `` ` ``, `n` | `\nu`             | `` ` ``, `y` | `\psi`            |
`` ` ``, `d` | `\delta`          | `` ` ``, `x` | `\xi`             | `` ` ``, `w` | `\omega`          |
`` ` ``, `e` | `\varepsilon`     | `` ` ``, `p` | `\pi`             |              |                   |
`` ` ``, `h` | `\eta`            | `` ` ``, `r` | `\rho`            |              |                   |
`` ` ``, `q` | `\theta`          | `` ` ``, `s` | `\sigma`          |              |                   |
`` ` ``, `i` | `\iota`           | `` ` ``, `t` | `\tau`            |              |                   |
`` ` ``, `k` | `\kappa`          | `` ` ``, `u` | `\upsilon`        |              |                   |


Commands | Mappings
--------|-----------------
`` ` ``, `G` | `\Gamma`       
`` ` ``, `D` | `\Delta`        
`` ` ``, `Q` | `\Theta`       
`` ` ``, `L` | `\Lambda`       
`` ` ``, `X` | `\Xi`  
`` ` ``, `P` | `\Pi`         
`` ` ``, `S` | `\Sigma`       
`` ` ``, `F` | `\Phi`        
`` ` ``, `Y` | `\Psi`       
`` ` ``, `W` | `\Omega`   

More symbols will be defined in further versions
