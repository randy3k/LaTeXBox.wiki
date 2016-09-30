Table of contents



## 1. Basics
<kbd>C</kbd> Stands for <kbd>Command</kbd> for OSX and <kbd>Ctrl</kbd> for Windows and Linux.

LaTeXBox adopts the LaTeXTools approach to define keybinds. The default keybind <kbd>C</kbd>+<kbd>l</kbd> which selects current line is remapped to <kbd>C</kbd>+<kbd>l</kbd>,<kbd>C</kbd>+<kbd>l</kbd>.

### Build and Clean
* <kbd>C</kbd>+<kbd>b</kbd> - build the project, `latexmk` does not compile if there are no modifications

* <kbd>C</kbd>+<kbd>Shift</kbd>+<kbd>b</kbd> to choose - force build the project

* <kbd>C</kbd>+<kbd>l</kbd>+<kbd>backspace</kbd> - clean most auxiliary files, excluding `.synctex.gz`

* <kbd>C</kbd>+<kbd>Shift</kbd>+<kbd>p</kbd> and choose `LaTeXBox: Clean auxiliary file (force)` - clean all auxiliary files (also look into subfolders).

### View and Sync
* <kbd>C</kbd>+<kbd>l</kbd>,<kbd>v</kbd> - view the PDF file

* <kbd>C</kbd>+<kbd>l</kbd>,<kbd>j</kbd> or <kbd>C</kbd>+<kbd>Shift</kbd>+<kbd>Click</kbd>  - forward sync with the PDF file

### Choose Build System

* LaTeXBox provides way to define and choose the building command. One can define different build systems in the settings file and choose among them via the Command Palette "LaTeXBox: Choose Build System".

## 2. LaTeX Commands
### AutoCompletion 
* <kbd>C</kbd>+<kbd>l</kbd>,<kbd>x</kbd> - the command will suggest you list of values to be inserted, depends on the preceding LaTeX command. Curly braces will be suitably added if necessary.
 * \include or \input - provide a list of *.tex files
 * \bibliography - provide a list of *.bib files
 * \ref - search over the whole project for available labels
 * \cite - search over the bib files for citations
 * If the cursor is at an empty line, this command will close any unclosed environment.

### Wrap selection in begin end pair
* <kbd>C</kbd>+<kbd>l</kbd>,<kbd>e</kbd> - this command will wrap the current selection by a pair of begin and end pair.

## 3. AutoMatch Pairs
The following is activated when `auto_match_enabled` is `true`.

