Ich habe den Text wie gewünscht übersetzt, wobei der englische Originalname der Rolle beibehalten und die deutsche Übersetzung in Klammern hinzugefügt wurde.

---

## Amnesiac
Der **Amnesiac** ist eine neutrale Rolle ohne eigene Siegbedingung. Er hat keine Aufgaben und ist im Grunde genommen „rollenlos“. Er kann sich jedoch an eine Rolle erinnern, indem er die Leiche eines toten Spielers findet. Sobald er sich an seine Rolle erinnert hat, versucht er, mit seiner neuen Siegbedingung zu gewinnen. Wenn sich der Amnesiac an keine Rolle erinnert, sobald nur noch die Mindestanzahl an Crewmitgliedern am Leben ist, wird er zum **Shifter**.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Amnesiac** | Die prozentuale Wahrscheinlichkeit, dass der Amnesiac auftaucht | Prozent | 50% |
| **Amnesiac Gets Arrows** | Ob der Amnesiac Pfeile bekommt, die auf Leichen zeigen | Umschalter | Falsch |
| **Arrow Appear Delay** | Die Verzögerung, bis die Pfeile nach dem Tod einer Person erscheinen | Zeit | 5s |
| **Latest Turn Into Shifter** | Mindestanzahl an lebenden Personen, damit der Amnesiac zum Shifter wird | Zahl | 5 |

---

## Guardian Angel (Schutzengel)
Der **Guardian Angel** ist eine neutrale Rolle, die sich der Fraktion ihres Ziels anschließt. Ihre Aufgabe ist es, ihr Ziel um jeden Preis zu beschützen. Wenn ihr Ziel verliert, verlieren sie ebenfalls.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Guardian Angel** | Die prozentuale Wahrscheinlichkeit, dass der Guardian Angel auftaucht | Prozent | 50% |
| **Protect Cooldown** | Die Abklingzeit der Schutz-Schaltfläche des Guardian Angels | Zeit | 25s |
| **Protect Duration** | Wie lange der Schutz des Guardian Angels anhält | Zeit | 10s |
| **Kill Cooldown Reset on Attack** | Die Abklingzeit des Angreifers, nachdem er das geschützte Ziel angegriffen hat | Zeit | 2.5s |
| **Max Uses** | Wie oft die Schutzfähigkeit verwendet werden kann | Zahl | 5 |
| **Show Protected Player** | Wer sehen kann, wer geschützt ist | Selbst / GA / Selbst + GA / Alle | Selbst |
| **Guardian Angel becomes on Target Dead** | Zu welcher Rolle der Guardian Angel wird, wenn sein Ziel stirbt | Crewmate / Amnesiac / Survivor / Jester | Crewmate |
| **Target Knows GA Exists** | Ob das Ziel des Schutzengels weiß, dass es einen Schutzengel hat | Umschalter | Falsch |
| **GA Knows Targets Role** | Ob der Schutzengel die Rolle seines Ziels kennt | Umschalter | Falsch |

---

## Survivor (Überlebender)
Der **Survivor** ist eine neutrale Rolle, die gewinnt, indem sie einfach überlebt. Wenn jedoch die Lovers oder eine neutrale böse Rolle das Spiel gewinnt, verliert der Survivor. Um dieses Ziel zu erreichen, hat der Survivor zwei Fähigkeiten: die Fähigkeit „**Vest**“, die den Survivor schützt und die Abklingzeit des Angreifers zurücksetzt. Die Fähigkeit „**Blank**“, mit der er die Waffe eines Killers (dies schließt auch den Sheriff ein) mit einer Platzpatrone füllen kann. Wenn der Killer versucht, jemanden zu töten, verfehlt er sein Ziel und seine Abklingzeiten werden wie gewohnt ausgelöst. Wenn der Killer die „Blank“ abfeuert, werden Schilde (z.B. Medic-Schild oder Time Master-Schild) nicht ausgelöst.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Survivor** | Die prozentuale Wahrscheinlichkeit, dass der Survivor auftaucht | Prozent | 50% |
| **Vest Cooldown** | Die Abklingzeit der Vest-Schaltfläche des Survivors | Zeit | 25s |
| **Vest Duration** | Wie lange die Weste des Survivors anhält | Zeit | 10s |
| **Kill Cooldown Reset on Attack** | Die Abklingzeit des Angreifers, nachdem er den verwesten Survivor angegriffen hat | Zeit | 2.5s |
| **Max Uses** | Wie oft die Vest-Fähigkeit verwendet werden kann | Zahl | 5 |
| **Blank Cooldown** | Die Abklingzeit der Blank-Fähigkeit des Survivors | Zeit | 10s |
| **Number Of Blanks** | Die Anzahl der Ladungen der Blank-Fähigkeit des Survivors | Zahl | 5 |

