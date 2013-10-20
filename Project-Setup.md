There are two options to set up a project.  If you don't setup a project, upon building, LaTeXSq will search `.synctex.gz` or `*.pdf` to locate the main latex file.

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

2. Or add the following line to each of the sub files
```
%!TEX root = main.tex
```