{{- $body := .Content | transform.HTMLToMarkdown | strings.TrimSpace -}}
{{- $coverURL := "" -}}
{{- with partial "cover/context.html" . -}}
	{{- $coverURL = (partial "render-image/resource.html" .).Permalink -}}
{{- end -}}
{{ partial "markdown/front-matter.html" (dict "page" . "coverURL" $coverURL) -}}
{{- printf "\n# %s\n\n%s\n" (partial "markdown/title.md" .) $body -}}
