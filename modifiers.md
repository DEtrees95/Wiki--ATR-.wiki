Alles klar, hier ist die deutsche Übersetzung deines Textes, wobei die englischen Namen beibehalten und die Anweisungen befolgt wurden:

## Bait (Köder)
**Angewandt auf: Crewmates**\
Das Töten des Bait führt dazu, dass der Killer automatisch einen Selbstreport auslöst.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Bait | Die prozentuale Wahrscheinlichkeit, dass Bait erscheint | Prozentsatz | 50 % |
| Bait Minimum Delay | Die minimale Zeit, die der Killer des Bait hat, um den Report auszulösen | Zeit | 0s |
| Bait Maximum Delay | Die maximale Zeit, die der Killer des Bait hat, um den Report auszulösen | Zeit | 1s |

---
## Diseased (Krank)
**Angewandt auf: Crewmates**\
Das Töten des Diseased verdreifacht den Kill-Cooldown des Killers.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Diseased | Die prozentuale Wahrscheinlichkeit, dass Diseased erscheint | Prozentsatz | 50 % |
| Kill Multiplier | Um wie viel sich der Kill-Cooldown des Impostors erhöht | Faktor | 3x |

---
## Torch (Fackel)
**Angewandt auf: Crewmates**\
Die Sicht des Torch wird nicht verringert, wenn die Lichter sabotiert sind.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Torch | Die prozentuale Wahrscheinlichkeit, dass Torch erscheint | Prozentsatz | 50 % |

---
## Multitasker
**Angewandt auf: Crewmates**\
Ein Spieler mit diesem Modifier kann alle Aufgaben, Konsolen und Türen-Minispiele durchschauen.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Multitasker | Die prozentuale Wahrscheinlichkeit, dass Multitasker erscheint | Prozentsatz | 50 % |
| Multitasker Alpha | Die prozentuale Deckkraft aller Minispiele | Prozentsatz | 50 % |

---
## Blind
**Angewandt auf: Crewmates**\
Die Report-Taste des Blind leuchtet nicht auf.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Blind | Die prozentuale Wahrscheinlichkeit, dass Blind erscheint | Prozentsatz | 50 % |

---
## Swapper (Tauscher)
**Angewandt auf: Crewmates**\
Der Swapper ist ein Modifier, der es dem Crewmate ermöglicht, die Stimmen von 2 Spielern während eines Meetings zu tauschen.\
Alle Stimmen für den ersten Spieler werden stattdessen für den zweiten Spieler gezählt und umgekehrt.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Swapper | Die prozentuale Wahrscheinlichkeit, dass Swapper erscheint | Prozentsatz | 50 % |
| Swapper Can Button | Ob der Swapper den Notfall-Button drücken kann | Umschalter | True |
| Swap After Voting | Kann der Swapper nach der Abstimmung tauschen | Umschalter | True |

---
## Drunk (Betrunken)
**Angewandt auf: All**\
Die Steuerung des Drunk ist invertiert.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Drunk | Die prozentuale Wahrscheinlichkeit, dass Drunk erscheint | Prozentsatz | 50 % |
| Round Limit | Die Anzahl der Runden, für die der Effekt des Drunk anhält | Anzahl | 2 |

---
## Button Barry
**Angewandt auf: All**\
Button Barry hat die Fähigkeit, von überall auf der Karte ein Meeting einzuberufen, sogar während Sabotagen.\
Er hat die gleiche Anzahl an Meetings wie ein normaler Spieler.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Button Barry | Die prozentuale Wahrscheinlichkeit, dass Button Barry erscheint | Prozentsatz | 50 % |
| Enabled After Round | Der Button kann erst nach dieser Anzahl von Runden verwendet werden | Anzahl | 2 |

---
## Flash
**Angewandt auf: All**\
Der Flash bewegt sich mit der doppelten Geschwindigkeit eines normalen Spielers.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Flash | Die prozentuale Wahrscheinlichkeit, dass Flash erscheint | Prozentsatz | 50 % |
| Speed | Wie schnell sich der Flash im Vergleich zu einem normalen Spieler bewegt | Faktor | 1.25x |

