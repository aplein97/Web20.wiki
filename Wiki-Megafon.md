Welcome to the Web20 wiki!

# Einleitung
Die App _Megafon_ soll die Möglichkeit bieten, einen Post einmalig zu verfassen und mit einem Klick in den ausgewählten Netzwerken zu posten.
Derzeit unterstützt Megafon diese Funktionalität für Twitter, Mastodon und Steemit. 

# Aufgabenstellung und Ziel
_<p>Autorin: Laura</p>_
Aufgabe dieses Projektes war es, einen Prototyp eines Interaccount Bots zwischen jeweils mind. einem Netzwerk des Fediverse und des Universe zu kreieren.
Die Wahl fiel auf Twitter als Player des Universe sowie auf Mastodon und Steemit als Vertreter des Fediverse. Insbesondere Twitter und Mastodon schienen gut zu vereinen zu sein, da Mastodon mit seinem Konzept ein Twitter-Pendant darstellt. Steemit machte währenddessen einen interessanten und vor allem in Hinblick auf Content recht flexiblen Eindruck, sodass es gut zu dem Twitter-Mastodon-Duo passen sollte.
Vorgenommen wurden sich folgende Funktionalitäten:
* aktiver Use Case: Übertragen eines Posts in alle 3 Netzwerke
* dafür Entwurf einer App 'Megafon', da mobiler Kontext zum Posten in sozialen Netzwerken mehr Sinn macht als am Desktop-PC
* Post-Inhalte werden in späterem Absatz "Posts" noch genauer thematisiert
* Registrieren in passwortgeschützter App
* Ablegen der verschlüsselten Nutzerdaten in eigener Datenbank
* Advertise-Funktionalität zum Bewerben eines Steemit-Posts auf Twitter und Mastodon
* ggf. zusätzl. Feature: netzwerkübergreifende Hashtag-Suche und Anzeigen der 5 beliebtesten Posts dieses Hashtags

# Wahl der Technologien
_<p>Autor: Clemens</p>_
Aus eigenem Interesse und aufgrund der Anwendungsfälle, haben wir uns dazu entschieden dem Nutzer eine Android Applikation vorzulegen. Diese, von jetzt an als Frontend bezeichnet, beinhaltet die komplette graphische Übersicht und Schnittstelle des Nutzers mit unserem Backend. Das Frontend wurde mit dem Open Source Framework React Native entwickelt, da ein Teil des Teams bereits Erfahrungen mit diesem besaß. Da die von uns genutzten API-Implementierungen der sozialen Netzwerke auf nodejs basieren, setzten wir einen Server für das Backend auf. Auf diesem läuft die Server Applikation auf nodejs Basis und eine MongoDB Datenbank für das Usermanagement. Aufgrund der höheren Flexibilität der abzulegenden Datensätze und um Erfahrungswerte zu sammeln, haben wir uns gegen eine klassische relationale Datenbank und für eine MongoDB Datenbank entschieden.
  
# Authentifizierung und Autorisierung im Login
_<p>Autorin: Alexandra</p>_
Da Megafon die Möglichkeit bietet, über Accounts von dritten Netzwerken zu posten, muss die Möglichkeit gegeben sein, deren Daten zu verschlüsseln und wieder zu entschlüsseln. Dafür nutzen wir im Prototyp einen Key auf dem Server und den Verschlüsselungsstandard AES-256. Die Megafon Nutzerdaten werden mit scrypt gehasht. Für beides haben wir die nodejs-eigene crypto library verwendet. 
Im folgenden Diagramm wird der Ablauf vom Registrierungs- und Loginprozess für Megafon dargestellt. Beim Login erhält der Client (konkret: das Android Smartphone) ein JSON Web Token zurück (jwt), welches eine Stunde gültig ist und in dem die UserId enthalten ist. Das token wird im Client im Android Keystore gespeichert und bei allen Anfragen an die API mitgeschickt. So muss der Nutzer sich theoretisch nicht jedes Mal beim Schließen der App neu anmelden. 

