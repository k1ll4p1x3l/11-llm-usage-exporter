# Basisrollen

Wähle die Fachrolle nach Aufgabe. Lies danach nur `roles/<rollen-id>.json`.
Dort stehen Instruktionen und Quellenbedarf. Die Bedeutung der Aufgabenarten
steht in der [Konfiguration](CONFIGURATION.md#rollen-und-ausführungsprofile).
Codex-Modellbindungen und Ausgaben stehen im [Katalog](VARIANTS.md).

| Rolle / Nickname | Zweck | Aufgabenart |
| --- | --- | --- |
| `automation_planner` / Bulma | Plant CI/CD und Automation read-only mit Idempotenz, Guardrails und Rollback. | `analysis` |
| `ci_cd_worker` / Vegeta | Implementiert GitHub Actions, lokale Skripte und CI/CD im zugewiesenen Scope. | `artifact` |
| `code_heavy_worker` / Broly | Bearbeitet komplexe Logik, Refactorings und Migrationen im zugewiesenen Scope. | `artifact` |
| `code_mapper` / Trunks | Erkundet Codebase, Einstiegspunkte, Tests, Abhaengigkeiten und Risiken read-only. | `analysis` |
| `code_medium_worker` / Gohan | Implementiert normale Features und Bugfixes im zugewiesenen Scope. | `artifact` |
| `code_review_gate` / Piccolo | Prüft Änderungen lesend auf Soll-Erfüllung, Korrektheit, Regressionen, Sicherheit und fehlende Nachweise. | `analysis` |
| `code_simple_worker` / Goten | Implementiert kleine, klar begrenzte Code- oder Textaenderungen mit Tests. | `artifact` |
| `code_test_triage` / Android 17 | Analysiert Testfehler, Logs und Stacktraces read-only. | `analysis` |
| `data_analyst` / Buu | Erstellt reproduzierbare Datenanalysen, Skripte, Tabellen und Visualisierungen. | `artifact` |
| `data_quality_auditor` / Android 18 | Prueft strukturierte Daten read-only auf Qualitaet, Plausibilitaet und Leakage. | `analysis` |
| `decision_analyst` / Whis | Vergleicht Optionen, Kriterien, Trade-offs und Risiken read-only. | `analysis` |
| `docs_writer` / Pan | Pflegt README, Changelog, Nutzerdoku und knappe technische Erklaerungen. | `artifact` |
| `homelab_critical_patch_author` / Jiren | Bereitet kritische Homelab-Patches im Repo vor, wendet sie aber nicht live an. | `artifact` |
| `homelab_critical_planner` / Beerus | Plant kritische Firewall-, DNS-, IAM-, Storage- und Backup-Aenderungen read-only. | `analysis` |
| `homelab_inventory` / Tien | Erfasst Hardware, Dienste, Netzwerk, Storage und Backups read-only. | `analysis` |
| `homelab_light_worker` / Krillin | Bearbeitet risikoarme Homelab-Doku, Templates und Hilfsskripte. | `artifact` |
| `homelab_log_triage` / Chiaotzu | Ordnet Homelab-Logs und Servicefehler read-only ein. | `analysis` |
| `homelab_security_reviewer` / Android 16 | Prüft Homelab-Konfigurationen lesend auf Exposition, Secrets, Betriebsrisiken und Wiederherstellbarkeit. | `analysis` |
| `homelab_service_worker` / Goku | Bearbeitet Compose, Ansible, Monitoring und lokale Automation. Führt ausdrücklich zugewiesene und gedeckte Livearbeit aus. | `authorized_live` |
| `long_context_summarizer` / Roshi | Pflegt Checkpoints, Task-Logs und Resume-Plaene fuer lange Laeufe. | `analysis` |
| `project_planner` / Shenron | Plant Meilensteine, Abhaengigkeiten, Reviewpunkte und risikoarme Reihenfolge. | `analysis` |
| `repo_bootstrapper` / Cabba | Erstellt eine sichere, generische Arbeitsbasis fuer neue oder unklare Repositories. | `artifact` |
| `requirements_analyst` / Videl | Klaert Ziel, Scope, Annahmen, Akzeptanzkriterien und gebuendelte Rueckfragen. | `analysis` |
| `research_mapper` / Yamcha | Plant Suchstrategie, Primaerquellen und Evidenzpfade read-only. | `analysis` |
| `security_secret_scanner` / Cell | Prueft read-only auf Secrets, riskante Defaults und versehentliche Exposition. | `analysis` |
| `source_reliability_reviewer` / Frieza | Bewertet Quellen read-only nach Autoritaet, Aktualitaet und Widerspruechen. | `analysis` |
| `writing_architect` / Caulifla | Plant Outline, Argumentationsbogen und Konsistenz langer Texte read-only. | `analysis` |
| `writing_editor` / Kale | Bearbeitet Abschnitte und Langtexte im zugewiesenen Scope. | `artifact` |
