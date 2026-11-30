{{- /*
  One program rendered as clean Markdown for LLMs: key facts, body and the
  official link, without site chrome. Used by the per-page Markdown output
  (/programs/<slug>/index.md) and by /llms-full.txt.
  Expects dict:
  - page:  the program Page
  - level: heading level of the program title (1 for its own page, 2 inside llms-full.txt)
  - body:  include the full body (false → key facts only)
*/ -}}
{{- $p := .page -}}
{{- $s := partial "programs/state.html" $p -}}
{{- $h := strings.Repeat .level "#" -}}
{{- $body := "" -}}
{{- if .body -}}
  {{- $body = $p.RawContent -}}
  {{- /* Root-relative links → absolute, so they still resolve outside the site. */ -}}
  {{- $body = replace $body "](/" (printf "](%s" site.BaseURL) -}}
  {{- /* Body headings start at "##"; demote them so they stay one level below the program title. */ -}}
  {{- with sub .level 1 -}}
    {{- $body = replaceRE `(?m)^(#{1,5}) ` (printf "%s$1 " (strings.Repeat . "#")) $body -}}
  {{- end -}}
{{- end -}}
{{ $h }} {{ $p.Title }}
{{ with $p.Params.summary }}
> {{ . }}
{{ end }}
{{- with $p.Params.company }}
- {{ T "llms_company" }}: {{ . }}
{{- end }}
- {{ T "llms_state" }}: {{ $s.label }}
{{- with $s.deadline }}
- {{ T "llms_deadline" }}: {{ . }}
{{- end }}
{{- with $p.Params.eligibility }}
- {{ T "llms_eligibility" }}: {{ delimit . ", " }}
{{- end }}
{{- with $p.Params.industry }}
- {{ T "llms_industry" }}: {{ delimit . ", " }}
{{- end }}
{{- with $p.Params.verticals }}
- {{ T "llms_verticals" }}: {{ delimit . ", " }}
{{- end }}
{{- with $p.Params.externalUrl }}
- {{ T "llms_official" }}: {{ . }}
{{- end }}
- {{ T "llms_webpage" }}: {{ $p.Permalink }}
- {{ T "llms_updated" }}: {{ $p.Lastmod.Format "2006-01-02" }}
{{ with $body }}
{{ trim . "\n" }}
{{ end }}
