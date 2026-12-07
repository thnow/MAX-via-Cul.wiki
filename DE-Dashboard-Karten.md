# Dashboard-Karten

*Deutsch · [English](Home) · [Übersicht](DE-Startseite)*

## Lovelace-Karte fuer Wochenprofile

MAX!-Geraete koennen ihr Wochenprogramm nicht melden. Wurde ein Programm
ausserhalb von Home Assistant eingestellt (z. B. mit dem alten Cube), zeigt die
Karte die Tage als „unbekannt“. Ein Tipp auf den Tag oeffnet trotzdem den
Editor (Startwert: Absenk-/Komforttemperatur), mit „Auch uebernehmen fuer“
lassen sich gleich mehrere Tage setzen.

**Kurz waermer oder kuehler:** Laufen alle Thermostate der Karte im
Wochenprogramm (Auto), zeigt die Karte unter den Chips `−`/`+` in
0,5-°C-Schritten. Die Aenderung gilt bis zum naechsten Schaltpunkt („19,5 °C
bis 22:00, danach 18 °C laut Plan“), danach folgt das Thermostat von selbst
wieder dem Programm. Mehrere Tipps werden gesammelt und gehen als ein Befehl
pro Thermostat raus; bei mehreren Thermostaten in der Karte (z. B. Kueche ohne
Wandthermostat) gilt die Aenderung fuer alle. „Zurueck zum Plan“ hebt sie
sofort auf. Abschalten mit `quick_change: false`.

