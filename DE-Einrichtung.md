# Einrichtung

*Deutsch · [English](Home) · [Übersicht](DE-Startseite)*

## Unterstuetzte Geraete

Aktuell ausgelegt fuer:

- MAX! Heizkoerperthermostate
- MAX! Heizkoerperthermostat+
- MAX! Wandthermostate
- MAX! Fensterkontakte
- MAX! Eco-Taster (PushButton): Tastendruecke als Ereignis-Entitaet
- virtuelle MAX!-Fensterkontakte innerhalb dieser Integration


## Einrichtung

### Voraussetzungen

- ein mit CULFW geflashter CUL/CUNO oder ein mit [a-culfw](https://github.com/heliflieger/a-culfw) geflashter
  MAX! Cube (ein Cube mit Originalfirmware funktioniert nicht)
- Anbindung per TCP (typischerweise Port `2323`) oder als USB-Stick
  (z. B. CUL, nanoCUL, meist 38400 Baud)
- Home Assistant 2026.11 oder neuer mit installiertem Custom Component `cul_max`

### Konfiguration

Die Integration wird ueber den Config Flow eingerichtet.

Zuerst waehlt man die Anbindung:

- **Netzwerk:** Hostname oder IP-Adresse und TCP-Port des CUL
- **USB-Stick / seriell:** serielles Geraet (am besten der stabile Name unter
  `/dev/serial/by-id/`) und Baudrate; die Einrichtung prueft, ob ein CULFW
  antwortet. Laeuft Home Assistant OS in einer VM (z. B. Proxmox), den Stick
  per USB-Durchreichung an die VM geben und die **VM von der
  Virtualisierung aus neu starten** (z. B. in Proxmox), damit er unter
  `/dev/serial/by-id/` erscheint – ein Neustart aus Home Assistant heraus
  reicht dafuer nicht. Getestet mit einem
  busware CUL868 (originale CULFW 1.58, auch per Proxmox-Durchreichung).

Dazu kommt die eigene MAX!-Adresse der Integration.

**Mehrere CULs:** Jeder CUL wird als eigener Eintrag eingerichtet; der
Einrichtungsdialog schlaegt dafuer eine freie MAX!-Adresse vor. Jeder CUL hat
seine eigene Geraeteliste. Dienste gehen automatisch an den CUL, zu dem das
Geraet gehoert. Dienste ohne Geraetebezug (`start_pairing`, `sync_time`,
`export_topology` …) haben das Feld `gateway`; zum Anlernen gibt es ausserdem
auf jeder CUL-Geraeteseite den Schalter „Anlernen“ (an = Anlernfenster offen,
aus = vorzeitig beenden). Zeit-Sync, Wecken und Urlaub ohne Gateway-Angabe
gelten fuer alle CULs.

Mehrere CULs (z. B. mehrere Cubes mit a-culfw in einem grossen Haus) arbeiten
nebeneinander, nicht als Repeater: Jeder CUL steuert die Geraete, die er
anlernt, also am besten die in seiner Funkreichweite. Geraete eines Raums
(Thermostate, Wandthermostat, Fensterkontakte) gehoeren an denselben CUL, weil
Verknuepfungen und Gruppen nur innerhalb eines CULs eingerichtet werden.

**Geraet entfernen:** Auf der Geraeteseite eines MAX!-Geraets „Geraet
loeschen“ waehlen. Das Geraet selbst vorher zuruecksetzen, wenn es an einer
anderen Zentrale weiterverwendet werden soll.

Hinweis:
Wenn ein bestehendes MAX!-Setup ersetzt wird, kann es sinnvoll sein, die Funk-Identitaet des alten Cubes sauber zu uebernehmen oder die Komponenten neu zu koppeln.
