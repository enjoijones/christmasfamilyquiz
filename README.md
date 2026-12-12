# Weihnachtsquiz: Wie gut kennst du mich?

Ein kleines Weihnachtsquiz für die Familie. Acht Multiple-Choice-Fragen über den Gastgeber, am Ende gibt es Punkte und einen Rang. Je mehr Punkte, desto größer darf der Geschenkwunsch sein.

## So funktioniert es

1. Die Spielerin oder der Spieler trägt den Namen ein und startet das Quiz.
2. Bei jeder Frage gibt es vier Antworten. Nach dem Antippen sieht man sofort, ob es richtig war, mit einem Kommentar dazu.
3. Am Ende zeigt die Seite Punktestand und Rang:

   | Punkte | Rang | Wunsch |
   |---|---|---|
   | 7–8 | Lieblingsmensch | frei, bis 50 € |
   | 4–6 | Solide Verwandtschaft | bis 25 € |
   | 0–3 | Entfernte Bekanntschaft | bis 5 €, der Gastgeber entscheidet |

4. Die Spielerin oder der Spieler schreibt den Wunsch auf. Die Seite baut daraus eine fertige Nachricht mit Name, Punkten und Wunsch, die man kopiert und an den Gastgeber schickt.

## Technik

- Eine einzige Datei: `index.html`, ohne Build-Schritt und ohne Abhängigkeiten außer den Schriften von Google Fonts.
- Es wird nichts gespeichert und nichts an einen Server geschickt. Die Wünsche kommen nur über die kopierte Nachricht an.
- Hell- und Dunkelmodus folgen den Geräteeinstellungen, der Schnee im Hintergrund ist bei reduzierter Bewegung aus.

## Fragen und Wunschgrenzen ändern

Alles steht oben im `<script>`-Block von `index.html`:

- `QUIZ` enthält die Fragen. Jede Frage hat den Text `q`, vier Antworten in `a`, die Nummer der richtigen Antwort in `right` (0 ist die erste) und zwei Kommentare, `yes` und `no`.
- `TIERS` enthält die Ränge, die Mindestpunktzahl und die Wunschgrenzen.
- Die Anzahl der Fragen ist frei wählbar. Der Fortschrittsbalken ist aber auf acht Segmente ausgelegt, bei einer anderen Anzahl muss in der CSS-Regel `.progress` die Spaltenzahl angepasst werden. Außerdem steht „/ 8“ fest im Ergebnisbereich.

## Veröffentlichen mit GitHub Pages

1. Repository auf **Public** stellen.
2. Unter **Settings → Pages** den Branch `main` und den Ordner `/ (root)` wählen und speichern.
3. Nach ein bis zwei Minuten ist die Seite unter `https://BENUTZERNAME.github.io/christmasfamilyquiz/` erreichbar.
