{{- printf "[%s](%s)" (partial "markdown/title.md" .) (.OutputFormats.Get "markdown").Permalink -}}
