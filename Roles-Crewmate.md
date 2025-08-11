## Detective (Detektiv)

Der Detektiv ist ein Crewmitglied, das die Kreideumrisse der kürzlich Verstorbenen untersuchen kann.
Sobald er sie untersucht hat, kann der Detektiv Spieler inspizieren, um den Mörder des Opfers zu finden.
Mörder leuchten rot, Unschuldige grün.
Beim nächsten Meeting erhält der Detektiv einen Bericht über jede Leiche oder jeden Kreideumriss, den er untersucht hat.

| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Detektiv | Die prozentuale Wahrscheinlichkeit, dass der Detektiv erscheint | Prozentsatz | 50% |
| Untersuchen/Inspizieren Abklingzeit | Die Abklingzeit der Untersuchen/Inspizieren-Fähigkeit des Detektivs | Zeit | 10s |
| Kreideumriss untersuchen Dauer | Die Zeit, die Sie neben dem Kreideumriss bleiben müssen, um ihn zu untersuchen | Zeit | 1s |
| Berichte anzeigen | Ob der Detektiv Informationen erhalten soll, wenn er eine Leiche meldet | Umschalten | True |
| Zeit Berichte werden Rolle haben | Wenn eine Leiche kürzer als diese Zeit tot war, enthält der Bericht des Detektivs die Rolle des Mörders | Zeit | 15s |
| Zeit Berichte werden Fraktion haben | Wenn eine Leiche kürzer als diese Zeit tot war, enthält der Bericht des Detektivs die Fraktion des Mörders | Zeit | 30s |


## Investigator (Ermittler)

Der Ermittler ist ein Crewmitglied, das die Fußabdrücke von Spielern sehen kann.
Jeder Fußabdruck verschwindet nach einer bestimmten Zeit.
Der Ermittler kann die Überwachungskameras von überall auf der Karte aus ansehen.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Ermittler | Die prozentuale Wahrscheinlichkeit, dass der Ermittler erscheint | Prozentsatz | 50% |
| Fußabdruckgröße | Die Größe des Fußabdrucks | Zahl | 1 |
| Fußabdruckintervall | Das Zeitintervall zwischen Fußabdrücken | Zeit | 0.25s |
| Fußabdruckdauer | Die Zeit, die der Fußabdruck auf dem Boden bleibt | Zeit | 10s |
| Anonymer Fußabdruck | Wenn aktiviert, sind alle Fußabdrücke grau anstelle der Spielerfarben | Umschalten | False |
| Fußabdruck-Lüftungsschacht sichtbar | Ob Fußabdrücke in der Nähe von Lüftungsschächten angezeigt werden | Umschalten | False |
| Kamera-Ladungen | Die Anzahl der Male, die der Ermittler Kameras ansehen kann | Zahl | 4 |
| Kamera-Dauer | Die Dauer einer Kameraladung | Zeit | 10s |


## Mystiker (Mystic)

Der Mystiker ist ein Crewmitglied, das eine Benachrichtigung erhält, wenn jemand gestorben ist.
Zusätzlich erhält der Mystiker kurzzeitig einen Pfeil, der in die Richtung der Leiche zeigt.
Der Mystiker kann mit der Fähigkeit "Gedankenblick" auch sehen, was andere Spieler aus ihrer Perspektive tun.

| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Mystiker | Die prozentuale Wahrscheinlichkeit, dass der Mystiker erscheint | Prozentsatz | 50% |
| Gedankenblick Abklingzeit | Die Abklingzeit der Gedankenblick-Fähigkeit des Mystikers | Zeit | 25s |
| Gedankenblick Dauer | Die Dauer der Gedankenblick-Fähigkeit des Mystikers | Zeit | 10s |
| Pfeildauer | Die Dauer der Pfeile, die auf die Leichen zeigen | Zeit | 1s |


## Priest (Priester)

