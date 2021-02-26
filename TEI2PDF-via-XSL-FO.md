## 1. Export des Gesamtwerks als PDF

- Klappt mit XSL-FO von Cindy (ausprobiert mit W0015, W0004 mit jeweils lokal installierem Oxygen v21) 

AUFGABE: 
- Integration von "marginal notes": 
>  Anchor: `<ref type="note-anchor"></ref>`
>  Note: `<note anchored="true"><p>¶ Cap. fi. de constitutionibus.</p></note>`

DONE: 
- Ausprobiert mit `<fo:static-content flow-name="xsl-region-end">`, der im XSL-FO für den rechten Rand verantwortlich ist. 

PROBLEME: 
1. `<fo:page-sequence>` erlaubt nur ein `<fo:flow>`-Element, welches bereits von `flow-name="xsl-region-body"` besetzt ist [^1]. D.h. `"xsl-region-end"` muss `<fo:static-content>`benutzen, und in dem Fall werden die Inhalte NICHT auf die nächste Seite übertragen, sondern einfach abgebrochen. _Work-around (?):_ alternativ kann nur `flow-name="xsl-region-body"` benutzt werden, aber mit zwei Spalten: eine für den Text, eine für die marginal notes.
 
2. Die Einschränkung der marginal notes nur auf die, die jeweils auf einer _gedruckten_ Seite sind, findet nicht statt. Die Seiten werden "on-the fly" generiert, daher wissen wir im Voraus nicht welche marginal notes zu welcher Seite gehören. _Work-around (?):_ das zweistufige Verfahren - im ersten Schritt wird ein FO-file mit leehrem `<region-end>` bzw. leehren zweiten Spalte erstellt. Im zweiten Schritt wird aus diesem File die Information über marginal notes genommen (eine gedruckte Seite entspricht einer `<fo:page-sequence>`) und damit `<region-end>`/ zweite Spalte gefüllt.

3. Eine andere Lösung wäre das`<fo:float>`-Konzept mit Anpassung der marginal notes an Text. Es wird von kommerziellen FO Prozessoren (zB. RenderX XERP) unterstützt, nicht aber von standard Apache FOP. 

TO DO: 
1. Anchoring der marginal notes (über `<fo:basic-link>`?).
2. Zwei-Spalten Lösung untersuchen.
3. Ausgabe als FO. Zweistufiges Verfahren untersuchen. 

DONE: 
2. Zwei-Spalten Lösung :erste Versuche. Die Verteilung war erfolgreich.

PROBLEM: Der Text und die Noten doppeln sich. Der Prozessor erkennt zwei ID und gibt einen xslt File aus. Die Kombination von Templates überprüfen. 


## 2 Export von Werk-Teilen 

#### Option 1: Export von diplomatischen Seiten (wie im Original-Manuscript), markiert im gesamt-XML durch `<pb>`.  

DONE: none
 

PROBLEME: 
- `<pb>`-Elemente sind auf verschiedenen Ebene positioniert: mal innerhalb von `<head>` (z.B. `<pb facs="facs:W0015-0001" n="[2]" xml:id="W0015-00-0001-pb-03e9"/>`), mal in `<item>` (z.B. `<pb facs="facs:W0015-0012" n="[13]" xml:id="W0015-00-0012-pb-03f4"/>`), mal in `<p>`. 

#### Option 2: Export aus vorgefertigten XML Text-Fragementen, die auf der Webseite generiert werden: 

DONE:
- Klappt mit angepassten XSL-FO von Cindy.

PROBLEME: 

- Überschriften sind in XML-Schnipsel abwesend und werden nicht ausgegeben falls `<head>`nicht innerhalb von `<p>` oder `<list>` ist.


[^1]: "The <fo:flow> element determines where the running text shall be inserted. Each <fo:page-sequence> element may only contain one <fo:flow> element. This element has to be put after all <fo:static-content> elements within <fo:page-sequence>." [data2type Manual](https://www.data2type.de/en/xml-xslt-xslfo/xsl-fo/xsl-fo-introduction/page-layout/)