---
## Giant (Riese)
**Angewandt auf: All**\
Der Giant ist ein riesiger Crewmate, der eine verringerte Laufgeschwindigkeit hat.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Giant | Die prozentuale Wahrscheinlichkeit, dass Giant erscheint | Prozentsatz | 50 % |
| Speed | Wie schnell sich der Giant im Vergleich zu einem normalen Spieler bewegt | Faktor | 0.75x |

---
## Lovers (Liebende)
**Angewandt auf: All**\
Die Lovers sind zwei Spieler, die miteinander verbunden sind.\
Diese beiden Spieler werden zufällig zwischen Crewmates und Impostors ausgewählt.\
Ihr Hauptziel ist es, gemeinsam am Leben zu bleiben.\
Wenn sie beide zu den letzten 3 Spielern gehören, gewinnen sie.\
Dafür haben sie Zugriff auf einen privaten Chat, der nur für sie zwischen den Meetings sichtbar ist.\
Sie können jedoch auch mit ihrem jeweiligen Team gewinnen, weshalb die Lovers die Rolle des anderen nicht kennen.

Die Lovers haben eine zweite Siegbedingung: Der Lover, der stirbt, weil sein Partner getötet wurde, wird in der nächsten Runde zum Avenger (Rächer).\
Der Avenger muss den Spieler töten, der für den Tod seines Lovers verantwortlich ist, damit beide Lovers gewinnen.\
Der Avenger ist für alle unsichtbar, bis er sich in einer bestimmten Entfernung zu seinem Ziel befindet.\
Ein Pfeil zeigt dem Ziel an, dass der Avenger auf dem Weg zu ihm ist.\
Wenn Avenger Activate Time auf „After Meeting“ eingestellt ist, spawnt der Avenger in einem zufälligen, unverschlossenen Vent.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Lovers | Die prozentuale Wahrscheinlichkeit, dass Lovers erscheint | Prozentsatz | 50 % |
| Both Lovers Die | Ob der andere Lover automatisch stirbt, wenn der eine stirbt | Umschalter | True |
| Loving Impostor Probability | Die Wahrscheinlichkeit, dass ein Lover ein Impostor ist | Prozentsatz | 20 % |
| Neutral Roles Can Be Lovers | Ob ein Lover eine neutrale Rolle sein kann | Umschalter | True |
| Lovers Can Kill Each Other | Ob Lovers sich gegenseitig töten können, wenn sie eine Tötungsfähigkeit haben | Umschalter | False |
| Lovers Can Be Avenged | Lovers können gerächt werden | Umschalter | True |
| Avenger Activate Time | Avenger-Aktivierungszeit | Immediately / After Meeting | Immediately |
| Avenger Kill Cooldown | Avenger-Kill-Cooldown | Zeit | 25s |
| Avenger Reveal Distance | Avenger-Aufdeck-Distanz | Anzahl | 5 |
| Avenger Update Interval | Avenger-Pfeil-Update-Intervall | Zeit | 5s |

---
## Sleuth (Detektiv)
**Angewandt auf: All**\
Der Sleuth ist ein Crewmate, der Informationen erhält, wenn er Leichen meldet.\
Während Meetings kann der Sleuth die Rollen aller Spieler sehen, die er gemeldet hat.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Sleuth | Die prozentuale Wahrscheinlichkeit, dass Sleuth erscheint | Prozentsatz | 50 % |

---
## Tiebreaker
**Angewandt auf: All**\
Bei einem Unentschieden bei der Abstimmung wird die Stimme des Tiebreaker durchgesetzt.\
Wenn er einen anderen Spieler gewählt hat, wird dieser hinausgeworfen.\
Wenn der Tiebreaker der Bürgermeister (Mayor) ist, gilt dies für die **erste** Stimme des Bürgermeisters.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Tiebreaker | Die prozentuale Wahrscheinlichkeit, dass Tiebreaker erscheint | Prozentsatz | 50 % |

