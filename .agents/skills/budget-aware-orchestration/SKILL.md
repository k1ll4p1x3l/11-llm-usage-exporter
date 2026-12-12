---
name: budget-aware-orchestration
description: Use when selecting roles and models for native Codex subagents or T3 delegated tasks, or when a large task needs explicit control of context, fan-out, and resource use.
---

# Ressourcenbewusst arbeiten

- Wähle Rolle, Modell und Effort nach Fachaufgabe, Schwierigkeit und Risiko.
  Berücksichtige Ergebnisqualität, Nacharbeit, Koordination, Nutzerunterbrechungen
  und verfügbare Verbrauchsdaten. Erhalte die explizite Nutzerwahl. Leite aus
  langer Laufzeit keinen hohen Effort oder Anlass zum Tempowechsel ab.
- Verwende bei OpenAI ausschließlich die aktuellste bestätigte verfügbare
  Version der vorgesehenen Familie nach `.agent-core/CONFIGURATION.md`,
  Abschnitt „Aktuelle OpenAI-Modelle“. Kein älterer Pin oder Legacy-Fallback;
  andere Provider und lokale Modellprofile bleiben unverändert.
- Nutze gezielte Suchen, vorhandene Dateizuordnungen und aktuelle Kurzstände.
  Prüfungen nur nach relevanter Änderung, echtem Fehler oder offener Frage wiederholen.
- Geeignete lokale Worker bevorzugen. Bei Clouddelegation den konkreten Grund
  im Aufgabenstand festhalten. Der Koordinator verantwortet Zuschnitt, Review,
  Korrekturen und Integration. Er vergibt Facharbeit im Normalbetrieb und
  lässt geeignete Integratoren oder vorhandene Werkzeuge integrieren. Keine
  rekursive Delegation ohne passenden Auftrag.
- Native Parallelitätsgrenzen und vereinbarte Budgets sind Obergrenzen, keine
  Auslastungsziele. Unbekannte Kapazität nicht als freie Kapazität ausgeben.
- Nutze die tatsächlich bereitgestellten Verbrauchs- und Quotenhinweise. T3s
  Codex-Turnwert mit `usageScope: main_agent` umfasst nicht automatisch die
  Descendants. Fehlende Werte bleiben unbekannt. Historische Zahlen belegen
  kein aktuelles Guthaben und kleinere Definitionsdateien keine Einsparung.
- API-Preisproxy, Abonnementverbrauch und zusätzliche Zahlung unterscheiden.
  Keine erfundenen Prozentwerte oder garantierten Einsparungen. Neue kostenpflichtige
  Wege und gewünschte Modellwechsel brauchen passende Autorisierung.
- Kontingentsperren nicht durch Konten, APIs, Threads oder Modelle umgehen.
  Vorhandene Plattforminformationen und echte Nutzergrenzen bleiben maßgeblich.
- Begrenze ergebnislose Problemloops anhand der vereinbarten kumulativen Grenzen
  und erwarteter Erkenntnis. Umbenennung oder Wiederaufnahme setzt nichts zurück.
  Ohne neue Evidenz keine weitere Review-/Hypothesenkampagne.
- Nach Muss-Erfüllung und erlaubtem Abschluss beenden. Ressourcenbewusstsein
  rechtfertigt weder eine still verkleinerte Aufgabe noch zusätzliche Infrastruktur.

## Eignung und Auftrag prüfen

1. Wähle die Fachrolle über `.agent-core/ROLES.md` und lies gezielt
   `.agent-core/roles/<rollen-id>.json`. Nutze die gemeinsamen Abnahmeregeln
   aus `.agent-core/registry.json` und bei Bedarf den Profilvertrag in
   `.agent-core/CONFIGURATION.md`. Prüfe fachliche Eignung, Originalquellen,
   nutzbaren Modellkontext, Transportgrenzen, Werkzeuge, erreichte Rechte und
   zulässige Nebenwirkungen. Globale Skills lösen diese Pfade gegen das
   aktive Projekt auf.