**Raum-Urlaub:** Das Flugzeug oben in der Karte senkt nur diesen Raum bis zu
einem Datum ab, siehe [Raum-Urlaub](DE-Urlaub-und-Sommermodus#raum-urlaub).

**Programm aus einem anderen Raum:** Im Tages-Editor oeffnet „Aus anderem Raum
uebernehmen …“ eine Auswahl der anderen MAX!-Thermostate mit bekanntem
Programm (nach Bereich sortiert). „Nur dieser Tag“ fuellt den Editor, man kann
also noch anpassen; „ganze Woche“ zeigt eine Vorschau und uebertraegt danach
alle bekannten Tage (gleiche Tage werden uebersprungen).

**Mehrere Thermostate in einer Karte:** „⋮“ oeffnet eine Auswahl, ein Tipp auf
die Statuszeile eines Thermostats oeffnet genau dieses.

Zusaetzlich zur Bearbeitung ueber die `text`-Entitaeten liegt eine kleine
Custom-Lovelace-Karte fuer Wochenprofile bei.

In Home Assistants normalem Lovelace-Storage-Modus wird die Karte
automatisch als Ressource registriert und erscheint danach auch im
visuellen Karteneditor. Sie kann dort direkt ueber die UI konfiguriert
werden.

Danach kann die Karte z. B. so verwendet oder ueber den Kartenpicker
angelegt werden:

```yaml
type: custom:cul-max-week-profile-card
entity: climate.thermostat_bad
title: Bad Wochenprofil
show_current_temp: true   # Ist-Temperatur anzeigen (Standard)
editable: true            # Bearbeiten in der Karte erlauben (Standard)
```

Mehrere Heizkoerperthermostate in einem Raum ohne Wandthermostat lassen sich
in einer gemeinsamen Karte zeigen:

```yaml
type: custom:cul-max-week-profile-card
title: Kueche Wochenprofil
entities:
  - climate.thermostat_kuche_links
  - climate.thermostat_kuche_rechts
```

![Gemeinsame Karte fuer zwei Thermostate](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/shared-room-card.png)

Je Thermostat erscheint eine Statuszeile (der gemeinsame Namensteil wird
weggelassen, z. B. „links“/„rechts“). Haben alle Thermostate an einem Tag
dasselbe Profil, gibt es eine Zeitleiste; sonst ist der Tag mit „≠“
markiert und zeigt je Thermostat eine eigene Leiste. Ein bearbeiteter Tag wird
nacheinander an alle Thermostate der Karte uebertragen. Im visuellen Editor
gibt es dafuer „Weitere Thermostate im selben Raum“.

![Wochenprogramm-Karte](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/week-profile-card.png)

Was die Karte zeigt:

- pro Tag eine 24-h-Zeitleiste, nach Temperatur eingefaerbt (Aus grau, kuehl
  blau, Eco petrol, Komfort orange bis rot), mit Schaltzeiten darunter
- den heutigen Tag hervorgehoben, eine Jetzt-Markierung und den aktiven
  Abschnitt umrandet
- Modus, Soll-, Ist-Temperatur und Ventilstellung sowie den naechsten
  Schaltpunkt (z. B. `morgen 06:05 → 22 °C`)
- einen Hinweis, wenn das Wochenprogramm nicht aktiv ist (Modus Manuell, Aus,
  Boost oder Urlaub)
- Hinweise, wenn ein Fenster offen ist, das Thermostat vom Plan abweicht, ein
  Wochenprofil noch uebertragen wird (mit Anzahl offener Pakete und letztem
  Fehler) oder ein Befehl nicht bestaetigt wurde

Bearbeiten:

![Tag bearbeiten](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/week-profile-editor.png)

- Einen Tag antippen oeffnet den Editor: Schaltzeiten (`hh:mm`, 5-Minuten-
  Schritte) und Temperaturen (4,5–30,5 °C, 4,5 = Aus) aendern, Schaltpunkte
  hinzufuegen oder entfernen (hoechstens 13 pro Tag).
- Unter „Auch uebernehmen fuer“ laesst sich der Tag auf andere Tage kopieren
  (Kurzwahl Mo–Fr, Sa–So, Alle).
- „Uebertragen“ prueft die Eingaben und sendet nur die betroffenen Tage ueber
  `cul_max.set_week_profile_days`. Fehler erscheinen direkt im Editor.
- Stammt das Profil von einem verknuepften Wandthermostat, ist die Karte
  nicht bearbeitbar; das Profil wird dann am Wandthermostat geaendert.

Hinweise:

- Bei bestehenden Setups mit alter manueller `/local/cul-max-week-profile-card.js`
  Ressource migriert die Integration den Eintrag im Storage-Modus
  automatisch auf den eingebetteten Pfad.
- Wer Lovelace im YAML-Modus betreibt, muss die Ressource weiterhin manuell
  eintragen, z. B. als `/cul-max/cul-max-week-profile-card.js` vom Typ
  `module`.
- Nach einem Update oder der ersten automatischen Registrierung kann ein
  Browser-Reload sinnvoll sein.
- Das Drei-Punkte-Symbol oeffnet das Mehr-Infos-Dialogfenster der
  Climate-Entitaet (bei mehreren Thermostaten erst eine Auswahl).
- Optionen: `entity` oder `entities`, `title`, `show_current_temp`
  (Standard an), `editable` (Standard an), `quick_change` (Standard an),
  `room_vacation` (Standard an).


## Karte fuer die Funk-Warteschlange

```yaml
type: custom:cul-max-queue-card
```

![Karte fuer die Funk-Warteschlange](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/queue-card.png)

Zeigt, was gerade auf Sendezeit wartet: Sendebudget mit Erholung pro Sekunde,
geschaetzte Restzeit, die wartenden Befehle in Klartext (z. B. „Thermostat
Kueche links: Wochenprogramm Mo (Teil 1)“, „wartet auf Sendezeit“, „wartet
auf Bestaetigung · Versuch 2/3“) und ausstehende Konfiguration pro Geraet.
Einzelne Befehle lassen sich entfernen, ausstehende Konfiguration eines
Geraets verwerfen. Die Karte fragt nur Home Assistant ab, sie erzeugt keinen
Funkverkehr.


## Karte zum Anlernen

```yaml
type: custom:cul-max-pairing-card
```

![Karte zum Anlernen](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/pairing-card.png)

Startet das Anlernen (60 s, 2 oder 5 min; bei mehreren CULs mit Auswahl),
zeigt einen Countdown und listet alle Geraete, die sich in dieser Sitzung
gemeldet haben – neu oder bereits bekannt – mit Namensvorschlag aus Typ und
Bereich („Thermostat Bad“, bei Bedarf „… 2“). Name, Bereich und optional „mit
den MAX!-Geraeten im Bereich verknuepfen“ (Gruppe und Verknuepfungen, nur fuer
das neue Geraet) werden in einem Schritt uebernommen. Geraete, die noch an
einer anderen Zentrale haengen, erscheinen mit dem Hinweis zum Zuruecksetzen.
