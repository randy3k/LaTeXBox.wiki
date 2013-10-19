LaTeXSq can be installed via [Package Control](https://sublime.wbond.net/installation).

__________

## LaTeX configuration

LaTeXSq relies on `latexmk`, which is an automatic LaTeX complication engine. It comes with TeXLive, MacTeX and MilTeX. Depends on different operation system, you should install a correct version of LaTeX distribution and a relevant PDF viewer.

### For OSX
You should have [MacTex](http://tug.org/mactex/) and [Skim](http://sourceforge.net/projects/skim-app/) installed. 

To enable backward sync of Skim, open Preferences -> Sync -> Unclick "Check for file changes" and Input the following in PDF-TeX Sync Support:
```
Command: /Applications/Sublime Text.app/Contents/SharedSupport/bin/subl
Arguments: "%file":%line
```

### For Windows
You should have [MilTeX](http://miktex.org) and [SumatraPDF](http://blog.kowalczyk.info/software/sumatrapdf/free-pdf-reader.html) installed. 
You should also have a Perl interpreter, eg, [ActivePerl](http://www.activestate.com/activeperl/downloads) installed. Make sure that the path to the interpreter is in your system environment PATH variable. To set the PATH variable, [see](http://www.computerhope.com/issues/ch000549.htm). In most situations, LaTeXSq should be able to find SumatraPDF via Windows Registry.

To enable backward sync of SumatraPDF, click Settings > Advanced Options, set InverseSearchCmdLine to
```
"C:\Program Files\Sublime Text 3\sublime_text.exe" "%f:%l"
```
or to the path where Sublime Text 3 binary is located.

### For Linux (Ubuntu)
You should have [TeXLive](http://www.tug.org/texlive/acquire-netinstall.html) installed. The document viewer [Evince](https://projects.gnome.org/evince/) should come together with your Ubuntu distribution.
Forward and backward sync will be automatic if the PATH variable is set correctly.

--------
To test whether `latexmk` is well set up, download this [sample](https://raw.github.com/randy3k/LaTeXSq/wiki/sample.tex), open terminal and navigate to where the file is downloaded and run `latexmk -pdf sample`. A pdf file will be created, if `latexmk` is working. If not, it means that your LaTeX engine is not properly installed.

##LaTeXSq Options

`"forward_sync_on_success" : true` - forward sync on success complication

### For Windows

If LaTeXSq cannot find SumatraPDF. Put the following into your user "LaTeXSq.sublime-settings" file.
```
{
        "windows": {
                // path to SumatraPDF
                "sumatrapdf" : "C:\\\\Program Files\\\\SumatraPDF\\\\SumatraPDF.exe"
        }
}
```

### For Linux
It may happen that LaTeXSq fails to find the sublime binary. Put the following into your user "LaTeXSq.sublime-settings" file.
```
{
	"linux": {
		// path to sublime
		"sublime": "/usr/local/bin/subl",
	}
}
```