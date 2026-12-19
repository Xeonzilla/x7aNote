{{- $body := .Content | transform.HTMLToMarkdown | strings.TrimSpace -}}
{{ partial "markdown/front-matter.html" (dict "page" .) -}}
{{- printf "\n# %s\n\n%s\n" (partial "markdown/title.md" .) $body -}}
