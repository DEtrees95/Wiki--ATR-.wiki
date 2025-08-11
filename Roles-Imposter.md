## Grenadier (Granate)
Der Grenadier ist ein Hochstapler, der Rauchgranaten werfen kann.\
Während des Spiels hat der Grenadier die Möglichkeit, eine Rauchgranate zu werfen, die die Crewmitglieder so blendet, dass sie nichts sehen können.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Grenadier | Die prozentuale Wahrscheinlichkeit, dass der Grenadier erscheint | Prozentsatz | 50% |
| Blendgranaten-Abklingzeit | Die Abklingzeit der Blendgranaten-Taste des Grenadiers | Zeit | 25s |
| Blendgranaten-Dauer | Wie lange die Blendgranate anhält | Zeit | 10s |
| Blitz-Radius | Wie groß der Blitzradius ist | Faktor | 1x |
| Geblitzte Crewmitglieder anzeigen | Ob der Grenadier sehen kann, wer geblitzt wurde | Umschalten | False |
| Kann lüften | Ob der Grenadier lüften kann | Umschalten | False |

-----------------------
## Morphling (Gestaltwandler)
Der Gestaltwandler ist ein Hochstapler, der sich in einen anderen Spieler verwandeln kann.\
Zu Beginn des Spiels und nach jedem Meeting kann er jemanden zum "Proben" auswählen.\
Er kann sich dann jederzeit für eine begrenzte Zeit in diese Person verwandeln.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Gestaltwandler | Die prozentuale Wahrscheinlichkeit, dass der Gestaltwandler erscheint | Prozentsatz | 50% |
| Verwandlungs-Abklingzeit | Die Abklingzeit der Verwandlungs-Taste des Gestaltwandlers | Zeit | 25s |
| Verwandlungs-Dauer | Wie lange die Verwandlung anhält | Zeit | 10s |
| Kann lüften | Ob der Gestaltwandler lüften kann | Umschalten | False |

-----------------------
## Swooper (Sturzflieger)
Der Sturzflieger ist ein Hochstapler, der vorübergehend unsichtbar werden kann.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Sturzflieger | Die prozentuale Wahrscheinlichkeit, dass der Sturzflieger erscheint | Prozentsatz | 50% |
| Sturz-Abklingzeit | Die Abklingzeit der Sturz-Taste des Sturzfliegers | Zeit | 25s |
| Sturz-Dauer | Wie lange das Sturzfliegen anhält | Zeit | 10s |
| Kann lüften | Ob der Sturzflieger lüften kann | Umschalten | False |

-----------------------
## Poisoner (Giftmischer)
Der Giftmischer ist ein Hochstapler, der einen anderen Spieler vergiften muss, anstatt ihn zu töten.\
Wenn er einen Spieler vergiftet, stirbt der vergiftete Spieler entweder zu Beginn des nächsten Meetings oder nach einer festgelegten Dauer.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Giftmischer | Die prozentuale Wahrscheinlichkeit, dass der Giftmischer erscheint | Prozentsatz | 50% |
| Vergiftungs-Abklingzeit | Die Abklingzeit der Vergiftungs-Taste des Giftmischers | Zeit | 25s |
| Vergiftungs-Tötungsverzögerung | Die Verzögerung der Tötung nach der Vergiftung | Zeit | 5s |
| Kann lüften | Ob der Giftmischer lüften kann | Umschalten | False |

-----------------------
## Traitor (Verräter)
Wenn alle Hochstapler vor einem bestimmten Zeitpunkt im Spiel sterben, wird ein zufälliges Crewmitglied ausgewählt, um zum Verräter zu werden.\
Der Verräter hat keine zusätzlichen Fähigkeiten und seine Aufgabe ist es einfach, die toten Hochstapler zu rächen.\
Sobald dieser Spieler zum Verräter geworden ist, gehört seine Allianz den Hochstaplern an.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Verräter | Die prozentuale Wahrscheinlichkeit, dass der Verräter erscheint | Prozentsatz | 50% |
| Späteste Spawnpunkt | Die Mindestanzahl an lebenden Personen, wenn ein Verräter spawnen kann | Zahl | 5 |
| Verräter spawnt nicht, wenn neutrale Killer am Leben sind | Ob der Verräter nicht spawnt, wenn neutrale Killerrollen am Leben sind | Umschalten | False |

