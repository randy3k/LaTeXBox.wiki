LaTeXSq relies on `latexmk`, which is an automatic LaTeX complication engine. To have `latexmk` comes with TeXlive, MacTeX and MilTeX. Depends on different operation system, you should install a correction version of LaTeX distribution.

## For OSX
You should have [MacTex](http://tug.org/mactex/) and [Skim](http://sourceforge.net/projects/skim-app/) installed. 

To enable backward sync of Skim, open Preferences -> Sync -> Unclick "Check for file changes" and Input the following in PDF-TeX Sync Support:
```
Command: /Applications/Sublime Text.app/Contents/SharedSupport/bin/subl
Arguments: "%file":%line
```