For those who are interested in getting [BracketHighlighter](https://github.com/facelessuser/BracketHighlighter) to work, please put the following to `bh_core.sublime-settings`.

![](https://raw.githubusercontent.com/randy3k/LaTeXSQ/wiki/bh.png)

```
"scope_brackets": [
    // default settings
    ...
    ...
    ...
    ...
    {
        "name": "latexsq_dollar",
        "open": "((?<!\\\\)\\$)",
        "close": "((?<!\\\\)\\$)",
        "style": "default",
        "scopes": ["meta.definition.math.latex"],
        "language_filter": "whitelist",
        "language_list": ["LaTeXSQ"],
        "sub_bracket_search": "true",
        "enabled": true
    }

],

"brackets": [
    // default settings
    ...
    ...
    ...
    ...
    // latexsq
    {
        "name": "latexsq_left_right",
        "open": "(\\\\left(?:[()\\[\\]|]|\\\\[{}|]|\\[a-zA-Z]+))",
        "close": "(\\\\right(?:[()\\[\\]|]|\\\\[{}|]|\\[a-zA-Z]+))",
        "scopes": ["meta.definition.math.latex"],
        "language_filter": "whitelist",
        "language_list": ["LaTeXSQ"],
        "style": "default",
        "scope_exclude": ["comment"],
        "enabled": true
    },
    {
        "name": "latexsq_begin_end",
        "open": "(\\\\begin\\{\\s*(?:\\w*)\\*?\\s*\\})",
        "close": "(\\\\end\\{\\s*(?:\\w*)\\*?\\s*\\})",
        "language_filter": "whitelist",
        "language_list": ["LaTeXSQ"],
        "style": "default",
        "scope_exclude": ["comment"],
        "enabled": true
    },
    {
        "name": "latexsq_square",
        "open": "((?<!\\\\)\\\\\\[)",
        "close": "((?<!\\\\)\\\\\\])",
        "style": "square",
        "scope_exclude": ["comment"],
        "language_filter": "whitelist",
        "language_list": ["LaTeXSQ"],            
        "ignore_string_escape": true,
        "enabled": true
    },
    {
        "name": "latexsq_curly",
        "open": "((?<!\\\\)\\\\\\{)",
        "close": "((?<!\\\\)\\\\\\})",
        "style": "curly",
        "scope_exclude": ["comment"],
        "language_filter": "whitelist",
        "language_list": ["LaTeXSQ"],            
        "ignore_string_escape": true,
        "enabled": true
    },
    {
        "name": "latexsq_round",
        "open": "((?<!\\\\)\\\\\\()",
        "close": "((?<!\\\\)\\\\\\))",
        "style": "round",
        "scope_exclude": ["comment"],
        "language_filter": "whitelist",
        "language_list": ["LaTeXSQ"],            
        "ignore_string_escape": true,
        "enabled": true
    }          
]
```