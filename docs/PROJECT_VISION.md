# Shopper - Projektvision

Version: 0.1
Status: Entwurf
Erstellt: 18.12.2026

## 1. Ausgangssituation

Beim Einkaufen in Supermärkten entstehen regelmäßig
Probleme durch fehlende Orientierung, unvollständige
Einkaufslisten und ineffiziente Laufwege.

Insbesondere in unbekannten Filialen ist häufig nicht
bekannt, wo sich bestimmte Produkte befinden.

Typische Probleme sind:

- Produkte werden vergessen.
- Produkte können nicht gefunden werden.
- Einzelne Gänge werden mehrfach durchlaufen.
- Unnötige Laufwege verlängern den Einkauf.
- Produktpositionen unterscheiden sich zwischen Filialen.
- Informationen über das Sortiment und die Verfügbarkeit
  einzelner Produkte fehlen.

Herkömmliche Einkaufslisten lösen primär das Problem
der Organisation, berücksichtigen jedoch häufig nicht
die räumliche Struktur eines Supermarkts.

## 2. Projektidee

Shopper verbindet eine digitale Einkaufsliste mit
einem interaktiven Supermarktgrundriss, einer
Produktdatenbank und einer algorithmischen
Routenoptimierung.

Der Nutzer erstellt eine Einkaufsliste und wählt
eine konkrete Supermarktfiliale aus.

Anhand der bekannten Produktpositionen und der
begehbaren Wege innerhalb der Filiale berechnet
ShopRoute eine möglichst effiziente Einkaufsroute.

Die Anwendung stellt sowohl die optimierte
Reihenfolge der Produkte als auch den entsprechenden
Laufweg auf einem zweidimensionalen Grundriss dar.

## 3. Projektziele

### 3.1 Primäre Ziele

- Minimierung unnötiger Laufwege.
- Reduzierung der Einkaufsdauer.
- Verbesserung der Orientierung im Supermarkt.
- Vermeidung vergessener Produkte.
- Vereinfachung der Einkaufsplanung.

### 3.2 Sekundäre Ziele

- Aufbau einer erweiterbaren Produktdatenbank.
- Erfassung individueller Supermarktgrundrisse.
- Wiederverwendung vorhandener Filialinformationen.
- Schrittweise Verbesserung der Datenqualität.
- Unterstützung unterschiedlicher Supermarktketten.
- Plattformübergreifende Verfügbarkeit.

## 4. Zielgruppen

ShopRoute richtet sich grundsätzlich an alle Personen,
die regelmäßig in Supermärkten einkaufen.

Besonders profitieren können:

- Personen mit umfangreichen Einkaufslisten.
- Personen, die unbekannte Supermärkte besuchen.
- Personen, die ihre Einkaufsdauer reduzieren möchten.
- Personen, die ihre Einkäufe systematisch planen.
- Personen, die regelmäßig dieselben Filialen besuchen.

## 5. Grundlegender Anwendungsablauf

1. Der Nutzer erstellt eine Einkaufsliste.
2. Der Nutzer wählt eine Supermarktfiliale aus.
3. Das System lädt den zugehörigen Grundriss.
4. Das System ermittelt bekannte Produktpositionen.
5. Das System identifiziert relevante Regale.
6. Das System berechnet begehbare Verbindungen.
7. Das System optimiert die Besuchsreihenfolge.
8. Das System visualisiert die Einkaufsroute.
9. Der Nutzer arbeitet die Einkaufsliste ab.
10. Fehlende oder fehlerhafte Produktpositionen
    können ergänzt oder korrigiert werden.

## 6. Produktdaten

ShopRoute soll verschiedene Arten von Produkten
unterstützen.

### 6.1 Produktkategorien

Übergeordnete Gruppierung ähnlicher Produkte.

Beispiele:

- Obst und Gemüse
- Nüsse
- Milchprodukte
- Backzutaten
- Tiefkühlprodukte

### 6.2 Generische Produkte

Produkte ohne Bindung an eine konkrete Marke.

Beispiele:

- Walnüsse
- Milch
- Bananen
- Haferflocken

### 6.3 Konkrete Produkte

Eindeutig identifizierbare Handelsprodukte mit
zusätzlichen Eigenschaften.

Mögliche Eigenschaften:

- Produktname
- Marke
- Barcode
- Verpackungsgröße
- Produktkategorie
- Produktbild

### 6.4 Externe Datenquellen

Externe Produktdatenbanken sollen den manuellen
Erfassungsaufwand reduzieren.

Eine mögliche Datenquelle ist Open Food Facts.

Die Verfügbarkeit eines Produkts in einer externen
Datenbank bedeutet jedoch nicht automatisch,
dass dieses Produkt in einer bestimmten Filiale
angeboten wird.

Externe Datenquellen müssen hinsichtlich ihrer
Datenqualität, Nutzungsbedingungen und technischen
Schnittstellen geprüft werden.