---

## Jester
Der **Jester** ist eine neutrale Rolle mit einer eigenen Siegbedingung. Wenn er nach einer Besprechung herausgewählt wird, endet das Spiel und er gewinnt. Der Jester gewinnt jedoch nicht, wenn die Crewmates, Impostors oder eine andere neutrale Rolle gewinnen.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Jester** | Die prozentuale Wahrscheinlichkeit, dass der Jester auftaucht | Prozent | 50% |
| **Can Button** | Ob der Jester den Knopf drücken kann | Umschalter | Wahr |
| **Has Impostor Vision** | Jester hat Impostor-Sicht | Umschalter | Wahr |
| **Can Vent** | Ob der Jester Lüftungsschächte benutzen kann | Umschalter | Falsch |

---

## Executioner (Henker)
Der **Executioner** ist eine neutrale Rolle mit einer eigenen Siegbedingung. Sein Ziel ist es, einen zu Beginn des Spiels festgelegten Spieler herauszuwählen. Wenn dieser Spieler herausgewählt wird, gewinnt er das Spiel.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Executioner** | Die prozentuale Wahrscheinlichkeit, dass der Executioner auftaucht | Prozent | 50% |
| **Executioner becomes on Target Dead** | Zu welcher Rolle der Executioner wird, wenn sein Ziel stirbt | Crewmate / Amnesiac / Survivor / Jester | Crewmate |
| **Can Button** | Ob der Executioner den Knopf drücken kann | Umschalter | Wahr |

---

## Phantom
Das **Phantom** ist eine neutrale Rolle mit einer eigenen Siegbedingung. Es wird nach seinem Tod halb unsichtbar und muss alle seine Aufgaben erledigen, ohne erwischt zu werden.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Phantom** | Die prozentuale Wahrscheinlichkeit, dass das Phantom auftaucht | Prozent | 50% |
| **When Phantom Can Be Clicked** | Die Anzahl der verbleibenden Aufgaben, wenn das Phantom angeklickt werden kann | Zahl | 5 |

---

## Arsonist (Brandstifter)
Der **Arsonist** ist eine neutrale Rolle mit einer eigenen Siegbedingung. Er hat zwei Fähigkeiten: die eine ist es, andere Spieler mit Benzin zu übergießen. Die andere ist es, alle übergossenen Spieler zu entzünden. Wenn alle Spieler entzündet wurden, gewinnt der Arsonist.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Arsonist** | Die prozentuale Wahrscheinlichkeit, dass der Arsonist auftaucht | Prozent | 50% |
| **Douse Cooldown** | Die Abklingzeit der Douse-Schaltfläche des Arsonist | Zeit | 25s |
| **Douse Duration** | Die Zeit, die man neben einem Ziel stehen muss, um es zu übergießen | Zeit | 1s |
| **Douse Radius** | Die Größe des Douse | Faktor | 1x |
| **Max Player Douse** | Maximale Spieler-Douse | Zahl | 1 |
| **Has Imposter Vision** | Wo der Brandstifter Impostor-Sicht hat | Umschalter | Falsch |
| **Arsonist Game End** | Das Spiel geht weiter, solange der Brandstifter am Leben ist | Umschalter | Falsch |

---

