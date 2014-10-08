There are two options to set up a project.  

1. Create a Sublime project and edit project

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
You should change the name of the main file.
If the `sublime-project` file is in another directory, you should also change the folder path.

2. Another option is like [TeXWorks](http://code.google.com/p/texworks/wiki/TipsAndTricks#Defining_a_root_file).
By adding the following line to each of the sub files


		%!TEX root = main.tex



If a project is not set up, upon building, LaTeX-Plus will search for `*.synctex.gz` or `*.pdf` to locate the main latex file.