## 7. Supermarktmodellierung

Jede Supermarktfiliale besitzt einen eigenen Grundriss.

Dieser beschreibt die räumliche Struktur der Filiale
und bildet die Grundlage der Navigation.

Ein Grundriss kann unter anderem enthalten:

- Außenwände
- Innenwände
- Regale
- Kühlregale
- Kühltruhen
- Verkaufsflächen
- Hindernisse
- Eingänge
- Ausgänge
- Kassen
- Begehbare Flächen

Grundrisse sollen über einen interaktiven
zweidimensionalen Editor erstellt und bearbeitet
werden können.

Ähnliche Filialen einer Supermarktkette sollen
langfristig durch kopierbare Grundrissvorlagen
unterstützt werden.

## 8. Geometrisches Modell

Die physische Struktur eines Supermarkts soll
koordinatenbasiert gespeichert werden.

Grundrisselemente besitzen beispielsweise:

- Position
- Breite
- Länge
- Rotationswinkel
- Elementtyp

Aus dieser geometrischen Beschreibung kann eine
geeignete Navigationsstruktur erzeugt werden.

Für die erste Implementierung wird eine Kombination
aus koordinatenbasiertem Grundriss und automatisch
generiertem Navigationsraster angestrebt.

Die gespeicherte Geometrie soll unabhängig vom
verwendeten Routingalgorithmus bleiben.

## 9. Produktpositionen

Produktpositionen werden filialspezifisch verwaltet.

Ein Produkt kann:

- In unterschiedlichen Filialen angeboten werden.
- In unterschiedlichen Regalen positioniert sein.
- Innerhalb einer Filiale mehrere Positionen besitzen.
- Eine unbekannte Position besitzen.
- Seine Position im Laufe der Zeit verändern.

Neben einzelnen Produkten sollen auch generische
Produkte und vollständige Produktkategorien
Regalen zugeordnet werden können.

Für die erste Version ist die Zuordnung auf
Regalebene ausreichend.

Eine spätere Erweiterung auf einzelne Regalabschnitte
und Regalfächer soll möglich bleiben.

## 10. Umgang mit unvollständigen Daten

ShopRoute darf nicht voraussetzen, dass sämtliche
Produkte und Positionen eines Supermarkts bekannt sind.

Das System unterscheidet beispielsweise zwischen:

- Bestätigten Produktpositionen.
- Aus generischen Produkten abgeleiteten Positionen.
- Aus Produktkategorien abgeleiteten Positionen.
- Unbekannten Produktpositionen.

Bestätigte produktspezifische Informationen sollen
gegenüber allgemeinen Kategoriezuordnungen
bevorzugt werden.

Unbekannte Positionen werden transparent dargestellt.

Eine berechnete Route darf nicht den Eindruck
erwecken, unbekannte Produkte seien berücksichtigt
worden.

Die Anwendung soll mit zunehmender Datenmenge
zuverlässiger und hilfreicher werden.

## 11. Routenoptimierung

Die Einkaufsroute wird algorithmisch auf Grundlage
der räumlichen Struktur des Supermarkts berechnet.

Dabei werden insbesondere berücksichtigt:

- Startposition.
- Endposition.
- Relevante Produktpositionen.
- Begehbare Wege.
- Regale und Hindernisse.
- Entfernungen zwischen möglichen Besuchspunkten.

Die Berechnung besteht grundsätzlich aus zwei
Teilproblemen:

1. Berechnung kürzester begehbarer Wege.
2. Optimierung der Reihenfolge der zu besuchenden
   Produktpositionen.

Das zweite Teilproblem kann als Variante des
Traveling Salesman Problems betrachtet werden.

Mehrere mögliche Positionen eines Produkts
erweitern dieses Optimierungsproblem.

Abhängig von Problemgröße und Anforderungen können
exakte oder heuristische Verfahren eingesetzt werden.

Langfristig können zusätzliche Nebenbedingungen
berücksichtigt werden, beispielsweise das möglichst
späte Einsammeln von Tiefkühlprodukten.

## 12. Abgrenzung zur verhaltensbasierten Optimierung

Die Reihenfolge, in der ein Nutzer Produkte während
eines Einkaufs abhakt, ist kein zuverlässiger
Indikator für eine optimale Einkaufsroute.

Historische Einkaufsabläufe können ineffiziente
Laufwege und unnötige Umwege enthalten.

ShopRoute soll daher nicht versuchen, vergangene
Laufwege als optimale Verhaltensmuster zu übernehmen.

Stattdessen gilt:

Das System lernt seine Umgebung.
Der Algorithmus optimiert die Einkaufsroute.

Historische Daten können zur Verbesserung von
Produktpositionen, Produktvorschlägen und
individuellen Präferenzen verwendet werden.

Die eigentliche Routenoptimierung bleibt unabhängig
von möglicherweise ineffizientem Nutzerverhalten.

## 13. Plattformstrategie

