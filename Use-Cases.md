# Use Cases für BizTrips

## 1. Use Case: Trips zur Wishlist hinzufügen
### 1.1 Ziel:
Ein Nutzer kann einen Trip seiner Wishlist hinzufügen.

### 1.2 Akteure:
- **Hauptakteur:** Nutzer  
- **Sekundärer Akteur:** System  

### 1.3 Vorbedingungen:
- Die Applikation ist geöffnet.  
- Der Trip ist in der Datenbank verfügbar.  

### 1.4 Ablauf:
1. Der Nutzer öffnet die Liste der verfügbaren Trips.  
2. Der Nutzer wählt einen Trip aus.  
3. Der Nutzer klickt auf **„Add to Wishlist“**.  
4. Das System speichert den Trip lokal auf dem Gerät in der Wishlist.  
5. Das System zeigt eine Bestätigungsmeldung an (*z. B. "Trip wurde zur Wishlist hinzugefügt"*).  

### 1.5 Nachbedingungen:
- Der ausgewählte Trip ist in der lokal gespeicherten Wishlist enthalten.  
---

## 2. Use Case: Trips einzeln löschen
### 2.1 Ziel:
Ein Nutzer kann einen spezifischen Trip aus seiner Wishlist entfernen.

### 2.2 Akteure:
- **Hauptakteur:** Nutzer  
- **Sekundärer Akteur:** System  

### 2.3 Vorbedingungen:
- Die Applikation ist geöffnet.  
- Es gibt mindestens einen Trip in der Wishlist.  

### 2.4 Ablauf:
1. Der Nutzer öffnet die Wishlist.  
2. Der Nutzer wählt einen Trip aus, den er löschen möchte.  
3. Der Nutzer klickt auf **„Delete Item“**.  
4. Das System entfernt den ausgewählten Trip aus der lokal gespeicherten Wishlist.  
5. Das System zeigt eine Bestätigungsmeldung an (*z. B. "Trip wurde entfernt"*).  

### 2.5 Nachbedingungen:
- Der ausgewählte Trip ist nicht mehr in der Wishlist enthalten.  
---

## 3. Use Case: Alle Trips löschen
### 3.1 Ziel:
Ein Nutzer kann alle Trips aus seiner Wishlist entfernen.  

### 3.2 Akteure:
- **Hauptakteur:** Nutzer  
- **Sekundärer Akteur:** System  

### 3.3 Vorbedingungen:
- Die Applikation ist geöffnet.  
- Es gibt mindestens einen Trip in der Wishlist.  

### 3.4 Ablauf:
1. Der Nutzer öffnet die Wishlist.  
2. Der Nutzer klickt auf **„Empty Wishlist“**.  
3. Das System zeigt eine Bestätigungsnachricht (*z. B. "Möchten Sie wirklich alle Trips löschen?"*).  
4. Der Nutzer bestätigt die Aktion.  
5. Das System löscht alle Trips aus der Wishlist.  
6. Das System zeigt eine Bestätigungsmeldung an (*z. B. "Alle Trips wurden gelöscht."*).  

### 3.5 Nachbedingungen:
- Die Wishlist ist leer.  
---
## 4. Use Case: Trips nach Monat filtern
### 4.1 Ziel:
Ein Nutzer kann die Trips in der Wishlist nach einem bestimmten Monat filtern.  

### 4.2 Akteure:
- **Hauptakteur:** Nutzer  
- **Sekundärer Akteur:** System  

### 4.3 Vorbedingungen:
- Die Applikation ist geöffnet.  
- Es gibt mindestens einen Trip in der Wishlist.  

### 4.4 Ablauf:
1. Der Nutzer öffnet die Wishlist.  
2. Der Nutzer wählt den Filter „Monat“ aus.  
3. Der Nutzer gibt den gewünschten Monat ein oder wählt ihn aus einer Liste.  
4. Das System zeigt alle Trips an, die mit dem ausgewählten Monat übereinstimmen.  

### 4.5 Nachbedingungen:
- Die gefilterte Liste wird angezeigt.  