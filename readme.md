# THW Patch Monstranz

Ein OpenSCAD-Aufsteller für Morale Patches – wahlweise im THW-Zahnkranz oder im Stil eines US-Feuerwehr-Badges, mit Standfuß, vorderer Acrylscheibe und offener oder geschlossener Rückplatte.

**Noch im Teststadium und derzeit nicht zum Nachbauen geeignet.** Passungen, Klemmwirkung und Montage müssen erst praktisch erprobt werden.

![Explosionsansicht der THW Patch Monstranz mit offener Rückplatte, zwei Acrylscheiben und Beispielpatch](images/exploded.png)

Zum Namen, leicht gekürzt aus Wikipedia:

> Eine Monstranz (von lateinisch monstrare „zeigen“) ist ein kostbares [...] Schaugerät (Ostensorium) mit einem Fensterbereich, in dem eine [...] Hostie („das Allerheiligste“) [...] zur Verehrung und Anbetung feierlich gezeigt wird.

Quelle: [„Monstranz“ – Wikipedia](https://de.wikipedia.org/wiki/Monstranz), gekürzter Auszug; Auslassungen mit `[...]` markiert. Text: Wikipedia-Autorinnen und -Autoren, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.de).

Hier wird stattdessen der Lieblingspatch feierlich präsentiert. 😉

Das Modell liegt vollständig in [patch_display.scad](patch_display.scad). `back_closed` schaltet die Rückplatte um; `part = "layout"` zeigt alle Druckteile einschließlich beider Rückplatten.

Mit `frame_style = "thw"` bleibt es beim THW-Zahnrad. `frame_style = "fire"` wählt den roten, vierarmigen US-Feuerwehr-Badge-Rahmen. Die neue Außenkontur ist an die bereitgestellte Bildvorlage angelehnt, symmetrisch gemittelt und geglättet; im Zentrum bleibt das Patchfenster. Bei den Standardmaßen ist dieser Rahmen rund 208 mm breit. Rückplatten, Acrylscheiben und Schrauben sind für beide Versionen gleich. Den Fuß passend zum gewählten Rahmenstil exportieren, da seine Aufnahme der jeweiligen Kontur folgt. `layout` zeigt die Teile des gewählten Stils.

![US-Feuerwehr-Badge-Variante als OpenSCAD-Montageansicht](images/fire-assembly.png)

Geplant sind diese [FAAING-Acrylscheiben auf Amazon](https://www.amazon.de/dp/B0D28VV4VZ?th=1), mit **100 mm Durchmesser und 1 mm Stärke**. Je nach Rückplatte wird eine oder werden zwei Scheiben benötigt. Die tatsächlichen Maße vor dem Druck prüfen. Die Acrylaufnahmen haben jetzt **1,0 mm Durchmesserspiel** (`diameter_clearance`), da 0,5 mm im ersten Probedruck zu stramm saßen. Bei 100-mm-Scheiben beträgt der Aufnahmedurchmesser damit 101 mm.

Die Fußaufnahme hat **0,2 mm gesamtes Steckspiel** (`fit_clearance`, 0,1 mm pro Seite). Nach dem ersten Probedruck wurde es von 0,4 mm reduziert, um Wackeln zu verringern. Der Zapfen bleibt gleich; zum Testen genügt ein neuer Fuß.

Für beide Rückplatten werden **4 × M3 × 6 mm Zylinderkopfschrauben mit Innensechskant** (DIN 912 / ISO 4762, Kopf bis 6,4 mm) benötigt. Sie werden ohne Muttern direkt in die gedruckten 2,7-mm-Pilotlöcher geschraubt. Vorsichtig über Kreuz anziehen; bei geänderten Modelldicken die Schraubenlänge prüfen.

Die Zahnradkontur stammt aus [THW.svg auf Wikimedia Commons](https://commons.wikimedia.org/wiki/File:THW.svg) (Bundesanstalt Technisches Hilfswerk; dort als gemeinfreies amtliches Werk gekennzeichnet) und ist direkt in die SCAD-Datei eingebettet.

Modell und eigene Dokumentation: © 2026 [goerdy](https://github.com/goerdy), lizenziert unter **[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.de)** (Namensnennung – Weitergabe unter gleichen Bedingungen). Vollständiger Lizenztext: [LICENSE](LICENSE). Die oben genannten Quellenhinweise gelten weiterhin.