## Glitch
Der **Glitch** ist eine neutrale Rolle mit einer eigenen Siegbedingung. Das Ziel des Glitch ist es, alle zu töten und als Letzter übrig zu bleiben. Der Glitch kann Spieler **hacken**, wodurch diese keine Leichen mehr melden und keine Aufgaben mehr erledigen können. Hacking hindert den gehackten Spieler daran, irgendetwas zu tun, außer sich auf der Karte zu bewegen. Der Glitch kann jemanden **imitieren**, wodurch er genau wie die andere Person aussieht.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Glitch** | Die prozentuale Wahrscheinlichkeit, dass der Glitch auftaucht | Prozent | 50% |
| **Kill Cooldown** | Die Abklingzeit der Tötungs-Schaltfläche des Glitch | Zeit | 30s |
| **Mimic Cooldown** | Die Abklingzeit der Mimik-Schaltfläche des Glitch | Zeit | 30s |
| **Mimic Duration** | Wie lange der Glitch einen Spieler imitieren kann | Zeit | 10s |
| **Hack Cooldown** | Die Abklingzeit der Hack-Schaltfläche des Glitch | Zeit | 30s |
| **Hack Duration** | Wie lange der Glitch einen Spieler hacken kann | Zeit | 10s |
| **Hack Distance** | Die Entfernung, aus der der Glitch jemanden hacken kann | Kurz / Normal / Lang | Kurz |
| **Can Vent** | Ob der Glitch Lüftungsschächte benutzen kann | Umschalter | Falsch |

---

## Juggernaut
Der **Juggernaut** ist eine neutrale Rolle mit einer eigenen Siegbedingung. Das Ziel des Juggernaut ist es, alle zu töten und als Letzter übrig zu bleiben.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Juggernaut** | Die prozentuale Wahrscheinlichkeit, dass der Juggernaut auftaucht | Prozent | 50% |
| **Kill Cooldown** | Die Abklingzeit der Tötungs-Schaltfläche des Juggernaut | Zeit | 25s |
| **Kill Cooldown Reduction** | Die Verringerung der Abklingzeit der Tötungs-Schaltfläche des Juggernaut, nachdem ein Kill gemacht wurde | Zeit | 5s |
| **Can Vent** | Ob der Juggernaut Lüftungsschächte benutzen kann | Umschalter | Falsch |

---

## Werewolf (Werwolf)
Der **Werewolf** ist eine neutrale Rolle mit einer eigenen Siegbedingung. Obwohl der Werwolf eine Tötungs-Schaltfläche hat, kann er sie nur verwenden, wenn er in **Rampage** ist. Sobald der Werwolf in Rage ist, erhält er die Impostor-Sicht und die Fähigkeit zu töten. Im Gegensatz zu den meisten Killern ist seine Abklingzeit jedoch sehr kurz. Der Werwolf muss der letzte verbleibende Killer sein, um das Spiel zu gewinnen.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Werewolf** | Die prozentuale Wahrscheinlichkeit, dass der Werwolf auftaucht | Prozent | 50% |
| **Rampage Cooldown** | Die Abklingzeit der Rampage-Schaltfläche des Werwolfs | Zeit | 25s |
| **Rampage Duration** | Die Dauer der Rampage des Werwolfs | Zeit | 25s |
| **Rampage Kill Cooldown** | Die Abklingzeit der Tötungs-Schaltfläche des Werwolfs | Zeit | 10s |
| **Can Vent when Rampaged** | Ob der Werwolf in Rage Lüftungsschächte benutzen kann | Umschalter | Falsch |

---

## Lawyer (Anwalt)
Der **Lawyer** ist eine neutrale Rolle, die einen Klienten hat. Der Klient könnte ein Impostor oder ein neutraler Killer sein, der kein Lover ist. Je nach den Optionen kann der Klient auch ein Jester sein. Der Lawyer muss, dass sein Klient gewinnt, um selbst zu gewinnen. Sein Klient weiß nicht, dass er sein Klient ist. Wenn sein Klient herausgewählt wird, stirbt der Lawyer mit dem Klienten. Wenn sein Klient stirbt, ändert der Lawyer seine Rolle und wird zu einer anderen Rolle (basierend auf den Einstellungen), die ein anderes Ziel hat, um das Spiel zu gewinnen. Während einer Besprechung kann der Lawyer seine Schutzfähigkeit auf Spieler anwenden, um zu verhindern, dass sie ermordet werden.

