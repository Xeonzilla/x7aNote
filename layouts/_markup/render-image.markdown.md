{{- with partial "render-image/resource.html" . -}}
	{{- /* Keep adjacent block images in separate paragraphs through HTMLToMarkdown. */ -}}
	{{- if $.IsBlock }}<p>{{ end -}}
	{{- /* Plain-text output skips contextual escaping; HTMLToMarkdown parses this tag as HTML. */ -}}
	<img src="{{ .Permalink }}" alt="{{ $.PlainText | htmlEscape }}"{{ if and $.Title (ne $.Title $.PlainText) }} title="{{ $.Title | htmlEscape }}"{{ end }}>
	{{- if $.IsBlock }}</p>{{ end -}}
{{- end -}}