ShopRoute wird zunächst als plattformübergreifende
Webanwendung entwickelt.

Langfristig wird eine Progressive Web App (PWA)
angestrebt.

Dadurch soll die Anwendung auf folgenden Geräten
verwendet werden können:

- Smartphones
- Tablets
- Desktop-Computern
- Laptops

Die Nutzung soll grundsätzlich ohne Installation
über einen Webbrowser möglich sein.

Eine spätere Veröffentlichung als native oder
hybride iOS- und Android-App bleibt möglich.

## 14. Offline-Strategie

Während eines Einkaufs kann die Internetverbindung
eingeschränkt oder vollständig unterbrochen sein.

Deshalb sollen zuvor geladene Daten lokal verfügbar
bleiben.

Dazu gehören insbesondere:

- Einkaufslisten
- Supermarktgrundrisse
- Produktinformationen
- Produktpositionen

Die Routenberechnung soll für typische Einkaufslisten
direkt auf dem Endgerät durchgeführt werden können.

Eine Internetverbindung soll für den eigentlichen
Einkauf nicht zwingend erforderlich sein.

## 15. Händlerunabhängigkeit

ShopRoute soll grundsätzlich unabhängig von
einzelnen Supermarktbetreibern funktionieren.

Die Anwendung darf nicht zwingend auf interne
Händlerschnittstellen angewiesen sein.

Falls keine offiziellen Grundrisse oder
Produktpositionsdaten verfügbar sind, sollen Nutzer
diese Informationen selbst erfassen können.

Offizielle Händlerschnittstellen können später
ergänzend integriert werden, sofern geeignete
Zugänge verfügbar sind.

## 16. Langfristige Erweiterungen

### 16.1 Barcode-Scanner

Identifikation konkreter Produkte mithilfe
der Smartphone-Kamera.

### 16.2 Kassenzettel-Erkennung

Automatische Erfassung gekaufter Produkte und
Preisinformationen aus Kassenzetteln.

Kassenzettel liefern jedoch keine zuverlässigen
Informationen über die räumliche Produktposition
oder die tatsächliche Einsammelreihenfolge.

### 16.3 Einkaufshistorie

Verwaltung vergangener Einkäufe und Vorschläge
regelmäßig gekaufter Produkte.

### 16.4 Community-Funktionen

Gemeinsame Erstellung, Verbesserung und
Wiederverwendung von Supermarktgrundrissen
und Produktpositionen.

### 16.5 Warenverfügbarkeit

Integration filialspezifischer Bestandsinformationen,
sofern geeignete und zuverlässige Datenquellen
verfügbar sind.

### 16.6 Indoor-Ortung

Automatische Bestimmung der aktuellen Nutzerposition
innerhalb eines Supermarkts.

### 16.7 Erweiterte Routenoptimierung

Berücksichtigung zusätzlicher Faktoren wie:

- Kühlketten
- Persönliche Präferenzen
- Temporär gesperrte Wege
- Alternative Produktpositionen
- Unterschiedliche Kassenziele
- Auslastung einzelner Bereiche

## 17. Entwicklungsprinzipien

- Web-first
- Mobile-first
- Offline-first
- Händlerunabhängigkeit
- Modulare Softwarearchitektur
- Austauschbare Datenquellen
- Nachvollziehbare Optimierungsalgorithmen
- Automatisierte Tests
- Schrittweise Erweiterbarkeit
- Transparenter Umgang mit unbekannten Daten

## 18. Erfolgskriterien

Die erste funktionsfähige Version gilt als erfolgreich,
wenn ein Nutzer:

1. Einen Supermarktgrundriss erstellen kann.
2. Produkte oder Produktkategorien Regalen zuordnen kann.
3. Eine Einkaufsliste erstellen kann.
4. Eine konkrete Filiale auswählen kann.
5. Eine begehbare Einkaufsroute berechnen kann.
6. Die optimierte Route visuell nachvollziehen kann.
7. Seine Einkaufsliste während des Einkaufs abarbeiten kann.
8. Fehlende Produktpositionen ergänzen kann.
9. Gespeicherte Daten auch offline verwenden kann.

Der Nutzen der Routenoptimierung soll anhand
vergleichbarer Laufwege untersucht werden.

Dabei können beispielsweise die berechnete Weglänge,
die tatsächliche Einkaufsdauer und die Anzahl
unnötiger Wegwiederholungen betrachtet werden.

## 19. Langfristige Vision

ShopRoute soll sich von einer intelligenten
Einkaufsliste zu einer umfassenden Plattform
für die Planung und Navigation von Einkäufen
entwickeln.

Langfristig sollen Nutzer einen Supermarkt betreten
können, ohne dessen Aufbau oder die Positionen
einzelner Produkte kennen zu müssen.

Die Anwendung soll ihnen ermöglichen, ihren Einkauf
möglichst effizient, vollständig und selbstständig
durchzuführen.