So gewinnt der Lawyer:
- Lawyer tot/lebendig, Klient lebendig und Klient gewinnt: Der Lawyer gewinnt zusammen mit dem Team des Klienten.
- Wenn sein Klient Jester ist und der Jester herausgewählt wird, gewinnt der Lawyer zusammen mit dem Jester.

**HINWEIS:**
- Wenn der Klient die Verbindung trennt, wird auch der Lawyer zu einer anderen Rolle, je nach den Einstellungen.
- Der Lawyer muss die Rolle seines Klienten herausfinden, je nach den Optionen.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Lawyer** | Die prozentuale Wahrscheinlichkeit, dass der Lawyer auftaucht | Prozent | 50% |
| **Target Can Be The Jester** | Ob der Lawyer einen Jester als Klienten haben kann | Umschalter | Wahr |
| **Lawyer Becomes On Target Dead** | Zu welcher Rolle der Lawyer wird, wenn sein Ziel stirbt | Crew / Amnesiac / Survivor / Jester | Crew |
| **Lawyer Vision** | Sichtmultiplikator des Lawyers | Faktor | 1x |
| **Lawyer Knows Target Role** | Ob der Anwalt die Rolle seines Ziels sehen kann | Umschalter | Wahr |

---

## Vulture (Geier)
Der **Vulture** ist eine neutrale Rolle, die eine festgelegte Anzahl von Leichen (abhängig von den Optionen) fressen muss, um zu gewinnen. Abhängig von den Optionen erhält der Vulture, wenn ein Spieler stirbt, einen Pfeil, der auf die Leiche zeigt. Wenn ein Vulture im Spiel ist, kann es keinen Altruisten, Janitor oder Necromancer geben.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Vulture** | Die prozentuale Wahrscheinlichkeit, dass der Vulture auftaucht | Prozent | 50% |
| **Devour Cooldown** | Abklingzeit des Verzehrens | Zeit | 25 |
| **Number Of Corpses Needed To Be Eaten** | Anzahl der Leichen, die gefressen werden müssen, um das Spiel zu gewinnen | Zahl | 3 |
| **Can Vent** | Ob der Vulture Lüftungsschächte benutzen kann | Umschalter | Wahr |
| **Show Corpse Arrows** | Pfeile anzeigen, die auf die Leichen zeigen | Umschalter | Wahr |

---

## Shifter (Formwandler)
Der **Shifter** ist eine neutrale Rolle, die die Rolle eines anderen Spielers stehlen kann. Wenn er jedoch versucht, eine Impostor-Rolle zu stehlen, wird er getötet.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Shifter** | Die prozentuale Wahrscheinlichkeit, dass der Shifter auftaucht | Prozent | 50% |
| **Shifter Cooldown** | Abklingzeit des Shifters | Zeit | 30s |
| **Shifter Who Shifts** | Wer die Shifter-Rolle beim Wechseln erhält | NoImps / RegCrew / Nobody | NoImps |
| **Shift Modifiers** | Modifikatoren, die beim Wechseln enthalten sind | Umschalter | Wahr |

---

## Jackal (Schakal)
Der **Jackal** ist Teil eines zusätzlichen Teams, das versucht, alle anderen Spieler zu eliminieren. Der Jackal hat keine Aufgaben und kann Impostors, Crewmates und Neutrals töten. Der Jackal kann (wenn es die Optionen erlauben) einen anderen Spieler als seinen **Sidekick** auswählen. Durch das Erstellen eines Sidekicks werden alle Aufgaben des Sidekicks entfernt und er wird dem Team Jackal hinzugefügt. Der Sidekick verliert seine aktuelle Rolle (außer wenn er ein Lover ist, dann spielt er in zwei Teams). Die Fähigkeit „Sidekick erstellen“ darf nur einmal pro Jackal oder einmal pro Spiel verwendet werden (abhängig von den Optionen). Der Jackal kann auch Impostors zu seinem Sidekick befördern, aber je nach den Optionen wird der Impostor entweder wirklich zum Sidekick und verlässt das Team Impostors, oder er sieht für den Jackal nur wie der Sidekick aus und bleibt, was er war. Auch wenn ein Spy oder Impostor zum Sidekick wird, wird er für die Impostors immer noch rot erscheinen.