Der Priester ist ein Crewmitglied, das die Allianz anderer Spieler enthüllen kann.
Je nach den Einstellungen kann der Priester herausfinden, ob eine Rolle gut oder böse ist.
Der Name eines Spielers ändert seine Farbe in die Farbe seines Teams.
Der Priester hat auch die Fähigkeit "Heiligen", die einen Bereich schafft, in dem keine Interaktion stattfinden kann.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Priester | Die prozentuale Wahrscheinlichkeit, dass der Priester erscheint | Prozentsatz | 50% |
| Beichten Abklingzeit | Die Abklingzeit der Beichten-Taste des Priesters | Zeit | 25s |
| Crewmate-Killing-Rollen zeigen als Böse | Crewmate-Killing-Rollen werden als Rot angezeigt | Umschalten | False |
| Neutral-Gut-Rollen zeigen als Böse | Neutral-Gut-Rollen werden als Rot angezeigt | Umschalten | False |
| Neutral-Böse-Rollen zeigen als Böse | Neutral-Böse-Rollen werden als Rot angezeigt | Umschalten | False |
| Neutral-Töten-Rollen zeigen als Böse | Neutral-Töten-Rollen werden als Rot angezeigt | Umschalten | False |
| Verräter tauscht Farben nicht | Der Verräter behält seine ursprüngliche Farbe | Umschalten | False |
| Heiligen Abklingzeit | Die Abklingzeit der Heiligen-Fähigkeit des Priesters | Zeit | 25s |
| Heiligen-Ladungen | Die Anzahl der Male, die Sie den Boden heiligen können | Zahl | 5 |
| Heiligen-Radius | Die Größe des Heiligen-Bereichs | Faktor | 1x |


## Snitch (Petze)

Die Petze ist ein Crewmitglied, das Pfeile erhält, die auf die Impostoren zeigen, sobald alle ihre Aufgaben erledigt sind.
Die Namen der Impostoren werden auf ihrem Bildschirm ebenfalls rot angezeigt.
Je nach den Spieleinstellungen weiß die Petze möglicherweise erst, wer sie sind, wenn sie nur noch eine Aufgabe hat.
Wenn sie jedoch nur noch eine einzige Aufgabe hat, erhalten die Impostoren einen Pfeil, der auf die Petze zeigt.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Petze | Die prozentuale Wahrscheinlichkeit, dass die Petze erscheint | Prozentsatz | 50% |
| Petze sieht neutrale Rollen | Ob die Petze auch neutrale Rollen enthüllt | Umschalten | False |
| Verbleibende Aufgaben bei Enthüllung | Die Anzahl der verbleibenden Aufgaben, wenn die Petze den Impostoren enthüllt wird | Zahl | 1 |
| Petze sieht Impostoren in Meetings | Ob die Petze die Namen der Impostoren in Meetings rot sieht | Umschalten | True |
| Petze sieht Verräter | Ob die Petze den Verräter sieht | Umschalten | True |


## Spy (Spion)

Der Spion ist ein Crewmitglied, das Informationen von Spielern enthüllen kann, indem er Wanzen an ihnen anbringt.
Informationen wie Interaktionen, Wiederbelebungen, erfolgreiche und fehlgeschlagene Angriffe, Vergeltungen und Statuseffekte.
Der Spion kann auch mehr Informationen erhalten, wenn er sich am Admin-Tisch befindet, und kann den Admin-Tisch von überall auf der Karte öffnen.
Am Admin-Tisch kann der Spion die Farben jeder Person auf der Karte sehen.
Der Spion kann auch lüften.

| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Spion | Die prozentuale Wahrscheinlichkeit, dass der Spion erscheint | Prozentsatz | 50% |
| Wanze anbringen Abklingzeit | Die Abklingzeit der Wanzen-Fähigkeit des Spions | Zeit | 30s |
| Spion-Lüftungsschacht | Spion kann lüften | Umschalten | True |


## Trapper (Fallensteller)

