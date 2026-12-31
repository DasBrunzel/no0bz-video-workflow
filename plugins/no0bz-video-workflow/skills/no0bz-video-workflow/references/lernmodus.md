# Lernmodus

Für Projekte, in denen der Nutzer einen neuen Ansatz testet. Der Skill lernt nicht von allein: Claude schreibt Versuche und Ergebnisse in `LERNLOG.md`, und was sich bewährt, kommt nach Freigabe in den Skill. Gilt für Musikvideo und Kurzfilm.

## Einschalten

- Neues Projekt: `projekt_anlegen.py <Ordner> "<Titel>" --lernmodus`, auch zusammen mit `--kurzfilm`.
- Laufendes Projekt: denselben Befehl mit dem Skript aus dem Skill auf den Ordner anwenden. Er ergänzt `LERNLOG.md`. Danach in `projekt.json` `"lernmodus": true` setzen.
- In die `CLAUDE.md` des Projekts gehört die Zeile „Lernmodus an: vor jedem Schritt `LERNLOG.md` lesen“.
- Ausschalten: `"lernmodus": false` und die Zeile entfernen. Das Lernlog bleibt.

## Am Anfang klären

1. Was ist die Idee, und was ist anders als im normalen Ablauf?
2. Woran erkennt der Nutzer, dass es klappt? Wann wird abgebrochen?
3. Welche Regeln des Skills bricht der Ansatz? Claude nennt sie, der Nutzer gibt jede einzeln frei. Sie kommen in die Tabelle „Gelockerte Regeln“.

**Nie gelockert werden:** nichts erfinden, nichts löschen, nichts veröffentlichen ohne Okay, keine privaten Daten in öffentliche Texte, der Nutzer rendert und gibt frei, Lizenzen und Erlaubnis für Stimmen und Songs klären.

Bei gelockerten Regeln nicht auf den alten Weg drängen. Ein bekanntes Risiko einmal nennen, dann den Versuch so gut wie möglich vorbereiten.

## Während der Arbeit

- **Vor jedem Schritt** Kurzstand und gelockerte Regeln lesen. Nichts vorschlagen, was unter „Klappt nicht“ steht. Hat sich etwas Wesentliches geändert (Modell, Einstellung), darf es ein neuer Versuch sein. Dann den Unterschied nennen.
- **Vor dem Versuch** eintragen, was erwartet wird. Hinterher passt sonst jede Erklärung.
- **Klein anfangen:** erst ein bis zwei Clips oder Bilder. Möglichst nur eine Sache ändern. Geht das nicht, alle Änderungen nennen, dann ist die Ursache unklar.
- **Nach dem Versuch** Ergebnis und Beleg eintragen, nach dem Urteil fragen und den Kurzstand anpassen. Ohne Urteil bleibt der Versuch „offen“. Claude trägt nie selbst ein Urteil ein.
- Messwerte und Beobachtungen aus Standbildern als solche kennzeichnen. Ton und Wirkung beurteilt der Nutzer.
- **Lag an:** Ansatz, Ablauf des Skills oder Modell und Technik trennen. Hakt nur der Ablauf, ist die Idee nicht gescheitert.
- **Gilt für:** im Zweifel nur die Art des eigenen Projekts eintragen.
- Einstellungsvergleiche mit gleichem Seed bleiben in `Drehbuch/PILOT.md`. Im Lernlog steht dazu nur Ergebnis und Verweis.

## Auswerten

Am Ende des Projekts, oder wenn der Nutzer es möchte, füllt Claude „Vorschläge für den Skill“. Auch was nicht klappt, ist eine Lehre.

| Sicherheit | Bedeutung | Im Skill |
|---|---|---|
| einmal beobachtet | ein Versuch | als Hinweis mit diesem Zusatz, nicht als Regel |
| mehrfach belegt | mindestens drei Versuche mit verschiedenen Shots, gleiches Urteil, kein Gegenbeispiel | als Regel möglich |
| widersprüchlich | Ergebnisse passen nicht zusammen | nicht übernehmen, im Lernlog offen lassen |

Zwei Versuche gelten noch als „einmal beobachtet“. Immer Modell und Fassung dazuschreiben, denn mit einem anderen Modell kann es anders sein.

**Wohin:**
- Gilt für beide → passende Phase in `SKILL.md`. Nur in einer Art getestet: Zusatz „im Kurzfilm belegt, im Musikvideo noch testen“ oder umgekehrt.
- Nur Kurzfilm → `references/kurzfilm.md`.
- Nur Musikvideo → `SKILL.md` mit dem Zusatz „nur Musikvideo“.

**Übernehmen:** Der Nutzer entscheidet über jede Zeile. Geändert wird im Repo des Skills, nicht in der installierten Kopie (ein Update überschreibt sie) und nicht in `_tools/` des Projekts. Ist das Repo nicht erreichbar, die freigegebenen Zeilen im Lernlog lassen und dem Nutzer sagen, dass sie noch in den Skill müssen. Keine Projektdaten, Namen oder Pfade mitnehmen. Widerspricht eine Lehre einer alten Regel, beide zeigen und den Nutzer wählen lassen.