Das Team Jackal ermöglicht mehrere neue Spielergebnisse, hier sind einige Beispiele:
- Die Impostors könnten eliminiert werden und die Crew spielt dann gegen das Team Jackal.
- Die Crew könnte eliminiert werden, dann kämpft das Team Jackal gegen die Impostors (Die Crew kann in diesem Szenario immer noch durch Aufgaben gewinnen).

Die Priorität der Siegbedingungen ist wie folgt:
1. Crewmate Mini verliert durch Abstimmung
2. Jester gewinnt durch Abstimmung
3. Arsonist gewinnt
4. Team Impostor gewinnt durch Sabotage
5. Team Crew gewinnt durch Aufgaben (auch möglich, wenn die gesamte Crew tot ist)
6. Lovers unter den letzten drei Spielern gewinnen
7. Team Jackal gewinnt durch zahlenmäßige Überlegenheit (Wenn das Team Jackal eine gleiche oder größere Anzahl an Spielern als die Crew enthält und keine Impostors mehr übrig sind und Team Jackal keine Lover enthält)
8. Team Impostor gewinnt durch zahlenmäßige Überlegenheit (Wenn das Team Impostors eine gleiche oder größere Anzahl an Spielern als die Crew enthält und keine Spieler des Teams Jackal mehr übrig sind und Team Impostors keine Lover enthält)
9. Team Crew gewinnt durch zahlenmäßige Überlegenheit (Wenn keine Spieler des Teams Jackal und des Teams Impostors mehr übrig sind)

**HINWEIS:**
- Der Jackal (und sein Sidekick) können von einem Sheriff getötet werden.
- Ein Jackal kann das Mini nicht ins Visier nehmen, während es heranwächst. Danach kann er es töten oder als Sidekick auswählen.
- Die Crew kann immer noch gewinnen, selbst wenn alle ihre Mitglieder tot sind, wenn sie ihre Aufgaben schnell genug erledigen (deshalb führt die Umwandlung des letzten Crewmitglieds mit verbleibenden Aufgaben in einen Sidekick zu einem Aufgabensieg für die Crew).

Wenn sowohl Impostors als auch Jackals im Spiel sind, wird das Spiel fortgesetzt, auch wenn alle Crewmates tot sind. Crewmates können in diesem Fall immer noch gewinnen, indem sie ihre Aufgaben erledigen. Jackal und Impostor müssen sich gegenseitig töten.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Jackal** | Die prozentuale Wahrscheinlichkeit, dass der Jackal auftaucht | Prozent | 50% |
| **Kill Cooldown** | Tötungs-Abklingzeit | Zeit | 25s |
| **Jackal and Sidekick have Impostor vision** | Ob der Jackal Impostor-Sicht hat | Umschalter | Wahr |
| **Can Vent** | Ob der Jackal Lüftungsschächte benutzen kann | Umschalter | Wahr |
| **Can Create a Sidekick** | Ja/Nein | Umschalter | Wahr |
| **Create Sidekick Cooldown** | Abklingzeit, bevor ein Sidekick erstellt werden kann | Umschalter | Wahr |
| **Jackals can make an Impostor to their Sidekick** | Ja/Nein (um zu verhindern, dass ein Jackal einen Impostor zu einem Sidekick macht, wenn er die Fähigkeit auf einen Impostor anwendet. Er sieht den Impostor als Sidekick, aber der Impostor wird nicht zum Sidekick konvertiert. Wenn diese Option auf „Nein“ gesetzt ist, können sich Jackal und Sidekick gegenseitig töten.) | Umschalter | Wahr |
| **Jackals promoted from Sidekick can create a Sidekick** | Ja/Nein (um zu verhindern, dass das Jackal-Team wächst) | Umschalter | Wahr |

