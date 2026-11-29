# Exact Instructions Challenge  
## 1. Drei Missverständnisse aus dem Video  
### Missverständnis 1
### Missverständnis 2
### Missverständnis 3  

## 2. Transfer zum Study Buddy  
#### Ausgewählte Anforderung  
**SR-002 – Personalisierte Erinnerungen**  

> „Das System soll personalisierte Erinnerungen an Studierende versenden können.“

(Quelle: Mission 3, final-requirements REQ-003b)

In unserem Katalog steht SR-002 noch als Entwurf: Die Funktion selbst ist klar, die Details sind aber offen (05_Entscheidungen/entscheidungen.md, E-006). Genau diese offenen Details machen sie missverständlich.  

#### Wie könnte sie missverstanden werden?
Wie der Vater im Video würde ein Entwicklungsteam genau das umsetzen, was dasteht, und alle Lücken mit eigenen Annahmen füllen:
- **Wann wird erinnert?** Eine Stunde vorher, eine Woche vorher oder jeden Tag?
- **Woran wird erinnert?** An Abgabefristen, Prüfungstermine oder daran, sich wieder einzuloggen?
- **Über welchen Kanal?** Per E-Mail, als Push-Nachricht oder als Hinweis in der App?
- **Was heißt „personalisiert“?** Steht nur der Name in der Anrede, oder können Studierende Zeitpunkt und Häufigkeit selbst wählen?
- **Wie oft?** Bekommt man bei mehreren Abgaben gleichzeitig mehrere Nachrichten pro Tag?
- **Was heißt „versenden können“?** Ist die Anforderung schon erfüllt, wenn die Funktion existiert, aber nie automatisch eine Erinnerung verschickt?

Ein Team könnte zum Beispiel allen Studierenden jeden Morgen eine E-Mail mit „Hallo, du hast Abgaben!“ schicken und die Anforderung als erfüllt ansehen. Technisch korrekt, aber am Bedarf vorbei.

#### Verbesserte Version als User Story
> Als Studierende im berufsbegleitenden Fernstudium möchte ich vor meinen Abgabefristen erinnert werden und selbst festlegen können, wann und wie, damit ich keine Abgabe versäume, ohne zu viele Nachrichten zu bekommen.

**Akzeptanzkriterien** (Zielwerte sind Beispielwerte und mit den Studierenden abzustimmen):
1. Standardmäßig erhalten Studierende 72 Stunden und 24 Stunden vor jeder offenen Abgabefrist ihrer belegten Lehrveranstaltungen eine Erinnerung. *(klärt: Wann? Woran?)*
2. Studierende können den Zeitpunkt der Erinnerung (z. B. 1, 3 oder 7 Tage vorher) und den Kanal selbst wählen. *(klärt: Was heißt „personalisiert“? Über welchen Kanal?)*
3. Jede Erinnerung nennt die Lehrveranstaltung, den Titel der Abgabe sowie Fälligkeitsdatum und Uhrzeit. *(klärt: Was steht in der Erinnerung?)*
4. Für bereits abgegebene Aufgaben wird keine Erinnerung mehr versendet. *(klärt: Wie oft?)*
5. Erinnerungen können jederzeit deaktiviert werden.*(passt zu UR-008: Studierende entscheiden selbst über Benachrichtigungen)*
6. Wird eine Frist geändert, richtet sich die Erinnerung nach dem neuen Termin. *(klärt: Was passiert, wenn sich eine Frist ändert?)*
7. Erinnerungen werden automatisch versendet, ohne dass jemand sie manuell auslösen muss. *(klärt: Was heißt „versenden können“?)*

#### Kurzer Check nach INVEST
- **Independent** Die Story ist weitgehend eigenständig, braucht aber die Fristdaten aus der Übersicht (SR-011).
- **Negotiable:** Die Zielwerte (72 h / 24 h) sind Beispielwerte und noch mit den Studierenden abzustimmen.
- **Estimable:** Durch die Akzeptanzkriterien ist der Umfang klar genug, um den Aufwand zu schätzen.
- **Valuable:** Studierende versäumen weniger Abgaben.
- **Small:** Die Story betrifft nur Erinnerungen an Abgabefristen, nicht alle Benachrichtigungen.
- **Testable:** Jedes Akzeptanzkriterium lässt sich mit Ja oder Nein prüfen.

   
## 3. Reflexion
Die Übung hat gezeigt, dass eine Anweisung für die Person, die sie gibt, vielleicht selbstverständlich erscheint, von einer anderen Person aber ganz anders verstanden werden kann. Deshalb müssen Anforderungen so formuliert sein, dass eindeutig erkennbar ist, was das System tun soll, wann es etwas tun soll und welches Ergebnis erwartet wird. Auch beim Study Buddy ist das wichtig, damit das Entwicklungsteam nicht selbst entscheiden muss, wie eine Anforderung gemeint ist, sondern die gewünschte Funktion so umsetzen kann, wie sie tatsächlich gedacht ist.
