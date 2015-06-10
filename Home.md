Additional Bookmarks for Python

```coffee
	},{
		filename: '.py'
		regexp: ///^[\s]*def\s(.*):///
		labelfx: (match)->
			return "def #{match[1]}"
	},{
		filename: '.py'
		regexp: ///^[\s]*import\s(.*)///
		labelfx: (match)->
			return "import #{match[1]}"
	},{
		filename: '.py'
		regexp: ///[\s]*class (.*):///
		labelfx: (match)->
			return "class #{match[1]}"
	},{
```