---

## Sidekick
Wird während des Spiels durch die Fähigkeit „Sidekick erstellen“ des Jackals einem Spieler zugewiesen und schließt sich dem Jackal in seinem Bestreben an, alle anderen Spieler zu eliminieren. Nach dem Tod des Jackals (abhängig von den Optionen) kann er selbst zum **Jackal** befördert werden und möglicherweise sogar einen eigenen Sidekick zuweisen.

**HINWEIS:**
- Ein Spieler, der zu einem Sidekick wird, verliert seine vorherige Rolle und seine Aufgaben (falls er welche hatte).
- Der Sidekick kann von einem Sheriff getötet werden.
- Der Sidekick kann das Mini nicht ins Visier nehmen, während es heranwächst.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Jackal/Sidekick Kill Cooldown** | Verwendet die gleiche Tötungs-Abklingzeit-Einstellung wie der Jackal | Zeit | 25s |
| **Sidekick gets promoted to Jackal on Jackal death** | Ja/Nein | Umschalter | Falsch |
| **Sidekick Can Kill** | Ob der Sidekick die Tötungsfähigkeit hat | Umschalter | Wahr |
| **Sidekick Can Vent** | Ob der Sidekick Lüftungsschächte benutzen kann | Umschalter | Wahr |

---

## Bomber
Der **Bomber** ist eine neutrale Rolle, die Bomben an anderen Spielern anbringen kann, die dann entweder für den Bomber töten oder selbst sterben, wenn der Timer abläuft.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Bomber** | Die prozentuale Wahrscheinlichkeit, dass der Bomber auftaucht | Prozent | 50% |
| **Place Bomb Cooldown** | Die Abklingzeit zum Platzieren der Bombe | Zeit | 25s |
| **Place Bomb Timer Delay** | Die Zeit, die es dauert, bis das Bombenopfer herausfindet, dass es eine Bombe bei sich hat | Zeit | 5s |
| **Bomb Timer** | Die Zeit, die es dauert, bis die Bombe explodiert | Zeit | 20s |
| **Bomb Indicator** | Bombenanzeige alle X Sekunden | Zeit | 5s |
| **Hot Potato Mode** | Hot-Potato-Modus aktiviert | Umschalter | Falsch |
| **Can Vent** | Ob der Bomber Lüftungsschächte benutzen kann | Umschalter | Falsch |

---

## Joker
Der **Joker** ist eine neutrale Rolle, die Lockvögel von anderen Crewmates platzieren kann. Um zu gewinnen, muss der Joker eine bestimmte Anzahl dieser Lockvögel töten lassen.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Joker** | Die prozentuale Wahrscheinlichkeit, dass der Joker auftaucht | Prozent | 50% |
| **Decoy Cooldown** | Die Abklingzeit der Decoy-Fähigkeit des Jokers | Zeit | 25s |
| **Number Of Decoys Needed To Be Killed** | Anzahl der Lockvögel, die getötet werden müssen, um das Spiel zu gewinnen | Zahl | 3 |

---

## Poltergeist
Der **Poltergeist** ist eine neutrale Rolle mit einer eigenen Siegbedingung. Er wird nach seinem Tod halb unsichtbar und muss eine ausreichende Anzahl falscher Leichen melden lassen, ohne erwischt zu werden. Falsche Leichen können von der Crew entfernt werden, indem sie 5 Sekunden lang neben ihnen stehen.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Poltergeist** | Die prozentuale Wahrscheinlichkeit, dass der Poltergeist auftaucht | Prozent | 50% |
| **Prank Cooldown** | Die Abklingzeit für die Verwendung der Prank-Fähigkeit des Poltergeists | Zeit | 25s |
| **Number Of Bodies Needed To Be Reported** | Anzahl der Leichen, die gemeldet werden müssen, um das Spiel zu gewinnen | Zahl | 3 |

---

