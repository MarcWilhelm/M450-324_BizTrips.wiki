# 1. Testing
Hier Wird das Testing in der Biz Trips Applikation Festgehalten und Dokumentiert

# 2. Testkonzept

## 2.1 Einleitung
Das Testkonzept für die BizTrips-Applikation basiert auf der **Testpyramide**, um eine effiziente und stabile Teststrategie zu gewährleisten.  
- **Unit-Tests**: Überprüfen die kleinsten Funktionseinheiten des Codes, werden mit **Jest** implementiert.  
- **Komponententests**: Validieren die Funktionalität einzelner UI-Komponenten in Isolation, werden mit **Cypress** umgesetzt.  
- **End-to-End-Tests (E2E)**: Testen die Applikation als Ganzes, um sicherzustellen, dass alle Features wie erwartet funktionieren, ebenfalls mit **Cypress** durchgeführt.

## 2.2 Testpyramide: Ebenen und Ziele
1. **Unit-Tests (Basis der Pyramide)**:  
   - Fokus: Sicherstellen, dass Funktionen und Logik korrekt arbeiten.  
   - Tool: Jest  
   - Abdeckung: Hohe Anzahl an Tests für Funktionen und Methoden.  

2. **Komponententests (Mitte der Pyramide)**:  
   - Fokus: Validierung von UI-Komponenten, z. B. Buttons oder Formulare, in Isolation.  
   - Tool: Cypress  
   - Abdeckung: Tests der Interaktion und des Renderings von Komponenten.  

3. **End-to-End-Tests (Spitze der Pyramide)**:  
   - Fokus: Überprüfung des gesamten Workflows der Applikation (z. B. Trips hinzufügen oder löschen).  
   - Tool: Cypress  
   - Abdeckung: Schlüsselfunktionen und Benutzerflüsse.

## 2.3 Testfälle für die BizTrips-Applikation

### 2.3.1 Unit-Tests
| Test-ID | Testname                       | Beschreibung                                                            | Erwartetes Ergebnis                   |
|---------|--------------------------------|------------------------------------------------------------------------|---------------------------------------|
| UT-01   | `addToWishlist` Funktion       | Überprüft, ob ein Trip korrekt zur Wishlist hinzugefügt wird.          | Trip wird der Wishlist hinzugefügt.   |
| UT-02   | `deleteItem` Funktion          | Prüft, ob ein Trip korrekt aus der Wishlist entfernt wird.             | Trip wird aus der Wishlist entfernt.  |
| UT-03   | `filterByMonth` Funktion       | Testet, ob Trips korrekt nach Monat gefiltert werden.                  | Nur Trips des ausgewählten Monats.    |

### 2.3.2 Komponententests
| Test-ID | Komponente           | Beschreibung                                                            | Erwartetes Ergebnis                   |
|---------|----------------------|------------------------------------------------------------------------|---------------------------------------|
| CT-01   | **Add to Wishlist Button** | Prüft, ob der Button korrekt gerendert und klickbar ist.               | Button wird korrekt angezeigt.        |
| CT-02   | **Delete Item Button**     | Testet, ob der Button korrekt funktioniert und Trips löscht.           | Button entfernt ausgewählten Trip.    |
| CT-03   | **Filter Dropdown**        | Überprüft, ob der Dropdown für die Monatsfilterung korrekt funktioniert.| Trips werden nach Monat gefiltert.    |

### 2.3.3 End-to-End-Tests
| Test-ID | Szenario                       | Beschreibung                                                            | Erwartetes Ergebnis                   |
|---------|--------------------------------|------------------------------------------------------------------------|---------------------------------------|
| E2E-01  | Trip hinzufügen                | Testet den kompletten Workflow: Trip zur Wishlist hinzufügen.           | Trip erscheint in der Wishlist.       |
| E2E-02  | Trip löschen                   | Testet, ob ein Trip erfolgreich aus der Wishlist entfernt werden kann.  | Trip wird aus der Wishlist entfernt.  |
| E2E-03  | Alle Trips löschen             | Überprüft, ob alle Trips mit der Funktion **Empty Wishlist** gelöscht werden.| Wishlist ist leer.                  |
| E2E-04  | Trips nach Monat filtern       | Testet den Workflow: Trips nach Monat filtern und anzeigen.             | Nur Trips des ausgewählten Monats.    |

## 2.4 Testwerkzeuge und Infrastruktur
- **Unit-Tests**: Jest wird in der Entwicklungsumgebung integriert. Tests werden bei jedem Commit automatisiert ausgeführt.  
- **Komponententests**: Cypress wird für isolierte UI-Komponenten eingesetzt und in Kombination mit Mock-Daten verwendet.  
- **End-to-End-Tests**: Cypress führt automatisierte Tests in einer realitätsnahen Umgebung durch (Staging- oder Produktionsumgebung).