Der Fallensteller ist ein Crewmitglied, das Fallen auf der Karte platzieren kann.
Wenn Spieler eine Falle betreten, lösen sie die Falle aus.
Beim nächsten Meeting wird allen Spielern, die eine Falle ausgelöst haben, ihre Rolle dem Fallensteller angezeigt.
Dies geschieht jedoch in zufälliger Reihenfolge, ohne anzugeben, wer die Falle betreten hat oder welche Rolle ein bestimmter Spieler hat.
Der Fallensteller kann auch Fallen auf Lüftungsschächten platzieren, die den Spieler, der sie ausgelöst hat, an Ort und Stelle verwurzeln und den Fallensteller alarmieren.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Fallensteller | Die prozentuale Wahrscheinlichkeit, dass der Fallensteller erscheint | Prozentsatz | 50% |
| Fallen-Abklingzeit | Die Abklingzeit der Fallen-Fähigkeit des Fallenstellers | Zeit | 25s |
| Maximale Anzahl von Fallen pro Spiel | Die Anzahl der Fallen, die sie in einem Spiel platzieren können | Zahl | 5 |
| Fallengröße | Die Größe jeder Falle | Faktor | 1x |
| Mindestanzahl an Rollen, die zum Auslösen der Falle erforderlich sind | Die Anzahl der Spieler, die die Falle betreten müssen, damit sie ausgelöst wird | Zahl | 3 |
| Mindestzeit in der Falle, um sich zu registrieren | Wie lange ein Spieler in der Falle bleiben muss, damit sie ausgelöst wird | Zeit | 1s |
| Fallen nach jeder Runde entfernt | Ob die Fallen des Fallenstellers nach jedem Meeting entfernt werden | Umschalten | True |
| Lüftungsschacht-Fallen-Abklingzeit | Die Abklingzeit der Lüftungsschacht-Fallen-Fähigkeit des Fallenstellers | Zeit | 25s |
| Maximale Anzahl von Lüftungsschacht-Fallen pro Spiel | Die Anzahl der Lüftungsschacht-Fallen, die sie in einem Spiel platzieren können | Zahl | 5 |
| Lüftungsschacht-Fallen-Wurzel-Dauer | Die Dauer, für die ein gefangener Spieler an Ort und Stelle verwurzelt wird | Zeit | 3s |


## Sheriff

Der Sheriff ist ein Crewmitglied, das die Impostoren mit seiner Tötungstaste eliminieren kann.
Wenn sie jedoch einen Crewmate oder einen neutralen Spieler töten, den sie nicht töten können, sterben sie stattdessen selbst.
Während der Meetings kann der Sheriff jemanden töten, indem er seine Rolle errät. Wenn er jedoch falsch rät, stirbt er stattdessen.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Sheriff | Die prozentuale Wahrscheinlichkeit, dass der Sheriff erscheint | Prozentsatz | 50% |
| Tötungs-Abklingzeit | Die Abklingzeit der Tötungs-Taste des Sheriffs | Zeit | 25s |
| Fehlschuss tötet Crewmate | Ob der andere Spieler getötet wird, wenn der Sheriff einen Fehlschuss hat | Umschalten | False |
| Kann Neutral töten | Ob der Sheriff in der Lage ist, einen neutralen Bösewicht zu töten | Umschalten | True |
| Keine Tötung in der ersten Runde | Ob der Sheriff seine Tötungsfähigkeit in der ersten Runde nicht verwenden kann | Umschalten | False |
| Kann melden, wen er getötet hat | Ob der Sheriff in der Lage ist, seine eigenen Tötungen zu melden | Umschalten | False |
| Kann raten | Ob der Sheriff in Meetings töten kann, indem er Rollen errät | Umschalten | True |
| Meeting-Tötungen | Die Anzahl der Tötungen, die der Sheriff mit seiner Fähigkeit ausführen kann | Zahl | 1 |
| Mehrfache Tötung | Ob der Sheriff mehr als einmal pro Meeting töten kann | Umschalten | True |
| Kann Neutral-Gut raten | Ob der Sheriff Neutral-Gut-Rollen erraten kann | Umschalten | True |
| Kann Neutral-Böse raten | Ob der Sheriff Neutral-Böse-Rollen erraten kann | Umschalten | True |
| Kann Neutral-Töten raten | Ob der Sheriff Neutral-Töten-Rollen erraten kann | Umschalten | True |
| Kann Geliebte raten | Ob der Sheriff Geliebte erraten kann | Umschalten | False |
| Kann nach dem Abstimmen raten | Ob der Sheriff raten kann, nachdem er abgestimmt hat | Umschalten | True |


