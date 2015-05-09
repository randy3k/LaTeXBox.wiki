Table of contents



## 1. Basics
`C` Stands for `Command` for OSX and `Ctrl` for Windows and Linux.


### Build and Clean
* `C+b` - build the project, `latexmk` does not compile if there are no modifications

* `C+Shirt+b` to choose - force build the project

* `C+Shirt+p` and choose `LaTeX-Plus: Clean auxiliary file` - clean most auxiliary files, excluding `.synctex.gz`

* `C+Shift+p` and choose `LaTeX-Plus: Clean auxiliary file (force)` - clean all auxiliary files (also look into subfolders).

### View and Sync
* `C+l,v` - view the PDF file

* `C+l,j` or `C+Shift+Click` - forward sync with the PDF file

### Choose Build System

* LaTeX-Plus provides way to define and choose the building command. One can define different build systems in the settings file and choose among them via the Command Palette "LaTeX-Plus: Choose Build System".

## 2. LaTeX Commands
### AutoCompletion 
* `C+l, x` - the command will suggest you list of values to be inserted, depends on the preceding LaTeX command. Curly braces will be suitably added if necessary.
 * \include or \input - provide a list of *.tex files
 * \bibliography - provide a list of *.bib files
 * \ref - search over the whole project for available labels
 * \cite - search over the bib files for citations
 * If the cursor is at an empty line, this command will close any unclosed environment.

## 3. AutoMatch Pairs
The following is activated when `auto_match_enabled` is `true`.

* The following pairs are auto matched: (), [], {}, &#92;(&#92;), &#92;[&#92;], &#92;{&#92;}, and $$.
* Single and double quotation marks are replaced by the LaTeX quotation pairs, e.g., 'foo' becomes \`foo' and "foo" becomes ``foo''.
* In Math mode, 
 
	 Commands | Mappings
	--------|-----------------
	`(`, `(`     | `\left(\right)`
	`[`, `[`     | `\left[\right]`
	`\`, `{`, `{`     | `\left\{\right\}`
		

_Note: AutoMatch will create fields. The cursor will move to the end of the pair when pressing `tab`._

## 4. Math Commands

Math Commands are only valid in math environment, eg, $$, &#92;[ &#92;] or \begin{equation},
\end{equation}.
These Math Commands are similar to those of vim-latex plugin (if you know what I am talking about).

_Note: Math Commands will create fields. The cursor will move to next field when pressing `tab`._

###Math Symbols

Commands | Mappings
--------|-----------------
`_`, `_`      | `_{}`
`^`, `^`      | `^{}`
`.`, `.`, `.` | `\ldots`
`` ` ``, `/`  | `\frac{}{}`
`` ` ``, `0`  | `\varnothing`
`` ` ``, `2`  | `\sqrt{}`
`` ` ``, `6`  | `\partial`
`` ` ``, `8`  | `\infity`

###Greek letters

Commands     | Mappings          | Commands     | Mappings          | Commands     | Mappings          |
--------     | ----------------- | --------     | ----------------- | --------     | ----------------- |
`` ` ``, `a` | `\alpha`          | `` ` ``, `i` | `\iota`           | `` ` ``, `s` | `\sigma`          |
`` ` ``, `b` | `\beta`           | `` ` ``, `k` | `\kappa`          | `` ` ``, `t` | `\tau`            |
`` ` ``, `g` | `\gamma`          | `` ` ``, `l` | `\lambda`         | `` ` ``, `u` | `\upsilon`        |
`` ` ``, `d` | `\delta`          | `` ` ``, `m` | `\mu`             | `` ` ``, `f` | `\varphi`         |
`` ` ``, `e` | `\varepsilon`     | `` ` ``, `n` | `\nu`             | `` ` ``, `c` | `\chi`            |
`` ` ``, `z` | `\zeta`           | `` ` ``, `x` | `\xi`             | `` ` ``, `y` | `\psi`            |
`` ` ``, `h` | `\eta`            | `` ` ``, `p` | `\pi`             | `` ` ``, `w` | `\omega`          |
`` ` ``, `q` | `\theta`          | `` ` ``, `r` | `\rho`            |              |                   |       


Commands | Mappings
--------|-----------------
`` ` ``, `G` | `\Gamma`       
`` ` ``, `D` | `\Delta`        
`` ` ``, `Q` | `\Theta`       
`` ` ``, `L` | `\Lambda`       
`` ` ``, `X` | `\Xi`  
`` ` ``, `P` | `\Pi`         
`` ` ``, `S` | `\Sigma`       
`` ` ``, `Y` | `\Upsilon` 
`` ` ``, `F` | `\Phi`        
`` ` ``, `Y` | `\Psi`       
`` ` ``, `W` | `\Omega`   

More symbols will be defined in further versions