2. Prüfe, ob der Consumer das lokale Profil für diesen Ausführungskontext
   ausdrücklich eingerichtet hat und der Aufruf zulässig ist. Unbekannte
   und vollständig beim Anbieter gehostete Kontexte rufen den lokalen
   Worker nicht auf. Bevorzuge einen geeigneten und verfügbaren lokalen
   Weg. Lege erkennbar ungeeignete Aufgaben gleich auf einen passenden Weg
   und vergib geeignete Vorarbeiten bei Bedarf lokal.
3. Bilde die kleinste sinnvoll abnehmbare fachliche Einheit. Implementierung,
   Prüfungen und knappe Dokumentation können zusammengehören. Verwende den
   vorhandenen Aufgabenstand und den bestehenden Slot-/Statusweg. Pflege
   keine separaten Issues für interne Workeraufgaben.
4. Übermittle Auftrag-ID, Zielbezug, gewünschtes Ergebnis, Ausgangsrevision
   oder Eingabehashes, Originalquellen und benötigte Dateien, Schreibpfade,
   feste Schnittstellen und Prüfkriterien, zulässige Wirkungen, Abnahme und
   Ergebnisempfänger. Verlange Revision oder Artefaktbezug, knappe Änderungen,
   tatsächlich durchgeführte Checks und konkrete Restpunkte. Lade Rohdaten
   nur gezielt zur Diagnose nach.

## Codex-Bindung wählen

1. Wähle für den Cloudweg die Codex-Standardbindung oder eine passende
   Variante im Katalog `.agent-core/VARIANTS.md`. Die native Datei führt
   den konkreten Modell-/Effortwert und die aufbereitete Instruktion für
   den nativen Spawn. Für T3 nutze die neutrale Instruktion mit den
   gemeinsamen Abnahmeregeln und der passenden Codex-Bindung.
   Gleiche OpenAI-Bindungen vor der ersten Auswahl mit dem aktuell angebotenen
   Familienstand ab. Nutze bei einem neueren bestätigten Modell eine aktuelle
   Definition oder einen erlaubten expliziten Auswahlweg mit derselben Rolle
   und demselben Effort. Starte keine veraltete native Rolle, deren Pin die
   aktuelle Auswahl überstimmen würde. Fehlende Unterstützung konkret melden.
2. Verwende den nach den wirksamen Provider-/T3-Anweisungen zulässigen Weg.
   Wenn native Subagenten angeboten und passend sind, wähle die konkrete
   registrierte Rolle als `agent_type`. T3 Stable v0.1.11 verlangt `delegate_task`
   unter anderem für andere Provider, ausdrücklich gewünschte Einstellungen,
   eigene Worktrees, Hintergrundaufträge oder ausdrücklich verlangte
   T3-Delegation. Es gelten die aktiven Provideranweisungen.
3. Bei T3 lies `orchestrator_capabilities` vor der ersten Delegation im Thread;
   erneut nach Fehler, geändertem Provider, bekanntem Modellupdate oder
   Wiederaufnahme nach einer Pause. Prüfe Modell
   und Optionen für die konkrete Instanz; suche bei Bedarf im angebotenen
   Modellkatalog weiter. Setze `target.providerInstanceId`, `target.model` und
   Codex-`target.options.reasoningEffort` ausdrücklich. Verwende Modell und
   Effort der gewählten Rolle; ersetze bei OpenAI eine ältere Familienversion
   durch die aktuellste bestätigte verfügbare Version. Nutze die Options-IDs
   der aktuellen Fähigkeiten.
   Setze für Standardtempo, sofern angeboten, `target.options.serviceTier`
   auf `default`. Erhalte eine ausdrückliche andere Nutzerwahl anhand der
   angebotenen Werte. Codex-TOML `fast` entspricht dem Request-/T3-Weg
   `priority`. Native Child-Tiers folgen der Root-Sitzung.
4. Wähle T3s generisches `role` nur als Kategorie. Übergib in `task` die
   Rolleninstruktion und den oben festgelegten Aufgabenvertrag. Nenne Skills mit
   eindeutigem Pfad und verlange ihr gezieltes Lesen. T3 kopiert keine
   Parent-Historie und lädt über `role` keine native Rollendatei. Bei gleichnamigen
   Skills die tatsächlich gewählte Quelle benennen. Für Bildprüfung das
   konkrete Bild auf einem erlaubten und im Child erreichbaren Pfad
   bereitstellen. Im geprüften T3-Pfad bleiben Attachments leer. Das Child
   öffnet das Bild selbst und meldet fehlenden Zugriff als Prüfgrenze.
