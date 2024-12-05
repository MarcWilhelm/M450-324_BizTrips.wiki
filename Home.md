# Welcome to the M450-324_BizTrips wiki!
# Use Cases für BizTrips

## Use Case 1: Trips zur Wishlist hinzufügen

### Name:
Trips zur Wishlist hinzufügen

### Ziel:
Ein Nutzer kann einen Trip seiner Wishlist hinzufügen.

### Akteure:
- **Hauptakteur:** Nutzer  
- **Sekundärer Akteur:** System  

### Vorbedingungen:
- Die Applikation ist geöffnet.  
- Der Trip ist in der Datenbank verfügbar.  

### Ablauf:
1. Der Nutzer öffnet die Liste der verfügbaren Trips.  
2. Der Nutzer wählt einen Trip aus.  
3. Der Nutzer klickt auf **„Add to Wishlist“**.  
4. Das System speichert den Trip lokal auf dem Gerät in der Wishlist.  
5. Das System zeigt eine Bestätigungsmeldung an (*z. B. "Trip wurde zur Wishlist hinzugefügt"*).  

### Nachbedingungen:
- Der ausgewählte Trip ist in der lokal gespeicherten Wishlist enthalten.  

### Alternative Szenarien:
- **Trip ist bereits in der Wishlist:** Das System zeigt eine Meldung an (*z. B. "Trip ist bereits in der Wishlist gespeichert"*).  

---

## Use Case 2: Trips einzeln löschen

### Name:
Einzelnen Trip aus der Wishlist löschen

### Ziel:
Ein Nutzer kann einen spezifischen Trip aus seiner Wishlist entfernen.

### Akteure:
- **Hauptakteur:** Nutzer  
- **Sekundärer Akteur:** System  

### Vorbedingungen:
- Die Applikation ist geöffnet.  
- Es gibt mindestens einen Trip in der Wishlist.  

### Ablauf:
1. Der Nutzer öffnet die Wishlist.  
2. Der Nutzer wählt einen Trip aus, den er löschen möchte.  
3. Der Nutzer klickt auf **„Delete Item“**.  
4. Das System entfernt den ausgewählten Trip aus der lokal gespeicherten Wishlist.  
5. Das System zeigt eine Bestätigungsmeldung an (*z. B. "Trip wurde entfernt"*).  

### Nachbedingungen:
- Der ausgewählte Trip ist nicht mehr in der Wishlist enthalten.  

### Alternative Szenarien:
- **Keine Trips in der Wishlist:** Das System zeigt eine leere Liste oder meldet: *"Keine Trips in der Wishlist verfügbar."*

---

## Use Case 3: Alle Trips löschen

### Name:
Alle Trips aus der Wishlist löschen  

### Ziel:
Ein Nutzer kann alle Trips aus seiner Wishlist entfernen.  

### Akteure:
- **Hauptakteur:** Nutzer  
- **Sekundärer Akteur:** System  

### Vorbedingungen:
- Die Applikation ist geöffnet.  
- Es gibt mindestens einen Trip in der Wishlist.  

### Ablauf:
1. Der Nutzer öffnet die Wishlist.  
2. Der Nutzer klickt auf **„Empty Wishlist“**.  
3. Das System zeigt eine Bestätigungsnachricht (*z. B. "Möchten Sie wirklich alle Trips löschen?"*).  
4. Der Nutzer bestätigt die Aktion.  
5. Das System löscht alle Trips aus der Wishlist.  
6. Das System zeigt eine Bestätigungsmeldung an (*z. B. "Alle Trips wurden gelöscht."*).  

### Nachbedingungen:
- Die Wishlist ist leer.  

### Alternative Szenarien:
- **Wishlist bereits leer:** Das System zeigt eine entsprechende Meldung an (*z. B. "Es gibt keine Trips zu löschen."*).  

---

## Use Case 4: Trips nach Monat filtern

### Name:
Trips nach Monat filtern  

### Ziel:
Ein Nutzer kann die Trips in der Wishlist nach einem bestimmten Monat filtern.  

### Akteure:
- **Hauptakteur:** Nutzer  
- **Sekundärer Akteur:** System  

### Vorbedingungen:
- Die Applikation ist geöffnet.  
- Es gibt mindestens einen Trip in der Wishlist.  

### Ablauf:
1. Der Nutzer öffnet die Wishlist.  
2. Der Nutzer wählt den Filter „Monat“ aus.  
3. Der Nutzer gibt den gewünschten Monat ein oder wählt ihn aus einer Liste.  
4. Das System zeigt alle Trips an, die mit dem ausgewählten Monat übereinstimmen.  

### Nachbedingungen:
- Die gefilterte Liste wird angezeigt.  

### Alternative Szenarien:
- **Keine Trips für den ausgewählten Monat:** Das System zeigt eine Meldung an (*z. B. "Keine Trips für diesen Monat gefunden."*).  
- **Kein Monat ausgewählt:** Das System zeigt die komplette Liste der Trips an.

# Testing

## Testkonzept

## Testprotokol