## Deputy (Polizist)
Der Stellvertreter hat die Fähigkeit, einem Spieler Handschellen anzulegen.
Handschellen bleiben versteckt, bis der gefesselte Spieler versucht, eine deaktivierte Taste/einen Hotkey zu verwenden.
Handschellen deaktivieren:
- Kill
- Abilities
- Vent
- Report\
\
**HINWEIS:**
- Die Dauer beginnt, nachdem die Handschellen sichtbar werden.
- Der Stellvertreter kann nicht im Spiel sein, wenn kein Sheriff dabei ist.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Stellvertreter | Die prozentuale Wahrscheinlichkeit, dass der Stellvertreter erscheint | Prozentsatz | 50% |
| Sheriff und Stellvertreter kennen sich | Ob sich Sheriff und Stellvertreter gegenseitig kennen | Umschalten | True |
| Handschellen-Abklingzeit | Abklingzeit für Handschellen | Zeit | 30s |
| Handschellen-Dauer | Dauer der Handschellen | Zeit | 15s |
| Wird zum Sheriff befördert | Ob der Stellvertreter zum Sheriff befördert wird | Aus / Ein (Sofort) / Ein (Nach dem Meeting) | Aus |
| Behält Handschellen bei Beförderung | Ob der Stellvertreter die Handschellen bei Beförderung behält | Umschalten | False |

-----------------------


## Veteran

Der Veteran ist ein Crewmitglied, das in Alarmbereitschaft gehen kann.
Wenn der Veteran in Alarmbereitschaft ist, stirbt jeder, egal ob Crew, neutral oder Impostor, wenn er mit dem Veteranen interagiert.
Der Veteran kann auch lüften, und wenn er in einem Lüftungsschacht angegriffen wird, wird stattdessen der Täter getötet.

| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Veteran | Die prozentuale Wahrscheinlichkeit, dass der Veteran erscheint | Prozentsatz | 50% |
| Kann im Alarm getötet werden | Ob der Veteran stirbt, wenn jemand versucht, ihn zu töten, während er in Alarmbereitschaft ist | Umschalten | False |
| Alarm-Abklingzeit | Die Abklingzeit der Alarm-Taste des Veteranen | Zeit | 5s |
| Alarm-Dauer | Die Dauer des Alarms | Zeit | 25s |
| Maximale Anzahl von Alarmen | Die Anzahl der Male, die der Veteran während des Spiels alarmieren kann | Zahl | 3 |
| Kann lüften | Ob der Veteran lüften kann | Umschalten | False |


## Vigilant (Selbstjustizler)

Der Vigilant ist ein Crewmitglied, das nur einen Schuss zur Verfügung hat.
Er kann auch andere Spieler verfolgen, indem er sie während einer Runde verfolgt.
Sobald er jemanden verfolgt, zeigt ein Pfeil kontinuierlich auf ihn, der sich in festgelegten Intervallen aktualisiert.
Wenn der Vigilant abgestimmt wird, überlebt er tatsächlich und erscheint in einem zufälligen Lüftungsschacht mit einem zusätzlichen Schuss.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Vigilant | Die prozentuale Wahrscheinlichkeit, dass der Vigilant erscheint | Prozentsatz | 50% |
| Tötungs-Abklingzeit | Die Abklingzeit der Tötungs-Taste des Vigilanten | Zeit | 25s |
| Pfeil-Aktualisierungsintervall | Die Zeit, die der Pfeil benötigt, um sich an den neuen Standort des verfolgten Spielers anzupassen | Zeit | 5s |
| Verfolgungs-Abklingzeit | Die Abklingzeit der Verfolgungs-Taste des Verfolgers | Zeit | 25s |
| Verfolger-Pfeile werden nach jeder Runde zurückgesetzt | Ob Verfolger-Pfeile nach jedem Meeting entfernt werden | Umschalten | False |
| Maximale Anzahl von Verfolgungen pro Runde | Die Anzahl der neuen Personen, die sie in jeder Runde verfolgen können | Zahl | 3 |


