# LaTeX-Buchsatz-Vorlage für Romane

Eine minimalistische, druckfertige **LaTeX-Vorlage** für Belletristik und Fantasy-Romane auf Basis von **KOMA-Script (`scrbook`)** und **LuaLaTeX**. 

Entwickelt für den Satz meiner eigenen Bücher unter [dornentreter.de](https://dornentreter.de) – für alle, die beim Selfpublishing Wert auf echte Buchtypografie legen, ohne auf teure Satzprogramme zurückgreifen zu müssen.

> **Direkt ansehen:** Eine fertig kompilierte Leseprobe mit dem aktuellen Satzbild findest du hier im Repository unter [`beispiel-ansicht.pdf`](beispiel-ansicht.pdf).

---

## Was die Vorlage mitbringt

* **Taschenbuch-Satzspiegel:** Konfiguriert für das handliche Buchformat **13 × 21 cm** mit angepasstem Bundsteg (`inner=1.7cm`) für saubere Lesbarkeit trotz Klebebindung.
* **Feintypografie:** Optischer Randausgleich und Zeichenexpansion über `microtype`, echte Anführungszeichen über `csquotes` sowie kontrollierte Umbruch-Regeln gegen Hurenkinder und Schusterjungen (`\widowpenalty`, `\clubpenalty`).
* **Kapitelanfänge & Szenentrenner:** Dekorative Initialen (`lettrine`), luftige Kapitelabstände und ein eigener Makro-Befehl (`\szene`) für ornamentale Szenenwechsel (`trenner.pdf` oder klassische Sternchen).
* **Kompletter Buchaufbau:** Inklusive Schmutztitel, Haupttitel, Impressumsseite und Widmung.
* **Optionales Linienraster:** Auskommentierte TikZ-Hilfslinien in der Präambel zur visuellen Prüfung der Registerhaltigkeit.

---

## Dateiaufbau

```text
latex-buchsatz/
├── main.tex               # Hauptdatei mit Seitenlayout, Schriften & Buchstruktur
├── kapitel1.tex           # Beispielkapitel als Leseprobe und Demo-Text
├── trenner.pdf            # Vektorgrafik für ornamentale Szenentrenner
├── beispiel-ansicht.pdf   # Fertig kompiliertes PDF zur direkten Vorschau
├── LICENSE                # MIT-Lizenz für den LaTeX-Quellcode
└── README.md              # Diese Anleitung
``` 

---

## Voraussetzungen & Schnellstart

### Was du brauchst
* Eine aktuelle TeX-Distribution (z. B. **TeX Live** oder **MiKTeX**) oder einen Online-Editor wie **Overleaf**
* Als Compiler muss zwingend **LuaLaTeX** ausgewählt werden (für moderne OpenType-Schriften und saubere Silbentrennung)

### So nutzt du das Template
1. Lade das Repository als ZIP herunter (**Code → Download ZIP**) oder klone es lokal über das Terminal mit `git clone https://github.com/dornentreter/latex-buchsatz.git`.
2. Öffne die `main.tex` in deinem LaTeX-Editor (z. B. TeXstudio, VS Code oder Overleaf).
3. Stelle sicher, dass in den Editor-Einstellungen **LuaLaTeX** als Standard-Compiler hinterlegt ist.
4. Kompiliere die `main.tex` – fertig.

### Eigene Schriften anpassen
Standardmäßig nutzt die Vorlage frei verfügbare Schriften (`Caladea` für den Fließtext und `TeX Gyre Bonum` für Überschriften), damit das Dokument auf jedem System sofort fehlerfrei durchläuft. Eigene `.otf`- oder `.ttf`-Schriftarten kannst du in der `main.tex` über `fontspec` direkt austauschen.

---

## Lizenz & Urheberrecht

* **LaTeX-Vorlage (`main.tex`):** Steht unter der [MIT-Lizenz](LICENSE) und darf frei für eigene (auch kommerzielle) Buchprojekte genutzt, angepasst und weitergegeben werden.
* **Beispielkapitel, Grafik & Vorschau-PDF (`kapitel1.tex`, `trenner.pdf`, `beispiel-ansicht.pdf`):** © 2026 A. M. Dornentreter. Alle Rechte vorbehalten. Der enthaltene Textauszug aus *Die Sache mit der verdammten Palundra* sowie das Szenentrenner-Ornament dienen ausschließlich als Leseprobe und zur Demonstration des Satzbildes. Eine Vervielfältigung, Verbreitung oder anderweitige Nutzung außerhalb dieses Templates ist ohne ausdrückliche Zustimmung nicht gestattet.

---

## Über das Projekt

Geschrieben, gesetzt und illustriert von **A. M. Dornentreter**.  
Mehr zu meinen Büchern, Weltkarten und Schreibprozessen findest du auf [dornentreter.de](https://dornentreter.de) oder auf TikTok unter [@dornenwerkstatt](https://www.tiktok.com/@dornenwerkstatt).