-----------------------
## Blackmailer (Erpresser)
Der Erpresser ist ein Hochstapler, der Leute in Meetings zum Schweigen bringen kann.\
In jeder Runde kann der Erpresser zu jemandem gehen und ihn erpressen.\
Dies hindert die erpresste Person daran, während des nächsten Meetings zu sprechen.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Erpresser | Die prozentuale Wahrscheinlichkeit, dass der Erpresser erscheint | Prozentsatz | 50% |
| Erpressungs-Abklingzeit | Die Abklingzeit der Erpressungs-Taste des Erpressers | Zeit | 10s |

-----------------------
## Janitor (Hausmeister)
Der Hausmeister ist ein Hochstapler, der Leichen wegräumen kann.\
Sowohl die Tötungs- als auch die Aufräum-Fähigkeit haben standardmäßig eine gemeinsame Abklingzeit, was bedeutet, dass er sich entscheiden muss, welche er verwenden möchte.
Wenn ein Hausmeister im Spiel ist, kann es keinen Aasgeier, Altruisten oder Totenbeschwörer geben.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Hausmeister | Die prozentuale Wahrscheinlichkeit, dass der Hausmeister erscheint | Prozentsatz | 50% |
| Beide Abklingzeiten auslösen | Wenn auf true gesetzt, löst das Ausführen der Aufräum-Fähigkeit auch die Abklingzeit der Tötungs-Taste aus und umgekehrt (die beiden Abklingzeiten können jedoch variieren) | Umschalten | False |

-----------------------
## Miner (Minenarbeiter)
Der Minenarbeiter ist ein Hochstapler, der neue Lüftungsschächte erschaffen kann.\
Diese Lüftungsschächte sind nur miteinander verbunden und bilden einen neuen Weg.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Minenarbeiter | Die prozentuale Wahrscheinlichkeit, dass der Minenarbeiter erscheint | Prozentsatz | 50% |
| Minen-Abklingzeit | Die Abklingzeit der Minen-Taste des Minenarbeiters | Zeit | 25s |

-----------------------
## Undertaker (Bestatter)
Der Bestatter ist ein Hochstapler, der Leichen ziehen und ablegen kann.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Bestatter | Die prozentuale Wahrscheinlichkeit, dass der Bestatter erscheint | Prozentsatz | 50% |
| Ziehen-Abklingzeit | Die Abklingzeit der Ziehen-Fähigkeit des Bestatters | Zeit | 25s |
| Kann lüften | Ob der Bestatter lüften kann | Umschalten | False |
| Kann lüften beim Ziehen | Ob der Bestatter lüften kann, wenn er eine Leiche zieht | Umschalten | False |

-----------------------
## Camouflager (Tarnkünstler)

Der Tarnkünstler ist ein Hochstapler, der alle Spieler in farblose Charaktere verwandeln kann.\
Jeder wird dann für eine bestimmte Zeit grau, und seine Namen verschwinden ebenfalls, wodurch sie unkenntlich werden.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Tarnkünstler | Die prozentuale Wahrscheinlichkeit, dass der Tarnkünstler erscheint | Prozentsatz | 50% |
| Tarnungs-Abklingzeit | Die Abklingzeit der Tarnungs-Taste des Tarnkünstlers | Zeit | 25s |
| Tarnungs-Dauer | Wie lange die Tarnung anhält | Zeit | 10s |

