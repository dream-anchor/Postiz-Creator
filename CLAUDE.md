# Postiz-Creator — Claude Code Routine Instructions

Dieses Repo steuert automatisierte Social-Media-Posts für mehrere Brands via Postiz.

## Repo-Struktur

```
brands/{brand}/
  agent-context.md   — vollständige Brand-Guidelines (Tonality, Compliance etc.)
  brand-config.json  — strukturierte Konfiguration für Routines
  topics.json        — Content-Pillar-Pool (rotiert)
  drafts/            — generierte Posts (warten auf Slack-Approval)
routines/
  generate.md        — Routine A Prompt (Content-Generator)
  publish.md         — Routine B Prompt (Publisher)
```

## Routine A — Content Generator (Cron, täglich)

1. Lies `brands/{brand}/brand-config.json` und `brands/{brand}/agent-context.md`
2. Wähle Thema aus `brands/{brand}/topics.json` (rotiere, vermeide Wiederholungen)
3. Generiere plattform-spezifischen Content gemäß Brand-Guidelines
4. Generiere Bild via Higsfield MCP
5. Speichere Draft in `brands/{brand}/drafts/YYYY-MM-DD.json`
6. Committe und pushe den Draft zu GitHub
7. Poste Slack-Preview mit Draft-Inhalt + Publish-API-Link

## Routine B — Publisher (API-Trigger, nach Slack-Approval)

1. Lese neusten Draft aus `brands/{brand}/drafts/`
2. Poste via Postiz MCP auf die konfigurierten Plattformen
3. Bestätige via Slack

## Compliance

- Niemals Inhalte erfinden, die nicht im agent-context.md stehen
- Compliance-Regeln aus brand-config.json sind BLOCKING RULES
- Bei Zweifel: Draft speichern, nicht posten
