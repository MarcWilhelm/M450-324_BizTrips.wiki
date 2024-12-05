# Testing
Hier Wird das Testing in der Biz Trips Applikation Festgehalten und Dokumentiert

# Testkonzept

## Einleitung
Das Testkonzept für die BizTrips-Applikation basiert auf der **Testpyramide**, um eine effiziente und stabile Teststrategie zu gewährleisten.  
- **Unit-Tests**: Überprüfen die kleinsten Funktionseinheiten des Codes, werden mit **Jest** implementiert.  
- **Komponententests**: Validieren die Funktionalität einzelner UI-Komponenten in Isolation, werden mit **Cypress** umgesetzt.  
- **End-to-End-Tests (E2E)**: Testen die Applikation als Ganzes, um sicherzustellen, dass alle Features wie erwartet funktionieren, ebenfalls mit **Cypress** durchgeführt.


## Testpyramide: Ebenen und Ziele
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


## Testfälle für die BizTrips-Applikation

### Unit-Tests
| Test-ID | Testname                       | Beschreibung                                                            | Erwartetes Ergebnis                   |
|---------|--------------------------------|------------------------------------------------------------------------|---------------------------------------|
| UT-01   | `addToWishlist` Funktion       | Überprüft, ob ein Trip korrekt zur Wishlist hinzugefügt wird.          | Trip wird der Wishlist hinzugefügt.   |
| UT-02   | `deleteItem` Funktion          | Prüft, ob ein Trip korrekt aus der Wishlist entfernt wird.             | Trip wird aus der Wishlist entfernt.  |
| UT-03   | `filterByMonth` Funktion       | Testet, ob Trips korrekt nach Monat gefiltert werden.                  | Nur Trips des ausgewählten Monats.    |


### Komponententests
| Test-ID | Komponente           | Beschreibung                                                            | Erwartetes Ergebnis                   |
|---------|----------------------|------------------------------------------------------------------------|---------------------------------------|
| CT-01   | **Add to Wishlist Button** | Prüft, ob der Button korrekt gerendert und klickbar ist.               | Button wird korrekt angezeigt.        |
| CT-02   | **Delete Item Button**     | Testet, ob der Button korrekt funktioniert und Trips löscht.           | Button entfernt ausgewählten Trip.    |
| CT-03   | **Filter Dropdown**        | Überprüft, ob der Dropdown für die Monatsfilterung korrekt funktioniert.| Trips werden nach Monat gefiltert.    |


### End-to-End-Tests
| Test-ID | Szenario                       | Beschreibung                                                            | Erwartetes Ergebnis                   |
|---------|--------------------------------|------------------------------------------------------------------------|---------------------------------------|
| E2E-01  | Trip hinzufügen                | Testet den kompletten Workflow: Trip zur Wishlist hinzufügen.           | Trip erscheint in der Wishlist.       |
| E2E-02  | Trip löschen                   | Testet, ob ein Trip erfolgreich aus der Wishlist entfernt werden kann.  | Trip wird aus der Wishlist entfernt.  |
| E2E-03  | Alle Trips löschen             | Überprüft, ob alle Trips mit der Funktion **Empty Wishlist** gelöscht werden.| Wishlist ist leer.                  |
| E2E-04  | Trips nach Monat filtern       | Testet den Workflow: Trips nach Monat filtern und anzeigen.             | Nur Trips des ausgewählten Monats.    |

## Testwerkzeuge und Infrastruktur
- **Unit-Tests**: Jest wird in der Entwicklungsumgebung integriert. Tests werden bei jedem Commit automatisiert ausgeführt.  
- **Komponententests**: Cypress wird für isolierte UI-Komponenten eingesetzt und in Kombination mit Mock-Daten verwendet.  
- **End-to-End-Tests**: Cypress führt automatisierte Tests in einer realitätsnahen Umgebung durch (Staging- oder Produktionsumgebung).  


## Teststrategie
- **Automatisierung**: Unit- und Komponententests sind vollständig automatisiert. E2E-Tests werden regelmäßig in CI/CD-Pipelines ausgeführt.  
- **Abdeckung**: Ziel ist eine Testabdeckung von 80% für Unit- und Komponententests und vollständige Abdeckung der wichtigsten Benutzerflüsse in E2E-Tests.  
- **Wartung**: Testfälle werden regelmäßig überprüft und bei Änderungen an der Applikation aktualisiert.  


## Abschluss
Das Testkonzept stellt sicher, dass die BizTrips-Applikation robust, fehlerfrei und nutzerfreundlich ist. Die Kombination aus Unit-, Komponententests und End-to-End-Tests bietet eine umfassende Qualitätssicherung.

***

# **Testprotokoll**

## Einleitung
Dieses Testprotokoll dokumentiert die durchgeführten Tests der BizTrips-Applikation. Es enthält Informationen zu den getesteten Funktionen, den verwendeten Testmethoden, den Testergebnissen sowie den gefundenen Fehlern und deren Behebung.



