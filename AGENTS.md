# AGENTS.md — CAPITAL-AI CAIDS

- Produktentwicklung: PRODUCT; Security/Compliance/Evidence: TRUST.
- TRUST-Branches: `capital-ai-trust/...`.
- PR-Titel: `[CAPITAL-AI-TRUST] ...`.
- PR-Texte Deutsch.
- Fail-closed: Tests sind keine automatische Lizenz-, Security-, Production- oder Marketplace-Freigabe.
- Keine Secrets oder fremden CAPITAL-AI-Domänen übernehmen.
- Keine NATS/Go- oder andere Vergleichsbenchmark-Aussage ohne neue reproduzierbare Evidence.

## Delegierte Agenten-Merge-Regel — CAIDS

Owner-Auftrag 2026-12-06: Die bisherige generelle Human/Owner-Review-Pflicht wird nach Inkrafttreten dieses Änderungssatzes durch eine delegierte, evidenzgebundene Merge-Regel entsprechend CAPITAL-AI SOLO_MAINTAINER_FLOW@2 ersetzt. Die lokale AGENTS.md bleibt maßgeblich; fremde Repository-Rechte und Required Checks werden nicht übernommen.

- Chat-Agenten dürfen im ausdrücklich autorisierten Scope mergen, sofern tatsächliche Runtime-Rechte, geltendes Recht, aktive Rulesets, Branch-Schutz und alle anwendbaren Reviews/Checks dies zulassen.
- Aktuellen Main-/Head-SHA, Diff, Akzeptanzkriterien und relevante positive/negative Tests prüfen. Bestehende CAIDS Standalone Acceptance (bisher CADS Standalone Acceptance) und anwendbare Security-/Quality-Checks müssen am tatsächlichen Head erfolgreich sein. Fehlende, laufende, fehlgeschlagene oder ungeklärt übersprungene relevante Checks sperren den Merge. Keine neuen Gates durch Interpretation.
- Konfliktfreiheit, erforderliche Main-Aktualität und verbindliche Review-Threads prüfen. Zulässige Merge-Methode mit expected_head_sha verwenden, anschließend Main rücklesen.
- Kritische Auth-, Tenant-, Secret-, Supply-Chain-, Lizenz-, Datenschutz-, Providerrechte- oder Kostenrisiken müssen im betroffenen Wirkpfad geklärt sein. NOT_PROVEN ist kein PASS. Nicht mergekritische Lücken als FOLLOW_UP dokumentieren.
- Evidence kompakt im vorhandenen PR: Base/Head, Risiko, Test- und Check-Referenzen, Restgrenzen, Rollback. Gültige Nachweise wiederverwenden. Höchstens zwei unterschiedliche Reparaturversuche. Owner nur bei tatsächlich erforderlicher Entscheidung oder fehlender Berechtigung einbinden.
- Diese Delegation gilt erst nach wirksamer Integration in Main; sie autorisiert nicht rückwirkend ihren eigenen Merge. Keine Ruleset-Umgehung, keine automatische Veröffentlichung, keine Zahlung oder Provideränderung.

## Produkt- und Exportgrenze

CAIDS (SvenKulessa/CAIDS, bisher CADS) ist ein eigenständiges Marketplace-Produkt des CAPITAL-AI-Universums. Fachliche Weiterentwicklung erfolgt in den bestehenden CAPITAL-AI-Domains; dieses Repository dient dem kontrollierten Export und der Standalone-Abnahme versionierter Produktupdates. Kein separates ChatGPT-Projekt oder zweiter Orchestrator erforderlich. Änderungen an Produktcode aus dem verifizierten CAPITAL-AI-Quellstand mit dem vorhandenen Export-/Provenance-Vertrag und regulären PRs übernehmen; lokale Governance und notwendige Standalone-Anpassungen bleiben zulässig. Keine ungeprüfte Synchronisierung, keine Übernahme fremder Secrets, keine automatische Marketplace-Veröffentlichung. Bestehende technische CADS-Bezeichner bleiben bis zu einem separat geprüften kompatiblen Rename unverändert.