## Doomsayer (Unheilsverkünder)
Der **Doomsayer** ist eine neutrale Rolle mit einer eigenen Siegbedingung. Während Besprechungen hat der Doomsayer die Fähigkeit, die Rolle eines Crewmates zu erraten und ihn zu ermorden. Um zu gewinnen, muss der Doomsayer die erforderliche Anzahl von Rollen korrekt erraten.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Doomsayer** | Die prozentuale Wahrscheinlichkeit, dass der Doomsayer auftaucht | Prozent | 50% |
| **Observe Cooldown** | Die Abklingzeit für die Verwendung der Observe-Fähigkeit des Doomsayers | Zeit | 25s |
| **Number Of Guesses Needed** | Anzahl der korrekten Mord-Errater, die zum Gewinnen des Spiels benötigt werden | Zahl | 3 |

---

## Pelican (Pelikan)
Der **Pelican** ist eine neutrale Rolle mit einer eigenen Siegbedingung. Er kann Spieler ganz verschlingen, aber sie sterben erst, wenn eine Besprechung einberufen wird. Wenn der Pelican getötet wird, bevor eine Besprechung einberufen wird, werden alle derzeit verschluckten Spieler freigelassen.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Pelican** | Die prozentuale Wahrscheinlichkeit, dass der Pelican auftaucht | Prozent | 50% |
| **Devour Cooldown** | Die Abklingzeit der Devour-Fähigkeit des Pelicans | Zeit | 25s |
| **Can Vent** | Ob der Pelican Lüftungsschächte benutzen kann | Umschalter | Falsch |

---

## Plaguebearer (Seuchenträger)
Der **Plaguebearer** ist eine neutrale Rolle mit einer eigenen Siegbedingung und der Fähigkeit, sich in eine andere Rolle zu verwandeln. Der Plaguebearer hat eine Fähigkeit, die es ihm ermöglicht, andere Spieler zu **infizieren**. Sobald ein Spieler infiziert ist, kann er durch Interaktion mit anderen Spielern diese ebenfalls infizieren. Sobald alle Spieler infiziert sind, wird der Plaguebearer zu **Pestilence** (Pest). Die Pest ist eine unbesiegbare Kraft, die nur durch Herauswählen getötet werden kann; selbst der Tod ihres Liebhabers tötet sie nicht. Der Plaguebearer oder die Pest muss der letzte verbleibende Killer sein, um das Spiel zu gewinnen.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Plaguebearer** | Die prozentuale Wahrscheinlichkeit, dass der Plaguebearer auftaucht | Prozent | 50% |
| **Infect Cooldown** | Die Abklingzeit der Infect-Schaltfläche des Plaguebearers | Zeit | 25s |
| **Pestilence Smite Cooldown** | Die Abklingzeit der Smite-Fähigkeit der Pest | Zeit | 25s |
| **Pestilence Can Vent** | Ob die Pest Lüftungsschächte benutzen kann | Umschalter | Falsch |

---

## Baker (Bäcker)
Der **Baker** ist eine neutrale Rolle mit einer eigenen Siegbedingung und der Fähigkeit, sich in eine andere Rolle zu verwandeln. Der Baker hat die Fähigkeit, anderen Spielern **Brot** zu geben. Wenn genügend Spieler Brot erhalten haben, wird der Baker zu **Famine** (Hungersnot). Wenn weniger als 3 Spieler am Leben sind und er sich noch nicht verwandelt hat, stirbt der Baker an Hunger. Alle Spieler ohne Brot sterben in der Runde nach der Verwandlung der Hungersnot an Hunger. Wenn sie vorher getötet werden, tritt der Hunger nicht ein. Spieler mit Brot überleben 3 weitere Runden, bevor sie verhungern, und werden benachrichtigt, dass die Hungersnot begonnen hat. Die Hungersnot hat die Fähigkeit, den Hunger eines Spielers um eine Runde zu beschleunigen. Die Hungersnot ist eine unbesiegbare Kraft, die nur durch Herauswählen getötet werden kann; selbst der Tod ihres Liebhabers tötet sie nicht. Die Hungersnot muss der letzte verbleibende Killer sein, um das Spiel zu gewinnen.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Baker** | Die prozentuale Wahrscheinlichkeit, dass der Baker auftaucht | Prozent | 50% |
| **Bread Cooldown** | Die Abklingzeit der Brot-Fähigkeit des Bäckers | Zeit | 25s |
| **Bread Count** | Die Anzahl der Spieler, die Brot haben müssen, damit die Hungersnot beginnt | Zahl | 3 |
| **Famine Starve Cooldown** | Die Abklingzeit der Starve-Fähigkeit der Hungersnot | Zeit | 25s |
| **Rounds To Starve** | Die Anzahl der Runden, bevor ein Spieler während der Hungersnot verhungert | Zahl | 3 |
| **Famine Can Vent** | Ob die Hungersnot Lüftungsschächte benutzen kann | Umschalter | Falsch |