---
## Bloody (Blutig)
**Angewandt auf: All**\
Wenn er getötet wird, hinterlässt der Bloody Modifier für x-Sekunden eine Spur auf seinem Killer. Die Spur hat die Farbe der getöteten Person. Impostor-, Neutral- oder Crewmate-Rollen können diesen Modifier haben.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Bloody | Die prozentuale Wahrscheinlichkeit, dass Bloody erscheint | Prozentsatz | 50 % |
| Trail duration | Die Zeit, bevor ein Blutspritzer verblasst | Zeit | 10s |

---
## VIP
**Angewandt auf: All**\
Jeder kann vom VIP (Very Important Player) Modifier betroffen sein.\
Der VIP zeigt allen mit einem Aufleuchten, wenn er stirbt.

Teams:
- Impostor = Rot
- Neutral = Blau
- Crewmate = Gelb

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| VIP | Die prozentuale Wahrscheinlichkeit, dass VIP erscheint | Prozentsatz | 50 % |

---
## Indomitable (Unbezwingbar)
**Angewandt auf: All**\
Ein Spieler mit diesem Modifier kann in einem Meeting nicht ermordet werden.\
Ein Bildschirmblitz zeigt sowohl dem Attentäter als auch dem Spieler an, wenn dies versucht wurde.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Indomitable | Die prozentuale Wahrscheinlichkeit, dass Indomitable erscheint | Prozentsatz | 50 % |

---
## Radar
**Angewandt auf: All**\
Ein Spieler mit diesem Modifier hat einen Pfeil, der auf den nächsten Spieler zeigt.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Radar | Die prozentuale Wahrscheinlichkeit, dass Radar erscheint | Prozentsatz | 50 % |

---
## Mini
**Angewandt auf: All**\
Der Charakter des Mini ist kleiner und daher für alle im Spiel sichtbar.\
Der Mini kann nicht getötet werden, bis er 18 Jahre alt wird, kann aber rausgewählt werden.
**Impostor/Neutral Killer Mini:**
- Während er heranwächst, verdoppelt sich der Kill-Cooldown. Wenn er ausgewachsen ist, beträgt sein Kill-Cooldown 2/3 des Standard-Wertes.
- Wenn er aus dem Schiff geworfen wird, ist alles in Ordnung.

**Crewmate Mini:**
- Der Crewmate Mini zielt darauf ab, die Stärke seiner Unbesiegbarkeit im frühen Spiel auszuspielen.
- Wenn er rausgewählt wird, bevor er 18 wird, verlieren alle. Überlege also zweimal, bevor du einen Mini hinauswählst.

**Neutral Mini:**
- Wenn er aus dem Schiff geworfen wird, ist alles in Ordnung, außer für den Jester.
- Wenn der Jester Mini rausgewählt wird, endet das Spiel mit einem Jester-Sieg.

**HINWEIS:**
- Wenn ein Sheriff versucht, den Mini zu töten, bevor er ausgewachsen ist, passiert nichts.
- Jeder Killer kann den Impostor/Neutral Mini töten, aber nur wenn er ausgewachsen ist.
- Wenn die primäre Rolle des Mini richtig erraten wird, stirbt er wie jede andere Rolle und es passiert nichts weiter.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Mini | Die prozentuale Wahrscheinlichkeit, dass Mini erscheint | Prozentsatz | 50 % |
| Mini Grows Up In Meeting | Ob der Mini während eines Meetings ausgewachsen ist | Umschalter | False |

---
## Chameleon (Chamäleon)
**Angewandt auf: All**\
Der Chameleon wird (teilweise oder vollständig) unsichtbar, wenn er für x-Sekunden stillsteht (abhängig von den Einstellungen).\
\
**HINWEIS**
- Du kannst Fähigkeiten nutzen, während du unsichtbar bist; nur Bewegung macht dich wieder sichtbar.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Chameleon | Die prozentuale Wahrscheinlichkeit, dass Chameleon erscheint | Prozentsatz | 50 % |
| Time Until Fading Starts | Zeit, bis das Verblassen beginnt | Zeit | 3s |
| Fade Duration | Dauer des Verblassens | Zeit | 1s |
| Minimum Visibility | Minimale Sichtbarkeit | Faktor | 0 % |

