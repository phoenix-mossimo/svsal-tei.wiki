## Aufgabe 1: Export vom Gesamtwerk 

- Klappt mit XSL von Cindy (W0015) 
- Aufgabe: Integration von "marginal notes" `<note @place="margin">`

## Aufgabe 2: Export von Werk-Teilen 

#### Option 1: Export von diplomatischen Seiten (wie im Original-Manuscript), markiert im gesamt-XML durch `<pb>`.  

Probleme: 
- `<pb>`-Elemente sind auf verschiedenen Ebene posizioniert: mal innerhalb von `<head>` (z.B. `<pb facs="facs:W0015-0001" n="[2]" xml:id="W0015-00-0001-pb-03e9"/>`), mal in `<item>` (z.B. `<pb facs="facs:W0015-0012" n="[13]" xml:id="W0015-00-0012-pb-03f4"/>`), mal in `<p>`.    

#### Option 2: Export aus vorgefertigten XML Text-Fragementen, die auf der Webseite generiert werden: 

Probleme: 

- Überschriften sind in XML-Schnipsel abwesend und werden nicht ausgegeben falls `<head>`nicht innerhalb von `<p>` oder `<list>`.
