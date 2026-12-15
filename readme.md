# THW Patch Monstranz

Ein OpenSCAD-Aufsteller für Morale Patches im THW-Zahnkranz – mit Standfuß, vorderer Acrylscheibe und wahlweise offener oder geschlossener Rückplatte.

**Noch im Teststadium und derzeit nicht zum Nachbauen geeignet.** Passungen, Klemmwirkung und Montage müssen erst praktisch erprobt werden.

Zum Namen, leicht gekürzt aus Wikipedia:

> Eine Monstranz (von lateinisch monstrare „zeigen“) ist ein kostbares, [...] Schaugerät (Ostensorium) mit einem Fensterbereich, in dem eine [...] Hostie („das Allerheiligste“) [...] zur Verehrung und Anbetung feierlich gezeigt wird.

Quelle: [„Monstranz“ – Wikipedia](https://de.wikipedia.org/wiki/Monstranz), gekürzter Auszug; Auslassungen mit `[...]` markiert. Text: Wikipedia-Autorinnen und -Autoren, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.de).

Hier wird stattdessen der Lieblingspatch feierlich präsentiert. 😉

Das Modell liegt vollständig in [patch_display.scad](patch_display.scad). `back_closed` schaltet die Rückplatte um; `part = "layout"` zeigt alle Druckteile einschließlich beider Rückplatten.

Geplant sind diese [FAAING-Acrylscheiben auf Amazon](https://www.amazon.de/dp/B0D28VV4VZ?th=1), mit **100 mm Durchmesser und 1 mm Stärke**. Je nach Rückplatte wird eine oder werden zwei Scheiben benötigt. Die tatsächlichen Maße vor dem Druck prüfen.

Die Zahnradkontur stammt aus [THW.svg auf Wikimedia Commons](https://commons.wikimedia.org/wiki/File:THW.svg) (Bundesanstalt Technisches Hilfswerk; dort als gemeinfreies amtliches Werk gekennzeichnet) und ist direkt in die SCAD-Datei eingebettet.
