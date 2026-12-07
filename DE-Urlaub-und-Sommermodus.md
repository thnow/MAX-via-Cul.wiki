# Urlaub und Sommermodus

*Deutsch · [English](Home) · [Übersicht](DE-Startseite)*

## Urlaubsmodus

Fuer Abwesenheiten nutzt die Integration den eingebauten Urlaubsmodus der
MAX!-Thermostate: Jedes Thermostat bekommt die Urlaubstemperatur zusammen mit
einem Endzeitpunkt, haelt diese Temperatur und kehrt zum Endzeitpunkt
**selbststaendig** zu seinem Wochenprogramm zurueck. Das funktioniert auch,
wenn Home Assistant oder der CUL waehrend des Urlaubs nicht laufen.

Am CUL-Geraet gibt es dafuer:

| Entitaet | Bedeutung |
| --- | --- |
| Urlaubsmodus (Schalter) | Ein = alle angemeldeten Thermostate und Wandthermostate in den Urlaub, Aus = vorzeitig zurueck |
| Urlaub: Temperatur | Temperatur waehrend der Abwesenheit, Standard 16 °C |
| Urlaub: Rueckkehr (Datum) und (Uhrzeit) | Tag und Uhrzeit der Rueckkehr (Standard-Uhrzeit 18:00) |
| Urlaub: Vorheizen | So viele Stunden vor der Rueckkehr gehen die Thermostate zurueck ins Programm |

Ablauf und Verhalten:

- MAX! kennt fuer das Ende nur volle und halbe Stunden; der Zeitpunkt wird
  (nach Abzug der Vorheizzeit) auf :00 bzw. :30 abgerundet.
- Jedes Thermostat bestaetigt den Befehl. Der Schalter zeigt in seinen
  Attributen pro Geraet `confirmed`, `pending` oder `failed`; nicht bestaetigte
  Geraete werden automatisch erneut versucht. Wandthermostate werden zuerst
  gesetzt, damit sie ihre Raeume nicht mit dem Wochenprogramm ueberschreiben.
- Die Integration merkt sich den Zustand vor dem Urlaub. Thermostate, die
  vorher manuell (oder aus) waren, werden danach wieder so gesetzt; alle
  anderen laufen einfach im Wochenprogramm weiter.
- Schalter aus = vorzeitige Rueckkehr: alle Thermostate gehen sofort zurueck.
- Aendert man Temperatur oder Rueckkehr waehrend des Urlaubs, wird neu
  gesendet (z. B. Urlaub verlaengern).
- Fensterkontakte und externe Raumfuehler arbeiten im Urlaub normal weiter.
- Die Wochenprogramm-Karte zeigt „Urlaub bis …“ an.

Am bequemsten geht das mit der mitgelieferten Karte (wird automatisch als
Ressource registriert):

```yaml
type: custom:cul-max-vacation-card
```

| Vor dem Urlaub | Waehrend des Urlaubs |
|---|---|
| ![Urlaubskarte](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/vacation-card.png) | ![Urlaubskarte waehrend des Urlaubs](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/vacation-card-active.png) |

Sie zeigt im Normalbetrieb Rueckkehr (Datum, Uhrzeit), Temperatur und
Vorheizen mit einem Knopf „Urlaub starten“ fuer die ganze Wohnung. Waehrend des
Urlaubs zeigt sie Rueckkehr, Temperatur, wann die Thermostate zurueck ins
Programm gehen und wie viele den Urlaub bestaetigt haben, dazu „Aendern“ und
„Urlaub beenden“.

Fuer Automationen gibt es die Dienste
`cul_max.start_vacation` (optional `temperature`, `end`, `preheat_hours`,
`entity_ids`, `areas`) und `cul_max.end_vacation`:

```yaml
action: cul_max.start_vacation
data:
  temperature: 16
  end: "2026-12-27 18:00"
  preheat_hours: 2
```

Mit dem Standard-Sendebudget dauert das Setzen einer ganzen Wohnung ein bis
zwei Minuten, die Warteschlange verteilt die Befehle automatisch.


## Raum-Urlaub

