# RockBot

![Der RockBot: sechs orange Räder, weißes Rocker-Bogie-Fahrwerk, schwarzer Rahmen](docs/rockbot.webp)

Unser RMRC-Roboter von Ende 2025 bis März 2026. Stefan und Anton haben ihn im Rahmen ihres W-Seminars gebaut, mit einem Rocker-Bogie-Fahrwerk wie bei einem Marsrover.

Er ist außer Dienst. Der Nachfolger ist der LümmelBot.

## Was hier drin liegt

| Ordner | Inhalt |
|---|---|
| `cad/rocker-bogie/` | Das Fahrwerk in Solid Edge. Zum Öffnen `Fahrwerk.asm` nehmen. |
| `hersteller/faulhaber/` | CAD-Modelle und Datenblätter von Faulhaber zum Motor (2232U SR) und zum Getriebe (22GPT) |
| `docs/` | Foto |
| `BOM.md`, `BOM.csv` | Stückliste mit Preisen und Links |

Die wichtigsten Teile:

- `Rocker.par`, `Bogie.par`, `Rocker Arm.par`: die Schwingen (Rocker auch für die andere Seite)
- `Getriebemotor + Rad.asm`: ein komplettes Rad mit Antrieb
- `Motorhalterung ….par`: oben und unten, kurz und lang, dazu eine Schablone
- `Rad.par`, `Radadapter.par`, `Radadapter Mutter.par`

Die Dateien in `cad/rocker-bogie/` bitte zusammen lassen und nicht umbenennen, sonst findet die Baugruppe ihre Teile nicht mehr.

Was alles verbaut ist, steht in der [Stückliste](BOM.md). Code und Schaltplan gibt es hier nicht.

Die Elektronik hat uns [EduArt Robotik](https://www.eduart-robotik.com) gesponsert, die Motoren hat uns Herr May von EduArt kostenlos über eine Sammelbestellung bei Faulhaber besorgt.

## Wie es in Köln lief

Zur RoboCup German Open 2026 hatten wir im Grunde nur diese CAD-Dateien. Stefan konnte nicht mitkommen, er hatte Abitur.

Zwei Tage haben wir nur gebaut, am dritten ist er gefahren und im Wettbewerb angetreten. Auf dem Parcours war dann schnell klar: Er ist viel zu breit, und die Halterungen von Differential und Rädern brechen ständig.

## Falls du auch ein Rocker-Bogie bauen willst

- Miss zuerst nach, wie breit dein Roboter sein darf.
- Plan die Halterungen stabiler, als du denkst.
- Unterschätz nicht, wie kompliziert das Fahrwerk ist. Wir haben es danach aufgegeben, andere Teams in Köln auch.