## Altruist (Selbstlosigkeit)

Der Altruist ist ein Crewmitglied, das tote Spieler wiederbeleben kann.
Wenn er eine Leiche findet, kann der Altruist seine Wiederbelebungs-Taste drücken und riskiert, sich selbst für die Wiederbelebung eines anderen Spielers zu opfern.
Wenn aktiviert, verschwindet die Leiche, sodass nur die Leiche des Altruisten am Tatort bleibt.
Nach einer bestimmten Zeit wird der Spieler wiederbelebt, wenn die Wiederbelebung nicht unterbrochen wird.
Wenn ein Altruist im Spiel ist, kann es keinen Aasgeier, Hausmeister oder Totenbeschwörer geben.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Altruist | Die prozentuale Wahrscheinlichkeit, dass der Altruist erscheint | Prozentsatz | 50% |
| Wiederbelebungs-Dauer | Die Zeit, die der Altruist benötigt, um eine Leiche wiederzubeleben | Zeit | 10s |
| Körper des Ziels verschwindet zu Beginn der Wiederbelebung | Ob die Leiche des Spielers, den der Altruist wiederbelebt, bei der Wiederbelebung verschwindet | Umschalten | False |
| Wiederbelebungs-Ladungen | Die Anzahl der Male, die Sie Spieler wiederbeleben können, bevor Sie sterben | Zahl | 3 |


## Medic (Sanitäter)

Der Sanitäter ist ein Crewmitglied, das jedem Spieler einen Schild geben kann, der ihn unsterblich macht, bis der Sanitäter stirbt.
Ein abgeschirmter Spieler kann nicht verschoben, gehackt oder von jemandem getötet werden, außer durch Selbstmord.
Der Sanitäter kann Vitalwerte von überall auf der Karte aus anzeigen.
Wenn der Sanitäter eine Leiche meldet, kann er einen Bericht erhalten, der Hinweise auf die Identität des Mörders enthält.
Ein Bericht kann den Namen des Mörders oder den Farbtyp (Dunkler/Heller) enthalten.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Sanitäter | Die prozentuale Wahrscheinlichkeit, dass der Sanitäter erscheint | Prozentsatz | 50% |
| Abgeschirmten Spieler anzeigen | Wer sehen kann, wer abgeschirmt ist | Selbst / Sanitäter / Selbst + Sanitäter / Alle | Selbst |
| Wer erhält Tötungsversuch-Anzeige | Wer eine Anzeige erhält, wenn jemand versucht, ihn zu töten | Sanitäter / Abgeschirmter / Alle / Niemand | Sanitäter |
| Schild aktiviert anzeigen | Schild wird aktiviert | Sofort / Sofort, sichtbar nach dem Meeting / Nach dem Meeting | Sofort |
| Schild bricht bei Tötungsversuch | Ob der Schild bricht, wenn jemand versucht, ihn zu töten | Umschalten | False |
| Schild wird nach dem Meeting zurückgesetzt | Schild wird nach dem Meeting zurückgesetzt | Umschalten | False |
| Berichte anzeigen | Ob der Sanitäter Informationen erhalten soll, wenn er eine Leiche meldet | Umschalten | True |
| Zeit Berichte werden Namen haben | Wenn eine Leiche kürzer als diese Zeit tot war, enthält der Bericht des Sanitäters den Namen des Mörders | Zeit | 0s |
| Zeit Berichte werden Farbtyp haben | Wenn eine Leiche kürzer als diese Zeit tot war, enthält der Bericht des Sanitäters den Farbtyp | Zeit | 15s |
| Max. Vitalwerte-Ladungen | Anzahl der Ladungen, mit denen Sie die Vitalwerte-Anzeige anzeigen können | Zahl | 5 |
| Vitalwerte-Dauer | Wie lange eine einzelne Ladung dauert | Zeit | 10s |