## HOLD/BLOCKED aktiv auflösen — SOLO2_HOLD_RESOLUTION@1

Owner-Auftrag 2026-12-05; gilt für die Arbeit in diesem Repository.
HOLD bezeichnet eine gesperrte Aktion, BLOCKED ein konkret blockiertes
Arbeitsergebnis. Beide benötigen eine Begründung und einen bearbeitbaren
Auflösungspfad; sie sind kein pauschaler Arbeitsstopp.

- **Begründen:** Im bestehenden PR/Task die betroffene Aktion, Ursache,
  Quelle der Sperre (aktueller Auftrag, Root-Regel, aktiver GitHub-Schutz,
  fehlendes Recht oder konkreter technischer Befund), Auswirkung,
  zuständige Rolle und das prüfbare Auflösungskriterium festhalten.
  Technische Fehler, fehlende Evidence, laufende Checks und fehlende
  Berechtigungen getrennt behandeln. Laufende Checks als WAIT, unbekannte
  Ergebnisse als NOT_PROVEN führen; keinen Erfolg ableiten.
- **Korrelieren:** Aktuellen Main-, PR-Head- und tatsächlich getesteten SHA,
  relevante Checks/Run-IDs, Dateischnittmengen und semantische Abhängigkeiten
  gezielt abgleichen. Gültige Evidence verlinken und wiederverwenden.
  Nur durch einen relevanten Diff, eine geänderte Abhängigkeit oder einen
  nachgewiesenen Fehler ungültige Nachweise neu erheben.
- **Bearbeiten:** Innerhalb des aktuellen autorisierten Scopes die kleinste
  vollständige reversible Reparatur im vorhandenen Scope-PR umsetzen,
  passende Prüfungen ausführen und deren tatsächliches Ergebnis auswerten.
  Höchstens zwei sachlich verschiedene Reparaturansätze; kein Blind-Retry.
  Ein blockierter Pfad hält unabhängige autorisierte Arbeit nicht auf.
- **Freigabe prüfen:** Eine aktuelle ausdrückliche Owner-Anweisung kann
  frühere auftragsbezogene HOLDs nur im tatsächlich freigegebenen Scope
  ersetzen. Die Zuordnung von alter Sperre, neuer Autorisierung und
  erlaubter Aktion nachvollziehbar festhalten. Kein Entfernen einer Sperre
  aufgrund von Alter, RAG, Logs, CI-Erfolg, Score oder Graphzustand.
  Fehlende Toolrechte, Kosten-, Lizenz-, Security- und Produktionsgrenzen
  durch die jeweils erforderliche reale Voraussetzung auflösen.
- **Abschließen:** Vorherigen Status, Reparatur/Autorisierungsquelle,
  geprüften SHA, Ergebnisnachweis und Restgrenzen im bestehenden PR/Task
  aktualisieren. Erst nach erfülltem Auflösungskriterium die konkrete
  Sperre als aufgehoben dokumentieren. Mergefähigkeit separat anhand der
  lokalen Root-Regeln, aktiven Rulesets, relevanten Checks, Reviews und
  aktuellen Main/Head-SHAs prüfen; Merge mit Head-SHA-Absicherung.
  Implementiert, getestet, mergefähig, gemergt und live verifiziert bleiben
  getrennte Aussagen.
- **Gezielt eskalieren:** Bleibt eine echte Owner-Entscheidung, fehlende
  Berechtigung oder ein materielles Risiko offen, Ursache, bereits geprüfte
  Ansätze und kleinste notwendige Entscheidung nennen. Bereits erteilte
  gültige Autorisierung nicht erneut anfordern.

Diese Arbeitsregel ergänzt den vorhandenen PR-/Evidence-Pfad. Sie schafft
keinen neuen Required Check, Pflichtreport, Scheduler, Orchestrator oder
Providerzugang und erteilt keine pauschale Merge-, Deploy-, Publishing- oder
Kostenfreigabe. Lokale Geräte-, Review-, Release- und Sicherheitsbedingungen
bleiben maßgeblich; fremde Repository-Regeln werden nicht importiert.