## 2.5 Teststrategie
- **Automatisierung**: Unit- und Komponententests sind vollständig automatisiert. E2E-Tests werden regelmässig in CI/CD-Pipelines ausgeführt.  
- **Abdeckung**: Ziel ist eine Testabdeckung von 80% für Unit- und Komponententests und vollständige Abdeckung der wichtigsten Benutzerflüsse in E2E-Tests.  
- **Wartung**: Testfälle werden regelmässig überprüft und bei Änderungen an der Applikation aktualisiert.

## 2.6 Abschluss
Das Testkonzept stellt sicher, dass die BizTrips-Applikation robust, fehlerfrei und nutzerfreundlich ist. Die Kombination aus Unit-, Komponententests und End-to-End-Tests bietet eine umfassende Qualitätssicherung.

***

# 3. **Testprotokoll**

## 3.1 Einleitung
Dieses Testprotokoll dokumentiert die durchgeführten Tests der BizTrips-Applikation. Es enthält Informationen zu den getesteten Funktionen, den verwendeten Testmethoden, den Testergebnissen sowie den gefundenen Fehlern und deren Behebung.

## 3.2 Testumgebung
- **Testwerkzeuge**: Jest (für Unit-Tests), Cypress (für Komponententests und End-to-End-Tests)  
- **Betriebssystem**: Windows 10, macOS  
- **Browser**: Google Chrome (Version 112)
- **Datenbank**: Lokale Speicherung der Trips  

## 3.3 Zusammenfassung der Testfälle
| Test-ID | Testname                       | Testart           | Ergebnis        | Anmerkungen              |
|---------|--------------------------------|-------------------|-----------------|--------------------------|
| UT-01   | `addToWishlist` Funktion       | Unit-Test         | GOOD| --- |
| UT-02   | `deleteItem` Funktion          | Unit-Test         | GOOD| --- |
| UT-03   | `filterByMonth` Funktion       | Unit-Test         | GOOD| --- |
| CT-01   | **Add to Wishlist Button**     | Komponententest   | GOOD| --- |
| CT-02   | **Delete Item Button**         | Komponententest   | GOOD| --- |
| CT-03   | **Filter Dropdown**            | Komponententest   | GOOD| --- |
| E2E-01  | Trip hinzufügen                | End-to-End-Test   | GOOD| --- |
| E2E-02  | Trip löschen                   | End-to-End-Test   | GOOD| --- |
| E2E-03  | Alle Trips löschen             | End-to-End-Test   | GOOD| --- |
| E2E-04  | Trips nach Monat filtern       | End-to-End-Test   | GOOD| --- |

## 3.4 Detaillierte Testergebnisse

### 3.4.1 **Unit-Test: `addToWishlist` Funktion**
- **Test-ID**: UT-01  
- **Durchgeführt von**: Marc Wilhelm  
- **Datum**: 16.01.2025  
- **Beschreibung**: Überprüft, ob ein Trip korrekt zur Wishlist hinzugefügt wird.  
- **Ergebnis**: Erfolgreich 
- **Details**: Der Test hat gezeigt, dass der Trip korrekt zur Wishlist hinzugefügt wird, wenn der Button **„Add to Wishlist“** geklickt wird.

### 3.4.2 **Unit-Test: `deleteItem` Funktion**
- **Test-ID**: UT-02  
- **Durchgeführt von**: Noah Lauper  
- **Datum**: 16.01.2025  
- **Beschreibung**: Überprüft, ob ein Trip korrekt aus der Wishlist entfernt wird.  
- **Ergebnis**: Erfolgreich  
- **Details**: Der Test hat gezeigt, dass der **„Delete Item“** Button den Trip aus der Wishlist entfernt.

### 3.4.3 **Komponententest: `Add to Wishlist Button`**
- **Test-ID**: CT-01  
- **Durchgeführt von**: Marc Wilhelm  
- **Datum**: 16.01.2025  
- **Beschreibung**: Überprüft, ob der **„Add to Wishlist“** Button korrekt gerendert und klickbar ist.  
- **Ergebnis**: Erfolgreich  
- **Details**: Der Button wird korrekt angezeigt und funktioniert wie erwartet.

### 3.4.4 **End-to-End-Test: Trip hinzufügen**
- **Test-ID**: E2E-01  
- **Durchgeführt von**: Kai Wenninger  
- **Datum**: 16.01.2025  
- **Beschreibung**: Testet den Workflow: Trip zur Wishlist hinzufügen.  
- **Ergebnis**: Erfolgreich  
- **Details**: Der Trip wird erfolgreich zur Wishlist hinzugefügt, und die Bestätigungsmeldung wird korrekt angezeigt.

## 3.5 Gefundene Fehler

| Fehler-ID | Beschreibung                                            | Schweregrad  | Status          | Lösung                                                    |
|-----------