5. Bei tatsächlichem "No Project" nach den Consumer-AGENTS keinen Worktree
   oder Projekt-/Repository-Bootstrap für Delegation erzwingen. Nutze einen
   angebotenen kompatiblen Modus oder erledige die Aufgabe im Hauptagenten.
   Wähle in einem Repository `shared` nur bei kompatiblen Zuständigkeiten im
   Parent-Checkout; beauftrage getrennte Checkouts mit T3-`isolation: "worktree"`. T3 erzeugt sie
   aus dem Parent-Commit ohne uncommittete Änderungen; abhängige Arbeit muss
   den benötigten Stand tatsächlich vorfinden. Keine Child-Worktrees per Shell
   anlegen. Folge dem zurückgegebenen `next`, starte keine Polling-Schleife und
   erlaube dem Child keine weitere Delegation ohne entsprechenden Auftrag.
6. Prüfe bei Steering oder Resume die tatsächlich wirksame Provider-, Modell-
   und Optionsauswahl anhand der angebotenen Update-Regeln. Ein sichtbares
   Custom Model oder Optionsfeld belegt allein keine Unterstützung.
7. Lies Ergebnis, Diff und offene Grenzen. Halte Rollen-ID, angeforderte
   Modell-/Effortwahl und das vom Provider gemeldete `executedModel` auseinander;
   behaupte ohne technische Evidenz keine tatsächliche Modellanwendung.
   Die Selbstauskunft eines Childs genügt dafür nicht. Ein fehlendes Modell
   oder ein inkompatibler Effort braucht eine konkrete Meldung.

Die Definitionen sind Anweisungen, keine technische Rechte- oder Modellgarantie.
`role: "review"` und eine read-only-Vorgabe in der Datei setzen nicht allein die
effektive Sandbox. Prüfe nur die auftragsrelevanten wirksamen Grenzen. Details
und versionsgebundene Quellen stehen im Consumer unter
`.agent-core/CONFIGURATION.md`, Abschnitt „T3 Code und delegierte Aufgaben“.

## Prüfen, korrigieren und fortsetzen

- Führe passende vorhandene mechanische Checks aus. Lies den Originalauftrag
  und prüfe das ausgewiesene Originalartefakt. Runnerexit und bestandene
  Tests ersetzen die fachliche Abnahme nicht. Für ein überschaubares Paket
  reicht der gezielte Lesedurchgang des Koordinators. Bei anspruchsvoller
  oder sicherheitsrelevanter Arbeit nutze eine geeignete unabhängige Prüfung.
- Nenne bei einem Befund Soll, beobachteten Fehler, Evidenz und erwartete
  Korrektur. Gib den vorherigen Kandidaten und unveränderte geschützte
  Kriterien bevorzugt an einen geeigneten lokalen Worker zurück. Zähle
  Versuche und Erkenntnisse über Jobs und Threads hinweg. Bei unveränderten
  Fehlern schneide das Paket besser zu oder wähle einen geeigneteren Worker.
- Gesunde langsame Generierung und kurz belegte Slots sind kein Ausfall.
  Unterscheide Transport, fachliche Eignung, Berechtigungsgrenzen und Quote.
  Diagnostiziere lokale Nichtverfügbarkeit mit den vorhandenen Statuswegen
  und wechsle bei längerer Störung auf ein geeignetes verfügbares Modell
  innerhalb desselben Mandats. Verwende keine pauschale Inferenzfrist und
  umgehe keine native Ablehnung.
- Lies vor einem Wechsel Jobs, Quittungen und Kandidaten nach. Halte den
  Wechsel und genau eine aktuelle Zuständigkeit fest. Ein verspäteter
  Kandidat wird erst nach Abgleich mit Zuständigkeit, Ausgangsrevision und
  aktuellem Soll berücksichtigt. Vergib nach Rückkehr passende neue Pakete
  lokal. Laufende brauchbare Cloudarbeit darf abschließen.
