---
name: autonomous-run
description: Use when a task should gather required inputs and approvals early, then run end-to-end autonomously until a result or checkpoint.
---

# Selbstständig bis zum vereinbarten Ende

1. Kläre Ziel, Muss-Punkte, Dateiumfang und gewünschten Endpunkt: Bearbeitung,
   Prüfung, Integration oder gesonderte Livewirkung. Keine stillen Scopeannahmen.
2. Unterscheide erlaubte lokale Arbeit, externe Wirkung, technische Fähigkeit
   und echte Autorisierung. Bündele tatsächlich fehlende Angaben und vorhersehbare
   Entscheidungen früh; vorhandene gültige Freigaben nicht nochmals erfragen.
   Ein Analyse-/Reviewauftrag bleibt read-only. Ein konkreter
   Implementierungsauftrag in einem Repository reicht ohne engeren Endpunkt
   bis zum prüfbereiten Draft-PR; ausdrücklich freigegebener Merge bleibt nach seinen frischen
   Gates möglich. Tatsächliches "No Project" nach den Consumer-AGENTS wird ohne
   Worktree und künstliche Git-/Repo-Artefakte bis zum vereinbarten Ergebnis
   erledigt. Verfügbare Erweiterungen sind keine Aktionsfreigabe.
3. Führe erlaubte Schritte selbstständig bis zum vereinbarten Ende. Jede
   wesentliche Teilaufgabe dient einem Muss-Punkt oder einer Voraussetzung.
   Halte den tatsächlich übernommenen Issue-/Backlogumfang fest. Spätere
   Einträge erweitern den Auftrag nicht. Für Delegation, lokale Präferenz,
   Review und Failover gilt `budget-aware-orchestration`. Ein gedeckter
   Modellwechsel bei lokaler Störung braucht keine eigene Freigabe.
4. Bei längerer Arbeit genügt ein kurzer aktueller Aufgabenstand nach der
   gelieferten HANDOFF-Vorlage. Keine Pflicht zu Laufverträgen oder Spezialdateien.
5. Behandle normale Fehler innerhalb des freigegebenen Scopes weiter. Halte
   Problem, bisherige Versuche, neue Erkenntnis und nächsten begrenzten Schritt
   zusammen. Neue Namen, Threads oder Hypothesen setzen Versuche nicht zurück.
6. Negative Prüfungen blockieren ihre abhängige Stufe, bis passende frische
   Evidenz vorliegt. Neue Rechte, Zieländerung, unabhängige Daten, nicht
   abgedeckte Live-/Credential-/Kostenwirkung oder echte Sicherheitsablehnung
   konkret melden und betroffene Wirkung stoppen.
7. Gib kurze Statusmeldungen im normalen Chat. Zur vollen Stunde in Europe/Berlin am
   nächsten sicheren Gesprächspunkt: erledigt, aktuell, offen,
   Blocker, Zeit/Zeitzone und nötige Nutzeraktion. Grobe Orientierung, bedingte
   Restzeit oder ehrliches Unbekannt und wesentliche Schätzungsänderung nennen.
   Nach Resume höchstens den aktuellen Status nachholen; keinen Bericht neben
   gleichzeitigem Abschluss doppeln. Schätzungen kennzeichnen; keine erfundenen
   Prozentwerte, Timer, garantierte Offlinezustellung oder Antwortpflicht.
8. Prüfe die tatsächlichen Muss-Punkte und den vereinbarten Abschluss nach
   Consumer-AGENTS. Bei Git-Aufträgen führt `git-change-lifecycle` durch
   Integration, lokalen Hauptstand und gedeckte Bereinigung. Für
   Wiederaufnahme verwende `long-running-goal`.

Der Hauptagent bleibt Ansprechpartner für Scope, Integration und Freigaben.
Weitere Einzelverfahren: `git-change-lifecycle`, `long-running-goal` und
`budget-aware-orchestration`. Diese Regeln schaffen keine technische Fähigkeit.
