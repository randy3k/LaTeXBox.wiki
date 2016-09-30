There are two options to set up a project.  

1. Create a Sublime project and edit project

		{
		  "folders": [
		    {
		      "path": "."
		    }
		  ],
		  "settings": {
		    "TEXroot": "main.tex"
		  }
		}
		
You should change the name of the main file.
If the `sublime-project` file is in another directory, you should also change the folder path.

2. Another option is like [TeXWorks](https://github.com/TeXworks/texworks/wiki/TipsAndTricks).
By adding the following line to each of the sub files


		%!TEX root = main.tex



If a project is not set up, upon building, LaTeXBox will search for `*.synctex.gz` or `*.pdf` to locate the main latex file.