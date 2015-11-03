For those who are interested in getting [BracketHighlighter](https://github.com/facelessuser/BracketHighlighter) to work, please put the following to `bh_core.sublime-settings`.

![](https://raw.githubusercontent.com/wiki/randy3k/LaTeX-Plus/bh.png)

```json
{
    "user_scope_brackets": [
    {
        "name": "latex_plus_dollar",
        "open": "((?<!\\\\)\\$)",
        "close": "((?<!\\\\)\\$)",
        "style": "default",
        "scopes": ["latex.tex.latex meta.function.environment.math.latex"],
        "sub_bracket_search": "true",
        "enabled": true
    }

],

"user_brackets": [
    {
        "name": "latex_plus_left_right",
        "open": "(\\\\left(?:[()\\[\\]|]|\\\\[{}|]|\\\\[a-zA-Z]+))",
        "close": "(\\\\right(?:[()\\[\\]|]|\\\\[{}|]|\\\\[a-zA-Z]+))",
        "scopes": ["latex.tex.latex meta.function.environment.math.latex"],
        "style": "default",
        "scope_exclude": ["comment"],
        "find_in_sub_search": "true",
        "enabled": true
    },
    {
        "name": "latex_plus_langle_rangle",
        "open": "(\\\\langle)",
        "close": "(\\\\rangle)",
        "scopes": ["latex.tex.latex meta.function.environment.math.latex"],
        "style": "default",
        "scope_exclude": ["comment"],
        "find_in_sub_search": "true",
        "enabled": true
    },
    {
        "name": "latex_plus_begin_end",
        "open": "(\\\\begin\\{\\s*(?:\\w*)\\*?\\s*\\})",
        "close": "(\\\\end\\{\\s*(?:\\w*)\\*?\\s*\\})",
        "scopes": ["latex.tex.latex"],
        "style": "default",
        "scope_exclude": ["comment"],
        "find_in_sub_search": "true",
        "enabled": true
    },
    {
        "name": "latex_plus_square",
        "open": "((?<!\\\\)\\\\\\[)",
        "close": "((?<!\\\\)\\\\\\])",
        "scopes": ["latex.tex.latex"],
        "style": "square",
        "scope_exclude": ["comment"],
        "ignore_string_escape": true,
        "find_in_sub_search": "true",
        "enabled": true
    },
    {
        "name": "latex_plus_curly",
        "open": "((?<!\\\\)\\\\\\{)",
        "close": "((?<!\\\\)\\\\\\})",
        "scopes": ["latex.tex.latex"],
        "style": "curly",
        "scope_exclude": ["comment"],
        "ignore_string_escape": true,
        "find_in_sub_search": "true",
        "enabled": true
    },
    {
        "name": "latex_plus_round",
        "open": "((?<!\\\\)\\\\\\()",
        "close": "((?<!\\\\)\\\\\\))",
        "scopes": ["latex.tex.latex"],
        "style": "round",
        "scope_exclude": ["comment"],
        "ignore_string_escape": true,
        "find_in_sub_search": "true",
        "enabled": true
    }
]
}
```