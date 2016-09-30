For those who are interested in getting [BracketHighlighter](https://github.com/facelessuser/BracketHighlighter) to work, please put the following to `bh_core.sublime-settings`. Pre-3119 users should see [this](https://github.com/randy3k/LaTeXBox/wiki/BracketHighlighter-settings/bb94c208a46f0daeab60200034f1bea9a63db52b).

![](https://raw.githubusercontent.com/wiki/randy3k/LaTeXBox/bh.png)

```json
{
    "user_scope_brackets": [
        {
            "name": "latexmath_block",
            "open": "((?<!\\\\)\\$\\$)",
            "close": "((?<!\\\\)\\$\\$)",
            "style": "default",
            "scopes": ["text.tex.latex meta.environment.math"],
            "sub_bracket_search": "true",
            "enabled": true
        }
    ],

    "user_brackets": [
        {
            "name": "latexmath_angle",
            "open": "(\\\\langle)",
            "close": "(\\\\rangle)",
            "style": "default",
            "language_filter": "whitelist",
            "language_list": ["LaTeX"],
            "scope_exclude": ["comment"],
            "find_in_sub_search": "true",
            "enabled": true
        },
        {
            "name": "latexmath_leftright",
            "open": "(\\\\left(?:[()\\[\\]|]|\\\\[{}|]|\\\\[a-zA-Z]+))",
            "close": "(\\\\right(?:[()\\[\\]|]|\\\\[{}|]|\\\\[a-zA-Z]+))",
            "style": "default",
            "language_filter": "whitelist",
            "language_list": ["LaTeX"],
            "scope_exclude": ["comment"],
            "find_in_sub_search": "true",
            "enabled": true
        },
        {
            "name": "latexmath_square",
            "open": "((?<!\\\\)\\\\\\[)",
            "close": "((?<!\\\\)\\\\\\])",
            "style": "square",
            "language_filter": "whitelist",
            "language_list": ["LaTeX"],
            "scope_exclude": ["comment"],
            "find_in_sub_search": "true",
            "enabled": true
        },
        {
            "name": "latexmath_curly",
            "open": "((?<!\\\\)\\\\\\{)",
            "close": "((?<!\\\\)\\\\\\})",
            "style": "curly",
            "language_filter": "whitelist",
            "language_list": ["LaTeX"],
            "scope_exclude": ["comment"],
            "find_in_sub_search": "true",
            "enabled": true
        },
        {
            "name": "latexmath_round",
            "open": "((?<!\\\\)\\\\\\()",
            "close": "((?<!\\\\)\\\\\\))",
            "style": "round",
            "language_filter": "whitelist",
            "language_list": ["LaTeX"],
            "scope_exclude": ["comment"],
            "find_in_sub_search": "true",
            "enabled": true
        }
    ]
}
```