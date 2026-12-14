{{- /* Keep the title on one line and escape Markdown inside the link label. \x60 is a backtick. */ -}}
{{- $title := replaceRE `[\r\n]+` " " .Title -}}
{{- $label := replaceRE `([\\\[\]*_\x60<>&~])` `\$1` $title -}}
{{- printf "[%s](%s)" $label (.OutputFormats.Get "markdown").Permalink -}}
