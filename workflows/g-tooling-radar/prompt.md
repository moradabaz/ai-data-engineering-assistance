# Prompt: data tooling radar

Stack manifest: {{STACK_MANIFEST}}
Open diagnostics: {{DIAGNOSTICS_SOURCE}}
Sources: {{SOURCES}}

1. Check releases and announcements since {{LAST_RUN_DATE}} for each tool in the manifest.
2. Keep an item only if it is: a security fix for a version we run, an end-of-support date, a release that fixes an open diagnostic, or a feature that removes real cost or toil.
3. For each kept item: what changed, which version we run, which diagnostic it addresses, effort, risk, source link. Mark it as a suggestion.
4. If nothing clears the bar, send nothing and log "no relevant items".
5. Write the brief to {{RADAR_PAGE}} and send a short summary to {{CHAT_CHANNEL}}.