## Engineer (Ingenieur)

Der Ingenieur ist ein Crewmitglied, das Sabotagen von überall auf der Karte aus beheben kann.
Sie können Lüftungsschächte benutzen, um sich leicht auf der Karte zu bewegen, und können sie auch versiegeln, damit niemand sonst hinein oder hinaus kann.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Ingenieur | Die prozentuale Wahrscheinlichkeit, dass der Ingenieur erscheint | Prozentsatz | 50% |
| Ingenieur-Reparatur-Limit | Anzahl der Male, die eine Reparatur pro Runde oder Spiel verwendet werden kann | Zahl | 1 |
| Ingenieur-Reparatur pro | Ob der Ingenieur 1 Sabotage pro Runde oder pro Spiel beheben kann | Runde / Spiel | Runde |
| Lüftungsschacht versiegeln Abklingzeit | Die Abklingzeit der Lüftungsschacht versiegeln-Taste des Ingenieurs | Zeit | 10s |
| Lüftungsschacht versiegeln Ladungen | Anzahl der Ladungen, mit denen Sie Lüftungsschächte versiegeln können | Zahl | 5 |
| Lüftungsschächte nächste Runde versiegeln | Ob die Lüftungsschächte sofort oder nach dem nächsten Meeting versiegelt werden | Umschalten | False |


## Mayor (Bürgermeister)

Der Bürgermeister ist ein Crewmitglied, das mehrmals abstimmen kann.
Der Bürgermeister hat eine Stimmenbank, die die Anzahl der Male ist, die er abstimmen kann.
Er hat die Möglichkeit, seine Stimme während eines Meetings zu enthalten, wodurch diese Stimme zur Stimmenbank hinzugefügt wird.
Solange nicht jeder abgestimmt hat, kann der Bürgermeister so viele Stimmen aus seiner Stimmenbank verwenden, wie er möchte.
Unabhängig davon, ob jeder abgestimmt hat oder nicht, kann der Bürgermeister alle seine Stimmen mit einem Klick auf ein Ziel übertragen.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Bürgermeister | Die prozentuale Wahrscheinlichkeit, dass der Bürgermeister erscheint | Prozentsatz | 50% |
| Anfängliche Bürgermeister-Stimmenbank | Die Anzahl der Stimmen in der Stimmenbank zu Beginn eines Spiels | Zahl | 1 |
| Stimmen zeigen anonym | Ob die zusätzlichen Stimmen des Bürgermeisters anonym angezeigt werden | Umschalten | False |


## Medium (Hellseher)

Das Medium ist ein Crewmitglied, das Geister sehen kann.
In jeder Runde hat das Medium eine Fähigkeit namens "Vermitteln".
Wenn das Medium diese Fähigkeit benutzt und niemand tot ist, passiert nichts.
Wenn jedoch jemand tot ist, können sich das Medium und der tote Spieler gegenseitig sehen und über das Grab hinaus kommunizieren!
Nach einem Meeting kann das Medium die Seelen der Toten sehen und sie um weitere Informationen bitten.
Beim nächsten Meeting erhält das Medium einen Bericht über jede Seele, die es befragt hat.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Medium | Die prozentuale Wahrscheinlichkeit, dass das Medium erscheint | Prozentsatz | 50% |
| Vermitteln Abklingzeit | Die Abklingzeit der Vermitteln-Taste des Mediums | Zeit | 10s |
| Erscheinung des Vermitteln-Ziels enthüllen | Ob die Geister als sie selbst oder getarnt erscheinen | Umschalten | True |
| Das Medium dem Vermitteln-Ziel enthüllen | Ob die Geister sehen können, dass das Medium das Medium ist | Umschalten | True |
| Wer wird enthüllt | Welche Spieler dem Medium enthüllt werden | Ältester Toter / Neueste Tote / Alle Toten | Ältester Toter |
| Vermitteln-Seelen-Dauer | Die Zeit, die Sie neben einer Seele bleiben müssen, um Informationen von ihr zu erhalten | Zeit | 1s |