---
## EMP
**Angewandt auf: All**\
Der EMP hat die Fähigkeit, die Cooldowns jeder Fähigkeit jedes Spielers zurückzusetzen.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| EMP | Die prozentuale Wahrscheinlichkeit, dass EMP erscheint | Prozentsatz | 50 % |
| Max Charges | Die Anzahl der Male, die der EMP verwendet werden kann | Anzahl | 3 |

---
## Professional
**Angewandt auf: Killers**\
Professional ist ein Killer-only-Modifier, der dazu führt, dass jede Leiche sofort verschwindet.\
Wenn jedoch jemand anderes in den Radius des Kills kommt, wird die Leiche gemeldet.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Professional | Die prozentuale Wahrscheinlichkeit, dass Professional erscheint | Prozentsatz | 50 % |

---
## Disperser
**Angewandt auf: Impostors**\
Disperser ist ein Button-Modifier, der den Impostors die Fähigkeit gibt, jeden Spieler zu einem zufälligen Vent zu teleportieren.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Disperser | Die prozentuale Wahrscheinlichkeit, dass Disperser erscheint | Prozentsatz | 50 % |

---
## Underdog
**Angewandt auf: Impostors**\
Der Underdog ist ein Modifier mit einem verlängerten Kill-Cooldown.\
Wenn er der einzige verbleibende Impostor ist, wird sein Kill-Cooldown verkürzt.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Underdog | Die prozentuale Wahrscheinlichkeit, dass Underdog erscheint | Prozentsatz | 50 % |
| Kill Cooldown Bonus | Die Zeit, die zum Kill-Cooldown des Underdog hinzugefügt oder von ihm entfernt wird | Zeit | 5s |
| Increased Kill Cooldown | Ob der Kill-Cooldown des Underdog erhöht wird, wenn 2+ Impostors am Leben sind | Umschalter | True |

---
## Double Shot
**Angewandt auf: Impostors**\
Double Shot ist ein Modifier, der dem Impostor ein zusätzliches Leben beim Attentat gewährt.\
Sobald sie ihr Leben verbraucht haben, wird dies durch einen roten Blitz angezeigt\
und sie können die Person, die sie falsch geraten haben, für den Rest des Meetings nicht mehr erraten.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Double Shot | Die prozentuale Wahrscheinlichkeit, dass Double Shot erscheint | Prozentsatz | 50 % |

---
## Ruthless
**Angewandt auf: Impostors**\
Ruthless ist ein Modifier, der es dem Impostor ermöglicht, durch Medic-Schilde, GA-Schutz, Survivor-Westen & Veteran-Alarme zu töten.\
Der Impostor stirbt jedoch weiterhin, wenn der Veteran im Alarmzustand ist.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Ruthless | Die prozentuale Wahrscheinlichkeit, dass Ruthless erscheint | Prozentsatz | 50 % |

---
## Confuse
**Angewandt auf: Impostors**\
Confuse ist ein Button-Modifier, der es dem Impostor ermöglicht, die Steuerung aller Crewmates umzukehren.\
\
**HINWEIS**
- Wenn ein Crewmate den Drunk-Modifier hat, wird seine Steuerung vorübergehend normalisiert.

**Spieleinstellungen**
| Name | Beschreibung | Typ | Standard |
|----------|:-------------:|:------:|:------:|
| Confuse | Die prozentuale Wahrscheinlichkeit, dass Confuse erscheint | Prozentsatz | 50 % |
| Confuse Cooldown | Der Cooldown der Confuse-Fähigkeit | Zeit | 30s |
| Confuse Duration | Die Dauer der Confuse-Fähigkeit | Zeit | 5s |