---

## Berserker
Der **Berserker** ist eine neutrale Rolle mit einer eigenen Siegbedingung und der Fähigkeit, sich in eine andere Rolle zu verwandeln. Der Berserker hat die Fähigkeit zu töten. Nach dem ersten Kill wird die Abklingzeit des Berserkers halbiert. Nach dem zweiten Kill erhält der Berserker die **Berserk**-Fähigkeit, die dazu führt, dass jeder Spieler, der mit ihm interagiert, stirbt. Wenn 3 Spieler getötet wurden, wird der Berserker zu **War** (Krieg). Der Krieg ist eine unbesiegbare Kraft, die nur durch Herauswählen getötet werden kann; selbst der Tod ihres Liebhabers tötet sie nicht. Der Krieg hat die Fähigkeit, 2 Spieler in einem einzigen Angriff zu töten, wenn ihre Opfer nahe beieinander sind. Der Berserker oder der Krieg muss der letzte verbleibende Killer sein, um das Spiel zu gewinnen.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Berserker** | Die prozentuale Wahrscheinlichkeit, dass der Berserker auftaucht | Prozent | 50% |
| **Kill Cooldown** | Die Abklingzeit der Tötungs-Fähigkeit des Berserkers | Zeit | 25s |
| **Berserk Cooldown** | Die Abklingzeit der Berserk-Fähigkeit des Berserkers | Zeit | 25s |
| **Berserk Duration** | Die Dauer der Berserk-Fähigkeit des Berserkers | Zeit | 10s |
| **War Kill Cooldown** | Die Abklingzeit der Tötungs-Fähigkeit des Krieges | Zeit | 25s |
| **War Can Vent** | Ob der Krieg Lüftungsschächte benutzen kann | Umschalter | Falsch |

---

## Reaper (Sensenmann)
Der **Reaper** ist eine neutrale Rolle mit einer eigenen Siegbedingung und der Fähigkeit, sich in eine andere Rolle zu verwandeln. Der Reaper hat eine Fähigkeit, die es ihm ermöglicht, die **Seelen** von Spielern zu sammeln, wenn sie sterben. Die Seelen können entweder direkt von toten Körpern gesammelt werden oder automatisch, wenn ein markiertes Ziel getötet wird. Sobald genügend Seelen gesammelt wurden, wird der Reaper zu **Death** (Tod). Der Tod ist eine unbesiegbare Kraft, die nur durch Herauswählen getötet werden kann; selbst der Tod ihres Liebhabers tötet sie nicht. Der Reaper oder der Tod muss der letzte verbleibende Killer sein, um das Spiel zu gewinnen.

**Spieloptionen**
| Name | Beschreibung | Typ | Standard |
|---|---|---|---|
| **Reaper** | Die prozentuale Wahrscheinlichkeit, dass der Reaper auftaucht | Prozent | 50% |
| **Soul Cooldown** | Die Abklingzeit der Soul-Fähigkeit des Reapers | Zeit | 25s |
| **Death Kill Cooldown** | Die Abklingzeit der Kill-Fähigkeit des Todes | Zeit | 25s |
| **Death Can Vent** | Ob der Tod Lüftungsschächte benutzen kann | Umschalter | Falsch |