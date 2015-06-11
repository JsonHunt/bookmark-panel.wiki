Additional Bookmarks for Python
imports, def, and class

```coffee
	},{
		filename: '.py'
		regexp: ///^[\s]*def\s(.*):///
		labelfx: (match)->
			return "def #{match[1]}"
	},{
		filename: '.py'
                regexp: ///^((from)?(.*))?import\s(.*)///
		labelfx: (match)->
			return "import #{match[1]}"
	},{
		filename: '.py'
		regexp: ///[\s]*class (.*):///
		labelfx: (match)->
			return "class #{match[1]}"
	},{
```