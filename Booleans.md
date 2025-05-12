# Blogpost: Booleans in Python

- Booleans sind Wahrheitswerte, werden oft verwendet, um zu überprüfen, ob eine Bedingung WAHR oder FALSCH ist
- `True` oder `False`
- wichtig: Großschreibung am Anfang
- `True` wird vom Rechner als nummerische 1 abgespeichert
- `False` wird vom Rechner als nummerische 0 abgespeichert

Um zu überprüfen, um welchen Typ es sich handelt, kann man man sich diesen mit folgendem Code in Python (PyCharm) anzeigen lassen:

Hier wird gezeigt, dass es sich bei einer Prüfung (Ist 2 > 1?), um den Typ boolean handelt. 

```bash
print(type(2 > 1))

<class 'bool'>
```

Im folgendem Beispiel wird überprüft, ob die Zahl 2 > 1 ist: 

Als Ergebnis gibt Python True aus

```bash
print(2 > 1)

True
```

Um zu überprüfen, ob Werte gleich sind, muss man zwei "=" setzen. Also "==", da in Python mit einem "=" Werte einer Variable zugewiesen werden. 

Daher Merke: 

"=" Zuweisung von Variablen 
"==" logische Aussagen (Prüfung) 

```bash
print(2 == 1)

False
```

```bash
print(2 == 2)

True
```

# if-else-Bedingungen

- logische Prüfung

**if** Prüfung:
Body = Programm für Prüfung _True_

**elif** weitere Prüfung: 
Body

**else**
Body: Programm, wenn alles bisherigen Prüfungen _False_

Bei Python wird bei einer if Bedingung der nach dem Doppelpunkt stehende Code nur ausgeführt, wenn dieser eingerückt ist:

```bash

if streckeInKm < 3:
     print("Lauf doch zu Fuß!")
else:
     print("Nimm doch das Fahrrad!")

```

Man kann so viele if-Bedingungen vor dem else machen, wie man möchte:

```bash

if streckeinkm < 3:
      print("Laufe doch zu Fuß!")
elif streckeinkm == 3:
      print("Die Stecke ist lang, nimm die Laufschuhe")
else:
      print("Nimm das Auto!")

```