-----------------------
## Bounty Hunter (Kopfgeldjäger)
Der Kopfgeldjäger ist ein Hochstapler, der kontinuierlich Kopfgelder erhält (der Zielspieler wird nicht benachrichtigt).\
Das Ziel des Kopfgeldjägers wechselt nach jedem Meeting und nach einer konfigurierbaren Zeit.\
Wenn der Kopfgeldjäger sein Ziel tötet, ist seine Tötungs-Abklingzeit viel kürzer als gewöhnlich.\
Das Töten eines Spielers, der nicht sein aktuelles Ziel ist, führt zu einer erhöhten Tötungs-Abklingzeit.\
Abhängig von den Optionen gibt es einen Pfeil, der auf das aktuelle Ziel zeigt.\
\
**HINWEIS:**
- Das Ziel ist kein Hochstapler, Spion oder Geliebter des Kopfgeldjägers.
- Das Töten des Ziels setzt den Timer zurück und ein neues Ziel wird ausgewählt.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Kopfgeldjäger | Die prozentuale Wahrscheinlichkeit, dass der Kopfgeldjäger erscheint | Prozentsatz | 50% |
| Dauer, nach der das Kopfgeld wechselt | - | Zeit | 60s |
| Abklingzeit nach dem Töten des Kopfgeldes | - | Zeit | 3s |
| Zusätzliche Abklingzeit nach dem Töten anderer | Die normale Hochstapler-Abklingzeit wird um diese Zeit verlängert, wenn der Kopfgeldjäger einen Nicht-Kopfgeld-Spieler tötet | Zeit | 20s |
| Pfeil zeigen, der auf das Kopfgeld zeigt | Wenn auf true gesetzt, erscheint ein Pfeil (nur für den Kopfgeldjäger sichtbar) | Umschalten | True |
| Aktualisierungsintervall des Kopfgeldjäger-Pfeils | Legt fest, wie oft die Position aktualisiert wird | Zeit | 15s |

-----------------------
## Warlock (Hexenmeister)
Der Hexenmeister ist ein Hochstapler, der einen anderen Spieler verfluchen kann (der verfluchte Spieler wird nicht benachrichtigt).\
Wenn die verfluchte Person neben einem anderen Spieler steht, kann der Hexenmeister diesen Spieler töten (unabhängig davon, wie weit sie entfernt sind).\
Wenn ein Tötung mithilfe eines verfluchten Spielers ausgeführt wird, wird der Fluch aufgehoben und der Hexenmeister kann sich für eine konfigurierbare Zeit nicht bewegen.\
Der Hexenmeister kann weiterhin normale Tötungen ausführen, aber die beiden Tasten haben die gleiche Abklingzeit.\
\
**HINWEIS:**
- Der Hexenmeister kann seine Hochstapler-Mitspieler (und sogar sich selbst) jederzeit mit dem "verfluchten Tod" töten
- Wenn ein Hexenmeister im Spiel ist, kann es keinen Vampir geben
- Das Ausführen einer normalen Tötung hebt den Fluch **nicht** auf

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Hexenmeister | Die prozentuale Wahrscheinlichkeit, dass der Hexenmeister erscheint | Prozentsatz | 50% |
| Fluch-Abklingzeit | Abklingzeit für die Verwendung des Fluchs und der verfluchten Tötung | Zeit | 0% |
| Fluch-Wurzel-Zeit | Zeit, für die der Hexenmeister nach dem Töten mit dem Fluch an Ort und Stelle verwurzelt ist | Zeit | 3s |
| Beide Abklingzeiten auslösen | Wenn auf true gesetzt, löst das Ausführen eines Zaubers auch die Abklingzeit der Tötungs-Taste aus und umgekehrt (die beiden Abklingzeiten können jedoch variieren) | Umschalten | False |
| Kann lüften | Ob der Hexenmeister lüften kann | Umschalten | False |

