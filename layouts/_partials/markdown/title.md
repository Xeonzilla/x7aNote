{{- /* Keep headings and link labels on one line and escape Markdown punctuation. \x60 is a backtick. */ -}}
{{- $title := replaceRE `[\r\n]+` " " .Title -}}
{{- return (replaceRE `([\\\[\]*_\x60<>&~#{}])` `\$1` $title) -}}
