Spieler können 4 verschiedene Ränge auf dem Server tragen: `Spieler` `Premium` `VIP` `Admin`<br>
Verschiedene Ränge ermöglichen es den Spielern verschiedene Berechtigungen zu geben. Die Berechtigungen, welche eine bestimmte Spielergruppe haben soll kann in der `permissions.yml` Datei eingestellt werden.<br>
Ränge sind in der Tablist (Spielerliste, welche sich beim Drücken der Taste `TAB` erscheint), als auch als farbig markierte Namen über den Spielerköpfen und im Chat zu erkennen.<br>
Die Farben und Ranglevel der Ränge sind:
1. Spieler: Hellgrün
2. Premium: Gold
3. VIP: Violett
4. Admin: Dunkelrot
### permissions.yml ###
In der `permissions.yml` werden die Berechtigungen (Permissions) der Spielergruppen festgelegt.
Der Aufbau der Datei wird automatisch, wenn die Datei nicht vorhanden ist, erstellt und mit Standardberechtigungen gefüllt. Diese Standardberechtigungen können entfernt, bearbeitet und ergänzt werden. Wichtig ist dabei die Syntax der Datei beizubehalten.<br>
Standardaufbau der Datei:
```
admin:
  minecraft-command-gamemode: true
  minecraft-command-give: true
  coderrcore-command-rank: true
  coderrcore-command-update: true
  coderrcore-command-permissions: true
  coderrcore-rank-admin: true
  coderrcore-command-testworld: true
  coderrcore-command-invact: true
vip:
  coderrcore-command-update: true
  coderrcore-command-permissions: true
  coderrcore-rank-vip: true
  coderrcore-command-testworld: true
  coderrcore-command-invsee: true
premium:
  coderrcore-command-permissions: true
  coderrcore-rank-premium: true
player:
  coderrcore-command-permissions: true
  coderrcore-rank-player: true
```
Berechtigungen mit dem Wert `false` nach dem Doppelpunkt werden nicht berücksichtigt.