![register login Megafon](https://github.com/aplein97/Web20/blob/main/src/images/login_register_Megafon.png)

# Twitter
_<p>Autor: Henrik</p>_

![post Twitter](https://github.com/aplein97/Web20/blob/main/src/images/post_to_Twitter.png)

# Mastodon
_<p>Autor: Clemens</p>_
Für den Zugriff auf die Mastodon-API haben wir die folgende Javascript Implementierung genutzt: https://github.com/mastodon/mastodon-api. Da der Prototyp jedoch lediglich einen Bruchteil der umgesetzten API-Funktionalitäten benötigt, haben wir eine eigene minimalistische Variante als Wrapper um die API-Implementierung geschrieben.
Die Mastodon API ermöglicht es jedem Nutzer beliebigen Applikationen Zugriff auf bestimmt Funktionen seines Accounts zu gewähren. Dafür ist die Ausführung des OAuth2-Protokolls nötig (s. Grafik). Die dabei generierten Tokens (Id, AccessToken, clientSecret) werden verschlüsselt in der Datenbank des Backends abgelegt und lediglich für das Ausführen des Postens dort entnommen und entschlüsselt.

![post Mastodon](https://github.com/aplein97/Web20/blob/main/src/images/backend_postToMastodon.jpg)

# Steemit
_<p>Autorin: Alexandra</p>_

Die Dokumentation der vorhandenen und noch aktuellen Schnittstellen für Steemit war leider nicht besonders gut ausgearbeitet. Wir haben steem-js verwendet ([Steem-js](https://github.com/steemit/steem-js)). Bei Steemit hat der Nutzer statt einem Passwort eine Liste von private und public keys, die ihm beim Registrieren ausgehändigt werden.
Wir speichern und nutzen nur den sogenannten Posting Key.


![post Steemit](https://github.com/aplein97/Web20/blob/main/src/images/post_to_Steemit.png)

# Fehlermeldungen unserer API Endpunkte ans Frontend
_<p>Autorin: Alexandra</p>_
| HTTPS Statuscode |               Message              |   
|------------------|:----------------------------------:|
| 400              | Please enter username and password |   
| 400              | User could not be registered       |   
| 400              |                                    |   
| 401              |                                    |   
| 403              | User does not exist                |   
| 403              | invalid credentials                |   
| 403              | Invalid credentials for steemit    |   


# Posts
_<p>Autorin: Laura</p>_
Das Posting auf den jeweiligen Netzwerken Twitter, Mastodon und Steemit soll mithilfe von Megafon vereint werden. Dafür mussten Gemeinsamkeiten der Post-Möglichkeiten gefunden und einzelne zusätzliche Einstellungen ausgeschlossen werden.
Geeinigt wurde sich auf das Eintragen einer Bild-URL (da man auf Steemit kein Bild hochladen kann), eines Post-Titels, eines Post-Bodys (Caption) und separat einzugebenen Hashtags. All diese Inhalte würden auf alle drei Netzwerke übertragen werden. Außerdem wurde die Länge der Caption auf 250 Zeichen begrenzt. Mastodon und Twitter hätten noch weitere Post-Einstellungen geboten (wie z.B. Umfragen etc.), die allerdings nicht mit Steemit bzw. untereinander vereinbar gewesen wären und somit ausgelassen wurden.
<p>Als zusätzliches Feature der App wurde eine advertise-Funktionalität erdacht. Diese soll dazu dienen, einen im Schnitt eher langen Steemit-Post auf den Postlängen-beschränkten Netzwerken Twitter und Mastodon zu bewerben und würde automatisch einen teaserhaften Post-Text vorschlagen: "Schau' mal, ich habe einen neuen Post auf Steemit verfasst. Klick' gerne mal rein! https://link-zum-steemit-post" Für diese Funktionalität ist im Prototyp allerdings lediglich der Switch zum Nutzen dieses Features vorhanden und wird im Backend noch nicht unterstützt.</p>
Zudem hat man sich konzeptionell darauf geeinigt, das Zusammenspiel der Netzwerke beim Posting wie folgt zu regeln:
<ul>
<li>Nur Twitter u. Mastodon ausgewählt: Begrenzung der Zeichenzahl auf 250.</li>
<li>Alle drei ausgewählt und Post länger als 250 Zeichen: Advertise-Funktionalität automatisch aktiviert, Twitter u. Mastodon bekommen Teaser-Text zu Steemit-Post</li>
<li>Alle drei ausgewählt und Post kürzer als 250 Zeichen: Popup-Dialog "Möchtest du diesen Post auf allen Netzwerken posten?"</li>
</ul>
<p>
Funktionell arbeitet der Protoyp noch etwas eingeschränkt: Postet man auf allen Netzwerken gleichzeitig, kann man bisher lediglich nur die Caption ausfüllen, da unser Handling von Twitter und Mastodon noch keine weiteren Post-Inhalte verarbeitet. Theoretisch sollen aber alle ausfüllbaren Felder der App in alle Netzwerke zu übertragen sein - der Post-Titel und/oder die Hashtags würden bei Twitter und Mastodon mit in die Caption transferiert werden.</p>

# Mentions
_<p>Autorin: Laura</p>_
<p>Mentions sind in diesem Prototyp nicht möglich. Stattdessen konzeptuelle Idee:</p>
<p>Kontaktbuch innerhalb der App, in das sich Kontakte quasi selbst eintragen - App-Benutzer kann "Anforderungslink" für bestimmtes Netzwerk an Kontakt verschicken, und dieser trägt dann seinen Namen, Nachnamen und Nutzername des angefragten Netzwerks selbst in das empfangene Formular ein (weil Kontakt weiß selbst seine Daten am besten)</p>
<p>&#8594; Formular übermittelt beim Abschicken automatisch Eintrag an das Kontaktbuch</p>
<p>App-Benutzer könnte dann zukünftig den gewünschten Kontakt über den entsprechenden (Vor-)Namen in einem Post erwähnen: @Name</p>
<p>Je nach Netzwerk können die entsprechenden Usernamen des Kontakts dann beim Submitten aus dem Kontaktbuch abgerufen werden.</p>

# Verantwortlichkeiten
<p>Laura: Frontend API Fetches, Keychain und Design, Logoentwurf und Mockups, PowerPoint-Slides der Zwischen- und Endpräsentationen, Organisieren des Servers</p>
<p>Clemens: Einrichten des Servers und der Db, Mastodon API</p>
<p>Henrik: Twitter API, Präsentationsvideo</p>
<p>Alexandra: Einrichten der ersten groben App-Struktur, Encryption/Decryption, Megafon register/login, Steemit API</p>

# Fazit
_<p>Autorin: Laura</p>_
Nach Abschluss dieser Gruppenarbeit lässt sich ein doch sehr positives Resümee ziehen. Die Zusammenarbeit untereinander funktionierte hervorragend, da alle zuverlässig und engagiert dabei waren. Ein regelmäßiges Gruppenmeeting im Sprachchannel auf Discord jeden Sonntag legte den Grundstein für ein konstantes Vorankommen, zu dem jede*r etwas beitragen konnte. Die Kommunikation über Discord erwies sich als sehr praktisch, da die Channel-Funktion hilfreich zum Gliedern der zusammengetragenen Informationen und Aufgaben war.
<p>Der Prototyp im Endergebnis ist insgesamt zufriedenstellend, bietet aber noch Verbesserungspotenzial: Besonders hinsichtlich der Datensicherheit herrschten noch einige Unsicherheiten, wie genau die best practice umzusetzen sei. Auch die asynchrone Programmierung mit Promises bereitete einiges an Kopfzerbrechen - hier hätte eventuell ein Aufgreifen des Themas zu einem früheren Zeitpunkt den Einstieg erleichtert.</p>
<p>Bedacht werden muss zudem der Prototyp-Status der App. Error-Handling und Logging sind nur rudimentär umgesetzt und auch der Nutzungs-"Flow" am Frontend ist noch nicht ausgereift (Weiterleitung zu entsprechenden Screens etc.).</p>
<p>Von den vorgenommenen Aufgaben konnten alle bis auf die Advertise-Funktionalität und die Hashtag-Suche prototypisch implementiert werden.
<p>Zusammenfassend bietet die App "Megafon" eine spannende erste Umsetzung eines Interaccount Bots zwischen den Netzwerken Twitter, Mastodon und Steemit, auf deren Grundlage man zukünftig noch ausgereiftere Funktionalitäten realisieren kann.</p>