# Aufbau des User Interfaces
In diesem Abschnitt werden die einzelnen Themenbereiche benannt und ihre Inhalte (in ganzen Sätzen) definiert. 
Die Anwendung ist wie ein Buch aufgebaut, wobei jeder Themenbereich ein Kapitel umfasst. Ein Themenbereich definiert einen Aspekt der Anwendung, mit ihren Unterkategorien. 

***
[Struktur](#Struktur)
- [0. Grundstruktur](#0-grundstruktur-eines-kapitels)<br>
- [1. landing_page](#1-landing_page--Startseite)<br>
- [2. table_of_contents](#2-table_of_contents--inhaltsverzeichnis)<br>
- [3. main_page](#3-main_page--hauptseite)<br>
- [4. routine_tracking](#4-routine_tracking--routinentracking)<br>
- [5. friend_collection](#5-friend_collection--freundebuch)<br>
- [6. resources](#6-resources--ressourcen)<br>

[Anhang](#anhang)<br>

***

## Struktur | [Regularien](Regularien)
### 0. Grundstruktur eines Kapitels
- Jede Seite der Anwendung ist am unteren Bildrand mit mit Navigationsreitern ausgestattet. Diese unterstützen dass Inhaltsverzeichnis und dienen zum schnellen Wechseln zwischen den Seiten. 
- Jede Seite der Anwendung ist mit einem Knopf ausgestattet, welcher das Einstellungsmenü öffnet.

***

### 1. landing_page | [Startseite](landing_page-%7C-Startseite)
<ins> Beschreibung Allgemein: </ins> <br>
Die landing_page beschreibt die erste Seite der App, die der User nach dem Start sieht.

<ins> Beschreibung Tutorial: </ins> <br>
/

***

### 2. table_of_contents | [Inhaltsverzeichnis](table_of_contents-%7C-Inhaltsverzeichnis)
<ins> Beschreibung Allgemein: </ins> <br>
Der table_of_contents beschreibt das Inhaltsverzeichnis unserer Anwendung. Hier gelangt der User, mithilfe von Verlinkungen, auf die verschiedenen Seiten unserer Anwendung. Die Einträge des Inhaltsverzeichnis stimmen mit den Navigationsreitern überein. 

<ins> Beschreibung Tutorial: </ins> <br>
Das Tutorial des table_of_contents dient zur Erklärung der Bedienung des Inhaltsverzeichnisses und der einzelnen Reiter. 

***

### 3. main_page | [Hauptseite](main_page-%7C-Hauptseite)
<ins> Beschreibung Allgemein: </ins> <br>
Die main_page zeigt den vom User ausgewählten Charakter umgeben von Symbolen, die seine wichtigsten (= favorisiert & dringlich) Aufgaben visualisieren. 

![Priorisierung Aufgaben](https://github.com/user-attachments/assets/0c4016d6-c5c4-49a4-97e5-0a869d244c64)

<ins> Beschreibung Tutorial: </ins> <br>
Das Tutorial der main_page dient zur Erklärung der Aufgaben und ihrer Priorisierung. 

***

### 4. routine_tracking | [Routinentracking](routine_tracking-%7C-Routinentracking)
#### 4.1 routine_tracking_overview | Übersicht des Routinentrackings
<ins> Beschreibung Allgemein: </ins> <br>
Durch Routinen kann der Nutzer seine Verhaltensangewohnheiten tracken. Routinen fragen den Nutzer, ob dieser eine Aufgabe erledigt hat. Der Nutzer muss dabei selber bewerten wie gut er diese Aufgabe erledigt hat.

Eigenschaften von Routinen:
- Titel
- Aufgaben Beschreibung
- Zeitpunkt der Abfragen (z.B. einmal Täglich Abends 18Uhr)
- Bewertungskriterium (eine Routine kann eine oder mehrere verschiedende Kriterien haben)
  - Erledigt/Nicht Erledigt (zwei Knöpfe)
  - Zahlenbereich (Slider oder einzugebende Zahl (min und max Wert))
  - Ereignisbeschreibung für z.B. Gefühlstagebuch etc. (ein Textfeld)
  - Auswahl vorgegebener Aussagen (Mehrer Buttons, welche man Auswählen kann)


<ins> Beschreibung Tutorial: </ins> <br>
ihren dazugehörigen Werkzeugen (= Hinzufügen, Bearbeiten´, etc.)

<ins> Anforderungen: </ins> <br>

#### 4.2 routine_tracking_detailview | Detailansicht des Routinentrackings
<ins> Beschreibung Allgemein: </ins> <br>



<ins> Beschreibung Tutorial: </ins> <br>

***

### 5. friend_collection | [Freundebuch](friend_collection-%7C-Freundebuch)
![Stilvorschlag](https://github.com/user-attachments/assets/f2f57572-75b1-4d5d-8a94-1bbd0f670421)
#### 5.1 friend_collection_me | Meine Seite (im Freundebuch)
<ins> Beschreibung Allgemein: </ins> <br>
Die friend_collection_me Seite ermöglicht das vermerken der persönlichen Informationen des Users und zeigt diese in Optik eines Freundebuchs an. Die Daten können im nachhinein noch bearbeitet werden. Die Informationen werden zusätzlich dafür genutzt um in den Büchern seiner Freunde angezeigt zu werden. Zusätzlich werden hier Auszeichnungen angezeigt, die man durch das erledigen der Routinen erhalten kann.

<ins> Beschreibung Tutorial: </ins> <br>
Das Tutorial des friend_collection_me dient dazu die Funktion der Seite vorzustellen und zu erklären wie Daten eingetragen und bearbeitet werden können.

#### 5.2 friend_collection_birthday_calender | Geburtstagskalender (im Freundebuch)
<ins> Beschreibung Allgemein: </ins> <br>
Der friend_collection_birthday_calender dient als Übersicht über die Geburtstage der befreundeten Personen des Users. Zusätzlich ist es eine Art Inhaltsverzeichnis, welches das einfache springen zu den jeweiligen Seiten der befreundeten Personen ermöglicht und die Navigation vereinfacht. 

<ins> Beschreibung Tutorial: </ins> <br>
Das Tutorial des friend_collection_birthday_calender dient dazu die Navigation zwischen den  Freundebuchseiten zu erklären.

#### 5.3 friend_collection_friend | Freunde Seite (im Freundebuch)
<ins> Beschreibung Allgemein: </ins> <br>
Die friend_collection_friend bildet die einzelnen Seiten der jeweiligen befreundeten Personen der User ab und zeigt die detaillierte Übersicht der Person. 

<ins> Beschreibung Tutorial: </ins> <br>
Das Tutorial der friend_collection_friend Seite erklärt die einzelnen Attribute der befreundeten Person. 

***

### 6. resources | [Ressourcen](resources-%7C-Ressourcen)
<ins> Beschreibung Allgemein: </ins> <br>
Bei den Ressourcen hat man die Möglichkeit sich Hilfsangebote und Tipps(z.B. wie trinkt man genügend Wasser) zeigen zu lassen. Ressourcen sind Hochschulpsychlogen der jeweiligen Hochschulen und eine ambulante Anlaufstelle für jede Stadt.

<ins> Beschreibung Tutorial: </ins> <br>
- Filter einmal ausprobieren

***

## Anhang
### Erste Skizze
![App-Konzept-1](https://github.com/user-attachments/assets/847a34df-cae2-42b4-9860-955dc36634a2)
