## Commands ##
<> bedeutet, dass das Argument erforderlich ist.<br>
[] bedeutet, dass das Argument angegeben werden kann.
### /defaultgamemode ###
Benutzung: `/defaultgamemode`<br>
Setzt den Spielmodus des Spielers auf den Standardspielmodus der Welt in der er sich befindet.
### /friend ###
Benutzung: `/friend`<br>
Öffnet ein Inventar zum Konfigurieren der Freunde. (Freundemenu)
### /invsee ###
Benutzung: `/invsee <Spielername>`<br>
Zeigt das aktuelle Inventar des angegebenen Spielers. Zum öffnen des Inventars wird die Berechtigung `coderrcore.command.invsee` oder `coderrcore.command.invact` vorrausgesetzt.<br>
Mit dem Inventar kann interagiert werden, wenn der Spieler die Berechtigung `coderrcore.command.invact` besitzt.
### /l ###
Benutzung: `/l`<br>
Teleportiert den Spieler zurück in die Lobby.
### /lobby ###
Benutzung: `/lobby`<br>
Teleportiert den Spieler zurück in die Lobby.
### /maintrance ###
Benutzung: `/maintrance`<br>
Stellt den in den Wartungsmodus. Nur Admins können den Server betreten und alle anderen Spieler werden gekickt.
### /permissions ###
Benutzung: `/permissions`<br>
Zeigt alle Berechtigungen (Permissions) des Spielers welcher den Command ausführt.
### /pos ###
Benutzung: `/pos <get|set|remove|Positionsname> [Positionsname]`<br>
Schreibt die Position des Spielers in den Chat, speichert Positionen in einer Datei oder ruft Positionen aus der Datei ab.
### /settings ###
Benutzung: `/settings`<br>
Öffnet ein Inventar zum Einsehen und Einstellen der Welteinstellungen. Bearbeiten der Einstellung nur mit `coderrcore.rank.admin` Berechtigung.
### /teleporter ###
Benutzung: `/teleporter <Zielwelt|x> [y] [z]`<br>
Setzt einen Teleporter an die Position des Spielers, welcher in eine Welt oder an eine Position der aktuellen Welt teleportiert.
### /testworld ###
Benutzung: `/testworld`<br>
Teleportiert Spieler in die Testwelt. Wenn die testwelt noch nicht geladen wurde, wird sie nun geladen.
### /world ###
Benutzung: `/world [Weltname|create|info|undo] [Weltname|Spielername] [Spielmodus] [Welttyp] [Schwierigkeitsgrad] [Hardcore-Modus] [Nether] [End] [Schaden] [Hunger]`<br>
`/world` Teleportiert den Spieler in eine bestimmte Welt oder erzeugt eine Welt.<br>
Mehr unter [Mehrere Welten](#mehrere-welten)
### /worlds ###
Benutzung: `/worlds [edit|reset]`<br>
Öffnet ein Inventar indem durch Klicken auf ein Item der Spieler in eine Welt teleportiert werden kann. Inventar kann bearbeitet oder auf eine Standardanordnung zurückgesetzt werden. Zum Bearbeiten und Zurücksetzen ist die Berechtigung `coderrcore.rank.admin` erforderlich.
### /rank ###
Benutzung: `/rank <set|remove> <Spielername> <Ranglevel>`<br>
Setzt den Serverrang eines Spielers auf das entsprechende Level oder löscht den Rang, sodass dieser zu `Spieler` wird.
