# Allgemein 

Listen gehören zu den **Komplexe Datentypen**, sie dienen zur Zusammenfassung von Daten verschiedener Datentypen. 

Weitere komplexe Datentypen sind zum Beispiel Tupel und Dictionaries.


**Listen** sind angegeben als `list` in eckigen Klammern **[ ]**.
**Geordnete & veränderbare** Sammlung von Daten. 

Listen sind veränderbar, das heißt man kann Objekte hinzufügen, entfernen und ändern.

Sie werden wie Variablen erstellt:


`leere_liste = [ ]`

`einkaufszettel = ["Banane" , " Weintrauben" , "Mohrrüben"] `


Wie im Beispiel **einkaufszettel** oben zu sehen, kann man in einer Liste mehrere Elemente speichern. 

im Beispiel ist nur der Datentyp `string` vorhanden, es könnte aber auch ein `int` oder `float` sein.

Man kann sich mit der Funktion `print` die gesamte Liste in der Konsole ausgeben lassen, oder mit Hilfe des Index eine bestimmte Position der Liste. 

```bash

einkaufszettel = ["Banane" , " Weintrauben" , "Mohrrüben"] 
print(einkaufszettel[2])

```
Damit würde die Konsole das `string` Element Mohrrüben ausgeben, da diese das dritte Element ist. 
ACHTUNG: Bei Python fängt man immer bei "0" an zu zählen. 

String-Funktionalitäten (Indexing, Slicing) sind auch auf Listeneinträge anwendbar. 

# Funktionen für Listen

Es gibt in Python verschiedene Funktionen für Listen, um diese zu bearbeiten. 

Zum Beipsiel gibt es die funktion `f.append(...)`, mit Hilfe welcher man eine Liste erweitern kann. 

Dies macht man, indem man den Listennamen erneut aufschreibt und am Ende mit einem "." ergänzt, dann kann man sich eine Listenfunktion aussuchen. 

```bash

einkaufszettel = ["Banane" , "Wassereis"]
einkaufszettel.append("Nüsse") 

```

# Weitere Funktionen für Listen sind 

`f.insert(_;...)`
Mit dieser Funktion kann man einen Wert an einer bestimmten Stelle in der Liste ergänzen

```bash

einkaufsliste.insert(0, "Schuhe")

In diesem Beispiel würden die Schuhe an der ersten Stelle der Liste eingefügt. 

```

`f.remove(...)`
Mit dieser Funktion kann man einen bestimmten Wert aus der Liste löschen. 

```bash

einkaufsliste.remove("Nüsse")

In diesem Beispiel würde man den Wert "Nüsse" aus der Liste löschen

```

`f.pop()` 
Mit dieser Funktion wird immer das letzte Element aus einer Liste gelöscht


`del f[_]` Löscht den angegebenen Wert aus der Liste


`len(f)` Beispiel: hier wird die Länge der Liste ausgegeben, um zum Beispiel herausfinden zu können, wie viele Kunden man schon in einer Liste hat

```bash

print(len(einkaufszettel))

```

`min(f)` 
Gibt das kleinste Element einer Liste aus


`max(f)`
Gibt das größte Element einer Liste aus


# Verschachtelte Listen

Listen sind verschachtelbar, `liste1[..., ..., liste2[..., ...]]`

In diesem Fall zählt die Liste2 als ein Element in Liste1. 
Wenn in diesem Beispiel der dritte Wert der Liste ausgegeben werden soll, dann würde das wie folgt aussehen. 

```bash

einkaufszettel = ["Banane" , "Möhren" , ["Schokolade", "Gummibären"]]
print(einkaufszettel[2])

# Ausgabe: [Schokolade, Gummibären]

# Möchte man nur einen Wert der zweiten Liste ausgegeben haben, kann man das wie folgt machen: 

einkaufszettel = ["Banane" , "Möhren" , ["Schokolade", "Gummibären"]]
print(einkaufszettel[2][0])

# Ausgabe: Schokolade

# Dabei wird die slice Methode angewendet, wenn man diese mehrfach hintereinander anwendet, wie im zweiten Beispiel, dann wird immer das nächst kleinere Element zerlegt. 
# Also: Liste -> einzelner String, für mehr Infos schaue unter slice nach. 

``` 