-----------------------
## Witch (Hexe)
Die Hexe ist ein Hochstapler, der die Fähigkeit hat, einen Zauber auf andere Spieler zu wirken.\
Während des nächsten Meetings wird der verzauberte Spieler hervorgehoben und stirbt direkt nach dem Meeting.\
Es gibt mehrere Optionen, die Sie unten konfigurieren können, um sie Ihrem Geschmack anzupassen.\
Ähnlich wie beim Vampir werden Schilde und Freischüsse zweimal überprüft (am Ende des Zaubers auf den Spieler und am Ende des Meetings, wenn der Zauber aktiviert wird).\
Dies kann dazu führen, dass Spieler während des Meetings als verzaubert markiert werden, aber am Ende nicht sterben (wenn sie einen Schild erhalten oder die Hexe, nachdem sie von der Hexe verzaubert wurde, einen Freischuss erhält).\
Wenn die Hexe stirbt, bevor das Meeting beginnt, oder wenn die Hexe während des Meetings erraten wird, werden die verzauberten Spieler hervorgehoben, aber sie überleben in jedem Fall.\
Je nach den Optionen können Sie wählen, ob das Abstimmen der Hexe alle verzauberten Spieler rettet oder nicht.\
\
**HINWEIS:**
- Die verzauberten Spieler sterben, bevor der abgestimmte Spieler stirbt (was z. B. eine Hochstapler-Siegbedingung auslösen könnte, selbst wenn die Hexe diejenige ist, die abgestimmt wird)

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Hexe | Die prozentuale Wahrscheinlichkeit, dass die Hexe erscheint | Prozentsatz | 50% |
| Hexen-Zauber-Abklingzeit | - | Zeit | 30s |
| Hexen-zusätzliche Abklingzeit | Die Zauber-Abklingzeit wird nach jedem Zauber um den hier eingestellten Wert erhöht | Zeit | 10s |
| Hexe kann jeden verzaubern | Wenn auf false gesetzt, kann die Hexe den Spion und andere Hochstapler nicht verzaubern | Umschalten | True |
| Hexe Zauber-Dauer | Die Zeit, die Sie neben dem Ziel bleiben müssen, um einen Zauber auf es zu wirken | Zeit | 1s |
| Beide Abklingzeiten auslösen | Wenn auf true gesetzt, löst das Ausführen eines Zaubers auch die Abklingzeit der Tötungs-Taste aus und umgekehrt (die beiden Abklingzeiten können jedoch variieren) | Umschalten | False |
| Das Abstimmen der Hexe rettet alle Ziele | Wenn auf true gesetzt, überleben alle verfluchten Ziele am Ende des Meetings | Umschalten | True |
| Kann lüften | Ob die Hexe lüften kann | Umschalten | False |

-----------------------
## Ninja
Der Ninja ist ein Hochstapler, der die Fähigkeit hat, einen anderen Spieler über die gesamte Karte hinweg zu töten.\
Sie können einen Spieler mit Ihrer Fähigkeit markieren und durch erneute Verwendung der Fähigkeit springen Sie an die Position des markierten Spielers und töten ihn.\
Abhängig von den Optionen wissen Sie, wo sich Ihr markierter Spieler befindet.\
Wenn der Ninja seine Fähigkeit verwendet, hinterlässt er eine Spur (Blätter) für eine konfigurierbare Zeit an dem Ort, an dem er die Fähigkeit aktiviert hat, und zusätzlich an dem Ort, an dem er den zuvor markierten Spieler getötet hat.\
Beim Ausführen einer Ninja-Fähigkeits-Tötung kann der Ninja für einige Sekunden unsichtbar sein (abhängig von den Optionen)\
\
**HINWEIS:**
- Der Ninja hat eine Abklingzeit von 5 Sekunden, nachdem er einen Spieler markiert hat
- Die Spur hat eine dunklere (schwarze) oder hellere (weiße) Farbe, abhängig von der Spielerfarbe, die in Grün übergeht
- Die Markierung auf dem markierten Spieler wird nach einem Meeting oder nach der Verwendung der Fähigkeit, den markierten Spieler zu töten, zurückgesetzt. Das Ausführen einer normalen Tötung setzt die Markierung **NICHT** zurück
- Wenn der Ninja versucht, einen abgeschirmten Spieler zu töten (z. B. Sanitäter-Schild, Schild der letzten Runde, erste Tötung), wird die Tötung nicht ausgeführt
- Wenn der Ninja versucht, den Zeitlord zu töten, während der Schild aktiv ist, teleportiert sich der Ninja nicht an die Position des Spielers, aber der Zeitlord-Schild wird trotzdem aktiviert
- Wenn sich das markierte Ziel auf einer anderen Etage auf Submerged befindet, zeigt der Pfeil immer zum Aufzug

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Ninja | Die prozentuale Wahrscheinlichkeit, dass der Ninja erscheint | Prozentsatz | 50% |
| Ninja-Markierungs-Abklingzeit | Abklingzeit für die Verwendung der Markieren/Töten-Fähigkeit | Zeit | 25s |
| Ninja kennt Standort des Ziels | Wenn aktiviert, zeigt ein Pfeil die Richtung des Ninja-Ziels an | Umschalten | False |
| Spur-Dauer | Die Zeit, die die Blätter nach einer Tötung bleiben | Zeit | 5s |
| Zeit bis Spur-Farbe verblasst | Zeit bis Spur-Farbe verblasst | Zeit | 2s |
| Unsichtbarkeits-Dauer | Zeit, für die der Ninja unsichtbar ist | Zeit | 10s |
| Kann lüften | Ob der Ninja lüften kann | Umschalten | False |

