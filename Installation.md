LaTeX-Plus can be installed via [Package Control](https://sublime.wbond.net/installation).
It is a self contained package, you can disable the default LaTeX package to avoid conflicts.

__________

## LaTeX configuration

LaTeX-Plus relies on `latexmk`, which is an automatic LaTeX complication engine. It comes with TeXLive, MacTeX and MikTeX. Depends on different operation system, you should install a correct version of LaTeX distribution and a relevant PDF viewer.

### For OSX
You should have [MacTex](http://tug.org/mactex/) and [Skim](http://sourceforge.net/projects/skim-app/) installed. 

To enable backward sync of Skim, open Preferences -> Sync -> Unclick "Check for file changes" and Input the following in PDF-TeX Sync Support:
```
Command: /Applications/Sublime Text.app/Contents/SharedSupport/bin/subl
Arguments: "%file":%line
```

### For Windows
You should have [TeXLive](http://www.tug.org/texlive/acquire-netinstall.html) and [SumatraPDF](http://blog.kowalczyk.info/software/sumatrapdf/free-pdf-reader.html) installed. [MikTeX](http://miktex.org) is supported, but TeXlive is recommended.

For MikTex, you should also have a Perl interpreter, eg, [ActivePerl](http://www.activestate.com/activeperl/downloads) installed. Also, make sure you have install `latexmk` via the Package manager of MikTex.

Make sure that the paths to `latxmk` and the Perl interpreter are in your system environment PATH variable. They should be there in default if you setup the softwares properly. To set the PATH variable, [see](http://www.computerhope.com/issues/ch000549.htm).

In most situations, LaTeX-Plus should be able to find SumatraPDF via Windows Registry.
To enable backward sync of SumatraPDF, click Settings > Advanced Options, set InverseSearchCmdLine to
```
"C:\Program Files\Sublime Text 3\sublime_text.exe" "%f:%l"
```
or to the path where Sublime Text 3 binary is located.

### For Linux (Ubuntu)
You should have [TeXLive](http://www.tug.org/texlive/acquire-netinstall.html) installed. Don't install via Ubuntu Software Center, that one is not updated. Checkout [this](https://github.com/scottkosty/install-tl-ubuntu) installation script. The document viewer [Evince](https://projects.gnome.org/evince/) should come together with your Ubuntu distribution. [Okular](http://okular.kde.org) and [zathura ](http://pwmt.org/projects/zathura/) are also supported.

Forward and backward sync will be automatic if the PATH variable is set correctly.

--------
To test whether `latexmk` is well set up, download this [sample](https://raw.github.com/wiki/randy3k/LaTeX-Plus/sample.tex), open terminal and navigate to where the file is downloaded and run `latexmk -pdf sample`. A pdf file will be created if `latexmk` is set up probably.