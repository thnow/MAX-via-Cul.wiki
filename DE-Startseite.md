# MAX! via CUL

*Deutsch · [English](Home)*

Home-Assistant-Integration für eQ-3 MAX!-Heizungskomponenten an einem CUL oder
CUNO mit CULFW – oder an einem MAX! Cube, der mit
[a-culfw](https://github.com/heliflieger/a-culfw) geflasht ist. Die
Integration spricht das MAX!-Funkprotokoll selbst, komplett lokal, und legt
echte Verknüpfungen auf den Geräten an: Fensterkontakte, Wand- und
Heizkörperthermostate arbeiten auch ohne laufenden Home Assistant zusammen.

> [!IMPORTANT]
> Ein Cube mit der originalen eQ-3-Firmware funktioniert **nicht**. Nach dem
> Flashen laufen eQ-3-Software und -App nicht mehr mit dem Cube.

## Dokumentation

| Seite | Inhalt |
|---|---|
| [Schnellstart](DE-Schnellstart) | Überblick, erste Schritte, Dashboard-Vorlage, Begriffe |
| [Einrichtung](DE-Einrichtung) | Unterstützte Geräte, Voraussetzungen, Verbindung |
| [Anlernen und Reset](DE-Anlernen-und-Reset) | Thermostate, Wandthermostate und Kontakte anlernen, Werksreset, Geräte an einer alten Zentrale |
| [Dashboard-Karten](DE-Dashboard-Karten) | Wochenprogramm, Funk-Warteschlange, Anlernen |
| [Urlaub und Sommermodus](DE-Urlaub-und-Sommermodus) | Ganze Wohnung absenken, Heizung über den Sommer aus oder Ventil offen |
| [Externer Raumfühler](DE-Raumfuehler) | Thermometer im Raum statt Fühler am Heizkörper |
| [Fensterkontakte und Eco-Taster](DE-Fensterkontakte-und-Eco-Taster) | MAX!-Kontakte, virtuelle Kontakte aus Zigbee/Matter, Eco-Taster in Automationen |
| [Entitäten und Diagnose](DE-Entitaeten-und-Diagnose) | Was jedes Gerät bereitstellt, Diagnose-Sensoren |
| [Topologie, Sicherung und Migration](DE-Topologie-und-Migration) | Topologie-Bild, Export/Import, Aufräumen nach einer Migration |
| [Services und Beispiele](DE-Services-und-Beispiele) | Alle Services mit Beispielen |
| [Funkbudget und Stabilität](DE-Funkbudget-und-Stabilitaet) | 1-%-Regel, Sendereihenfolge, Wiederholungen |
| [Entwicklung](DE-Entwicklung) | Architektur, Tests, Übersetzungen, Lizenz, Dank |

Verwandtes Projekt: [eq3_max](https://github.com/ma-schmitz/eq3_max) von ma-schmitz, eine weitere Home-Assistant-Integration für MAX! über CUL.

Fragen und Ideen: [Discussions](https://github.com/thnow/MAX-via-Cul/discussions) · Fehler: [Issues](https://github.com/thnow/MAX-via-Cul/issues) · Änderungen: [Changelog](https://github.com/thnow/MAX-via-Cul/blob/main/README.md#changelog)
