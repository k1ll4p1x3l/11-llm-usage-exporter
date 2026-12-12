# Varianten und Parentprofile

Die Bindungen gelten für Codex. Die [Basisrollen](ROLES.md)
beschreiben die Aufgabe unabhängig von der Laufzeit.
Die konkrete Verfügbarkeit hängt vom Client und vom Konto ab.

## Aktuelle OpenAI-Modelle

Je Familie gilt ausschließlich die aktuellste bestätigte verfügbare Version;
kein Rückfall auf Vorgänger. Pflege und Katalogabgleich nach der
[Modellregel](CONFIGURATION.md#aktuelle-openai-modelle).

Quellenabgleich: 2026-12-12.

| Familie | Aktuelle native ID |
| --- | --- |
| Astra | `gpt-6.3-astra` |
| Luna | `gpt-6-luna` |
| Sol | `gpt-6.2-sol` |
| Terra | `gpt-6.1-terra` |

## Standardbindungen

| Rolle | Modell | Effort | Varianten |
| --- | --- | --- | --- |
| [automation_planner](../.codex/agents/automation_planner.toml) | `gpt-6.2-sol` | `high` | — |
| [ci_cd_worker](../.codex/agents/ci_cd_worker.toml) | `gpt-6.2-sol` | `medium` | — |
| [code_heavy_worker](../.codex/agents/code_heavy_worker.toml) | `gpt-6.2-sol` | `high` | [Varianten](#code_heavy_worker) |
| [code_mapper](../.codex/agents/code_mapper.toml) | `gpt-6-luna` | `high` | [Varianten](#code_mapper) |
| [code_medium_worker](../.codex/agents/code_medium_worker.toml) | `gpt-6.2-sol` | `medium` | [Varianten](#code_medium_worker) |
| [code_review_gate](../.codex/agents/code_review_gate.toml) | `gpt-6.2-sol` | `high` | [Varianten](#code_review_gate) |
| [code_simple_worker](../.codex/agents/code_simple_worker.toml) | `gpt-6-luna` | `high` | [Varianten](#code_simple_worker) |
| [code_test_triage](../.codex/agents/code_test_triage.toml) | `gpt-6.2-sol` | `medium` | [Varianten](#code_test_triage) |
| [data_analyst](../.codex/agents/data_analyst.toml) | `gpt-6.2-sol` | `medium` | — |
| [data_quality_auditor](../.codex/agents/data_quality_auditor.toml) | `gpt-6.2-sol` | `medium` | — |
| [decision_analyst](../.codex/agents/decision_analyst.toml) | `gpt-6.2-sol` | `high` | — |
| [docs_writer](../.codex/agents/docs_writer.toml) | `gpt-6-luna` | `high` | — |
| [homelab_critical_patch_author](../.codex/agents/homelab_critical_patch_author.toml) | `gpt-6.2-sol` | `high` | — |
| [homelab_critical_planner](../.codex/agents/homelab_critical_planner.toml) | `gpt-6.2-sol` | `high` | [Varianten](#homelab_critical_planner) |
| [homelab_inventory](../.codex/agents/homelab_inventory.toml) | `gpt-6-luna` | `high` | — |
| [homelab_light_worker](../.codex/agents/homelab_light_worker.toml) | `gpt-6-luna` | `high` | — |
| [homelab_log_triage](../.codex/agents/homelab_log_triage.toml) | `gpt-6.2-sol` | `medium` | — |
| [homelab_security_reviewer](../.codex/agents/homelab_security_reviewer.toml) | `gpt-6.2-sol` | `high` | — |
| [homelab_service_worker](../.codex/agents/homelab_service_worker.toml) | `gpt-6.2-sol` | `medium` | — |
| [long_context_summarizer](../.codex/agents/long_context_summarizer.toml) | `gpt-6-luna` | `high` | — |
| [project_planner](../.codex/agents/project_planner.toml) | `gpt-6.2-sol` | `high` | — |
| [repo_bootstrapper](../.codex/agents/repo_bootstrapper.toml) | `gpt-6.2-sol` | `medium` | — |
| [requirements_analyst](../.codex/agents/requirements_analyst.toml) | `gpt-6.2-sol` | `medium` | — |
| [research_mapper](../.codex/agents/research_mapper.toml) | `gpt-6-luna` | `high` | — |
| [security_secret_scanner](../.codex/agents/security_secret_scanner.toml) | `gpt-6.2-sol` | `high` | — |
| [source_reliability_reviewer](../.codex/agents/source_reliability_reviewer.toml) | `gpt-6.2-sol` | `medium` | — |
| [writing_architect](../.codex/agents/writing_architect.toml) | `gpt-6.2-sol` | `medium` | — |
| [writing_editor](../.codex/agents/writing_editor.toml) | `gpt-6-luna` | `high` | [Varianten](#writing_editor) |

## Rollenvarianten

### code_heavy_worker

| Variante | Modell | Effort | Einsatz |
| --- | --- | --- | --- |
| [code_heavy_worker__astra_6_3_high](../.codex/agents/code_heavy_worker__astra_6_3_high.toml) | `gpt-6.3-astra` | `high` | Komplexer Umbau mit mehreren gekoppelten Schnittstellen und schwer prüfbaren Zustandsübergängen. |

### code_mapper

| Variante | Modell | Effort | Einsatz |
| --- | --- | --- | --- |
| [code_mapper__terra_6_1_medium](../.codex/agents/code_mapper__terra_6_1_medium.toml) | `gpt-6.1-terra` | `medium` | Bildschirmbefund mit zugänglichem Screenshot zu Komponenten und Einstiegspunkten zuordnen. |

### code_medium_worker

| Variante | Modell | Effort | Einsatz |
| --- | --- | --- | --- |
| [code_medium_worker__sol_6_2_high](../.codex/agents/code_medium_worker__sol_6_2_high.toml) | `gpt-6.2-sol` | `high` | Begrenzte Änderung mit verzahnten Zuständen oder anspruchsvoller Regressionseingrenzung. |

### code_review_gate

| Variante | Modell | Effort | Einsatz |
| --- | --- | --- | --- |
| [code_review_gate__astra_6_3_high](../.codex/agents/code_review_gate__astra_6_3_high.toml) | `gpt-6.3-astra` | `high` | Folgenreicher Review über mehrere Komponenten mit schwer überprüfbaren Invarianten. |

### code_simple_worker

| Variante | Modell | Effort | Einsatz |
| --- | --- | --- | --- |
| [code_simple_worker__terra_6_1_medium](../.codex/agents/code_simple_worker__terra_6_1_medium.toml) | `gpt-6.1-terra` | `medium` | Eng begrenzte UI-Korrektur anhand eines verfügbaren Bildbefunds und eines überprüfbaren Sollzustands. |

### code_test_triage

| Variante | Modell | Effort | Einsatz |
| --- | --- | --- | --- |
| [code_test_triage__sol_6_2_high](../.codex/agents/code_test_triage__sol_6_2_high.toml) | `gpt-6.2-sol` | `high` | Mehrere plausible Ursachen anhand widersprüchlicher Tests oder verteilter Stacktraces abgrenzen. |

### homelab_critical_planner

| Variante | Modell | Effort | Einsatz |
| --- | --- | --- | --- |
| [homelab_critical_planner__astra_6_3_high](../.codex/agents/homelab_critical_planner__astra_6_3_high.toml) | `gpt-6.3-astra` | `high` | Wechselwirkungen kritischer Infrastruktur und unabhängige Recovery-Pfade bei dicht gekoppelten Diensten bewerten. |

### writing_editor

| Variante | Modell | Effort | Einsatz |
| --- | --- | --- | --- |
| [writing_editor__terra_6_1_high](../.codex/agents/writing_editor__terra_6_1_high.toml) | `gpt-6.1-terra` | `high` | Anspruchsvollere Redaktion mit besonderem Augenmerk auf natürlichen Stil und den Ton der Vorlage. |

## Inaktive Parentprofile

Die Dateien sind feste Beispiele für eine ausdrücklich gewählte Sitzung.

| Profil | Modell | Effort | Einsatz |
| --- | --- | --- | --- |
| [coordinator_deep](profiles/coordinator_deep.config.toml) | `gpt-6.2-sol` | `high` | Koordination mehrerer beteiligter Komponenten mit anspruchsvoller Ursachenanalyse. |
| [coordinator_standard](profiles/coordinator_standard.config.toml) | `gpt-6.2-sol` | `medium` | Normale Koordination mit klar begrenzten Abhängigkeiten. |
| [quality_build](profiles/quality_build.config.toml) | `gpt-6.3-astra` | `max` | Ausdrücklich gewählte höchste Qualitätsstufe für einen komplexen, schwer überprüfbaren Bauauftrag. |
| [review_deep](profiles/review_deep.config.toml) | `gpt-6.2-sol` | `high` | Vertiefte Prüfung von Anforderungen, Nachweisen und Risiken. |