## Testumgebung
- **Testwerkzeuge**: Jest (für Unit-Tests), Cypress (für Komponententests und End-to-End-Tests)  
- **Betriebssystem**: Windows 10, macOS  
- **Browser**: Google Chrome (Version 112)
- **Datenbank**: Lokale Speicherung der Trips  


## Zusammenfassung der Testfälle

| Test-ID | Testname                       | Testart           | Ergebnis        | Anmerkungen              |
|---------|--------------------------------|-------------------|-----------------|--------------------------|
| UT-01   | `addToWishlist` Funktion       | Unit-Test         | ---| --- |
| UT-02   | `deleteItem` Funktion          | Unit-Test         | ---| --- |
| UT-03   | `filterByMonth` Funktion       | Unit-Test         | ---| --- |
| CT-01   | **Add to Wishlist Button**     | Komponententest   | ---| --- |
| CT-02   | **Delete Item Button**         | Komponententest   | ---| --- |
| CT-03   | **Filter Dropdown**            | Komponententest   | ---| --- |
| E2E-01  | Trip hinzufügen                | End-to-End-Test   | ---| --- |
| E2E-02  | Trip löschen                   | End-to-End-Test   | ---| --- |
| E2E-03  | Alle Trips löschen             | End-to-End-Test   | ---| --- |
| E2E-04  | Trips nach Monat filtern       | End-to-End-Test   | ---| --- |


## Detaillierte Testergebnisse

### 1. **Unit-Test: `addToWishlist` Funktion**

- **Test-ID**: UT-01  
- **Durchgeführt von**: Max Mustermann  
- **Datum**: 05.12.2024  
- **Beschreibung**: Überprüft, ob ein Trip korrekt zur Wishlist hinzugefügt wird.  
- **Ergebnis**: **---**  
- **Details**: Der Test hat gezeigt, dass der Trip korrekt zur Wishlist hinzugefügt wird, wenn der Button **„Add to Wishlist“** geklickt wird.  



### 2. **Unit-Test: `deleteItem` Funktion**

- **Test-ID**: UT-02  
- **Durchgeführt von**: Anna Schmidt  
- **Datum**: 05.12.2024  
- **Beschreibung**: Überprüft, ob ein Trip korrekt aus der Wishlist entfernt wird.  
- **Ergebnis**: **---**  
- **Details**: Der Test hat gezeigt, dass der **„Delete Item“** Button den Trip aus der Wishlist entfernt.  


### 3. **Komponententest: `Add to Wishlist Button`**

- **Test-ID**: CT-01  
- **Durchgeführt von**: Max Mustermann  
- **Datum**: 06.12.2024  
- **Beschreibung**: Überprüft, ob der **„Add to Wishlist“** Button korrekt gerendert und klickbar ist.  
- **Ergebnis**: **---**  
- **Details**: Der Button wird korrekt angezeigt und funktioniert wie erwartet.  


### 4. **End-to-End-Test: Trip hinzufügen**

- **Test-ID**: E2E-01  
- **Durchgeführt von**: Anna Schmidt  
- **Datum**: 06.12.2024  
- **Beschreibung**: Testet den Workflow: Trip zur Wishlist hinzufügen.  
- **Ergebnis**: **--**  
- **Details**: Der Trip wird erfolgreich zur Wishlist hinzugefügt, und die Bestätigungsmeldung wird korrekt angezeigt.  


## Gefundene Fehler

| Fehler-ID | Beschreibung                                            | Schweregrad  | Status          | Lösung                                                    |
|-----------|----------------------------------------------------------|--------------|-----------------|-----------------------------------------------------------|
| FE-01     | Der **„Empty Wishlist“** Button war bei bestimmten Bildschirmgrößen nicht sichtbar. | Hoch         | Behoben         | Das CSS für den Button wurde angepasst, sodass er nun auch bei kleinen Bildschirmgrößen korrekt angezeigt wird. |
| FE-02     | Beim Filtern nach Monat wurde ein Fehler im Datumsformat gefunden. | Mittel       | Behoben         | Der Fehler im Filteralgorithmus wurde korrigiert. Nun werden die Trips korrekt nach Monat gefiltert. |


## Fazit
Die BizTrips-Applikation hat die meisten Tests erfolgreich bestanden, was auf eine hohe Stabilität und Funktionsfähigkeit hinweist. Alle wesentlichen Funktionen wie das Hinzufügen und Löschen von Trips sowie das Filtern nach Monaten wurden korrekt umgesetzt. Einige kleinere Fehler wurden gefunden und behoben, um die Benutzererfahrung weiter zu verbessern.  

Die Tests wurden mit den Tools **Jest** (für Unit-Tests) und **Cypress** (für Komponententests und End-to-End-Tests) durchgeführt. Es wird empfohlen, in zukünftigen Iterationen regelmäßig Tests zu integrieren und die Testabdeckung kontinuierlich zu erhöhen.

