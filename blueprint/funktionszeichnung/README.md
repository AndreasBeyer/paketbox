# Die Paketbox im Schnitt

![Das Paket ruht auf zwei Klappen. Bei verriegelter Tür schwenken diese nach unten. Nach dem Schließen ist die Ablage wieder frei.](Paketbox-Heft.png)

## Bildunterschrift

Der Boden des oberen Fachs besteht aus zwei Klappen. Nach jeder Zustellung lassen sie das Paket ins Fach darunter fallen. So kann der nächste Bote eine Sendung ablegen, ohne von oben an die erste zu gelangen. Die Bewohner holen die Pakete über eine eigene Tür heraus.

## Dateien

| Motiv | Druck | Bearbeitung | Vorschau |
| --- | --- | --- | --- |
| Drei Phasen für den mehrspaltigen Heftsatz | [Vektor-PDF](Paketbox-Heft.pdf) | [SVG](Paketbox-Heft.svg?raw=true) | [PNG](Paketbox-Heft.png) |
| Illustrierte A4-Übersicht in fünf Schritten | [PDF](Paketbox-Funktionszeichnung.pdf) | [SVG](Paketbox-Funktionszeichnung.svg?raw=true) | [PNG](Paketbox-Funktionszeichnung.png) |

[Beide Fassungen als PDF und SVG im ZIP herunterladen](Paketbox.zip?raw=true) · [Schnittillustration ohne Beschriftung](Paketbox-Schnittansicht.png) · [Foto der fertigen Box](../Paketbox.jpeg)

## Hinweise zum Abdruck

- Die Heftgrafik ist für **170 × 92 mm** angelegt. Bei 170 mm Breite hat der Fließtext 9,25 pt, bei 140 mm noch 7,6 pt. Die Maße sind ein Gestaltungsvorschlag. Die Redaktion kann die Grafik proportional an den Satzspiegel anpassen.
- Das Heft-PDF enthält ausschließlich Vektorgrafik und eingebettete Schriften. Die SVG-Texte lassen sich mit der Schrift Open Sans bearbeiten. Für die Druckvorstufe liegen die Farben in RGB vor.
- Die große Schnittansicht auf dem A4-Blatt ist eine KI-generierte Illustration nach dem Projektfoto. Sie zeigt die Box mit ausgeblendeter Front. Die Heftgrafik kommt ohne diese Illustration aus. Beide Darstellungen sind schematisch und nicht maßstäblich.
- Für die Außenansicht eignet sich das [Originalfoto](../Paketbox.jpeg). Es zeigt die Zustellertür links und den Briefschlitz rechts.

## Zum Funktionsprinzip

Der [Türkontakt](../../paketbox.py) meldet das Schließen der Zustellertür. Auch eine leere Box durchläuft den Zyklus. Öffnet jemand die Tür während der [Wartezeit von standardmäßig 60 Sekunden](../../config.py) erneut, bricht die Steuerung den Countdown ab. Die Schlosssymbole zeigen die vorgesehene Stellung des Magnetbolzens. Die Software prüft das Einrasten nicht separat.

**Quetschgefahr.** Die Zeichnung zeigt den Normalbetrieb. Bleibt die Zustellertür 15 Minuten offen, kann die [Steuerung](../../handler.py) die Klappen auch bei offener Tür starten. Die Lichtschranke garantiert keinen Sofortstopp. Nicht in den Bewegungsbereich greifen. Vor Arbeiten an der Mechanik die Motorversorgung abschalten und gegen Wiedereinschalten sichern.
