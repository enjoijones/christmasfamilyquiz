# Weihnachtsquiz: Wie gut kennst du mich?

Ein kleines Weihnachtsquiz für die Familie. Multiple-Choice-Fragen über den Gastgeber, am Ende gibt es Punkte und einen Rang. Je mehr Punkte, desto größer darf der Geschenkwunsch sein.

## So funktioniert es

1. Die Spielerin oder der Spieler trägt den Namen ein und startet das Quiz.
2. Ab dem Start läuft ein Timer von 5 Minuten (`TIME_LIMIT_MS` im Skript). Ist die Zeit um, endet das Quiz automatisch, offene Fragen zählen als falsch.
3. Bei jeder Frage gibt es mehrere Antworten, bis zu fünf. Nach dem Antippen sieht man sofort, ob es richtig war, mit einem Kommentar dazu.
4. Am Ende zeigt die Seite Punktestand und Rang:

   | Punkte | Rang | Wunsch |
   |---|---|---|
   | 13–15 | Lieblingsmensch | frei, bis 50 € |
   | 10–12 | Gute Verwandtschaft | bis 40 € |
   | 7–9 | Solide Verwandtschaft | bis 25 € |
   | 0–6 | Entfernte Bekanntschaft | bis 5 €, der Gastgeber entscheidet |

5. Die Seite schickt das Ergebnis (Name, Punkte, Rang) automatisch an den Gastgeber. Danach schreibt die Spielerin oder der Spieler den Wunsch auf und tippt auf **Wunsch abschicken**. Der Gastgeber bekommt jeweils eine E-Mail. Die Familie sieht die Einsendungen anderer nicht.

## Technik

- Eine einzige Datei: `index.html`, ohne Build-Schritt und ohne Abhängigkeiten außer den Schriften von Google Fonts.
- Die Seite selbst speichert nichts. Ergebnisse und Wünsche gehen über [Web3Forms](https://web3forms.com) per E-Mail an den Gastgeber und sind dort im Dashboard abrufbar.
- Der Web3Forms-Zugangsschlüssel (`WEB3FORMS_KEY` im Skript) steht im Seitencode. Das ist so vorgesehen, er erlaubt nur das Einsenden und nicht das Lesen. Wer ihn kennt, könnte allerdings Spam schicken.
- Hell- und Dunkelmodus folgen den Geräteeinstellungen, der Schnee im Hintergrund ist bei reduzierter Bewegung aus.

## Fragen und Wunschgrenzen ändern

Alles steht oben im `<script>`-Block von `index.html`:

- `QUIZ` enthält die Fragen. Jede Frage hat den Text `q`, bis zu fünf Antworten in `a`, die Nummer der richtigen Antwort in `right` (0 ist die erste) und zwei Kommentare, `yes` und `no`.
- `TIERS` enthält die Ränge, die Mindestpunktzahl (`min`) und die Wunschgrenzen. Ändert sich die Zahl der Fragen, müssen die Mindestpunktzahlen von Hand angepasst werden.

## Veröffentlichen mit GitHub Pages

1. Repository auf **Public** stellen.
2. Unter **Settings → Pages** den Branch `main` und den Ordner `/ (root)` wählen und speichern.
3. Nach ein bis zwei Minuten ist die Seite unter `https://BENUTZERNAME.github.io/christmasfamilyquiz/` erreichbar.
