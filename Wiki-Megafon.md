Welcome to the Web20 wiki!

# Einleitung
Megafon soll die Möglichkeit bieten, einen Post einmalig zu verfassen und mit einem Klick in den ausgewählten Netzwerken zu posten.
Derzeit unterstützt Megafon diese Funktionalität für Twitter, Mastodon und Steemit. 
  
# Authentifizierung und Autorisierung im Login
Da die Nutzerdaten von Megafon Zugriff auf mehrere Accounts bieten (genauer: die Möglichkeit, über diese Accounts zu posten), war uns der Sicherheitsaspekt besonders wichtig. 

# Fehlermeldungen
| HTTPS Statuscode |               Message              |   
|------------------|:----------------------------------:|
| 400              | Please enter username and password |   
| 400              |                                    |   
| 400              |                                    |   
| 401              |                                    |   
| 403              |         User does not exist        |   
| 403              |         invalid credentials        |   
| 404              |                                    |   
| 500              |                                    |   

# Posts

# Mentions
<p>Mentions sind in diesem Prototyp nicht möglich. Stattdessen konzeptuelle Idee:</p>
<p>Kontaktbuch innerhalb der App, in das sich Kontakte quasi selbst eintragen - App-Benutzer kann "Anforderungslink" für bestimmtes Netzwerk an Kontakt verschicken, und dieser trägt dann seinen Namen, Nachnamen und Nutzername des angefragten Netzwerks selbst in das empfangene Formular ein (weil Kontakt weiß selbst seine Daten am besten)</p>
<p>&#8594; Formular übermittelt beim Abschicken automatisch Eintrag an das Kontaktbuch</p>
<p>App-Benutzer könnte dann zukünftig den gewünschten Kontakt über den entsprechenden (Vor-)Namen in einem Post erwähnen: @Name</p>
<p>Je nach Netzwerk können die entsprechenden Usernamen des Kontakts dann beim Submitten aus dem Kontaktbuch abgerufen werden.</p>

