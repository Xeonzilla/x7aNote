{{- $collections := partial "home/collections.html" . -}}
{{/* gotmplfmt-ignore-start */ -}}
---
title: {{ site.Title | jsonify }}
canonical: {{ .Permalink | jsonify }}
---

# {{ site.Title }}

> {{ site.Params.description }}

[关于]({{ ((site.GetPage "/about").OutputFormats.Get "markdown").Permalink }}) · [标签]({{ "tags/" | absURL }}) · [订阅 Atom]({{ "feed.xml" | absURL }})

## 最近发布

{{ range $collections.latestPosts -}}
- {{ partial "markdown/post-link.md" . }} ({{ .Date.Format "2006-01-02" }})
{{ end }}
{{ if $collections.featuredPosts -}}
## 推荐阅读
{{ with $collections.featuredMeta }}
{{ .date }}由{{ .model }}选读：

{{ .note }}
{{ end }}
{{ range $collections.featuredPosts -}}
- {{ partial "markdown/post-link.md" . }} ({{ .Date.Format "2006-01-02" }})
{{ end }}
{{ end -}}
## 最近更新

{{ range $collections.recentlyUpdatedPosts -}}
- {{ partial "markdown/post-link.md" . }} ({{ .Lastmod.Format "2006-01-02" }})
{{ end }}
## 其他文章
{{ range $collections.remainingGroups }}
### {{ .Key }}

{{ range .Pages -}}
- {{ partial "markdown/post-link.md" . }} ({{ .Date.Format "2006-01-02" }})
{{ end -}}
{{ end -}}
{{/* gotmplfmt-ignore-end */ -}}
