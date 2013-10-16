## 1. Basics
`C` Stands for `Command` for OSX and `Ctrl` for Windows and Linux.
### Build and Clean
* `C-b` - Building the Project

* `C-Shift-b` - Clean all auxiliary files

### View and Sync
* `C-l,v` - View the PDF file

* `C-l,j` or `C-Shift-Click` - Sync with the PDF file

## 2. Project Setup

There are two ways to set up a project. 
* 1. Create a Sublime project and edit project
```
{
  "folders": [
    {
      // path to the project directory
      "path": ".", 
      "file_exclude_patterns": [ "*.pdf", "*.aux", "*.dvi", "*.lis", 
                                 "*.blg", "*.bbl", "*.toc", "*.idx", 
                                 "*.ind", "*.ilg", "*.thm", "*.out", 
                                 "*.fdb_latexmk", "*.fls", "*.synctex.gz", 
                                 "*.nav", "*.snm"
                                 ]
    }
  ],
  // the root file
  "settings": {"TEXroot": "main.tex"} 
}
```
* 2. Add the following line to each of the sub files
```
!TEX root = main.tex
```

## 3. LaTeX Commands