Soll nur ein Raum eine Zeit lang abgesenkt werden (Gaestezimmer, Homeoffice in
den Ferien), das kleine Flugzeug oben in seiner Wochenprogramm-Karte antippen.
Rueckkehr (Datum, Uhrzeit) und Temperatur eingeben und „Starten“ druecken:

| Starten | Waehrend der Raum im Urlaub ist |
|---|---|
| ![Formular fuer den Raum-Urlaub in der Wochenprogramm-Karte](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/room-vacation-form.png) | ![Wochenprogramm-Karte waehrend des Raum-Urlaubs](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/room-vacation-active.png) |

- Das Thermostat haelt die Temperatur und kehrt selbststaendig zum
  Wochenprogramm zurueck, auch wenn Home Assistant gerade nicht laeuft. Das
  Wochenprogramm wird nicht veraendert.
- „Beenden“ holt den Raum vorzeitig zurueck. Ueber das Flugzeug lassen sich
  Datum und Temperatur aendern.
- Jeder Raum hat seine eigene Temperatur und Rueckkehr. Thermostate, die mit
  denen der Karte verknuepft sind (Wandthermostat, weitere Heizkoerper), gehen
  mit.
- Wie beim Urlaubsmodus wird das Ende auf :00 bzw. :30 abgerundet, und vorher
  manuell eingestellte Thermostate werden danach wieder so gesetzt.
- Zusammen mit einem Urlaub fuer das ganze Haus: Startet der Haus-Urlaub,
  behaelt ein Raum seinen eigenen Urlaub, wenn dieser laenger dauert; sonst
  uebernimmt der Haus-Urlaub. Kommt ein Raum zurueck, waehrend das Haus noch
  weg ist, uebernimmt er den Haus-Urlaub, statt wieder hochzuheizen.
- Der Sommermodus laesst sich erst starten, wenn kein Raum im Urlaub ist.
- `room_vacation: false` in der Kartenkonfiguration blendet das Flugzeug aus.

Fuer Automationen:

```yaml
action: cul_max.start_room_vacation
data:
  areas: [gaestezimmer]      # oder entity_ids: [climate.gaestezimmer]
  end: "2026-12-20 18:00"
  temperature: 17
```

`cul_max.end_room_vacation` mit denselben `areas` oder `entity_ids` beendet ihn
vorzeitig. Das Climate-Entity zeigt einen laufenden Raum-Urlaub im Attribut
`room_vacation`.


## Sommermodus

| Sommermodus starten | Sommermodus aktiv |
|---|---|
| ![Sommermodus in der Urlaubskarte](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/summer-card.png) | ![Urlaubskarte bei aktivem Sommermodus](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/summer-card-active.png) |

Ist die Heizsaison vorbei, schaltet der Sommermodus alle Thermostate dauerhaft
um – unten in der Urlaubskarte ueber *Sommermodus …* oder mit dem Schalter
`Sommermodus` am Geraet `MAX! CUL`:

- **Aus – Ventil zu** (4,5 °C): nichts heizt, auch wenn die Therme noch laeuft.
- **Ein – Ventil ganz offen** (30,5 °C): entlastet den Ventilstoessel; nur
  sinnvoll, wenn die Heizung selbst abgeschaltet ist.

Die Wahl gilt ueber die Auswahl `Sommermodus Ventil` am CUL-Geraet; im laufenden
Sommermodus wird eine Aenderung sofort an alle Thermostate geschickt.

- Beim Beenden geht jedes Thermostat in seinen Zustand von vorher zurueck
  (meist das Wochenprogramm). Wer im Sommer ein Thermostat von Hand verstellt
  hat, behaelt diese Einstellung.
- Die woechentliche Entkalkungsfahrt der Thermostate laeuft weiter.
- Die Wochenprogramm-Karte zeigt *Sommermodus – Wochenprogramm pausiert*
  statt nur „Aus“ (im Urlaub entsprechend *Urlaub bis …*).
- Raumthermometer senden in dieser Zeit nichts an die Thermostate; ein Urlaub
  ist gesperrt.
- Nicht erreichbare Thermostate bekommen den Befehl erneut, auch nach einem
  Neustart.

Fuer Automationen: `cul_max.start_summer` (optional `valve: closed` oder `open`)
und `cul_max.end_summer`. Der Sommermodus endet nur, wenn man ihn beendet –
bewusst ohne Enddatum.
