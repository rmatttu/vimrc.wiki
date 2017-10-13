* `markdown.snip`

```
snippet bash
abbr bash code block
options head
	\`\`\`bash
	${1}
	\`\`\`

snippet ``
abbr block
options head
	\`\`\`
	${1}
	\`\`\`

snippet date_jpn
abbr yyyy/MM/dd(ddd)
options word
	`strftime("%Y/%m/%d (%a)")`${1}
```


* `textile.snip`

```
snippet pre
abbr <pre>...</pre>
	<pre>
	${0}
	</pre>
```