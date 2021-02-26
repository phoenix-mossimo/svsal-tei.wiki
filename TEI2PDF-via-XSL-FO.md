## Aufgabe 1: Export des Gesamtwerks als PDF

DONE: 
- Klappt mit XSL-FO von Cindy (Ausprobiert mit W0015, W0004 in jeweils lokal installieren Oxygen V21 Instanzen) 

AUFGABE: 
- Integration von "marginal notes": 
>  Anchor: `<ref type="note-anchor"></ref>`
>  Note: `<note anchored="true"><p>¶ Cap. fi. de constitutionibus.</p></note>`

- Lösungsvorschläge: 
1. Dafür kann `<fo:static-content flow-name="xsl-region-end">` benutzt werden, der im XSL-FO für den rechten Rand verantwortlich ist. 

- Probleme: 
1. `<fo:page-sequence>` erlaubt nur ein `<fo:flow>`-Element, welches bereits von `flow-name="xsl-region-body"` besetzt ist [^1]. Wenn wir `<fo:static-content>`benutzen, wird der Inhalt NICHT auf die nächste Seite übertragen, sondern, falls er auf der laufende Seite nicht passt, wird abgebrochen. 
2. Einschränkung der marginal notes nur auf die, die jeweils auf einer Seite sind, ist schwierig. Das Konzept der "gedruckten Seite" existiert in Salamanca-XML nicht (diplomatische Seiten werden mit `<pb>` markiert), die Seiten werden "on-the fly" generiert.

TO DO: 
1. Anchoring der marginal notes.

## Aufgabe 2: Export von Werk-Teilen 

#### Option 1: Export von diplomatischen Seiten (wie im Original-Manuscript), markiert im gesamt-XML durch `<pb>`.  

DONE: 
- None 

Probleme: 
- `<pb>`-Elemente sind auf verschiedenen Ebene posizioniert: mal innerhalb von `<head>` (z.B. `<pb facs="facs:W0015-0001" n="[2]" xml:id="W0015-00-0001-pb-03e9"/>`), mal in `<item>` (z.B. `<pb facs="facs:W0015-0012" n="[13]" xml:id="W0015-00-0012-pb-03f4"/>`), mal in `<p>`. Das verhindert das einfache Export von Text.   

#### Option 2: Export aus vorgefertigten XML Text-Fragementen, die auf der Webseite generiert werden: 

Probleme: 

- Überschriften sind in XML-Schnipsel abwesend und werden nicht ausgegeben falls `<head>`nicht innerhalb von `<p>` oder `<list>`.


[^1]: "The <fo:flow> element determines where the running text shall be inserted. Each <fo:page-sequence> element may only contain one <fo:flow> element. This element has to be put after all <fo:static-content> elements within <fo:page-sequence>." [data2type Manual](https://www.data2type.de/en/xml-xslt-xslfo/xsl-fo/xsl-fo-introduction/page-layout/)
