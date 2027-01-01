## [1.2.7] - 2027-01-01

Sicherheitsrelease. Keine Funktionsänderungen.

### Sicherheit

- **Electron 44.13.4.** Der aktuelle Stand der Reihe 44.
- **`axios` 1.23.0.** Unter bestimmten Umständen konnte eine Anfrage an eine andere Adresse gehen als vorgesehen. Die App gibt die Adresse der Shelf immer vollständig an und war davon nicht betroffen.
- **`vue-i18n` 11.4.26.** Behebt weitere Meldungen zu Cross-Site-Scripting. Die App nutzt die betroffenen Stellen nicht (#157).
- **`semver` und `js-yaml` aktualisiert.** Beide gehören zur Update-Prüfung und ließen sich mit präparierten Eingaben ausbremsen.
- **Das Installationspaket enthält nur noch, was die App zum Laufen braucht.** Bisher landeten auch Dateien aus dem Projektordner darin.

### Intern

- **Build-Werkzeuge aktualisiert,** darunter `vite`, `tar`, `node-gyp`, `minimatch` und `cross-spawn`. Damit sind auch die in 1.2.6 offen gebliebenen Meldungen zu `electron-builder` erledigt.

---

## [1.2.6] - 2026-11-06

Sicherheitsrelease. Keine Funktionsänderungen.

### Sicherheit

- **Electron 44.** Die bisherige Reihe 41 bekommt keine Korrekturen mehr, darunter fehlte unter anderem die Reaktion auf ein kompromittiertes Zwischenzertifikat. Enthält Chromium 152 und Node 24.
- **Anmelde-Header bleiben bei Weiterleitungen, wo sie hingehören.** `follow-redirects` ist aktualisiert, die Bibliothek hinter den Verbindungen zur Shelf.
- **`vue-i18n` und `vue` aktualisiert.** Behebt Meldungen zu Cross-Site-Scripting. Die App nutzte die betroffenen Stellen nicht, die Korrekturen sind trotzdem drin.

### Intern

- **Build-Werkzeuge aktualisiert,** darunter `vite`, `vitest`, `undici`, `shell-quote` und `fast-uri`.
- **Sechs Meldungen mittlerer Stufe zu `electron-builder` bleiben offen.** Sie betreffen nur das Packen, die vorgeschlagene Lösung wäre eine ältere Hauptversion.

---

## [1.2.5] - 2026-11-06

### Geändert

- **Die Wunschliste ist entfallen.** Herz, Menüpunkt und Seite sind weg, Listen leisten dasselbe. Auf der Shelf werden vorhandene Einträge beim Update zu einer normalen Liste „Merkliste“, die beim nächsten Abgleich hier erscheint. Vormerkungen ohne Shelf bleiben in der lokalen Datenbank, werden aber nicht mehr angezeigt.

---

## [1.2.4] - 2026-10-03

### Behoben

- **Das Kaufdatum ging beim Abgleich mit der Shelf verloren.** Wurde ein Film über die TMDb-Suche angelegt, kam beim ersten Abgleich nur der TMDb-Bezug auf der Shelf an. Kaufdatum, Kaufpreis, Medium, Edition, Region, Lagerort und Zustand fehlten dort. Weil der Abgleich die Server-Fassung gleich wieder zurückholte, verschwanden die Angaben anschließend auch in der App. Jetzt gehen sie direkt mit. **Wer betroffen ist:** die Angaben einmal neu eintragen und abgleichen, das bringt sie an beide Stellen (#150).
- **Dasselbe galt für Filme, die beim Abgleich einer Liste neu angelegt wurden.** Dort fehlten die Angaben zum Exemplar sogar ohne TMDb-Bezug (#150).
- **„Hinzugefügt am“ kommt jetzt auf der Shelf an.** Das Datum lässt sich in der App ändern, und die Liste „Neueste“ sortiert danach. Auf die Shelf ging es aber nie, dort stand stattdessen der Zeitpunkt des Abgleichs. Ein auf 2009 datierter Film erschien deshalb auf der Shelf als Neuzugang, in der App dagegen weit hinten. Setzt eine aktuelle Shelf voraus, bei einer älteren bleibt alles wie bisher (#150).
- **Neue Filme bekommen nachts das richtige Datum vorgeschlagen.** Zwischen Mitternacht und 1 bzw. 2 Uhr stand bei „Hinzugefügt am“ noch der Vortag (#150).

---

## [1.2.3] - 2026-10-03

Sicherheitsrelease. Keine Funktionsänderungen — die Punkte unten betreffen Bibliotheken, die mit der App ausgeliefert werden, und erreichen die Installation deshalb nur über eine neue Version.

### Sicherheit

- **Die Netzwerkbibliothek der App ist auf den neuesten Stand gebracht.** Über axios laufen alle Verbindungen nach außen: zur Shelf, zu TMDb und Jellyfin, für Cover-Downloads und die Update-Prüfung. Die bisherige Version hatte zwölf bekannte Schwachstellen. Am ehesten ausnutzbar war eine, bei der ein Server mit einer präparierten Weiterleitung die App minutenlang beschäftigen konnte. Die übrigen ließen sich nur zusammen mit einem weiteren Fehler ausnutzen, etwa über manipulierte Kopfzeilen oder Weiterleitungen trotz Verbots. Aktualisiert auf axios 1.20.0 (#147).
- **Electron 41.10.7.** Behebt unter anderem eine Lücke, durch die Fenster, die aus einer abgeschotteten Seite heraus geöffnet werden, deren Einschränkungen nicht übernahmen, und eine, durch die Seiten über die Protokolle `file:` und `http:` fremde Inhalte lesen konnten. Die App zeigt nur ihre eigenen Seiten und hat eingebettete Webansichten abgeschaltet, war also kaum angreifbar — die Korrekturen kommen trotzdem mit (#147).

### Intern

- **Sicherheitsmeldungen zu `undici`, `brace-expansion` und `fast-uri` abgearbeitet.** Alle drei sind Werkzeuge des Bauvorgangs (u. a. für das Herunterladen der Electron-Dateien) und nicht Teil der ausgelieferten App (#147).
- **`http-cache-semantics` bleibt vorerst offen.** Für die gemeldete Lücke gibt es noch keine korrigierte Version. Die Bibliothek läuft nur beim Bauen, und die Lücke setzt einen Zwischenspeicher voraus, den sich mehrere Nutzer teilen — beides trifft hier nicht zu.

---

## [1.2.2] - 2026-09-27

Sicherheitsrelease. Keine Funktionsänderungen — die drei Punkte unten betreffen Bibliotheken, die mit der App ausgeliefert werden, und erreichen die Installation deshalb nur über eine neue Version.

### Sicherheit

- **Eine präparierte Backup-Datei konnte die App beim Einlesen zum Absturz bringen.** Die ZIP-Bibliothek legte den Speicher für einen Eintrag nach der Größe an, die in der Datei *behauptet* wird, bevor sie diese mit den tatsächlich vorhandenen Daten abglich. Eine 105 Byte kleine Datei konnte so eine Speicheranforderung im Gigabyte-Bereich auslösen und den Programmabbruch erzwingen. Betroffen war das Wiederherstellen einer `.ms`-Datei aus fremder Quelle; aktualisiert auf adm-zip 0.6.1 (#144).
- **Dieselbe Bibliothek folgte beim Entpacken Verknüpfungen im Zielordner.** Damit ließen sich theoretisch Dateien außerhalb des Zielordners überschreiben. Die Wiederherstellung packt in einen frisch angelegten Ordner mit zufälligem Namen aus, weshalb die Lücke hier kaum auszunutzen war — geschlossen wurde sie trotzdem (#144).
- **Die Update-Prüfung ist gegen präparierte Update-Daten gehärtet.** Der YAML-Leser, mit dem der Updater die Versionsinformationen vom Server liest, konnte über verschachtelte Verweise beliebig lange rechnen. Ausnutzbar nur für jemanden, der die Verbindung zum Update-Server kontrolliert; aktualisiert auf js-yaml 4.3.2 (#144).

### Intern

- **Die Testläufe laufen wieder auf GitHubs Maschinen.** Der eigene Runner aus 1.2.1 wurde nur zu angekündigten Zeiten gestartet — unangekündigte Sicherheitsmeldungen fanden deshalb keine Maschine und wurden nach 24 Stunden Wartezeit abgeräumt, ohne je geprüft worden zu sein (#143).
- **Die Installer-Zwischenstände werden nach einem Tag gelöscht statt nach 90.** Sie dienen nur der Übergabe zwischen den Bau- und Veröffentlichungsschritten; als Anhang der Veröffentlichung bleiben die Installer unverändert erhalten. Der Speicherplatz für Bauartefakte war damit vollgelaufen (#143).
- **Sicherheitsmeldungen zu `fast-uri`, `@xmldom/xmldom` und `browserslist` abgearbeitet.** Alle drei sind indirekte Werkzeuge des Bauvorgangs und nicht Teil der ausgelieferten App (#141).

---

## [1.2.1] - 2026-08-23

### Behoben

- **Die FSK-Siegel fehlten.** In der Filmansicht stand statt der Alterskennzeichnung nur das Symbol für ein fehlendes Bild. Der Pfad zum Siegel wurde erst beim Anzeigen zusammengesetzt und blieb dabei absolut — in der installierten App suchte er deshalb im Wurzelverzeichnis des Rechners statt im Programmordner. In der Entwicklungsfassung fiel das nicht auf, weil dort anders ausgeliefert wird.

### Intern

- Die Testläufe auf GitHub laufen jetzt auf einem eigenen Runner statt auf geliehenen Maschinen. Einzige Ausnahme ist der Windows-Installer: dessen Datenbankmodul lässt sich nur auf Windows selbst übersetzen.

---

## [1.2.0] - 2026-08-20

### Neu

- **Angemeldete Geräte sehen und abmelden.** Unter *Einstellungen → Zugriffe* stehen die Geräte und verbundenen Apps, die auf dein Konto zugreifen — mit dem Datum der letzten Nutzung. Was du nicht wiedererkennst, meldest du dort ab; wer sein Notebook verliert, musste dafür bisher in die Weboberfläche. Der eigene Zugang ist gekennzeichnet, und wer ihn widerruft, wird vorher gefragt.
- **Wunschliste.** Ein Herz in der Filmansicht merkt einen Titel vor, eine eigene Seite zeigt alle vorgemerkten. Nicht zu verwechseln mit der Sammlung: ein Titel kann vorgemerkt sein und trotzdem im Regal stehen. Die Vormerkung wird sofort gespeichert, auch ohne Netz, und geht beim nächsten Abgleich zur Shelf.

---

## [1.1.3-linux] - 2026-08-17

Testpaket, nur für Linux gebaut.

### Behoben

- **Das Update unter Linux scheiterte mit "Command pkexec exited with code 127".** Die Installation lief über `pkexec` mit abgeschaltetem eigenen Abfrage-Dialog — ohne laufenden Polkit-Agenten bricht das ab, und die Rohmeldung sagte niemandem, was zu tun ist. Das geladene Paket geht jetzt an die grafische Paketverwaltung, die ihre eigene Rechteabfrage mitbringt. Klappt auch das nicht, nennt die App den Pfad zum Paket und den Befehl zum Nachinstallieren.

---

## [1.1.2] - 2026-08-17

### Neu

- **Die saisonalen Themes verzieren das Logo.** Bei Weihnachten sitzt eine Nikolausmütze auf dem Logo in der Titelleiste, bei Halloween ein Kürbis, im Sommer eine Sonne. Reines Beiwerk, sonst ändert sich nichts.

### Behoben

- **Ein entfernter Jellyfin-Server kam zurück.** "Trennen" löschte nur Token und Benutzerkennung; Adresse und Benutzername blieben gespeichert und standen beim nächsten Öffnen wieder im Formular. War das Token weg, gab es überhaupt keinen Knopf mehr, um den Server loszuwerden — nur das vorausgefüllte Login. Trennen entfernt jetzt alles, und im nicht verbundenen Zustand steht "Server entfernen" bereit.
- **Der Autostart-Schalter sprang zurück.** Der Eintrag wurde mit Startargument gesetzt, beim Auslesen aber ohne abgefragt — Windows vergleicht beides und meldete daraufhin "aus", obwohl der Autostart eingetragen war.
- **Verweise auf die Einstellungen landeten im falschen Bereich.** Die Links aus dem Abgleich, der TMDb-Suche und dem Onboarding öffneten immer den zuerst gezeigten Bereich statt Verbindung beziehungsweise TMDb.

### Intern

- Der Bereich "Erscheinungsbild" ist aufgelöst: Design und Sprache stehen jetzt unter "Allgemein", die Bereichsliste ist alphabetisch sortiert.

---

## [1.1.1] - 2026-08-15

### Behoben

- **Die Zählung meldete sich erst beim nächsten Start.** Die Kennung fährt auf der Versionsabfrage mit, und die läuft nur beim App-Start, beim Öffnen der Einstellungen und auf Knopfdruck — wer den Schalter umlegt, hat alle drei gerade hinter sich. Es passierte also sichtbar nichts, und die Installation tauchte erst später auf. Dasselbe galt für die Zustimmung im Onboarding: ausgerechnet der Moment, in dem man zustimmt, wurde nicht gezählt. Beide melden jetzt sofort (#120).

### Intern

- Kommentare, Testnamen und Doku verwenden durchgehend echte Umlaute statt `ae`/`oe`/`ue` (#121).

---

## [1.1.0] - 2026-08-15

Bewertung und Folgenstand erreichen die Shelf jetzt tatsächlich — und die
Synchronisation sagt endlich, was sie überträgt.

### Neu

- **Das verbundene Konto steht in den Einstellungen.** Bisher zeigte die App nirgends, mit welchem Konto sie bei der Shelf angemeldet ist. Das fällt erst auf, wenn es das falsche ist: Bewertungen kommen dann zwar an, tauchen in der Shelf aber nicht auf, weil dort nach dem angemeldeten Nutzer gefiltert wird. Unter Verbindung stehen jetzt Name, E-Mail und Kennung, dazu ein Knopf zum erneuten Prüfen. Läuft die Anmeldung ab, steht das im Klartext da (#116).
- **Die Installation lässt sich freiwillig mitzählen.** Ein Schalter unter Updates, standardmäßig aus. Eingeschaltet fährt bei der ohnehin stattfindenden Versionsabfrage eine zufällige Kennung und die installierte Version mit — an movieshelf.info, nicht an deine Shelf, ohne Bezug zu deinem Konto und ohne IP-Adresse. Beim ersten Start wird einmal gefragt, mit "Nein" als Vorauswahl (#118).

### Behoben

- **Die Vorschau verschwieg, was zur Shelf geht.** Unter "Desktop → Shelf" stand nur der Titel, ohne ein Wort dazu, was sich ändert — der Absatz mit den geänderten Feldern fehlte in dieser Liste, während die Gegenrichtung ihn längst hatte (#117).
- **Offene Bewertungen galten als "keine Änderungen".** Bewertung und Folgenstand hängen bewusst nicht am Zeitstempel des Films, sonst löste jeder Sternklick eine vollständige Übertragung aus. Dadurch fielen sie aus der Zählung: die Seite meldete "Aktuell", obwohl etwas anstand. Beide erscheinen jetzt in der Vorschau, Folgen je Serie zusammengefasst (#117).
- **Fehlermeldungen zu Folgen nannten eine Datenbank-Kennung.** Statt "Folge 4711" steht dort jetzt die Serie mit dem Folgentitel (#117).

### Intern

- Die winget-Einreichung trägt die Release-Notizen je Sprache nach. komac kennt dafür keinen Schalter und schreibt sie nur ins Standard-Locale, das seit 1.0.0 englisch ist — ohne diesen Schritt stünde deutscher Text in der englischen Manifest-Datei. Feature-Releases brauchen dafür ab jetzt einen Abschnitt in `CHANGELOG.en.md` (#115).

**Hinweis:** Bewertung und Folgenstand setzen die Shelf ab 2.41.2 voraus. Bis
dahin schlug das Übertragen fehl beziehungsweise kam beim Abgleich nie an.

---

## [1.0.0] - 2026-08-15

Die Oberfläche folgt jetzt durchgehend der Web Shelf. Weil damit kaum eine Ansicht
unverändert bleibt, trägt diese Ausgabe die 1.0.0.

### Neu

- **Die Optik entspricht der Web Shelf.** Rose statt Indigo als Markenfarbe, Glasflächen statt flacher Karten, und dieselben zehn Farbschemata — darunter Weihnachten, Halloween und Sommer. Umgesetzt über die Farbpalette selbst statt über einzelne Ansichten: die Skalen werden aus der Akzentfarbe abgeleitet, weshalb jede Stelle dem gewählten Schema folgt. Die saisonalen Schemata tragen zusätzlich einen eigenen Flächenton, weil Weihnachten ohne Tannengrün nur ein zweites Rot wäre (#107).
- **Dashboard nach dem Vorbild der Shelf.** Ein Hero-Bereich mit wechselnden Empfehlungen, darunter waagrecht scrollende Reihen für "Neu dabei", Filme und Serien. Die Suchleiste sitzt wie dort auf der Unterkante des Hero und führt in die Filmliste. Die Kennzahlen sind von der Startseite in einen eigenen Punkt der Seitenleiste gewandert (#113).
- **Eigene Bewertung mit fünf Sternen.** Getrennt von der TMDb-Note, die weiterhin daneben steht. Ein erneuter Klick auf denselben Stern nimmt die Bewertung zurück (#109).
- **Die FSK wird endlich angezeigt.** Das Feld liess sich seit jeher erfassen, tauchte in der Detailansicht aber nirgends auf. Jetzt steht dort das Siegel, für Altersstufen ohne eigenes Siegel eine Textangabe (#109).
- **Gesehen-Stand je Folge und Staffel.** Serien liessen sich importieren, aber kein Fortschritt festhalten — die Datenbank kannte das Feld gar nicht. Die Staffelzeile zeigt jetzt "3/8" statt der blossen Folgenzahl. Eine Staffel gilt erst als gesehen, wenn jede Folge markiert ist (#111).
- **Bewertung und Folgenstand gehen zur Shelf.** Beides wird in beide Richtungen abgeglichen, wie schon der Gesehen-Stand bei Filmen. Setzt die Shelf ab 2.41.0 voraus (#112).
- **Duplikate finden.** Ein neuer Bereich in den Einstellungen sucht mehrfach vorhandene Filme — über dieselbe TMDb-Kennung und über Titel und Jahr. Film und Serie gleichen Namens gelten nicht als Dublette (#110).
- **TMDb läuft im Online-Betrieb über die Shelf.** Wer angemeldet ist, braucht keinen eigenen TMDb-Schlüssel mehr; im Alleinbetrieb bleibt es beim eigenen Schlüssel (#105).

### Behoben

- **Die Sortierung beachtete Gross- und Kleinschreibung.** Dadurch stand "EUReKA" vor "Emergency Room" — in der Liste wie im Dashboard. Betroffen waren auch Boxset-Inhalte, Suche, Listennamen und Schauspieler (#109).
- **Frisch geholte Filme galten als offen.** Beim Anlegen aus dem Abgleich blieb der gemerkte Gesehen-Stand leer, die Zeile zählte als "noch nicht übertragen" und der nächste Abgleich schob einen Stand hinauf, den die Shelf längst hatte (#103).
- **"Von TMDb laden" brauchte zwei Aufrufe.** Die Videos kommen jetzt mit dem Datensatz zusammen, wie im Serien-Zweig ohnehin schon (#104).

### Intern

- Die winget-Beschreibung ist zweisprachig vorbereitet; ab dieser Ausgabe wird `en-US` das Standard-Locale (#106).

---

## [0.25.5] - 2026-08-13

### Behoben

- **Der in der Shelf gesetzte Gesehen-Stand kam nie hier an.** Die Gegenrichtung funktionierte seit 0.25.4, der Rückweg nicht: Die Übernahme hing an einem Zeitvergleich zwischen dem lokalen Änderungsdatum und dem der Shelf. Wer hier einen Film umschaltet, setzt damit das lokale Datum auf jetzt - liegt es danach vor dem der Shelf, war deren Stand für genau diesen Film dauerhaft ausgesperrt, auch beim Vollabgleich. Der Schutz davor, eine noch nicht übertragene Markierung zu überschreiben, kommt jetzt allein aus dem gemerkten Stand der letzten Übertragung. Der trägt die Aussage "steht noch aus" ohnehin genau; stimmt er mit dem lokalen Wert überein, gibt es hier nichts zu schützen und die Shelf gibt den Ton an. Die Android-App handhabt es seit jeher so.
- **Die Abgleich-Vorschau verschwieg Gesehen-Änderungen.** Sie vergleicht eine feste Liste von Feldern, und "gesehen" war keines davon. Ein Film, an dem sich nur der Gesehen-Stand geändert hatte, erschien deshalb als "keine Änderung" - obwohl der Abgleich ihn sehr wohl übernommen hätte. Die Vorschau meldete "nichts zu tun", während etwas anstand.

### Intern

- **Toter Pfad für die Gegenrichtung entfernt.** `applyWatchedFromServer()` war seit 0.25.4 vorhanden, aber nie verdrahtet - weder als IPC-Kanal noch als Aufruf. Der Pull läuft vollständig über das Einspielen des Films; ein zweiter Weg für dieselbe Sache hätte nur die Frage aufgeworfen, welcher von beiden gilt.

---

## [0.25.4] - 2026-08-12

### Behoben

- **Der Gesehen-Stand kam nie bei der Shelf an.** Was hier als gesehen markiert wurde, blieb dauerhaft auf diesem Rechner: Der Abgleich überträgt eine feste Liste von Feldern, und "gesehen" ist keines davon - es hängt am Benutzer, nicht am Film, und hat einen eigenen Endpunkt. Der Abgleich bringt offene Markierungen jetzt einzeln zur Shelf und merkt sich den bestätigten Stand, sodass nichts doppelt übertragen wird und nichts liegenbleibt. Bei einem Boxset gehen seine Teile einzeln hinaus, denn ihr Stand bestimmt den der Hülle. Schlägt eine Übertragung fehl, steht sie im Fehlerprotokoll statt stillschweigend zu verschwinden.
- **Die Vorschau des Vollabgleichs zeigte das Falsche.** Sie holte nur die Änderungen seit dem letzten Abgleich, während anschliessend ein Vollabgleich lief - war das Wasserzeichen aktuell, blieb sie leer und es sah aus, als gäbe es gar keine Vorschau. Bestätigt wurde damit etwas anderes als das, was dann geschah.
- **Die Statistik wies keinen Gesehen-Stand aus.** Die Zahl wurde längst berechnet, aber nirgends angezeigt. Die Übersicht zeigt jetzt "Gesehen" samt Anteil und "Serien" - im selben Format wie die Weboberfläche.

---

## [0.25.3] - 2026-08-12

### Behoben

- **Boxsets standen dauerhaft als ungesehen da.** Ein Boxset schaut niemand - man schaut die Filme darin, und deshalb bekam die Hülle nie eine eigene Markierung. In der Übersicht stand eine Sammlung damit für immer als ungesehen, auch wenn längst jeder Teil geschaut war. Der Stand eines Boxsets wird jetzt aus seinen Teilen abgeleitet: gesehen ist es erst, wenn wirklich alle enthaltenen Filme gesehen sind - ein halb geschautes Boxset als "gesehen" auszuweisen wäre die unangenehmere Unwahrheit. Passend dazu markiert das Auge am Boxset nun alle enthaltenen Filme statt der Hülle; ihr eigener Wert bleibt unberührt, er stünde sonst als zweite Wahrheit neben der Ableitung. Web-Oberfläche und Android-App verhalten sich ab sofort genauso.

### Intern

- **Sicherheitsmeldung zu nanoid behoben.** Die Bibliothek kam über postcss als indirekte Abhängigkeit herein und konnte bei benutzerdefinierten Generatoren mit Größe 0 endlos laufen. Betroffen war damit nur die Aufbereitung der Stile beim Bauen, nicht die laufende Anwendung - aktualisiert wurde trotzdem (3.3.16 auf 3.3.18).

---

## [0.25.2] - 2026-08-11

### Neu

- **Möglichkeit, die Entwicklung zu unterstützen.** Der Info-Bereich in den Einstellungen hat eine eigene Karte mit Verweis auf Buy Me a Coffee. Die App bleibt kostenlos und quelloffen - der Hinweis ist rein freiwillig und taucht an keiner anderen Stelle auf.

---

## [0.25.1] - 2026-08-06

### Behoben

- **"Import starten" im Jellyfin-Bereich tat nichts.** Die Auswahl der Bibliotheken wurde unverändert an den Hintergrundprozess gereicht; dabei brach der Aufruf sofort ab, weil sich die Auswahlliste in dieser Form nicht übertragen lässt. Der Import startete deshalb nie - ohne Fortschritt, ohne Ergebnis und ohne Fehlermeldung. Die Auswahl wird jetzt als einfache Liste übergeben, und Fehler im verbundenen Bereich werden angezeigt, statt stillschweigend zu verschwinden (#93).
- **Importierte Titel hatten keine Besetzung.** Der Import schrieb die Schauspieler nur in das Namensfeld; die Detailansicht zeigt die Besetzung aber aus den verknüpften Personen. Jetzt legt der Import sie als richtige Datensätze samt Rollenname und Portrait an - mit hinterlegtem TMDb-Schlüssel aus den TMDb-Credits, sonst aus den Angaben des Jellyfin-Servers. Bereits bekannte Personen werden wiederverwendet statt doppelt angelegt (#93).
- **Importierte Titel hatten keinen Trailer.** Weder Jellyfins hinterlegte Trailer noch die Videos von TMDb wurden ausgewertet. Beide Quellen werden jetzt berücksichtigt, TMDb hat Vorrang (#93).
- **Gelöschte Titel liessen sich nicht erneut importieren.** Ein gelöschter Film bleibt in der Datenbank liegen, bis die Shelf die Löschung bestätigt - ohne Abgleich also dauerhaft. Der Import überging ihn deshalb bei jedem Lauf. Der Jellyfin-Bereich hat jetzt den Schalter "Gelöschte Titel erneut übernehmen": damit wird ein solcher Film wieder aufgenommen und mit frischen Daten, Bildern und Besetzung gefüllt. Ohne den Schalter bleibt es beim bisherigen Verhalten (#93).
- **Schauspieler ohne Shelf-Kennung liessen sich nicht speichern.** Das Anlegen brach mit einem Datenbankfehler ab, sobald ein Schauspieler nicht von der Shelf stammte (#93).
- **Kein Hinweis auf den nötigen Abgleich im Online-Modus.** Der Import legt die Titel in der lokalen Datenbank an. Wer die App mit einer Shelf verbindet, sah die übernommenen Filme deshalb nirgends. Der Jellyfin-Bereich weist jetzt darauf hin und verlinkt nach dem Import direkt auf den Abgleich (#93).

### Intern

- **Einreichung bei winget repariert.** Die Übergabe an winget lief über eine fremde Aktion und scheiterte mit einer irreführenden Rechte-Meldung; tatsächlich fehlte dem Token eine Berechtigung. Der Ablauf ruft das Werkzeug jetzt direkt auf und meldet Fehler ungefiltert (#92).

---

## [0.25.0] - 2026-08-06

### Neu

- **Filme und Serien aus Jellyfin übernehmen.** Die Einstellungen haben einen neuen Bereich "Jellyfin": Server-Adresse, Benutzer und Passwort eintragen, Bibliotheken auswählen, Import starten. Übernommen werden Filme und Serien samt Staffeln, Episoden, Covern, Hintergrundbildern und dem Gesehen-Status aus Jellyfin. Titel, die bereits in der Sammlung stehen, werden übersprungen - erkannt an der TMDb-Kennung, ersatzweise an Titel und Jahr. Ein zweiter Durchlauf legt also nichts doppelt an (#88).
- **Abgleich der Jellyfin-Daten mit TMDb.** Jellyfin liefert seine Metadaten in der Sprache des Servers und mitunter selbst überschrieben. Auf Wunsch holt die App deshalb beim Import den Datensatz von TMDb in der Sprache der App nach und ordnet Titel, denen Jellyfin keine TMDb-Kennung mitgibt, über Titel und Jahr zu - damit landen sie später auch auf der Shelf als vollwertiger TMDb-Eintrag. Felder, zu denen TMDb nichts liefert, behalten den Wert aus Jellyfin. Die Option lässt sich abschalten und setzt einen hinterlegten TMDb-Schlüssel voraus (#88).
- **Info-Bereich in den Einstellungen.** Zeigt Version, die verwendeten Electron-, Chromium- und Node-Versionen, das System, den Speicherort der Daten samt Schaltfläche zum Öffnen des Ordners sowie Verweise auf Webseite, Quellcode, Versionsübersicht und Fehlermeldung. Dazu die Herkunftsangaben zu TMDb und Jellyfin (#88).

### Intern

- **Sicherheitshinweise der Abhängigkeiten abgearbeitet.** Fünf offene Meldungen zu `brace-expansion`, `fast-uri` und `undici` betrafen ausschliesslich Werkzeuge des Bau- und Testvorgangs, nicht die App selbst; sie sind über die Sperrdatei geschlossen (#89).
- **Testwerkzeuge nicht mehr im Installationspaket.** `@playwright/test` und `electron-playwright-helpers` standen unter den Produktionsabhängigkeiten und wurden dadurch mit ausgeliefert. Sie sind jetzt Entwicklungsabhängigkeiten (#90).

---

## [0.24.1] - 2026-08-02

### Behoben

- **Box-Sets zeigten die falschen Filme.** Beim Abgleich mit der Shelf wurde die Zugehörigkeit eines Films zu seinem Box-Set mit der falschen Kennung gespeichert. Dadurch tauchten in einem Box-Set fremde Filme auf, während die meisten Box-Sets gar keinen Inhalt mehr anzeigten. Die Zuordnung wird jetzt korrekt übersetzt und beim ersten Start nach dem Update automatisch repariert - ein erneuter Abgleich ist dafür nicht nötig (#85).
- **Die App liess sich von aussen nicht beenden.** Da das Schliessen grundsätzlich ins Tray führte, blieb die Anwendung auch beim Herunterfahren des Rechners als Prozess zurück. Nur der Weg über "Beenden" im Tray-Menü hat sauber beendet (#86).

### Intern

- **Tests:** Die Oberflächen-Tests liefen seit ihrer Einführung durchgehend ins Leere - ursächlich war das blockierte Beenden, in dessen Folge sich jede weitere Testinstanz selbst aussperrte. Dazu kamen Testanweisungen, die Bedienelemente an Stellen suchten, an denen es sie nie gab. Beides ist behoben, die Suite läuft vollständig durch (#86).

---

## [0.24.0] - 2026-08-02

### Neu

- **Box-Sets lassen sich direkt in der Filmliste aufklappen.** Ein Klick auf das Box-Set-Badge dreht die Karte um und zeigt die enthaltenen Filme mit Jahr und Gesehen-Markierung - jeder Eintrag springt direkt zum Film, ohne Umweg über die Detailseite (#84).
- **Gesehen-Status für Box-Set-Inhalte.** Enthaltene Filme sind in der Filmliste ausgeblendet, dadurch liess sich ihr Gesehen-Status bisher nirgends umschalten. Das geht jetzt sowohl auf der Kartenrückseite als auch in der Detailansicht des Box-Sets (#84).
- **Aufgeräumte Filmkarte.** Der Hover-Effekt zeigt die Aktionen als einheitliche Icon-Reihe statt einer breiten Schaltflächenleiste, das Medienformat steht in einem eigenen Badge mit passendem Symbol statt in der gedrehten Ecke - dadurch verschwindet die Bewertung nicht mehr darunter - und die Angabe "Film" beziehungsweise "Serie" entfällt, weil sie sich aus der Ansicht ergibt (#84).

### Behoben

- **Schauspielerbilder wurden nicht mehr angezeigt.** Die App gab beim Laden entfernter Medien ihren lokalen Dateipfad als Herkunft an, woraufhin der Hotlink-Schutz der Medien-Domain die Bilder abwies. Sie werden nun ohne Herkunftsangabe geladen; das betrifft alle entfernten Medien, nicht nur Schauspielerfotos. Nebenbei verlässt der lokale Dateipfad die App nicht mehr (#84).
- **Unschärfe beim Überfahren einer Karte.** Das Cover wurde beim Hover vergrössert, wodurch Symbole und Badges verwaschen wirkten. Die Karte hebt sich jetzt an, statt zu wachsen (#84).

### Intern

- **winget:** Der Versuch, ein Paket-Logo ins Manifest aufzunehmen, wurde von der winget-Validierung abgelehnt - das Feld `Icons` ist verifizierten Herausgebern vorbehalten. Der vorbereitete Block bleibt für später liegen, der Hintergrund steht in `packaging/winget/README.md` (#81).

---

## [0.23.0] - 2026-08-02

### Neu

- **Tray-Menü kann mehr als öffnen und beenden.** Über das Icon in der Taskleiste lassen sich jetzt direkt ein Film oder eine Serie anlegen - der Typ ist im Formular schon vorbelegt und die Überschrift sagt, was gerade entsteht. Dazu kommt ein Eintrag "Einstellungen" (#82).
- **Update-Hinweis im Tray.** Steht eine neuere Version bereit, bekommt das Tray-Icon einen grünen Punkt, der Tooltip nennt die Version und das Menü zeigt "Update x.y.z verfügbar" - ein Klick springt direkt in den Updates-Bereich der Einstellungen. Der Hinweis ist damit auch sichtbar, wenn das Fenster geschlossen im Tray liegt (#82).

### Behoben

- **Statistiken:** Die Kachel "Filme gesamt" zählte Serien mit, obwohl sie daneben noch einmal separat ausgewiesen wurden. Filmbezogene Auswertungen (Gesamtlaufzeit, Genres, Jahre, Laufzeit-Verteilung, gesehen, Durchschnittsbewertung) beziehen sich jetzt durchgehend nur auf Filme - wie in der Shelf (#75).

### Intern

- **winget:** Das Paket kann ein Logo mitgeben - der `Icons`-Block für das defaultLocale-Manifest liegt samt 256er-Icon unter `packaging/winget/` bereit und muss einmalig in den winget-pkgs-PR übernommen werden (#81).
- **Abhängigkeiten:** electron-updater 6.8.9, app-builder-lib und postcss 8.5.25 samt tar-Override gegen offene Advisories aktualisiert (#76, #77, #78).
- **Projekt:** LICENSE, README, SECURITY und Issue-Vorlagen ergänzt (#80).

---

## [0.22.0] - 2026-07-24

### Neu

- **Physische Sammlungs-Felder pro Titel.** Edition/Auflage, Regionalcode, Standort im Regal, Kaufdatum, Kaufpreis und Zustand lassen sich jetzt beim Anlegen und Bearbeiten erfassen und werden in der Detailansicht angezeigt. Die Felder werden mit der Shelf synchronisiert (Pull sowie Push beim Anlegen und Bearbeiten) und stehen auch in der Android-App zur Verfügung (#74).

---

## [0.21.2] - 2026-07-21

### Behoben

- **Sync:** Der Staffel-Abgleich beim Push (#66, #67) hat auf der Shelf tatsächlich nie etwas gelöscht - `apiGet('/movies/{id}')` liefert eine einzelne API-Resource gewrappt in `{ data: {...} }`, es wurde aber direkt auf `remote.seasons` zugegriffen. Dadurch war die Menge der Server-Staffeln strukturell immer leer und überzählige Shelf-Staffeln wurden nie erkannt. Fehler in diesem Schritt werden jetzt außerdem protokolliert statt komplett verschluckt zu werden (#68).

---

## [0.21.1] - 2026-07-21

### Behoben

- **Sync:** Der Staffel-Abgleich beim Push (#66) lief nur für Filme mit ausstehenden Metadaten-Änderungen ("dirty") - eine Serie ohne solche Änderungen, aber mit falscher Staffelanzahl auf der Shelf, wurde beim Push komplett übersprungen. `push()` prüft jetzt alle bereits synchronisierten Serien unabhängig vom dirty-Status (#67).

---

## [0.21.0] - 2026-07-21

Sync-Verhalten grundlegend überarbeitet: statt "Shelf ist Master" bestimmt jetzt die Sync-Richtung, wessen Stand gilt.

### Neu

- **Sync-Vorschau warnt bei Filmen, die nur auf einer Seite bekannt sind.** Beim Vollsync zeigt die Vorschau jetzt separat an, welche Filme nur auf der Shelf oder nur auf diesem Gerät existieren (Badges "Nicht hier" / "Nicht auf Shelf"). Standardmäßig ist nichts ausgewählt - "fehlt hier" kann genauso "auf diesem Gerät noch nie synchronisiert" bedeuten wie "bewusst entfernt". Nur explizit angekreuzte Filme werden über einen eigenen Bestätigen-Button gelöscht, nie automatisch (#66).

### Behoben

- **Sync:** Staffeln wurden bislang einseitig von der Shelf diktiert ("Shelf ist Master") - eine auf der Shelf fälschlich importierte Staffel (z. B. durch einen alten Import-Bug) überschrieb beim Pull die korrekten lokalen Daten. Jetzt gerichtetes Spiegeln: Push macht die Staffeln der Shelf 1:1 wie lokal (inkl. Entfernen überzähliger Shelf-Staffeln), Pull macht die lokalen Staffeln 1:1 wie auf der Shelf. Wer synct, bestimmt die Richtung (#66).
- **Sync:** Filme wurden beim Vollsync fälschlich lokal gelöscht, wenn sie zwar nicht gelöscht, aber nur "nicht in Sammlung" markiert waren (z. B. Wunschliste) - beide Fälle sahen für die App identisch aus ("fehlt im Export"). Löschungen werden jetzt ausschließlich über das explizite Shelf-Flag erkannt. Benötigt Shelf >= 2.31.0 (#66).

---

## [0.20.1] - 2026-07-21

### Behoben

- **Sync:** Beim erstmaligen Hochladen einer neuen Serie fehlte der `seasons`-Parameter beim Import - der Shelf-Server importierte dadurch alle bei TMDb bekannten Staffeln statt nur der lokal vorhandenen. Die App schickt jetzt die lokal vorhandenen Staffelnummern mit. Staffel-/Episodenänderungen (z. B. eine auf der Shelf entfernte Staffel) werden in der Sync-Vorschau jetzt außerdem als Änderung erkannt (#63).
- **Sicherheit:** brace-expansion, axios und adm-zip auf gepatchte Versionen aktualisiert (#64, #65).

---

## [0.20.0] - 2026-07-19

Aus „Staffeln nachladen" wird „Staffeln verwalten": einzelne Staffeln lassen sich jetzt auch wieder entfernen – wie in der Shelf.

### Neu

- **Staffeln verwalten.** Im Dialog auf der Serien-Detailseite sind vorhandene Staffeln jetzt vorbelegt und abwählbar: Anhaken lädt fehlende Staffeln nach, Abwählen entfernt vorhandene samt Folgen (mit rotem „Wird entfernt"-Hinweis und Warnung). Im Online-Modus entfernt der Shelf-Server (ab Shelf 2.30.0) und die App spiegelt das Ergebnis; im Standalone-Modus passiert es direkt lokal (#60).

### Behoben

- **Sync:** Auf der Shelf entfernte Staffeln werden beim Delta-/Full-Sync jetzt auch lokal entfernt. Bisher blieben sie ewig liegen, weil der Sync Staffeln nur anlegte/aktualisierte. Lokal (standalone) angelegte Staffeln bleiben unangetastet (#60).
- **winget:** Die winget-Einreichung läuft jetzt als Job im Release-Workflow – der bisherige eigenständige Workflow wurde vom Release-Event nie gestartet, weshalb winget seit 0.15.0 keine neuen Versionen bekam.

---

## [0.19.1] - 2026-07-19

### Behoben

- **Statistik-Popup:** Das X im Statistik-Fenster schloss das Hauptfenster statt des Popups. Die Fenster-Buttons (Schließen/Minimieren/Maximieren) steuern jetzt immer das Fenster, in dem sie geklickt wurden; das Hauptfenster minimiert weiterhin ins Tray.

---

## [0.19.0] - 2026-07-19

Bestehende Serien können jetzt Staffeln nachladen – mit Auswahl, welche man wirklich besitzt. Dazu zählen die Statistiken exakt wie in der Shelf.

### Neu

- **Staffeln nachladen.** Auf der Serien-Detailseite lassen sich fehlende Staffeln per Dialog importieren (wie in der Shelf): keine Vorauswahl, bereits vorhandene Staffeln sind markiert und gesperrt, importiert werden nur die gewählten inklusive Episoden. Im Online-Modus importiert der Shelf-Server (ab Shelf 2.29.0) und die App spiegelt das Ergebnis; im Standalone-Modus läuft der Import direkt über TMDb (#58).

### Behoben

- **Statistik:** Das Sammlungstypen-Panel zählt Boxset-Container nicht mehr mit und stimmt damit exakt mit den Kacheln und der Shelf überein (#57).

---

## [0.18.0] - 2026-07-18

Der TMDb-Import arbeitet jetzt exakt wie in der Shelf – Serien bekommen einen eigenen Staffel-Dialog, Filme vollständige Metadaten, und das Datenschema ist mit Shelf und Android-App vereinheitlicht.

### Neu

- **Serien-Import mit Staffel-Dialog.** Ein Serien-Treffer in der TMDb-Suche öffnet wie in der Shelf direkt die Staffel-Auswahl (Poster, Episodenzahl, „Alle wählen"/„Auswahl leeren"). Keine Vorauswahl mehr – importiert wird erst ab einer gewählten Staffel, inklusive aller Episoden (#52).
- **Film-Import mit Shelf-Feldern.** FSK wird automatisch aus TMDb übernommen (deutsches Zertifikat, bei Serien mit US-Fallback), Trailer akzeptieren jetzt auch Teaser als Fallback (#53).
- **Einheitliches Typ-Schema.** Typ ist jetzt Film oder Serie; das Medium (DVD, Blu-ray, 4K, Streaming, …) steht im Tag – identisch zu Shelf und Android-App (#54).

### Migration

- Bestehende Einträge werden beim ersten Start automatisch normalisiert: Format-Werte im Typ-Feld (z. B. Blu-ray, DVD) wandern in leere Tags, Dokumentation/Kurzfilm werden zu Film. Serien bleiben unverändert.

---

## [0.17.0] - 2026-07-14

MovieShelf spricht jetzt Deutsch und Englisch – und begrüßt neue Nutzer mit einem überarbeiteten Onboarding.

### Neu

- **Zweisprachige Oberfläche (Deutsch/Englisch).** Neue Sprachauswahl unter *Einstellungen → Erscheinungsbild*; der Wechsel wirkt sofort ohne Neustart – inklusive Tray-Menü und System-Dialogen. Die gewählte Sprache steuert auch die TMDb-Metadaten (Suche, Details, Besetzung laden englische bzw. deutsche Inhalte). Die Einstellung gilt pro Gerät (#50).
- **Überarbeitetes Onboarding.** Willkommensseite mit MovieShelf-Logo und kurzer Feature-Übersicht, neuer Schritt zur Wahl zwischen Standalone und Cloud-Modus (jederzeit in den Einstellungen änderbar) sowie Registrierungs-Link zu movieshelf.info (#51).

### Migration

- Keine – die neue Einstellung `language` wird additiv angelegt, Standard ist Deutsch.

---

## [0.16.0] - 2026-07-12

Sync-Korrektheit-Release nach der zweiten Runde des Projekt-Scans: lokale Änderungen können nicht mehr still verloren gehen, und Listen-Entfernungen erreichen jetzt den Server.

### Neu

- **Aus Listen entfernte Filme bleiben entfernt.** Der Listen-Sync merkt sich lokale Entfernungen (Tombstones) und überträgt sie beim nächsten Sync auf den Server – bisher kamen entfernte Filme durch die Vereinigungs-Logik wieder zurück (#49).

### Behoben

- **Lokale Bearbeitungen überleben den Sync.** Der Pull hatte lokal geänderte, noch nicht hochgeladene Filme als synchronisiert gestempelt – sie wurden dann nie mehr gepusht und Desktop und Server liefen still auseinander. Auch der lokal gesetzte Gesehen-Status wird vom Pull nicht mehr zurückgesetzt (#42).
- **Keine Sync-Nachfrage mehr beim Beenden im Standalone-Modus.** Ohne konfigurierten Server erschien beim Beenden über das Tray fälschlich „Du hast N Filme noch nicht synchronisiert" (#43).
- **Listen:** Löschen einer Liste räumt jetzt auch externe Filme auf, die nur dort lagen; das Entfernen von Items aktualisiert den Änderungszeitstempel; neue Listen erhalten ihre Server-ID zuverlässig (verhinderte sonst Listen-Duplikate auf dem Server) (#44).
- **Statistik:** Laufzeit-Verteilung ohne Lücken und Überlappungen an den Bucket-Grenzen (#45).
- **Serien-Sync:** Episoden gehen nicht mehr verloren, wenn der Server sie neu angelegt oder umnummeriert hat (#46).
- **Trailer-Fenster:** Navigation ist auf YouTube begrenzt; andere Links öffnen im Standardbrowser (#47).

### Migration

- Beim ersten Start wird automatisch die neue Tabelle `list_item_tombstones` angelegt (additiv, kein Eingriff in bestehende Daten).

---

## [0.15.1] - 2026-07-12

Sicherheits- und Wartungsrelease nach einem vollständigen Projekt-Scan (Bugs & Sicherheitslücken).

### Sicherheit

- **Pfad-Traversal über die IPC-Brücke geschlossen.** `media:upload` und `media:exists` erzwingen jetzt – wie `media:download` – eine numerische ID; manipulierte IPC-Argumente können damit nicht mehr aus dem Covers-Ordner ausbrechen (#36).
- **`movie-resource://` gegen kodierte Traversal gehärtet.** Prozent-kodierte Pfad-Separatoren (`%2F`, `%5C`) werden jetzt vor der Prüfung aufgelöst; erlaubt sind nur noch einfache Dateinamen (#38).
- **Keine Secrets mehr im Backup.** `shelf_token` und `tmdb_api_key` werden nicht mehr in `.ms`-Backups exportiert; beim Wiederherstellen werden nur noch bekannte Settings-Keys übernommen (#37).
- **Medien-Downloads:** Die Domain-Prüfung kennt jetzt öffentliche Second-Level-TLDs (z. B. `co.uk`) und lässt dort keine fremden Domains mehr durch (#36).
- **Abhängigkeiten aktualisiert:** `npm audit` meldet 0 Schwachstellen (vorher 10, davon 2 kritisch in der Dev-Toolchain) (#41).

### Behoben

- Abgebrochene Cover-Downloads lassen keine halbfertigen Dateien mehr zurück und hängen nicht mehr (#36).
- Update-Fortschritt/-Fehler feuerten nach erneutem Öffnen der Einstellungen mehrfach (Listener-Leck im Preload) (#39).
- OAuth-Login: Der Callback ging bei geöffnetem Trailer-/Statistik-Fenster an das falsche Fenster und verpuffte (#40).

---

## [0.15.0] - 2026-06-24

### Neu

- **Drei Ansichten im Filme-/Serien-Reiter.** Umschaltbar zwischen Raster (Poster), Liste und Tabelle; die Wahl wird dauerhaft gemerkt. Liste und Tabelle zeigen u. a. Bewertung, Laufzeit und Gesehen-Status und unterstützen die Mehrfachauswahl.
- **Protokolle.** Neuer Bereich unter Einstellungen → Entwickler: zeigt die letzten Meldungen des Hauptprozesses, mit Aktualisieren, Logordner öffnen und Leeren. Logs werden zusätzlich in `userData/logs/main.log` geschrieben.

### Geändert

- **Einstellungen aufgeräumt:** neuer Abschnitt „Allgemein" (Autostart liegt jetzt dort), Menüpunkte alphabetisch sortiert.

### Behoben

- Autostart-Schalter funktioniert nun zuverlässig (fälschlicher Dev-Kurzschluss entfernt).
- Defensiver Schutz gegen TMDb-404-Meldungen bei Datensätzen, die faktisch Serien sind (lokale Staffeln werden vorab geprüft).

---

## [0.14.0] - 2026-06-23

### Neu

- **Installationsverzeichnis wählbar & Desktop-Icon optional.** Der Windows-Installer ist jetzt ein geführter Assistent (statt One-Click): der Zielordner lässt sich frei wählen und die Desktop-Verknüpfung per Checkbox an-/abwählen.
- **Autostart beim Systemstart.** Neuer Schalter „Beim Systemstart öffnen" in den Einstellungen (Erscheinungsbild). Beim Login startet MovieShelf leise ins Tray.
- **Tray-Icon.** MovieShelf läuft jetzt mit Symbol im Infobereich. Schließen (X) minimiert ins Tray statt zu beenden; tatsächliches Beenden erfolgt über das Tray-Menü (inkl. der bestehenden Sync-Abfrage bei nicht synchronisierten Änderungen).

---

## [0.13.1] - 2026-06-21

### Behoben

- **Auto-Update brach mit „not signed by the application owner" / UntrustedRoot ab.** Der Installer ist mit einem selbstsignierten Zertifikat signiert, dessen Stammzertifikat Windows nicht kennt; electron-updater verweigerte daraufhin den Auto-Install. Die Signaturprüfung des Updaters ist jetzt deaktiviert (`win.verifyUpdateCodeSignature: false`) – passend für die selbstgehostete Installation, Downloads bleiben auf den Master-Server beschränkt.

> Hinweis: Die Einstellung steckt im Build. Die Aktualisierung **auf** 0.13.1 muss daher einmalig **manuell** installiert werden (Setup von der Release-Seite); ab 0.13.1 funktionieren Auto-Updates wieder.

---

## [0.13.0] - 2026-06-21

### Geändert

- **Datenmodell-Split: externe Listen-Filme von der Sammlung getrennt.** Filme, die nur in einer Liste liegen (nicht besessen), sind jetzt eigene Datensätze (`external_movies`) statt Sammlungsfilme mit `in_collection=0`. Listen referenzieren Sammlungs- **und** externe Filme gemischt (polymorpher `list_items`-Pivot). Folgen:
  - Externe Filme ziehen **keine Sammlungsnummern** mehr.
  - Die Sammlung erhält eine **lückenlose `collection_no`** (in der Detailansicht als „Nr." sichtbar).
  - Listen können Sammlungs- und externe Filme zugleich enthalten (Badge „Sammlung"/„Extern").
- **Sync** auf den neuen Items-Vertrag umgestellt (Sammlung + extern), UNION-Logik bleibt – Listen werden in keine Richtung überschrieben.

### Behoben

- Medien-Download akzeptiert jetzt die eigene Medien-Subdomain des Master-Servers (z. B. `medien.<domain>`), blockiert weiter Fremdhosts.

### Migration

- Beim ersten Start verschiebt eine einmalige lokale Migration `in_collection=0`-Filme nach `external_movies` und `list_movies` → `list_items` (destruktiv – vorher `movieshelf.db` sichern).
- **Setzt einen MovieShelf-Server ≥ passendem Datenmodell-Split voraus**; bitte Server zuerst migrieren, dann einmalig Voll-Sync.

---

## [0.12.0] - 2026-06-20

### Behoben

- **Update wird heruntergeladen, aber nicht installiert**: Der Download lief bis 100 % und brach dann ab, ohne dass etwas passierte. Ursachen und Fixes:
  - **Differential-Download abgeschaltet** (`disableDifferentialDownload = true`): Passte die `.blockmap` nicht exakt zur veröffentlichten `.exe` (Folge einer früheren doppelten Build-Pipeline), ergab das Blockmap-Patching am Ende eine abweichende SHA512 → Prüfsummen-Fehler genau bei 100 %. Es wird jetzt die vollständige Datei geladen.
  - **Fehler waren unsichtbar**: Das `update:error`-Event wurde nie im Renderer abonniert, und die Meldung stand nur im Download-Block (verschwand also sofort wieder). Es gibt jetzt `update.onError`/`update.onReady` in der Bridge und einen dauerhaft sichtbaren Fehlerhinweis.
  - **Installer-Start abgesichert**: `quitAndInstall(false, true)` wird per `setImmediate` aufgerufen (IPC-Antwort wird zuerst geflusht), der NSIS-Setup-Dialog erscheint zuverlässig und die App startet nach dem Update neu.
- **Update-Logdatei**: Updater-Vorgänge und -Fehler werden jetzt nach `userData/updater.log` geschrieben — in der Produktion diagnostizierbar statt nur auf der unsichtbaren Konsole.

### Hinweis

- Diese Verbesserungen wirken erst ab einem Build, der sie enthält. Die Aktualisierung **auf** 0.12.0 muss daher einmalig **manuell** (Setup von der Release-Seite) installiert werden; danach läuft Auto-Update sauber.

### Release

- App-Version auf `0.12.0` gesetzt; `package-lock.json` synchronisiert.
- Duplikat-Installer (`MovieShelf.Setup.0.11.0.exe`) aus dem v0.11.0-Release entfernt.
- **`build.yml` entfernt** (lief parallel zu `release.yml` auf `v*` und erzeugte den zweiten, inkonsistenten Installer → Blockmap-Mismatch).
- **`release.yml` veröffentlicht jetzt `latest.yml`** (Update-Manifest): bisher kam es nur aus dem entfernten `build.yml`; ohne dieses Manifest kann electron-updater Updates gar nicht erst erkennen.

---

## [0.11.0] - 2026-06-20

### Sicherheit

- **Bild-Downloads nur noch vom konfigurierten Master-Server** (kein TMDb/Fremdhost). Zusätzlich: Datei-ID strikt numerisch (Schutz vor Pfad-Traversal) und 15-MB-Größenlimit.
- **Token & TMDb-API-Key verschlüsselt** im OS-Schlüsselspeicher (`safeStorage`) statt im Klartext in der lokalen Datenbank — sanfte Migration bestehender Werte.
- **Content-Security-Policy** für die App-Oberfläche; OAuth- und Trailer-Fenster bleiben unberührt.
- **Navigations-Härtung**: Links/Popups zu fremden Zielen öffnen extern statt im App-, Login- oder Trailer-Fenster (`will-navigate` + Window-Open-Handler).

### Behoben

- **Sync – stiller Datenverlust behoben**: Das Delta-Wasserzeichen (`since`) kommt jetzt vom Server (`exported_at`) statt von der lokalen Uhr. Damit gehen bei Zeitabweichung zwischen Computer und Server keine Änderungen mehr verloren. Reines Hochladen verschiebt das Wasserzeichen nicht mehr.
- **Auto-Updater**: Fehler werden jetzt sauber behandelt und gemeldet statt unbemerkt zu bleiben.
- **Backup-Wiederherstellung**: `foreign_keys` wird auch im Fehlerfall wieder aktiviert.
- **Globale Fehler-Behandlung** im Haupt- und Renderer-Prozess, damit Fehler nicht still verschluckt werden.

### CI

- Obsoletes `build.yml` entfernt (Duplikat von `release.yml`, das einen fehlschlagenden Parallel-Lauf verursachte).

### Release

- App-Version auf `0.11.0` gesetzt; `package-lock.json` mit `package.json` synchronisiert.

---

## [0.9.8](https://github.com/lunasans/movieshelf-desktop/compare/v0.9.7...v0.9.8) (2026-05-25)


### Bug Fixes

* **ci:** Build-Workflow auf release:published Event umstellen ([ddd099d](https://github.com/lunasans/movieshelf-desktop/commit/ddd099da035c9302d793946e1ff2df531c605fa9))

## [0.9.7](https://github.com/lunasans/movieshelf-desktop/compare/v0.9.6...v0.9.7) (2026-05-25)


### Bug Fixes

* **ci:** npm install statt npm ci für semantic-release (Linux optional deps fehlen im Windows lock file) ([#27](https://github.com/lunasans/movieshelf-desktop/issues/27)) ([a1ba24a](https://github.com/lunasans/movieshelf-desktop/commit/a1ba24adcf52a5c83885a378a24bbf10e1a647f2))
* **sync:** runPreviewSync + needsUpdate-Vergleich korrigiert ([#25](https://github.com/lunasans/movieshelf-desktop/issues/25)) ([9bf8208](https://github.com/lunasans/movieshelf-desktop/commit/9bf8208298234894031ed169fa7098a8fde13051)), closes [#1](https://github.com/lunasans/movieshelf-desktop/issues/1) [#3](https://github.com/lunasans/movieshelf-desktop/issues/3) [#1](https://github.com/lunasans/movieshelf-desktop/issues/1) [#3](https://github.com/lunasans/movieshelf-desktop/issues/3)

# Changelog – MovieShelf Desktop

## [0.10.0] - 2026-05-15

### Hinzugefuegt

- **Sync-Vorschau mit Pull + Push**: Wenn die Vorschau sowohl Shelf- als auch lokale Desktop-Aenderungen zeigt, fuehrt das Bestaetigen jetzt einen bidirektionalen Delta-Sync aus: Pull, Push und Listen-Sync. Der Vollsync-Button bleibt weiterhin ein echter Vollsync.
- **Serien-/Episoden-Import robuster**: Lokale TMDb-Folgen ohne `remote_id` werden beim spaeteren Shelf-Sync mit der passenden Remote-Folge zusammengefuehrt, statt einen `UNIQUE`-Konflikt auf `(season_id, episode_number)` auszuloesen.
- **Regressionstest fuer Episode-Merge**: Abgedeckt ist nun der Fall, dass eine lokal importierte Folge beim ersten Shelf-Sync ihre `remote_id` erhaelt.

### Geaendert

- **Sync-Ergebnis zaehlt uebersprungene Filme korrekt**: Filme mit identischem `updated_at` werden nicht mehr als aktualisiert gezaehlt, sondern als uebersprungen.
- **Episode-Deduplizierung bevorzugt Remote-Daten**: Die Migration behaelt bei doppelten Episoden bevorzugt eine Zeile mit `remote_id`.

### Release

- App-Version auf `0.10.0` gesetzt.
- `package-lock.json` Root-Version wieder mit `package.json` synchronisiert.

---

## [0.9.6] – 2026-05-14

### Behoben

- **Vollsync: UNIQUE constraint failed: movies.remote_id**: Beim Vollsync konnte es passieren, dass ein Film lokal bereits synchronisiert (mit `remote_id`) und zusätzlich als Orphan (ohne `remote_id`, aber gleiche `tmdb_id`) vorlag. Der Orphan-Merge-Code versuchte dann, dem Orphan die bereits vergebene `remote_id` zuzuweisen → UNIQUE-Fehler. Fix: Orphan-Merge wird übersprungen wenn schon eine Zeile mit der eingehenden `remote_id` existiert — die bestehende `INSERT ... ON CONFLICT`-Logik übernimmt dann das Update

---

## [0.9.5] – 2026-05-14

### Behoben

- **Installer startet nach Download nicht**: `install()` wurde ausschließlich über ein IPC-Event (`update:ready`) ausgelöst, das unter bestimmten Timing-Bedingungen nicht ankam. Da `download()` intern bereits auf die vollständige Fertigstellung wartet (`downloadUpdate()` resolved erst nach abgeschlossenem Download), wird `install()` jetzt direkt danach aufgerufen — zuverlässig und ohne Event-Abhängigkeit

---

## [0.9.4] – 2026-05-14

### Behoben

- **Serien-Import: Folgen werden nicht importiert**: `upsertSeason` gab beim lokalen Import (ohne `remote_id`) immer `undefined` zurück statt der neuen Zeilen-ID. Dadurch schlug die `seasonId != null`-Prüfung in `importSeasons` immer fehl und keine Folge wurde gespeichert. Fix: `lastInsertRowid` wird jetzt zurückgegeben wenn `remote_id` nicht gesetzt ist
- **Update-Changelog wird nicht angezeigt**: `extractVersionSection` hat die Versionsnummer für den Regex-Vergleich falsch escaped — zwei aufeinanderfolgende `.replace('.')` haben den ersten Punkt doppelt escaped. Fix: `.replace(/\./g, '\\.')` tauscht alle Punkte in einem Durchlauf aus

---

## [0.9.3] – 2026-05-14

### Behoben

- **Installer wird heruntergeladen aber nicht ausgeführt**: `autoUpdater.quitAndInstall()` löste intern `app.quit()` aus, das vom `mainWindow.on('close')`-Handler abgefangen wurde (dieser ruft `e.preventDefault()` auf, sofern `isQuitting` nicht gesetzt ist). `isQuitting` wird jetzt vor dem `quitAndInstall()`-Aufruf auf `true` gesetzt, sodass der Close-Handler die App-Beendigung durchlässt

---

## [0.9.2] – 2026-05-14

### Behoben

- **Serien-Suche liefert keine Ergebnisse**: `isOnline` hatte Priorität über `searchMode` — der Server-Endpoint `/tmdb/search` unterstützt nur Filme. TV-Suche geht jetzt immer direkt gegen TMDb, unabhängig vom Online-Modus

---

## [0.9.1] – 2026-05-14

### Behoben

- **Update-Download bleibt auf 0%**: `autoUpdater.quitAndInstall()` wurde aufgerufen ohne dass `downloadUpdate()` vorher ausgeführt wurde (`autoDownload = false`). Neuer IPC-Handler `update:download` ruft `checkForUpdates()` + `downloadUpdate()` in Sequenz auf; `installUpdate()` startet jetzt den Download, und ein `onReady`-Listener löst danach automatisch `quitAndInstall()` aus

---

## [0.9.0] – 2026-05-14

### Hinzugefügt

- **Serien-Import mit Staffelauswahl**: TMDb-Suche unterstützt jetzt den Modus „Serie" (Toggle Film / Serie über der Suchleiste). Beim Importieren einer Serie lädt die App die verfügbaren Staffeln von TMDb und zeigt eine Auswahl-Checkbox-Liste im Import-Modal – Staffeln 0 (Specials) werden automatisch ausgeblendet. Mit „Alle / Keine" können alle Staffeln in einem Klick selektiert werden. Nach dem Bestätigen werden alle gewählten Staffeln inkl. ihrer Folgen (Nummer, Titel, Beschreibung) direkt in die lokale Datenbank geschrieben
- **Schauspieler im Bearbeitungsformular**: Film-Bearbeiten-Ansicht zeigt jetzt eine Schauspieler-Sektion mit Avatar, Rollenname und Hauptrolle-Badge. Über „Hinzufügen" öffnet sich ein Modal mit zwei Modi:
  - *Lokal*: Debounced-Suche über alle bereits in der Datenbank vorhandenen Schauspieler
  - *TMDb*: Personensuche via `/search/person` mit Profilbild-Vorschau und automatischem Download beim Hinzufügen
  - Beide Modi erlauben die Angabe eines Rollennamen und des Hauptrolle-Flags vor dem Speichern
  - Schauspieler können per X-Button direkt aus dem Film entfernt werden

### Geändert

- `useTmdbSearch.ts`: `searchMode`-State (`'movie' | 'tv'`), normalisierter TV-Result-Shape, TV-Detail-Fetch mit `/tv/{id}?append_to_response=credits,videos,content_ratings`, Season/Episode-Import-Schleife in `confirmImport()`
- `TmdbImportModal.vue`: neues Staffelauswahl-Panel (nur wenn `collection_type === 'Serie'`), `selectedSeasons` als v-model-Prop
- `TmdbSearchView.vue`: Film/Serie Toggle-Buttons, Suchfeld-Placeholder passt sich dem Modus an

### Neu: Backend-Funktionen (`electron/handlers/actors.ts`)

| Funktion | IPC-Kanal |
|---|---|
| `searchActors(db, query)` | `db:actors:search` |
| `unlinkActor(db, filmId, actorId)` | `db:actors:unlink` |

- `upsertActor` dedupliziert jetzt nach `tmdb_id` wenn keine `remote_id` vorhanden ist (verhindert Duplikate beim manuellen TMDb-Import)

---

## [0.8.0] – 2026-05-13

### Hinzugefügt

- **Sortierung & erweiterte Filter**: Filmübersicht sortierbar nach Titel, Jahr, Bewertung, Laufzeit oder Hinzufügedatum (auf- und absteigend). Genre-Chips filtern die Liste per AND-Verknüpfung
- **Virtuelles Scrolling**: Filmgitter rendert nur sichtbare Zeilen via `@tanstack/vue-virtual` – performant auch bei 500+ Filmen im Speicher
- **Zufälliger Film (Random Picker)**: Würfel-Button öffnet Modal mit zufälligem Film aus der aktuellen Sammlung inkl. „Neu würfeln" und Direktlink zum Detail
- **Watchlist-Toggle**: Auge-Icon auf jeder Filmkarte setzt `is_watched` um. Gesehene Filme erhalten ein grünes Badge
- **Bulk-Aktionen**: Mehrfachauswahl-Modus mit Checkbox pro Karte. Floating `BulkActionBar` ermöglicht Sammel-Löschen und Tag-Vergabe für alle markierten Filme
- **Onboarding-Wizard**: Dreistufiger Einrichtungsassistent (`/onboarding`) beim ersten Start ohne TMDb-Key und leerer Sammlung. Kann übersprungen werden und erscheint nicht erneut
- **Keyboard-Navigation**: Globale Shortcuts – `/` fokussiert die Suche, `Escape` hebt den Fokus auf, `r` navigiert zur Filmübersicht. Automatisch deaktiviert wenn ein Eingabefeld fokussiert ist
- **CSV / Letterboxd-Import**: Dateiauswahl in Einstellungen → Backup. Parst Letterboxd-CSV (`Name, Year, Rating, Tags, Watched Date`), konvertiert die 0.5–5-Sterne-Skala auf 1–10, überspringt Duplikate per Titel + Jahr
- **Auto-Updater**: `electron-updater` ersetzt den bisherigen manuellen Download-Mechanismus. `autoUpdater.checkForUpdates()` / `quitAndInstall()` – CI publiziert mit `--publish always`
- **E2E-Tests (Playwright)**: `playwright.config.ts` + Shared App-Fixture + 4 Spec-Dateien (`smoke`, `movies`, `random-picker`, `import`)

### Geändert

- `listMovies()` akzeptiert nun `sortBy`, `sortDir` und `genres[]` als Parameter; SQL-Injection-Schutz via Allowlist
- `MovieCard.vue` unterstützt `bulkMode`- und `selected`-Props; Hover-Overlay zeigt zusätzlichen Watched-Toggle-Button
- `movies`-Store erweitert um `sortBy`, `sortDir`, `selectedGenres`, `bulkMode`, `selectedIds` sowie die Actions `toggleMovieWatched`, `bulkDeleteSelected`, `bulkTagSelected`, `toggleSelect`
- `electron/main.ts`: Alter manueller Update-Download (~110 Zeilen) durch 10 Zeilen `electron-updater`-Wiring ersetzt
- `release.yml`: Build-Jobs verwenden `--publish always` damit `latest.yml` in den GitHub-Release kommt
- `package.json`: `publish`-Konfiguration für GitHub-Releases ergänzt, Version auf `0.8.0` gesetzt

### Neu: Backend-Funktionen (`electron/handlers/movies.ts`)

| Funktion | IPC-Kanal |
|---|---|
| `randomMovie(db, filters?)` | `db:movies:random` |
| `toggleWatched(db, id)` | `db:movies:toggle-watched` |
| `bulkDelete(db, ids[])` | `db:movies:bulk-delete` |
| `bulkUpdateTag(db, ids[], tag)` | `db:movies:bulk-tag` |
| `importMovies(db, rows[])` | `db:movies:import` |

### Tests

92 → **111 Unit Tests** (+19). Abdeckung der neuen Backend-Funktionen: Sortierung, Genres-Filter, Random Picker, Toggle Watched, Bulk Delete/Tag, Import inkl. Duplikat- und Leer-Titel-Behandlung.

---

## [0.7.1] – 2026-05-10

### Behoben
- **Icons nicht sichtbar**: Bootstrap Icons wurden durch Tailwind 4's PostCSS-Pipeline falsch verarbeitet (Font-Pfade nicht aufgelöst). Import wurde nach `main.ts` verschoben, wo Vite die Assets korrekt verarbeitet

---

## [0.7.0] – 2026-05-10

### Geändert
- **Major-Dependency-Upgrade**: Komplettes Toolchain-Update auf aktuelle Major-Versionen
  - Tailwind CSS 3 → 4 (neue CSS-Import-Syntax, `@theme`-Block, `@reference` in Scoped-Styles)
  - Vite 5 → 7 (Vite 8 noch inkompatibel mit `vite-plugin-electron`)
  - TypeScript 5 → 6 (`baseUrl` entfernt, `paths` mit relativen Pfaden)
  - Vue Router 4 → 5
  - Pinia 2 → 3
  - Electron 41 → 42
  - `@electron/rebuild` 3 → 4
  - `vitest` 2 → 4, `vue-tsc` 2 → 3, `@vitejs/plugin-vue` 5 → 6

---

## [0.6.6] – 2026-05-10

### Hinzugefügt
- **Handler Unit Tests**: Vitest-Testsuite für alle IPC-Handler-Pure-Functions (32 Tests)
  - `electron/handlers/movies.ts`, `actors.ts`, `sync.ts` als testbare Pure Functions extrahiert
  - GitHub Actions: Test-Job läuft vor den Build-Jobs
- **Codebase-Refactoring**: SyncView und TmdbSearchView in Sub-Komponenten und Composables aufgeteilt

### Behoben
- Fehlende Default-Werte für Named Parameters in `createMovie` (RangeError bei optionalen Feldern)
- `is_deleted` aus `ALLOWED_MOVIE_COLUMNS` entfernt (kein Soft-Delete über `updateMovie` möglich)

---

## [0.6.5] – 2026-05-09

### Geändert
- **TMDb-Import immer lokal**: Filme werden beim Import über TMDb immer zuerst lokal in der Datenbank angelegt – auch im Online-Modus. Auf die Shelf gelangen sie erst beim nächsten Sync

---

## [0.6.4] – 2026-05-09

### Hinzugefügt
- **„Hinzugefügt am" im Bearbeitungsformular**: Das Hinzufügedatum kann jetzt direkt im Film-Formular eingesehen und geändert werden (beim Bearbeiten vorbelegt, beim Neuanlegen mit dem heutigen Datum)

---

## [0.6.3] – 2026-05-09

### Behoben
- **Filme nach Vollsync doppelt/dreifach**: Wenn ein Film vor dem Sync mehrfach lokal angelegt wurde (z. B. weil er in der Sammlung nicht sichtbar war), wurden beim Sync nur zwei der Duplikate zusammengeführt – die übrigen blieben erhalten. Jetzt werden beim Merge alle Duplikate mit gleicher TMDb-ID hart gelöscht
- **Cover nach Vollsync nicht sichtbar**: `movie-resource://`-Pfade wurden in Schritt 1 von `resolveMediaUrl` fälschlicherweise mit der Shelf-URL zusammengesetzt – lokale Bilder wurden nie geladen

---

## [0.6.2] – 2026-05-09

### Behoben
- **Bilder werden lokal gespeichert**: Cover und Backdrop werden beim TMDb-Import einmalig heruntergeladen und lokal abgelegt (`movie-resource://`) – kein TMDb-Traffic mehr beim Öffnen der App
- **Sync speichert Bilder lokal**: Beim Shelf-Sync werden Cover und Backdrop von der Shelf heruntergeladen; `cover_path` / `backdrop_path` werden anschließend auf den lokalen Pfad umgeschrieben – die App lädt Bilder danach nicht mehr vom Server

### Hinzugefügt
- **Hinzufügedatum im Import-Modal**: Das Datum kann vor dem Import angepasst werden (Standard: heute)

### Behoben
- **Import-Modal leer bei Online-Modus**: TMDb-Details (Genre, Regisseur, Laufzeit etc.) wurden im Online-Modus nicht geladen – der Detail-Fetch ist jetzt immer aktiv wenn ein TMDb-Key vorhanden ist
- **Nicht alle Filme im Vollbild sichtbar**: Im Vollbild wurden zu viele Spalten angezeigt, sodass 30 Filme den Viewport füllten ohne Scroll auszulösen – Infinite Scroll lädt jetzt automatisch nach bis der Viewport gefüllt ist

---

## [0.6.0] – 2026-05-09

### Hinzugefügt
- **Bearbeiten vor Import**: Beim Hinzufügen eines Films über die TMDb-Suche öffnet sich jetzt ein Modal mit allen vorausgefüllten Daten (Titel, Jahr, Typ, Genre, Regisseur, Laufzeit, Bewertung, FSK, Beschreibung, Trailer-URL, Format-Tag) – Änderungen können vor dem Speichern vorgenommen werden

### Behoben
- **Film erscheint nicht in Sammlung**: Nach dem Hinzufügen eines Films (manuell oder via TMDb) wurde der gespeicherte Listen-Cache nicht geleert – der neue Film war erst nach einem Neustart der App sichtbar
- **Bewertung mit drei Dezimalstellen**: TMDb-Bewertungen (z. B. `7.456`) werden jetzt auf eine Stelle gerundet angezeigt, sowohl in der Detailansicht als auch im Bearbeitungsformular

---

## [0.4.0] – 2026-04-26

### Hinzugefügt
- **Serien-Tab**: Eigener Reiter „Serien" in der Sidebar filtert nach `collection_type = Serie`; Wechsel zwischen Filme und Serien stellt Scroll-Position und geladene Seiten wieder her
- **Staffeln & Folgen**: Serien-Detailansicht zeigt Staffeln als ausklappbare Akkordeons mit Folgenliste (Nummer, Titel, Beschreibung); erste Staffel ist standardmäßig geöffnet
- **Backup-Funktion**: Lokale Sammlung als `.ms`-Datei exportieren und wiederherstellen (Einstellungen → Backup); Format ist kompatibel mit dem SaaS-Backup

### Behoben
- **Filmanzahl falsch**: Boxset-Parents werden aus Liste und Zähler ausgeschlossen; Boxset-Children werden korrekt gezählt
- **Nur 30 Filme nach Tab-Wechsel**: Beim Wechsel zwischen Filme/Serien werden alle zuvor geladenen Seiten wiederhergestellt statt neu von Seite 1 zu laden
- **Gelöschte Einträge im Sync**: Beim vollständigen Sync werden Filme, die auf dem Shelf gelöscht wurden, jetzt lokal entfernt und korrekt im Ergebnis gezählt
- **Push 404 nach Löschung**: Wenn der Shelf einen Film als gelöscht meldet, wird er lokal sofort hard-deleted und erscheint nicht mehr im Push-Queue; 404-Antworten beim Push von Löschungen werden als Erfolg gewertet
- **Staffeln nicht angezeigt**: API-Response-Parsing korrigiert (`data`-Wrapper); Online-Fallback lädt Staffeln direkt von der API wenn lokal keine vorhanden sind und speichert sie für Offline-Nutzung

### Sync-Verbesserungen
- Delta-Sync zeigt gelöschte Einträge korrekt in der Vorschau an
- Full-Sync erkennt lokale Filme ohne SaaS-Gegenstück und entfernt sie
- Staffeln und Folgen werden beim Sync für Serien automatisch mitgeladen

---

## [0.3.5] – 2026-04-25

### Behoben
- **Windows: Update-Installation**: Installer wird jetzt per `spawn` gestartet statt `shell.openPath` – der NSIS-Setup-Dialog erscheint zuverlässig
- **Update-URL leer**: Fehlermeldung statt lautlosem Abbruch wenn keine Download-URL verfügbar
- **Release-Pipeline**: SHA256-Hashes werden berechnet und mit dem Webhook übertragen; nur noch NSIS-Installer (kein Portable) wird gebaut und verlinkt

---

## [0.3.4] – 2026-04-25

### Behoben
- **Filmanzahl Dashboard / Synchronisation**: Beide Ansichten zählen jetzt identisch – Boxset-Children werden gezählt (sind Filme), Boxset-Parents nicht (sind nur Behälter)
- **Linux: Update-Installation**: `pkexec dpkg -i` öffnet nativen GUI-Passwort-Dialog; Fallback auf `xdg-open` (GDebi), danach Anleitung-Dialog mit Terminal-Befehl
- **Linux: weißes Update-Fenster**: Hauptfenster wird erst nach vollständigem Rendern angezeigt (`ready-to-show`)


---

## [0.3.3] – 2026-04-25

### Behoben
- **Fenster verschieben**: Hauptfenster lässt sich wieder per Titelleiste verschieben (Drag-Region war auf Windows/Linux nicht korrekt gesetzt)
- **Scroll-Position**: Nach dem Bearbeiten eines Films kehrt die Filmliste zur vorherigen Scroll-Position zurück, statt nach oben zu springen
- **Boxsets in der Filmliste**: Box-Set-Teile (Children) erscheinen nicht mehr separat in der Hauptliste; stattdessen zeigt das Box-Set-Parent ein „Box-Set"-Badge und die enthaltenen Filme werden in der Detailansicht unter „Enthaltene Filme" aufgelistet
- **Linux: weißes Login-Fenster**: OAuth-Fenster blieb auf Linux weiß; wird jetzt erst nach vollständigem Rendern angezeigt (`ready-to-show`)
- **Linux: App-Icon fehlt nach Installation**: Icon-Quelle auf `icon.png` (1024×1024) umgestellt; `category: AudioVideo` für korrekte Launcher-Integration ergänzt

### Build
- `build-linux.sh` erstellt jetzt ausschließlich das `.deb`-Paket
- Icon-Konfiguration für alle Plattformen vereinheitlicht (`icon.png`)

---

## [0.3.2] – 2026-04-14

### Hinzugefügt
- Play-Button durch Cover-Bild ersetzt für einheitlicheres Erscheinungsbild
- Anpassung der Play-Overlay-Deckkraft für bessere Sichtbarkeit auf Film-Karten
- `AdminMovieController` für Film-CRUD, Bild-Uploads und Datenexporte
- Movie-Model mit dynamischer Bildauflösung

### Behoben
- Code-Struktur für bessere Lesbarkeit und Wartbarkeit refaktoriert
