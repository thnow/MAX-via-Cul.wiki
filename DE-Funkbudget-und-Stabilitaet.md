# Funkbudget und Stabilität

*Deutsch · [English](Home) · [Übersicht](DE-Startseite)*

## Hinweise zur Stabilitaet

Fuer einen stabilen Betrieb sind ein paar Punkte wichtig:

- Schlafende Thermostate vor Konfigurationsschritten wecken
- Fensterkontakte koennen Konfigurationsaenderungen zeitversetzt uebernehmen; `Config Pending` zeigt solche ausstehenden Schritte an
- Wochenprofile koennen wegen Paketanzahl und Funkgrenzen etwas laenger brauchen; auch hier ist `Config Pending` die wichtigste Orientierung
- Nach groesseren Raumkopplungen oder Umbauten sollte immer ein echter Abschlusstest folgen:
  Fensterkontakte real betaetigen, Solltemperaturen pruefen und die Reaktion aller beteiligten Geraete beobachten
- Nicht zwei Cubes mit derselben Funk-Identitaet parallel betreiben
- Bei vielen Schreiboperationen die serielle Abarbeitung der Integration nutzen
- `Last Seen`, `Stale` und Kommunikationssensoren fuer Ueberwachung verwenden

### Funkbudget und Sendereihenfolge

- Der CUL darf nur 1 % der Zeit senden (`credit_10ms`, bei a-culfw maximal
  900 = 9 s, +1 pro Sekunde). Jedes Paket an ein schlafendes Thermostat braucht
  eine 1-s-Weckpraeambel und kostet etwa 113 Einheiten. Die Integration liest
  den echten Wert per `X` vom CULFW, wartet bei Bedarf und sendet nach einem
  `LOVF` erneut. Firmware mit groesserem Budget wird automatisch erkannt.
- Befehle werden priorisiert: Solltemperatur und Modus vor
  Konfigurationsschritten, beides vor Zeitsynchronisation. Hintergrundverkehr
  laesst immer genug Budget fuer einen interaktiven Befehl uebrig.
- Die Zeitsynchronisation sendet ein Paket und wartet auf das ACK, statt
  mehrere Pakete blind zu wiederholen.
- Antwortet ein Geraet auf 3 Befehle in Folge nicht (leere Batterie, ausser
  Reichweite), wird der automatische Verkehr dorthin gebremst:
  Raumfuehler-Werte, Fensterkontakt-Zustaende, Wochenprofil-Wiederholungen und
  Zeitsync gehen nur noch als einzelnes Paket ohne Wiederholungen raus, im
  Abstand von 2, 4, 8, 16 und dann alle 30 Minuten. Ein totes Geraet kostet
  so nur noch etwa 2 Pakete pro Stunde statt das ganze Budget. Was du selbst
  ausloest, geht weiter sofort und mit allen Wiederholungen raus. Sobald vom
  Geraet wieder irgendetwas empfangen wird, endet die Bremse. Der Sensor
  *Kommunikation* zeigt waehrenddessen „Antwortet nicht“, das Topologie-Bild
  „antwortet nicht“, und im Log steht eine Warnung.
- Beim Verbinden wird das Auto-ACK des CULFW (`Za<eigene Adresse>`) aktiviert.
  Damit bestaetigt der CUL Telegramme von Fensterkontakten und
  Wandthermostaten an die Zentrale sofort, und die Geraete wiederholen sie
  nicht mehrfach.
- Andere Programme, die gleichzeitig mit demselben CUL verbunden sind (etwa
  FHEM oder ioBroker), teilen sich dieses Budget.

### Erhoehtes Sendebudget (veraenderte Firmware)

> **Rechtlicher Hinweis:** MAX! funkt auf 868,3 MHz in einem SRD-Band, in dem
> ein Geraet hoechstens 1 % der Zeit senden darf (EU-Regeln fuer
> Funkanwendungen mit geringer Reichweite, ETSI EN 300 220; in Deutschland die
> Allgemeinzuteilung der Bundesnetzagentur). Die Grenze gilt in der ganzen EU,
> nicht nur in Deutschland. Eine CULFW, die mehr Sendezeit
> erlaubt, haelt diese Grenze nicht ein. Ihr Betrieb ist **nicht zulaessig** und
> kann andere Funkteilnehmer stoeren. Die Integration veraendert keine Firmware,
> schaltet nichts frei und sendet nie mehr, als die Firmware selbst zulaesst.

Die Integration stellt ihr Verhalten selbst auf das Budget ein, das der CUL
meldet:

| Profil | aktiv bei | Verhalten |
|---|---|---|
| `standard` | bis 1350 `credit_10ms` und Erholung bis 1,5/s (normale a-culfw: 900, 1/s) | SetTemperature: 5 s ACK-Timeout, 4 Wiederholungen; Reserve fuer 1 interaktives Paket |
| `extended` | deutlich groesseres Budget oder schnellere Erholung | SetTemperature: 3 s ACK-Timeout, 6 Wiederholungen; Konfiguration und Wochenprofil je 2 Wiederholungen mehr; ausstehende Konfiguration wird nach 10 s statt 30 s erneut versucht (max. 120 s statt 300 s); Zeitsync beim Start schneller; Reserve fuer einen interaktiven Befehl inklusive aller Wiederholungen |

Das Budget wird beim Verbinden, bei Bedarf und alle 5 Minuten per `X`
abgefragt (das benutzt keinen Funk). Aus aufeinanderfolgenden Werten misst die
Integration, wie schnell der CUL Budget zurueckgewinnt. Der Diagnose-Sensor
`Sendebudget` am Geraet `MAX! CUL` zeigt die verbleibende Sendezeit in Sekunden
(Kredit geteilt durch 100, ganze Sekunden) sowie als Attribute Maximum,
Erholungsrate, aktives Profil und Warteschlangenlaenge. Den Rohwert mit 10 ms
Aufloesung zeigt die Warteschlangen-Karte; als Attribut hat er bei jeder
Sendung einen neuen Zustand in die Datenbank geschrieben.

Das erweiterte Profil beschleunigt vor allem die Fehlerbehandlung bei
verlorenen Paketen. Die 1-s-Weckpraeambel pro Paket an ein schlafendes
Thermostat bleibt, deshalb wird ein Wochenprofil dadurch nicht wesentlich
schneller uebertragen.
