# VERAX-CHECK

**E-invoice validation for XRechnung, ZUGFeRD and Factur-X — rule-based, not AI.**
Operated by [JOKA Automation](https://joka-automation.de), Wuppertal, Germany.

→ **[verax-check.de](https://verax-check.de)**

*[Deutsche Fassung weiter unten](#verax-check--deutsch)*

---

## Four modules, one platform

| | |
|---|---|
| **Validator** | Technical validation against EN 16931, XRechnung and ZUGFeRD — with an auditable report, SHA-256 binding and more than 50 additional VERAX checks |
| **Viewer** | Quick look at an XRechnung or ZUGFeRD file, visually and as structured JSON. No account, no validation |
| **Lexikon** | Reference work for e-invoicing: over 500 entries explaining every field, field group and validation rule of EN 16931 |
| **REST API** | Validate, convert and extract — straight from your ERP, accounting system or your own application |

## What the own rules are for

> **An e-invoice can be technically valid and still be wrong.**
> Standard validators check structure and mandatory fields, not business logic.

That gap is what **more than 50 VERAX checks in 9 categories** close — payment data, tax data,
public-sector communication, arithmetic consistency, date logic, mandatory fields and format,
plausibility, document-type specifics, security and compliance.

They are not invented. They come from **real errors seen in projects with ERP and invoicing
systems**: IBAN check digits verified mathematically, net + VAT = gross with commercial rounding,
invoice date before delivery date, reverse-charge consistency under §13b.

## Deterministic, reproducible, auditable

Validation, extraction and processing are **fully rule-based — no AI, no LLM, no machine
learning** anywhere in the pipeline. The same invoice always produces exactly the same result. No
guessing, no hallucination, no probabilities.

The report carries a **SHA-256 hash binding it to the original file**, so a report and the invoice
it describes cannot be separated unnoticed.

## What it is built on

VERAX-CHECK reads the XML **directly into its own data model** — independently of any validator.
Two established open-source components are embedded for the conformance verdict itself:

| Component | Role |
|---|---|
| [KOSIT Validator](https://github.com/itplr-kosit/validator) | conformance check XRechnung / EN 16931 / PEPPOL BIS |
| [Mustangproject](https://github.com/ZUGFeRD/mustangproject) | conformance check ZUGFeRD / Factur-X, CII, PDF/A-3 |

Both return a technical valid/invalid plus a list of findings. Everything around it — extraction,
data model, own rule checks, enrichment, the reports and the output formats — is ours. Current
component versions are reported live at `/health`.

## Giving something back

Running these components in production surfaces things. When it does, we report them with numbers
rather than impressions:

- [mustangproject#1207](https://github.com/ZUGFeRD/mustangproject/issues/1207) — narrowed a
  validation crash to a single version step, with a publicly available reproduction, the full
  stack trace, and a run of all 59 official ZUGFeRD 2.5 sample invoices against both versions.

The tool used for that comparison is published here.

## Contact

support@joka-automation.de

---
---

# VERAX-CHECK — Deutsch

**Prüfung elektronischer Rechnungen: XRechnung, ZUGFeRD und Factur-X — regelbasiert, nicht KI.**
Betrieben von [JOKA Automation](https://joka-automation.de), Wuppertal.

→ **[verax-check.de](https://verax-check.de)**

## Vier Module auf einer Plattform

| | |
|---|---|
| **Validator** | Technische Prüfung nach EN 16931, XRechnung und ZUGFeRD — mit auditfähigem Bericht, SHA-256-Bindung und über 50 zusätzlichen VERAX-Prüfregeln |
| **Viewer** | Schnelle Datenansicht für XRechnung und ZUGFeRD, visuell und als strukturiertes JSON. Ohne Anmeldung, ohne Validierung |
| **Lexikon** | Das Nachschlagewerk für die E-Rechnung: über 500 Einträge erklären jedes Rechnungsfeld, jede Feldgruppe und jede Prüfregel nach EN 16931 |
| **REST-API** | Validieren, Konvertieren und Extrahieren — direkt aus dem ERP, der Buchhaltung oder der eigenen Anwendung |

## Wozu die eigenen Regeln da sind

> **Eine E-Rechnung kann technisch valide sein – und trotzdem fachliche Fehler enthalten.**
> Standard-Validatoren prüfen Struktur und Pflichtfelder, aber nicht die Geschäftslogik.

Diese Lücke schließen **über 50 VERAX-Prüfungen in 9 Kategorien** — Zahlungsdaten, steuerliche
Daten, Behördenkommunikation, rechnerische Konsistenz, Datums-Logik, Pflichtfelder und Format,
Plausibilitäten, dokumenttyp-spezifische Prüfungen sowie Sicherheit und Compliance.

Sie sind nicht am Schreibtisch entstanden, sondern stammen aus **realen Fehlern aus
Praxisprojekten mit ERP- und Fakturasystemen**: IBAN-Prüfziffer mathematisch validiert,
Netto + USt = Brutto mit kaufmännischer Rundung, Rechnungsdatum vor Lieferdatum,
Reverse-Charge-Konsistenz nach §13b.

## Deterministisch, reproduzierbar, auditfähig

Validierung, Extraktion und Aufbereitung erfolgen **vollständig regelbasiert — ohne KI, ohne LLM,
ohne maschinelles Lernen**. Gleiche Rechnung, immer exakt gleiches Ergebnis. Kein Raten, keine
Halluzination, keine Wahrscheinlichkeiten.

Der Bericht trägt einen **SHA-256-Hash, der ihn an die Originaldatei bindet** — Bericht und
geprüfte Rechnung lassen sich nicht unbemerkt trennen.

## Worauf der Dienst aufbaut

VERAX-CHECK liest das XML **unabhängig und direkt in ein eigenes Datenmodell** ein. Für das
Konformitätsurteil selbst sind zwei etablierte Open-Source-Komponenten eingebunden:

| Komponente | Aufgabe |
|---|---|
| [KOSIT Validator](https://github.com/itplr-kosit/validator) | Konformitätsprüfung XRechnung / EN 16931 / PEPPOL BIS |
| [Mustangproject](https://github.com/ZUGFeRD/mustangproject) | Konformitätsprüfung ZUGFeRD / Factur-X, CII, PDF/A-3 |

Beide liefern ein technisches valid/invalid samt Fehlerliste. Alles darum herum — Extraktion,
Datenmodell, eigene Regelprüfung, Anreicherung, Berichte und Ausgabeformate — ist
Eigenentwicklung. Die jeweils laufenden Versionen meldet `/health` live.

## Was wir zurückgeben

Wer diese Komponenten produktiv betreibt, stößt auf Dinge. Wenn das passiert, melden wir es mit
Zahlen statt mit Eindrücken:

- [mustangproject#1207](https://github.com/ZUGFeRD/mustangproject/issues/1207) — einen Absturz auf
  **einen einzigen Versionsschritt** eingegrenzt, mit öffentlich zugänglicher Reproduktion, vollem
  Stacktrace und einem Lauf über alle 59 offiziellen ZUGFeRD-2.5-Musterrechnungen gegen beide
  Fassungen.

Das dafür benutzte Werkzeug liegt hier offen.

## Kontakt

support@joka-automation.de
