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