* The following pairs are auto matched: (), [], {}, &#92;(&#92;), &#92;[&#92;], &#92;{&#92;}, and $$.
* Single and double quotation marks are replaced by the LaTeX quotation pairs, e.g., 'foo' becomes \`foo' and "foo" becomes ``foo''.
* In Math mode, 
 
Keys                                   | Mappings
--------                               | -----------------
<kbd>(</kbd>,<kbd>(</kbd>              | `\left(\right)`
<kbd>[</kbd>,<kbd>[</kbd>              | `\left[\right]`
<kbd>&#92;</kbd>,<kbd>{</kbd>,<kbd>{</kbd> | `\left\{\right\}`
<kbd>&#92;</kbd>,<kbd>&#124;</kbd>              | `\|\|`
<kbd>&#92;</kbd>,<kbd>&#124;</kbd>,<kbd>&#124;</kbd> | `\left\|\right\|`
<kbd>&#92;</kbd>,<kbd>&lt;</kbd>              | `\langle\rangle`
<kbd>&#92;</kbd>,<kbd>&lt;</kbd>,<kbd>&lt;</kbd> | `\left\langle\right\rangle`
        

_Note: AutoMatch will create fields. The cursor will move to the end of the pair when pressing `tab`._

## 4. Math Commands

Math Commands are only valid in math environment, eg, $$, &#92;[ &#92;] or \begin{equation},
\end{equation}.
These Math Commands are similar to those of vim-latex plugin (if you know what I am talking about).

_Note: Math Commands will create fields. The cursor will move to next field when pressing `tab`._

###Math Symbols

Keys                                   | Mappings
--------                               | -----------------
<kbd>_ </kbd>,<kbd>_</kbd>              | `_{}`
<kbd>^</kbd>,<kbd>^</kbd>              | `^{}`
<kbd>.</kbd>,<kbd>.</kbd>,<kbd>.</kbd> | `\ldots`
<kbd>\`</kbd>,<kbd>/</kbd>            | `\frac{}{}`
<kbd>\`</kbd>,<kbd>0</kbd>            | `\varnothing`
<kbd>\`</kbd>,<kbd>2</kbd>            | `\sqrt{}`
<kbd>\`</kbd>,<kbd>6</kbd>            | `\partial`
<kbd>\`</kbd>,<kbd>8</kbd>            | `\infity`
<kbd>&lt;</kbd>,<kbd>&lt;</kbd>               | `\ll`
<kbd>&gt;</kbd>,<kbd>&gt;</kbd>             | `\gg`

Keys                                   | Mappings
--------                               | -----------------
<kbd>&lt;</kbd>,<kbd>-</kbd>,<kbd>&lt;space&gt;</kbd>               | `\leftarrow`
<kbd>&lt;</kbd>,<kbd>-</kbd>,<kbd>-</kbd>,<kbd>&lt;space&gt;</kbd> | `\longleftarrow`
<kbd>&lt;</kbd>,<kbd>=</kbd>,<kbd>&lt;space&gt;</kbd>               | `\Leftarrow`
<kbd>&lt;</kbd>,<kbd>=</kbd>,<kbd>=</kbd>,<kbd>&lt;space&gt;</kbd> | `\Longleftarrow`
<kbd>-</kbd>,<kbd>&gt;</kbd>,<kbd>&lt;space&gt;</kbd>               | `\rightarrow`
<kbd>-</kbd>,<kbd>-</kbd>,<kbd>&gt;</kbd>,<kbd>&lt;space&gt;</kbd>| `\longrightarrow`
<kbd>=</kbd>,<kbd>&gt;</kbd>,<kbd>&lt;space&gt;</kbd>               | `\Rightarrow`
<kbd>=</kbd>,<kbd>=</kbd>,<kbd>&gt;</kbd>,<kbd>&lt;space&gt;</kbd> | `\Longrightarrow`
<kbd>&lt;</kbd>,<kbd>-</kbd>,<kbd>&gt;</kbd>,<kbd>&lt;space&gt;</kbd>               | `\leftrightarrow`
<kbd>&lt;</kbd>,<kbd>-</kbd>,<kbd>-</kbd>,<kbd>&gt;</kbd>,<kbd>&lt;space&gt;</kbd>| `\longleftrightarrow`
<kbd>&lt;</kbd>,<kbd>=</kbd>,<kbd>&gt;</kbd>,<kbd>&lt;space&gt;</kbd>               | `\Leftrightarrow`
<kbd>&lt;</kbd>,<kbd>=</kbd>,<kbd>=</kbd>,<kbd>&gt;</kbd>,<kbd>&lt;space&gt;</kbd> | `\Longleftrightarrow`

###Greek letters

Keys                    | Mappings          | Keys                    | Mappings          | Keys                    | Mappings          |
--------                    | ----------------- | --------                    | ----------------- | --------                    | ----------------- |
<kbd>\`</kbd>,<kbd>a</kbd> | `\alpha`          | <kbd>\`</kbd>,<kbd>i</kbd> | `\iota`           | <kbd>\`</kbd>,<kbd>s</kbd> | `\sigma`          |
<kbd>\`</kbd>,<kbd>b</kbd> | `\beta`           | <kbd>\`</kbd>,<kbd>k</kbd> | `\kappa`          | <kbd>\`</kbd>,<kbd>t</kbd> | `\tau`            |
<kbd>\`</kbd>,<kbd>g</kbd> | `\gamma`          | <kbd>\`</kbd>,<kbd>l</kbd> | `\lambda`         | <kbd>\`</kbd>,<kbd>u</kbd> | `\upsilon`        |
<kbd>\`</kbd>,<kbd>d</kbd> | `\delta`          | <kbd>\`</kbd>,<kbd>m</kbd> | `\mu`             | <kbd>\`</kbd>,<kbd>f</kbd> | `\varphi`         |
<kbd>\`</kbd>,<kbd>e</kbd> | `\varepsilon`     | <kbd>\`</kbd>,<kbd>n</kbd> | `\nu`             | <kbd>\`</kbd>,<kbd>c</kbd> | `\chi`            |
<kbd>\`</kbd>,<kbd>z</kbd> | `\zeta`           | <kbd>\`</kbd>,<kbd>x</kbd> | `\xi`             | <kbd>\`</kbd>,<kbd>y</kbd> | `\psi`            |
<kbd>\`</kbd>,<kbd>h</kbd> | `\eta`            | <kbd>\`</kbd>,<kbd>p</kbd> | `\pi`             | <kbd>\`</kbd>,<kbd>w</kbd> | `\omega`          |
<kbd>\`</kbd>,<kbd>q</kbd> | `\theta`          | <kbd>\`</kbd>,<kbd>r</kbd> | `\rho`            |                             |                   |


Keys         | Mappings
--------                    | -----------------
<kbd>\`</kbd>,<kbd>G</kbd> | `\Gamma`
<kbd>\`</kbd>,<kbd>D</kbd> | `\Delta`
<kbd>\`</kbd>,<kbd>Q</kbd> | `\Theta`
<kbd>\`</kbd>,<kbd>L</kbd> | `\Lambda`
<kbd>\`</kbd>,<kbd>X</kbd> | `\Xi`
<kbd>\`</kbd>,<kbd>P</kbd> | `\Pi`
<kbd>\`</kbd>,<kbd>S</kbd> | `\Sigma`
<kbd>\`</kbd>,<kbd>Y</kbd> | `\Upsilon`
<kbd>\`</kbd>,<kbd>F</kbd> | `\Phi`
<kbd>\`</kbd>,<kbd>Y</kbd> | `\Psi`
<kbd>\`</kbd>,<kbd>W</kbd> | `\Omega`

More symbols will be defined in further versions