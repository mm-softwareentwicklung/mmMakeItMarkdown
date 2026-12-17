<p align="center">
  <img src="images/icon-512.png" width="128" height="128" alt="mmMakeItMarkdown-Icon">
</p>

<h1 align="center">mmMakeItMarkdown</h1>

<p align="center">
  Dokumente in Markdown umwandeln – ideal für Claude und andere KI-Assistenten.<br>
  <a href="../../releases/latest"><b>Download</b></a> · <a href="#english">English</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/de/hero-dark.png">
  <img src="images/de/hero-light.png" alt="mmMakeItMarkdown: Fenster mit umgewandelten Dateien und Pop-up in der Menüleiste">
</picture>

## Funktionen

- **Einfach ablegen:** Dateien oder ganze Ordner ins Fenster ziehen, aufs Symbol in der Menüleiste oder aufs App-Icon im Dock – oder „Datei wählen …“. Aus `Bericht.pdf` wird `Bericht.md`.
- **Viele Formate:** PDF, Word (`.docx`), PowerPoint (`.pptx`), Excel (`.xlsx`, `.xls`), Outlook-Mails (`.msg`), HTML, EPUB, CSV, Text und Jupyter-Notebooks.
- **Bilder inklusive:** Bilder aus Word und PowerPoint landen auf Wunsch als Dateien im Ordner `Bericht.files` und sind im Markdown verlinkt – jedes Bild nur einmal.
- **Wohin du willst:** neben dem Original (Standard), in „Downloads“ oder in einem eigenen Ordner. Nichts wird überschrieben – bei gleichem Namen heisst die Datei `Bericht (2).md`.
- **Aufräumen in einem Zug:** Mit „Original danach löschen“ kommt die Originaldatei nach erfolgreicher Umwandlung in den Papierkorb – von dort lässt sie sich zurückholen.
- **Fortschritt im Blick:** Balken je Datei und für den ganzen Stapel, am Ende ein Häkchen; jede fertige Datei lässt sich öffnen oder im Finder zeigen.
- **Lokal und kostenlos:** Die Umwandlung übernimmt [MarkItDown](https://github.com/microsoft/markitdown), Microsofts Open-Source-Werkzeug. Es läuft auf deinem Mac, keine Datei wird hochgeladen. Die App richtet es auf Wunsch mit einem Klick ein.
- **Start bei der Anmeldung**, wählbares Symbol in der Menüleiste, **Erscheinungsbild** Automatisch, Hell oder Dunkel.
- **Signiert und von Apple beglaubigt**, **automatische Updates** nach Bestätigung, **Deutsch und Englisch**, Liquid Glass ab macOS 26.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/de/window-dark.png">
    <img src="images/de/window-light.png" width="49%" alt="Fenster mit Ablagefeld">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/de/popover-dark.png">
    <img src="images/de/popover-light.png" width="49%" alt="Pop-up in der Menüleiste während der Umwandlung">
  </picture>
</p>

## Einstellungen

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/de/settings-convert-dark.png">
    <img src="images/de/settings-convert-light.png" width="49%" alt="Einstellungen – Umwandeln">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/de/settings-converter-dark.png">
    <img src="images/de/settings-converter-light.png" width="49%" alt="Einstellungen – Konverter">
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/de/settings-general-dark.png">
    <img src="images/de/settings-general-light.png" width="49%" alt="Einstellungen – Allgemein">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/de/about-dark.png">
    <img src="images/de/about-light.png" width="49%" alt="Info-Fenster">
  </picture>
</p>

## Download und Installation

1. Unter [Releases](../../releases/latest) die Datei `mmMakeItMarkdown-<Version>.dmg` herunterladen.
2. DMG öffnen und mmMakeItMarkdown in den Ordner „Programme“ ziehen.
3. mmMakeItMarkdown per Doppelklick öffnen – die App ist mit einem Apple-Entwicklerzertifikat signiert und von Apple beglaubigt (notarisiert), es erscheint keine Sicherheitsabfrage.
4. Beim ersten Start „Jetzt installieren“ klicken: Die App legt MarkItDown in einer eigenen Python-Umgebung an (etwa 100 MB, einmal Internet nötig). Ein schon installiertes MarkItDown (pipx, Homebrew, pip) findet sie selbst.

Danach aktualisiert sich mmMakeItMarkdown selbst: Die App sucht täglich nach neuen Versionen und installiert sie nach Bestätigung (Einstellungen › Allgemein › „Jetzt suchen …“).

## Bedienung

- **Fenster:** Dateien hineinziehen oder „Datei wählen …“. Solange das Fenster offen ist, steht die App im Dock.
- **Klick** auf das Symbol in der Menüleiste: Pop-up zum Ablegen oder Wählen, mit dem Fortschritt.
- **Dateien aufs Symbol ziehen:** wandelt sofort um.
- **Rechtsklick** auf das Symbol: „Datei umwandeln …“, „Fenster öffnen“, „Einstellungen“, „Beenden“.
- Im Finder: **„Öffnen mit › mmMakeItMarkdown“** oder aufs App-Icon ziehen.

## Voraussetzungen

- macOS 14 (Sonoma), macOS 15 (Sequoia) oder neuer, Mac mit Apple-Chip oder Intel
- Für MarkItDown ein Python ab 3.10 (z. B. von [python.org](https://www.python.org/downloads/macos/) oder mit Homebrew: `brew install python`)
- Alte Office-Formate (`.doc`, `.ppt`) bitte zuerst als `.docx` bzw. `.pptx` speichern; gescannte PDFs enthalten keinen Text.

---

## English

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/en/hero-dark.png">
  <img src="images/en/hero-light.png" alt="mmMakeItMarkdown: window with converted files and the popover in the menu bar">
</picture>

mmMakeItMarkdown turns documents into Markdown – ideal for Claude and other AI assistants.

- **Just drop them:** drag files or whole folders onto the window, the menu bar icon or the app’s Dock icon – or click “Choose File…”. `Report.pdf` becomes `Report.md`.
- **Many formats:** PDF, Word (`.docx`), PowerPoint (`.pptx`), Excel (`.xlsx`, `.xls`), Outlook mails (`.msg`), HTML, EPUB, CSV, text and Jupyter notebooks.
- **Pictures included:** pictures from Word and PowerPoint can go into a `Report.files` folder as files, linked in the Markdown – each picture only once.
- **Wherever you like:** next to the original (default), in Downloads or in a folder of your choice. Nothing is overwritten – if the name is taken, the file is called `Report (2).md`.
- **Tidy up in one go:** with “Delete original afterwards” the original goes to the Trash after a successful conversion – you can always put it back.
- **Progress at a glance:** a bar for each file and for the whole batch, a check mark at the end; open each finished file or show it in the Finder.
- **Local and free:** the conversion is done by [MarkItDown](https://github.com/microsoft/markitdown), Microsoft’s open-source tool. It runs on your Mac, no file is uploaded. The app can set it up with one click.
- **Launch at login**, menu bar icon of your choice, **appearance** Automatic, Light or Dark.
- **Signed and notarized by Apple**, **automatic updates** once you confirm, **English and German**, Liquid Glass on macOS 26 and later.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/en/window-done-dark.png">
    <img src="images/en/window-done-light.png" width="49%" alt="Window with converted files">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/en/popover-done-dark.png">
    <img src="images/en/popover-done-light.png" width="49%" alt="Popover after the conversion">
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/en/settings-convert-dark.png">
    <img src="images/en/settings-convert-light.png" width="49%" alt="Settings – Convert">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/en/settings-converter-dark.png">
    <img src="images/en/settings-converter-light.png" width="49%" alt="Settings – Converter">
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/en/settings-general-dark.png">
    <img src="images/en/settings-general-light.png" width="49%" alt="Settings – General">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/en/about-dark.png">
    <img src="images/en/about-light.png" width="49%" alt="About window">
  </picture>
</p>

### Download and installation

1. Download `mmMakeItMarkdown-<version>.dmg` from [Releases](../../releases/latest).
2. Open the disk image and drag mmMakeItMarkdown to the Applications folder.
3. Double-click mmMakeItMarkdown – the app is signed with an Apple developer certificate and notarized by Apple, so macOS opens it without any warning.
4. On first launch click “Install Now”: the app sets up MarkItDown in a Python environment of its own (about 100 MB, needs the internet once). An existing MarkItDown (pipx, Homebrew, pip) is found automatically.

After that mmMakeItMarkdown updates itself: it checks for new versions daily and installs them once you confirm (Settings › General › “Check Now…”).

### How to use it

- **Window:** drag files in or click “Choose File…”. While the window is open, the app shows in the Dock.
- **Click** the menu bar icon: popover to drop or choose files, with the progress.
- **Drop files on the icon:** converts them right away.
- **Right-click** the icon: “Convert File…”, “Open Window”, “Settings”, “Quit”.
- In the Finder: **“Open With › mmMakeItMarkdown”** or drop files on the app icon.

### Requirements

- macOS 14 (Sonoma), macOS 15 (Sequoia) or later, Mac with Apple silicon or Intel
- Python 3.10 or later for MarkItDown (e.g. from [python.org](https://www.python.org/downloads/macos/) or with Homebrew: `brew install python`)
- Please save old Office files (`.doc`, `.ppt`) as `.docx` or `.pptx` first; scanned PDFs contain no text.

---

© 2026 Matthias Müller – Softwareentwicklung · Alle Rechte vorbehalten / All rights reserved · [Lizenzbestimmungen / License terms](LICENSE.md) · [www.mm-softwareentwicklung.de](https://www.mm-softwareentwicklung.de)

Alle genannten Produkt- und Firmennamen sind Marken ihrer jeweiligen Inhaber.<br>
All product and company names mentioned are trademarks of their respective owners.