## Time Lord (Zeitwandler)

Der Zeitlord ist ein Crewmitglied, das die Zeit zurückspulen und die Positionen aller Spieler umkehren kann.
Wenn aktiviert, werden alle Spieler, die während dieser Zeit getötet wurden, wiederbelebt.
Nur Bewegungen und Tötungen sind betroffen.
Der Zeitlord hat auch einen Zeitschutzschild, den er verwenden kann, um sich zu schützen, und der Angreifer wird von selbst zurückgespult.
Wenn aktiviert, kann der Zeitlord die Vitalwerte nicht verwenden, um die Dinge ausgewogener zu gestalten.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Zeitlord | Die prozentuale Wahrscheinlichkeit, dass der Zeitlord erscheint | Prozentsatz | 50% |
| Wiederbelebung während des Rückspulens | Ob der Zeitlord tote Spieler wiederbelebt, wenn er zurückspult | Umschalten | False |
| Rückspul-Dauer | Wie weit die Rückspulung in der Zeit zurückgeht | Zeit | 2s |
| Rückspul-Abklingzeit | Die Abklingzeit der Rückspul-Taste des Zeitlords | Zeit | 25s |
| Max. Verwendungen | Die Anzahl der Male, die die Rückspul-Fähigkeit verwendet werden kann | Zahl | 5 |
| Kann Vitalwerte verwenden | Ob der Zeitlord die Fähigkeit hat, Vitalwerte zu verwenden | Umschalten | False |
| Zeitschutzschild-Abklingzeit | Zeitschutzschild-Abklingzeit | Zeit | 25s |
| Zeitschutzschild-Dauer | Zeitschutzschild-Dauer | Zeit | 5s |


## Transporter

Der Transporter ist ein Crewmitglied, das die Positionen von zwei zufälligen Spielern nach Belieben ändern kann.
Spieler, die transportiert wurden, werden mit einem blauen Blitz auf ihrem Bildschirm alarmiert.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Transporter | Die prozentuale Wahrscheinlichkeit, dass der Transporter erscheint | Prozentsatz | 50% |
| Transport-Abklingzeit | Die Abklingzeit der Transport-Fähigkeit des Transporters | Zeit | 25s |
| Max. Verwendungen | Die Anzahl der Male, die die Transport-Fähigkeit verwendet werden kann | Zahl | 5 |
| Transporter kann Vitalwerte verwenden | Ob der Transporter die Fähigkeit hat, Vitalwerte zu verwenden | Umschalten | False |
| Selbsttransport-Abklingzeit | Selbsttransport-Abklingzeit | Zeit | 25s |
| Selbsttransport-Verzögerung | Selbsttransport-Verzögerung | Zeit | 5s |


## Bodyguard (Leibwächter)

Der Leibwächter ist ein Crewmitglied, das einen anderen Spieler vor dem Tod schützen und seinen Platz als Opfer einnehmen kann,
mit der Option, auch den Angreifer zu töten.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Leibwächter | Die prozentuale Wahrscheinlichkeit, dass der Leibwächter erscheint | Prozentsatz | 50% |
| Wache wird nach dem Meeting zurückgesetzt | Wache wird nach dem Meeting zurückgesetzt | Umschalten | False |
| Tötet Angreifer bei Wache | Tötet Angreifer bei Wache | Umschalten | False |


## Imitator (Nachahmer)

Der Nachahmer ist ein Crewmitglied, das tote Crewmates nachahmen kann.
Während der Meetings kann der Nachahmer auswählen, wen er in der folgenden Runde von den Toten nachahmen wird.
Er kann jeden toten Spieler so oft verwenden, wie er möchte.

HINWEIS:

    Der Nachahmer kann nicht zum Bürgermeister oder zur Petze werden


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Nachahmer | Die prozentuale Wahrscheinlichkeit, dass der Nachahmer erscheint | Prozentsatz | 50% |