-----------------------
## Astral
Der Astral ist ein Hochstapler, der seine physische Form verlassen und als Geist töten kann.\
Wenn er jedoch nicht innerhalb eines bestimmten Zeitraums tötet, bleibt er tot.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Astral | Die prozentuale Wahrscheinlichkeit, dass der Astral erscheint | Prozentsatz | 50% |
| Astral-Abklingzeit | Abklingzeit der Astral-Form | Zeit | 25s |
| Astral-Dauer | Dauer der Astral-Form | Zeit | 10s |
| Kann lüften | Ob der Astral lüften kann | Umschalten | False |

-----------------------
## Necromancer (Totenbeschwörer)
Der Totenbeschwörer ist ein Hochstapler, der tote Spieler auferwecken und sie zu einem Ghul machen kann.\
Wenn ein Totenbeschwörer im Spiel ist, kann es keinen Aasgeier, Altruisten oder Hausmeister geben.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Totenbeschwörer | Die prozentuale Wahrscheinlichkeit, dass der Totenbeschwörer erscheint | Prozentsatz | 50% |
| Auferstehungs-Dauer | Die Zeit, die Sie neben einer Leiche bleiben müssen, um den toten Spieler aufzuerwecken | Zeit | 1s |
| Auferstehungs-Abklingzeit | Abklingzeit für die Verwendung der Auferstehungs-Fähigkeit | Zeit | 10s |
| Auferstehungs-zusätzliche Abklingzeit | Die Zauber-Abklingzeit wird nach jeder Auferstehung um den hier eingestellten Wert erhöht | Zeit | 10s |
| Auferstehungs-Ladungen | Die Anzahl der Male, die der Totenbeschwörer einen toten Spieler auferwecken kann | Zahl | 5 |
| Beide Abklingzeiten auslösen | Wenn auf true gesetzt, löst das Ausführen der Auferstehungs-Fähigkeit auch die Abklingzeit der Tötungs-Taste aus und umgekehrt (die beiden Abklingzeiten können jedoch variieren) | Umschalten | False |
| Kann lüften | Ob der Totenbeschwörer lüften kann | Umschalten | False |

-----------------------
## Scorpion (Skorpion)
Der Skorpion ist ein Hochstapler, der einen Spieler zur Teleportation markieren und diesen Spieler zu sich teleportieren kann.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Skorpion | Die prozentuale Wahrscheinlichkeit, dass der Skorpion erscheint | Prozentsatz | 50% |
| Teleport-Abklingzeit | Abklingzeit für die Verwendung der Teleport-Fähigkeit | Zeit | 10s |
| Skorpion kennt Ziel-Standort | Einen Pfeil anzeigen, der auf das markierte Ziel zeigt | Umschalten | True |
| Kann lüften | Ob der Skorpion lüften kann | Umschalten | False |

