* `markdown.snip`

```
snippet bash
abbr ```bash ```
	\``\`bash
	${0}
	\`\`\`

snippet `
abbr ``` ～ ```
	\``\`
	${0}
	\`\`\`

snippet date_jpn
abbr yyyy/MM/dd(ddd)
	`strftime("%Y/%m/%d/(%a)")`${0}

```


* `textile.snip`

```
snippet pre
abbr <pre>...</pre>
	<pre>
	${0}
	</pre>
```