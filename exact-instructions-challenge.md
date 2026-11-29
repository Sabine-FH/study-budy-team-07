# Exact Instructionsen Challenge  
## 1. Drei Missverständnisse aus dem Video:  
### Missverständnis 1
### Missverständnis 2
### Missverständnis 3  

## 2. Transfer zum Study Buddy  
### Ausgewählte Anforderung  
**SR-002 – Personalisierte Erinnerungen**  
> „Das System soll personalisierte Erinnerungen an Studierende versenden können.“
(Quelle: Mission 3, final-requirements REQ-003b)

In unserem Katalog steht SR-002 noch als Entwurf: Die Funktion selbst ist klar, die Details sind aber offen (05_Entscheidungen/entscheidungen.md, E-006). Genau diese offenen Details machen sie missverständlich.  

#### Wie könnte sie missverstanden werden?
Wie der Vater im Video würde ein Entwicklungsteam genau das umsetzen, was dasteht, und alle Lücken mit eigenen Annahmen füllen:
- **Wann wird erinnert?** Eine Stunde vorher, eine Woche vorher oder jeden Tag?
- **Woran wird erinnert?** An Abgabefristen, Prüfungstermine oder daran, sich wieder einzuloggen?
- **Über welchen Kanal?** Per E-Mail, als Push-Nachricht oder als Hinweis in der App?
- **Was heißt personalisiert?** Steht nur der Name in der Anrede, oder können Studierende Zeitpunkt und Häufigkeit selbst wählen?
- **Wie oft?** Bekommt man bei mehreren Abgaben gleichzeitig mehrere Nachrichten pro Tag?
- **Was heißt „versenden können“?** Ist die Anforderung schon erfüllt, wenn die Funktion existiert, aber nie automatisch eine Erinnerung verschickt?

Ein Team könnte zum Beispiel allen Studierenden jeden Morgen eine E-Mail mit  „Hallo, du hast Abgaben!“ schicken und die Anforderung als erfüllt ansehen. Technisch korrekt, aber am Bedarf vorbei.

## 3. Reflexion
Die Übung hat gezeigt, dass eine Anweisung für die Person, die sie gibt, vielleicht selbstverständlich erscheint, von einer anderen Person aber ganz anders verstanden werden kann. Deshalb müssen Anforderungen so formuliert sein, dass eindeutig erkennbar ist, was das System tun soll, wann es etwas tun soll und welches Ergebnis erwartet wird. Auch beim Study Buddy ist das wichtig, damit das Entwicklungsteam nicht selbst entscheiden muss, wie eine Anforderung gemeint ist, sondern die gewünschte Funktion so umsetzen kann, wie sie tatsächlich gedacht ist.
