[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextForm

> Dieses private Repository wurde anhand der Framework-Spezifikation eingerichtet. Implementierung, Veröffentlichung und Betriebsreife erfordern eine gesonderte Prüfung. Originalmaterial und Historie bleiben im Framework erhalten.
>
> [Quellspezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextForm/README.de.md) · [Planung und Analyse](https://github.com/human-centered-computing/nextroadmap/tree/main/NextForm)

> **Lokalisierungsstandard:** Englisch ist die maßgebliche Standard- und Ausweichsprache; Deutsch, Türkisch und Arabisch sind obligatorische auswählbare Übersetzungen. Bestehende zusätzliche Sprachen können beibehalten werden. Siehe [HCC-Richtlinie](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## Repository und Modulabhängigkeiten

- **Eigenständiges Produkt-Repository:** [NextForm](https://github.com/human-centered-computing/nextform)
- [Framework-Repository-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.de.md)

**Verbundene Module und Repositories (Entwurfsreferenzen, kein Nachweis laufender Integrationen):**

- [NextID](https://github.com/human-centered-computing/nextid) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.de.md)
- [NextData](https://github.com/human-centered-computing/nextdata) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextData/README.de.md)
- [NextVoice](https://github.com/human-centered-computing/nextvoice) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextVoice/README.de.md)
- [NextVote](https://github.com/human-centered-computing/nextvote) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextVote/README.de.md)

## Zweck

NextForm ist der NextLife-Anwendungsarbeitsbereich für Formulare, Datenerfassung, Validierung und strukturierte Einreichungen.

## Entwurfs- und Abnahmekriterien (vorgeschlagen)

Definieren Sie barrierefreie Feldbezeichnungen, Validierung, Einwilligung und Datenminimierung, mehrsprachige Formulardefinitionen und Einreichungsberechtigungen.

## Architektur

Anwendungsspezifische Konfiguration, Schnittstellen und Integrationen gehören hierher. Gemeinsame Open-Source-Core-Komponenten bleiben unabhängig versioniert und werden über den zentralen [Core-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md) referenziert, statt in dieses Modul kopiert zu werden.

## Bestehende Arbeiten

Das persönliche NextLife-Repository enthält einen [bestehenden NextForm-Anwendungsarbeitsbereich](https://github.com/muratdelen/NextLife/tree/main/apps/NextForm). Er dient als Referenz für spätere Bewertung und Migration; **sein Quellcode und seine Konfiguration wurden noch nicht hierher kopiert**. Prüfen Sie Abhängigkeiten, Lizenzen, Datenschutz und Geheimnisse vor jeder Migration.

**Status:** Nur Dokumentationsgerüst; dieses Repository enthält noch keine migrierte Anwendungsimplementierung.