## Tank (Panzer)

Der Panzer ist eine Crewmate-Rolle mit der Fähigkeit, andere Spieler zu verspotten.
Wenn ein verspotteter Spieler versucht, den Panzer anzugreifen, schlägt der Angriff fehl.
Wenn dies geschieht, erhält der Panzer die Fähigkeit, einen Gegenangriff zu starten und seinen Angreifer zu töten.
Verspottete Spieler werden nur zurückgesetzt, wenn der Panzer seine Verspotten-Fähigkeit erneut verwendet.


HINWEIS:

    Verspotten hält durch Meetings an


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Panzer | Die prozentuale Wahrscheinlichkeit, dass der Panzer erscheint | Prozentsatz | 50% |
| Verspotten-Abklingzeit | Die Abklingzeit der Verspotten-Fähigkeit des Panzers | Zeit | 25s |
| Verspotten-Radius | Die Größe des Wirkungsbereichs beim Verspotten | Faktor | 1x |
| Max. Verspotten-Anzahl | Die Anzahl der Spieler, die gleichzeitig verspottet werden können | Zahl | 1 |


## Oracle (Orakel)

Das Orakel ist ein Crewmitglied, das einen anderen Spieler dazu bringen kann, ihm Einblicke zu gewähren.
Das Orakel hat 3 Fähigkeiten: Die erste ist, dass, wenn es stirbt, die Person, die ihm Einblicke gewährt hat, ihre Gesinnung enthüllt.
Die zweite ist, dass das Orakel bei jedem Meeting Einblicke darüber erhält, wer böse sein könnte.
Die letzte Fähigkeit ist, der Person, die ihm Einblicke gewährt hat, einen Segen zu geben und Abstimmungs-Immunität zu erhalten!


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Orakel | Die prozentuale Wahrscheinlichkeit, dass das Orakel erscheint | Prozentsatz | 50% |
| Einblicks-Abklingzeit | Die Abklingzeit der Einblicks-Fähigkeit des Orakels | Zeit | 25s |
| Enthüllungs-Genauigkeit | Die prozentuale Wahrscheinlichkeit, dass der Zielspieler des Orakels die Wahrheit sagt | Prozentsatz | 80% |
| Neutral-Gut-Rollen zeigen als Böse | Neutral-Gut-Rollen werden als Böse angezeigt | Umschalten | False |
| Neutral-Böse-Rollen zeigen als Böse | Neutral-Böse-Rollen werden als Böse angezeigt | Umschalten | False |
| Neutral-Töten-Rollen zeigen als Böse | Neutral-Töten-Rollen werden als Böse angezeigt | Umschalten | True |


## Haunter (Gespenst)

Das Gespenst ist ein toter Crewmate, der Impostoren enthüllen kann, wenn er alle seine Aufgaben erledigt hat.
Nachdem alle seine Aufgaben erledigt sind, werden die Impostoren den lebenden Crewmates enthüllt, nachdem ein Meeting einberufen wurde.
Wenn das Gespenst jedoch angeklickt wird, verliert es seine Fähigkeit, Impostoren zu enthüllen, und ist wieder ein normaler Geist.


| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Gespenst | Die prozentuale Wahrscheinlichkeit, dass das Gespenst erscheint | Prozentsatz | 50% |
| Wann Gespenst angeklickt werden kann | Die Anzahl der verbleibenden Aufgaben, wenn das Gespenst angeklickt werden kann | Zahl | 5 |
| Gespenst-Alarm | Die Anzahl der verbleibenden Aufgaben, wenn die Impostoren alarmiert werden, dass das Gespenst fast fertig ist | Zahl | 1 |
| Gespenst enthüllt neutrale Rollen | Ob das Gespenst auch neutrale Rollen enthüllt | Umschalten | False |
| Wer kann Gespenst anklicken | Ob sogar andere Crewmates das Gespenst anklicken können | Alle / Nicht-Crew / Nur Impostoren | Alle |