-----------------------
## Outlaw
Der Outlaw ist ein Hochstapler, der innerhalb eines bestimmten Zeitraums zweimal hintereinander töten kann.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Outlaw | Die prozentuale Wahrscheinlichkeit, dass der Outlaw erscheint | Prozentsatz | 50% |
| Tötungs-Abklingzeit | Abklingzeit für die Verwendung der Tötungs-Fähigkeit | Zeit | 10s |
| Zweite Tötungs-Abklingzeit | Zeitfenster, in dem der Outlaw erneut töten kann, bevor die Abklingzeit beginnt | Zeit | 10s |
| Outlaw-Lüftung | Ob der Outlaw lüften kann | Umschalten | False |

-----------------------
## Banshee
Die Banshee ist eine Hochstapler-Geisterrolle, die die Lebenden erschrecken und an Ort und Stelle verwurzeln kann.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Banshee | Die prozentuale Wahrscheinlichkeit, dass die Banshee erscheint | Prozentsatz | 50% |
| Schreck-Abklingzeit | Abklingzeit für die Verwendung der Schreck-Fähigkeit | Zeit | 25s |
| Schreck-Dauer | Zeit, für die das Schreck-Ziel verwurzelt ist | Zeit | 3s |

-----------------------
## Sniper (Scharfschütze)
Der Scharfschütze ist eine Hochstapler-Rolle, die Spieler aus der Ferne töten kann.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Scharfschütze | Die prozentuale Wahrscheinlichkeit, dass der Scharfschütze erscheint | Prozentsatz | 50% |
| Scharfschützen-Abklingzeit | Abklingzeit für die Verwendung der Scharfschützen-Fähigkeit | Zeit | 25s |
| Kann Hochstapler töten | Scharfschütze kann Hochstapler töten | Umschalten | False |
| Kann lüften | Ob der Scharfschütze lüften kann | Umschalten | False |

-----------------------
## Possessor (Besetzer)
Der Besetzer ist eine Hochstapler-Rolle, die die Kontrolle über Spieler übernehmen und sie töten kann.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Besetzer | Die prozentuale Wahrscheinlichkeit, dass der Besetzer erscheint | Prozentsatz | 50% |
| Besetzungs-Abklingzeit | Abklingzeit für die Verwendung der Besetzungs-Fähigkeit | Zeit | 25s |
| Besetzungs-Dauer | Die Zeit, die Sie neben dem Ziel bleiben müssen, um einen Zauber auf es zu wirken | Zeit | 1s |
| Besetzungs-Verzögerung | Die Zeit nach dem Zauber, bevor der Besetzer die Kontrolle über sein Opfer übernimmt | Zeit | 5s |
| Besetzungs-Tötungs-Abklingzeit | Abklingzeit für die Verwendung der Tötungs-Fähigkeit, sobald ein Opfer besessen ist | Zeit | 5s |
| Kann lüften | Ob der Besetzer lüften kann | Umschalten | False |

-----------------------
## Vampire (Vampir)
Der Vampir ist eine Hochstapler-Rolle, die nur töten kann, wenn die Lichter aus sind.\
Um beim Töten zu helfen, hat der Vampir eine separate Fähigkeit zum Ausschalten der Lichter.\
Während die Lichter aus sind, wird der Vampir schneller, färbt sich schwarz und sein Name wird rot und zeigt "VAMPIR" an.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Vampir | Die prozentuale Wahrscheinlichkeit, dass der Vampir erscheint | Prozentsatz | 50% |
| Lichter-Abklingzeit | Abklingzeit für die Verwendung der Lichter-Fähigkeit | Zeit | 25s |
| Lichter-Dauer | Dauer der Lichter-Fähigkeit | Zeit | 25s |
| Tötungs-Abklingzeit | Abklingzeit für die Verwendung der Tötungs-Fähigkeit | Zeit | 25s |
| Gnadenfrist nach Meeting | Dauer nach einem Meeting, in der sich ein Vampir nicht als Vampir zeigt | Zeit | 10s |
| Kann lüften | Ob der Vampir lüften kann | Umschalten | False |