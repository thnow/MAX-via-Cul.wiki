# Anlernen und Reset

*Deutsch · [English](Home) · [Übersicht](DE-Startseite)*

## Reset und Anlernen

Die folgenden Schritte sind als praxiserprobte Kurzreferenz fuer typische
MAX!-Geraete gedacht.

Vor dem Anlernen in Home Assistant:

1. das Anlernfenster oeffnen – am einfachsten mit der
   [Karte zum Anlernen](DE-Dashboard-Karten#karte-zum-anlernen), alternativ mit dem Schalter
   „Anlernen“ auf der CUL-Geraeteseite oder `cul_max.start_pairing`
2. danach das jeweilige Geraet in den Anlernmodus bringen

Die Karte zeigt jedes gefundene Geraet sofort an; Name, Bereich und
Verknuepfung mit dem Raum lassen sich dort direkt setzen.

Wenn alles korrekt laeuft, sollte das Pairing in der Regel schnell
abgeschlossen sein.

### Heizkoerperthermostat

Reset:

1. Batterie entfernen.
2. Alle drei Tasten gleichzeitig gedrueckt halten.
3. Batterie wieder einsetzen.
4. Warten, bis im Display `res` erscheint.

Anlernen:

1. In Home Assistant das Pairing starten.
2. Am Thermostat die Boost-Taste fuer etwa 3 Sekunden gedrueckt halten.
3. Im Display erscheint ein Countdown von `30` nach `0`.
4. Das Geraet sollte waehrenddessen schnell angelernt werden.

### Fensterkontakt

Reset:

1. Batterie entfernen.
2. Taste gedrueckt halten.
3. Batterie wieder einsetzen.
4. Die Taste weiter gedrueckt halten. Zunaechst leuchtet die LED dauerhaft.
5. Taste erst loslassen, wenn der Sensor zu blinken beginnt.

Anlernen:

1. In Home Assistant das Pairing starten.
2. Die Taste am Fensterkontakt fuer etwa 3 Sekunden gedrueckt halten.
3. Die LED beginnt zu blinken.
4. Das Geraet sollte dann angelernt werden.

### Noch an einer anderen Zentrale angemeldet

Ein MAX!-Geraet kennt genau eine Zentrale. Wurde es frueher an einem MAX! Cube
angelernt und nicht zurueckgesetzt, meldet es sich weiter dort. Es nimmt dann
keine Konfiguration von Home Assistant an und wiederholt jede Meldung, weil die
alte Zentrale nicht antwortet. Verknuepfte Thermostate reagieren oft trotzdem,
deshalb faellt das im Alltag kaum auf. Ein erneutes Anlernen ohne Reset reicht
nicht: das Geraet fragt dann gezielt seine alte Zentrale.

Die Integration erkennt das an Telegrammen eines bekannten Geraets an eine
unbekannte Adresse, wenn es sich seit zwei Tagen nicht bei dieser Zentrale
gemeldet hat. Dann:

- erscheint unter Einstellungen → Reparaturen der Hinweis „… ist noch an einer
  anderen Zentrale angemeldet“ mit der fremden Adresse,
- zeigt `Pairing State` den Wert `paired_elsewhere` (Climate-Attribut
  `paired_elsewhere_central` nennt die Adresse),
- zeigt die Wochenprogramm-Karte einen Hinweis.

Abhilfe: Geraet zuruecksetzen (siehe oben) und neu anlernen. Name, Verknuepfungen
und gespeicherte Daten bleiben beim erneuten Anlernen in Home Assistant
erhalten. Der Hinweis verschwindet, sobald sich das Geraet bei dieser Zentrale
meldet.

### Wandthermostat

Reset:

1. Beide Batterien entfernen.
2. Wirklich einige Zeit warten.
3. `Mond`, `Boost/OK` und `Minus` gleichzeitig gedrueckt halten.
4. Batterien wieder einsetzen.
5. Zuerst erscheint kurz eine Versionsanzeige, danach `res` im Display.

Hinweise:

- Beim Wandthermostat braucht man fuer den Reset je nach Softwareversion und
  Geraet manchmal mehrere Versuche.
- Bei manchen Versionen kommt man auch ueber einen langen Druck auf
  `Mode/Menu` ins Menue und kann dort `res` direkt auswaehlen.

Anlernen:

1. In Home Assistant das Pairing starten.
2. Das Wandthermostat in den Anlernmodus bringen.
3. Nach dem Reset muss am Wandthermostat gelegentlich einmalig die Uhrzeit
   gesetzt werden.
4. In der Regel bekommt das Geraet Uhrzeit und weitere Basisdaten nach dem
   erfolgreichen Pairing aber auch automatisch vom Cube bzw. von der
   Integration.
