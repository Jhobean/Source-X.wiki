# De:Intrinsic Functions

{{Languages|Intrinsic_Functions}}

Intrinsic Funktionen sind spezielle Funktionen, die nur innerhalb von "evals", wie bspw. [EVAL](EVAL.md), [FEVAL](FEVAL.md), [FVAL](FVAL.md) und [HVAL](HVAL.md) benutzt werden können. Manche der eingebauten Funktionen sind sehr speziell und können automatisch übergebene Paramater automatisch evaluieren, wie bspw [IF](IF.md) und [WHILE](WHILE.md), wodurch in solchen Fällen Intrinsics nicht innerhalb eines "evals" benutzt werden müssen.


Anders als die normale Syntax für Funktionen (&lt;FUNCTION args&gt;), ist die Syntax bei der Verwendung eines Intrinsics:


<tt>FUNCTION(*args*)<br /></tt>


Folgende Tabelle listet alle in Sphereserver verfügbaren Instricfunktionen auf:

{| border="1" cellspacing="4" cellpadding="4"
| **Name** || **Description**
|-
| [COS](COS.md)(*value*) || Berechnet den Kosinus von *value*.
|-
| [ID](ID.md)(*defname*) || Berechnet die ID eines *defname*s.
|-
| [ISOBSCENE](ISOBSCENE.md)(*text*) || Liefert 1, wenn der *text* Wörter aus der OBSCENE-Liste enthält (siehe [Kapitel 2](De:Chapter_2.md)).
|-
| [ISNUMERIC](ISNUMERIC.md)(*value*) || Liefert 1, wenn *value* eine Zahl ist.
|-
| [LOGARITHM](LOGARITHM.md)(*value*) || Liefert den Logarithmus von *value* zur Basis 10.
|-
| [LOGARITHM](LOGARITHM.md)(*value*, *base*) || Liefert den Logarithmus von *value* zur Basis *base*. Für die Basis kann "e", "pi" oder ein beliebiger Zahlenwert angegeben werden.
|-
| [NAPIERPOW](NAPIERPOW.md)(*value*) || Liefert e (2.7182818) hoch *value*.
|-
| [QVAL](QVAL.md)(*a, b, kleiner_als, gleich, größer_als*) || Liefert *kleiner_als*, wenn *a* kleiner als *b*, *gleich* wenn *a* gleich *b* und *größer_als* wenn *a* größer als *b* ist.
|-
| [RAND](RAND.md)(*value*) || Liefert eine Zufallszahl zwischen 0 und *value* - 1.
|-
| [RAND](RAND.md)(*min, max*) || Liefert eine Zufallszahl zwischen *min* und *max*.
|-
| [RANDBELL](RANDBELL.md)(*value, variance*) || Berechnet eine Zufallszahl basierend auf einer Glockenkurve (siehe: [http://de.wikipedia.org/wiki/Normalverteilung Normalverteilung]).
|-
| [SIN](SIN.md)(*value*) || Liefert den Sinus von *value*.
|-
| [STRCMP](STRCMP.md)(*string1, string2*) || Vergleicht *string1* mit *string2* und liefert das Ergebnis. Unterscheidet zwischen Groß- und Kleinschreibung. (<= 1 = *string1* kleiner als *string2*, 0 = *string1* gleich *string2*, >= 1 = *string1* größer als *string2*)
|-
| [STRCMPI](STRCMPI.md)(*string1, string2*) || Vergleicht *string1* mit *string2* und liefert das Ergebnis. Unterscheidet nicht zwischen Groß- und Kleinschreibung. (<= 1 = *string1* kleiner als *string2*, 0 = *string1* gleich *string2*, >= 1 = *string1* größer als *string2*)
|-
| [STRINDEXOF](STRINDEXOF.md)(*text, search, n*) || Liefert den Index  von eines ersten Auftreten von *search* innerhalb von *text*, beginnend beim *n*ten Buchstaben. (0 ist der erste Buchstabe)
|-
| [STRLEN](STRLEN.md)(*text*) || Liefert die Länge von *text*.
|-
| [STRMATCH](STRMATCH.md)(*pattern, text*) || Liefert 1, wenn *text* zum angegebenen Wildcard *pattern* passt.
|-
| [STRREGEX](STRREGEX.md)(*pattern, text*) || Liefert 1, wenn 1 if *text* zum angegebenen regulären Ausdruck *pattern* passt.
|-
| [SQRT](SQRT.md)(*value*) || Liefert die Quadratwurzel von *value*.
|-
| [TAN](TAN.md)(*value*) || Liefert den Tangens von *value*.
|}


[Category: Reference Compendium](Category:_Reference_Compendium.md)
[Category: Scripts](Category:_Scripts.md)