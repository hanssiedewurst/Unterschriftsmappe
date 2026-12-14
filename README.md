# Unterschriftenmappe

Verträge auf dem iPad öffnen, mehrere PDFs zusammenfügen, Felder ausfüllen und vor Ort mit dem Apple Pencil unterschreiben lassen.
Die PDFs werden nur im Browser des iPads verarbeitet. Sie werden nie hochgeladen, auch nicht auf den Server, auf dem die App liegt.

**Adresse für die iPads:** https://hanssiedewurst.github.io/Unterschriftsmappe/

## Inhalt dieses Repositorys

| Datei | Zweck |
|---|---|
| `index.html` | die App |
| `sw.js` | Offline-Speicher: hält die App nach dem ersten Start auf dem iPad bereit |
| `manifest.webmanifest` | Name und Icon für den Home-Bildschirm |
| `icons/` | App-Icons |
| `lib/` | PDF-Bibliotheken (pdf.js von Mozilla, pdf-lib) mit ihren Lizenzen |
| `lib/ocr/` | Texterkennung für Scans (tesseract.js mit deutschen Sprachdaten, Apache-2.0), wird nur am PC bei Bedarf geladen |
| `README.md` | diese Anleitung |

---

## 1. Online stellen mit GitHub Pages

Für dieses Repository ist das bereits eingerichtet. Die Schritte braucht man nur, um die App in einem neuen Repository noch einmal aufzusetzen. Das geht am einfachsten am Mac oder PC.

1. Auf **github.com** ein kostenloses Konto anlegen (oder anmelden).
2. Oben rechts auf **+** und dann **New repository**.
   - Sichtbarkeit: **Public**. Im kostenlosen Tarif geht GitHub Pages nur mit öffentlichen Repositories. Öffentlich ist nur der App-Code, nie ein Vertrag.
3. Alle Dateien und Ordner dieses Repositorys hochladen (**Add file** → **Upload files**). `index.html` muss direkt oben liegen, nicht in einem Unterordner.
4. **Settings** → links **Pages** → Source **Deploy from a branch**, Branch **main**, Ordner **/ (root)** → **Save**.
5. Nach ein bis zwei Minuten steht oben auf derselben Seite die Adresse.

---

## 2. Auf dem iPad einrichten (jeder Kollege einmal)

1. Die Adresse in **Safari** öffnen. Dafür muss das iPad online sein.
2. Auf das **Teilen-Symbol** tippen → **Zum Home-Bildschirm** → **Hinzufügen**.
3. Die App einmal **vom Home-Bildschirm aus** öffnen, solange Internet da ist, und warten, bis der Beispielvertrag erscheint.

Danach läuft die App auch ohne Netz, zum Beispiel beim Kunden im Funkloch.

---

## 3. Benutzen

1. Vertrag vorher in der Dateien-App ablegen (iCloud Drive oder „Auf meinem iPad“).
2. App öffnen → **PDF öffnen** → Vertrag auswählen. Weitere PDFs mit **PDF anhängen** hinten anfügen.
3. **Unterschreiben:** Unterschriftsstellen sind gelb markiert („Hier unterschreiben“). Antippen, unterschreiben, **Übernehmen**. Sobald der Pencil erkannt ist, werden Finger und Handballen ignoriert.
4. **Ausfüllen:** Ausfüllbare Felder, die schon im PDF stecken, sind blau gestrichelt umrandet. Antippen und Text eingeben, Kästchen werden per Antippen an- und ausgehakt.
5. **Eigene Felder:** **Hinzufügen** → Unterschrift, Textfeld, Datum oder Häkchen → auf die Stelle im Dokument tippen.
   - Ein Textfeld kann auch leer bleiben. Mit einer *Bezeichnung* (z. B. „Kontonummer (IBAN)“) steht dann ein Hinweis im Feld, der nicht mitgedruckt wird. So lässt sich ein Vertrag für den Kunden vorbereiten.
   - Eigene Felder lassen sich verschieben (ziehen) und über den blauen Punkt breiter machen. Nach dem Verschieben erscheinen **Bearbeiten** und **Entfernen**.
6. **Speichern** → **Sichern oder teilen** → **In Dateien sichern** oder direkt per Mail verschicken. Unterschriften und Feldinhalte werden dabei fest ins PDF übernommen.

**Nicht gesichert?** Die App merkt sich, ob das unterschriebene PDF wirklich gesichert oder geteilt wurde. Schließt man das Fenster „PDF ist fertig“ ohne zu sichern, erscheint ein Hinweis, und **Leeren** fragt „Nicht gesichert! Trotzdem leeren?“. Außerdem legt die App während der Arbeit alle paar Sekunden einen Entwurf auf dem iPad ab (nur auf dem Gerät, kein Upload). Wird die App unterbrochen oder von iPadOS beendet, bietet sie beim nächsten Öffnen **Wiederherstellen** an.

Unter **Seiten ordnen** lässt sich die Reihenfolge ändern, und überflüssige Seiten lassen sich entfernen.

**Kopie an den Kunden:** Nach dem Speichern eines unterschriebenen Vertrags erscheint im Fenster „PDF ist fertig“ (am PC: „Gespeichert in …“) das Feld **Kopie an den Kunden**. Mailadresse eintragen → **Kopie per Mail senden**. Auf dem iPad öffnet sich das Teilen-Menü mit vorbereitetem Betreff und Text, die Adresse liegt in der Zwischenablage und wird in Mail bei „An“ eingefügt. Am PC öffnet sich das Mailprogramm, das PDF wird heruntergeladen und als Anhang eingefügt. Die Adresse merkt sich die App pro Angebot auf dem Gerät. Steht eine Kundenadresse im PDF, wird sie vorgeschlagen. Eine Kopie beim Kunden ist der beste Beleg, falls später jemand bestreitet, was unterschrieben wurde.

**Für Salesforce:** Im selben Fenster liest die App aus dem gespeicherten PDF Kunde, Kundennummer, Angebot, **MRR (monatlich)**, Einmalbetrag, Dienstleistungen, Laufzeit und Module. Der MRR ist der Monatsbetrag **ohne** Nutzerlizenzen („App aktive Mitarbeiter“, „PersonalManager aktive Mitarbeiter“), weil die monatlich änderbar sind. Sie stehen getrennt als „Nutzerlizenzen (flexibel)“. Welche Positionen nicht zum MRR zählen, lässt sich unter **Provision → Einstellungen → MRR für Salesforce** einstellen.
- **Daten kopieren** legt alles als Text in die Zwischenablage, zum Einfügen in die Verkaufschance.
- **An Salesforce senden** schickt das PDF mit diesen Daten an deine persönliche „E-Mail an Salesforce“-Adresse (in Salesforce unter *Einstellungen → E-Mail → Meine E-Mail an Salesforce*). Die Adresse trägt man einmal ein, die App merkt sie sich pro Gerät. Auf dem iPad liegt sie beim Senden in der Zwischenablage und wird in Mail bei „An“ eingefügt.
- Am PC setzt „Kopie an den Kunden“ die Salesforce-Adresse automatisch in BCC. So landet die Kundenmail mit Vertrag direkt beim Kontakt in Salesforce.
- In der Provisionsübersicht hat jeder Vertrag einen Kasten **Für Salesforce** mit „MRR kopieren“ und „Alle Daten kopieren“.
- Damit Salesforce den MRR automatisch in ein Feld der Verkaufschance übernimmt, braucht es auf Salesforce-Seite einen E-Mail-Dienst, der die Zeile „MRR (monatlich): …“ ausliest. Das richtet der Salesforce-Admin ein.

**Text im PDF ändern (z. B. Preis oder Laufzeit):** **Hinzufügen → Text ändern**. Alle änderbaren Texte werden blau hinterlegt. Auf einen Text tippen, neuen Wert eintragen, Ausrichtung prüfen (Beträge rechtsbündig), **Übernehmen**. Geänderte Stellen sind gestrichelt umrandet. Ein Tipp darauf ändert sie erneut, **Original** stellt sie wieder her. Mit **Fertig** endet der Modus.
- Beim Speichern wird der alte Text aus dem PDF entfernt, nicht nur überdeckt, und der neue in derselben Schrift, Größe und Farbe gesetzt, soweit die Zeichen in der eingebetteten Schrift vorhanden sind. Sonst nimmt die App Helvetica.
- **Automatisch mitrechnen** (Häkchen im Dialog, standardmäßig an): Ändert man Menge, Einzelpreis oder Rabatt in einer Preistabelle, rechnet die App den Gesamtpreis der Zeile, die Summe („Gesamtpreis (pro Monat)“ usw.) und einen Satz wie „Der Sonderpreis beträgt …“ neu. Automatisch geänderte Stellen sind grün gepunktet umrandet und lassen sich per Tipp von Hand überschreiben. Was nicht in der Tabelle steht (z. B. eine Summe auf einer anderen Seite in eigenem Wortlaut), bitte selbst prüfen.
- Am PC im Ordnermodus landet ein geändertes, noch nicht unterschriebenes Angebot als „…_geaendert_Datum.pdf“ im **Angebote**-Ordner. Mit Unterschrift geht es wie gewohnt nach **Unterschrieben**.

**Kunde schickt nur die unterschriebene Seite:** Angebot aus der Liste öffnen, die unterschriebene Seite mit **PDF anhängen** dazunehmen (Reihenfolge egal) und **Speichern**. Am PC heißt das Ergebnis dann wie ein unterschriebenes Angebot („Angebotsname_unterschrieben_Datum.pdf“), landet in **Unterschrieben**, und das Angebot gilt in der Liste als unterschrieben. Liegt der Scan der einzelnen Seite ebenfalls im Ordner Unterschrieben, entsteht daraus **kein zweiter Vertrag**: Die App erkennt über die Verknüpfung bzw. die Texterkennung, dass der Scan zum selben Angebot gehört, und fasst beides zu einem Vertrag zusammen. Faktor, Häkchen, Notizen und Zahlungszuordnungen, die schon beim Scan eingetragen waren, gehen auf den Vertrag über, als Unterschriftsdatum gilt das frühere der beiden. Unter *Alle Dateien anzeigen* steht der Scan als „Scan der unterschriebenen Seite, steckt in …“. Wird das zusammengefügte PDF wieder gelöscht, ist der Scan wieder ein eigener Vertrag mit seinen Daten. Auf dem iPad bzw. beim Herunterladen heißt die Datei weiter „…_zusammengefuegt_Datum.pdf“.

---

## 4. Mit OneDrive arbeiten

### Am Windows-PC: Angebote-Liste mit fester Ablage

Am PC zeigt die App links eine Liste aller Angebote aus einem OneDrive-Ordner. Ein Klick öffnet das Angebot, und **Speichern** legt das unterschriebene PDF direkt in einem zweiten Ordner ab. OneDrive synchronisiert es von dort wie gewohnt. Das funktioniert mit **Microsoft Edge** oder **Google Chrome**, Voraussetzung ist der normale OneDrive-Ordner im Explorer.

**Einmal einrichten:**

1. Die Adresse in Edge öffnen.
2. Als Programm installieren: **…** (oben rechts) → **Apps** → **Diese Website als App installieren**. Danach liegt die Unterschriftenmappe im Startmenü und kann an die Taskleiste angeheftet werden.
3. In der App auf **Angebote** → **Ordner wählen** und im OneDrive den Ordner mit den Angeboten auswählen.
4. Bei **Ablage für unterschriebene PDFs** den Zielordner wählen, z. B. `OneDrive › Unterschrieben`. Edge fragt einmal, ob die App dort speichern darf: **Dateien bearbeiten** bzw. **Zulassen**.
5. **Fertig**. Die Liste erscheint.

**Im Alltag:**

- Die Liste zeigt neueste Angebote oben. Unterordner (z. B. pro Kunde) werden mit durchsucht.
- **Offen** blendet bereits unterschriebene Angebote aus, **Alle** zeigt sie mit dem Vermerk „unterschrieben“. Als unterschrieben gilt ein Angebot, sobald im Zielordner eine Datei *Angebotsname_unterschrieben_…pdf* liegt.
- Nach einem Neustart fragt Edge eventuell einmal nach, ob die App wieder auf die Ordner zugreifen darf: **Zugriff erlauben**. In der installierten App lässt sich das meist dauerhaft erlauben.
- Gibt es den Dateinamen im Zielordner schon, wird nichts überschrieben, die neue Datei bekommt eine Nummer angehängt.
- Die Ordnerwahl gilt nur für diesen PC und diesen Browser. Andere Kollegen richten sie bei sich einmal selbst ein.

### Auf dem iPad: OneDrive in der Dateiauswahl

Auf dem iPad gibt es diese Liste nicht, Safari erlaubt keinen dauerhaften Ordnerzugriff. Mit der **OneDrive-App** geht es trotzdem bequem:

1. OneDrive-App aus dem App Store installieren und anmelden.
2. In der App **Dateien** → **…** → **Bearbeiten** → **OneDrive** einschalten.
3. In der Unterschriftenmappe **PDF öffnen** → **OneDrive** → Ordner *Angebote*. Die Dateiauswahl merkt sich den zuletzt benutzten Ordner.
4. Nach dem Unterschreiben: **Speichern** → **Sichern oder teilen** → **In Dateien sichern** → **OneDrive** → *Unterschrieben*.

---

## 5. Kunden und Provision (am PC)

Im Ordnermodus liest die App alle PDFs aus dem Ablageordner für Unterschriebene aus, also auch die vom iPad, sobald sie dort liegen.

**Kunden-Ordner:** In der Seitenleiste unter **Kunden** steht jeder Kunde mit seinen Verträgen: *Kunde › Angebot › Provision & Status / PDF ansehen*. Kunde, Kundennummer, Adresse, Angebotsnummer, Datum, Laufzeit und alle Positionen kommen direkt aus dem Angebots-PDF. Die Kundennummer nimmt die App aus „Kunden Nr.“ im PDF, sonst aus der Zahl vor dem „_“ in der Angebotsnummer (1006213_4216 → 1006213). Verträge mit derselben Kundennummer landen beim selben Kunden. In der Kundenübersicht steht die Kundennummer oben rechts mit einem Knopf **Kopieren**. Wurde keine gefunden, steht dort ein Feld zum Eintragen; über **Ändern** lässt sich eine Nummer auch korrigieren. Die eingetragene Nummer gilt für alle Verträge des Kunden. Passen beide Nummern nicht zusammen, wird der Vertrag mit „prüfen“ markiert. Auch den **Kundennamen** kannst du auf der Kundenseite über **Name ändern** selbst eintragen. Wurde keiner erkannt, erscheint das Feld direkt. Der eingetragene Name gilt für alle Verträge des Kunden und geht dem Namen aus dem PDF vor, **Name aus dem PDF verwenden** nimmt ihn wieder zurück.

**Provision heißt immer Auszahlungsbetrag:** Wo nur ein Provisionsbetrag steht (Installation, Jahr, Ziele), ist das die Auszahlung = Basis × Faktor. Fehlt der Faktor, rechnet die App mit deinem Ø-Faktor und setzt „≈“ davor. Die **Basis** (Provision laut Regeln vor dem Faktor) ist nur die Berechnungsgrundlage und steht dort, wo auch Faktor und Auszahlung stehen.

**Provision:** Der Knopf **Provision** oben öffnet den Bereich, die rote Zahl daran sind die Punkte unter *Zu erledigen*. Auf allen Provisionsseiten steht dieselbe Leiste: **Zu erledigen · Übersicht · Offen · Installation · Zahlungen · Jahr · Ziele · MQ-Kunden · Module · Einstellungen**, rechts das Suchfeld und „Gespeichert …“. Die Begriffe sind überall gleich: **Bezahlt** (Provision kam bzw. ist abgehakt), **Unbezahlt**, **Eingegangen** (Geld aus Abrechnungen), **Faktor fehlt**.

**Kundennummer kopieren:** Überall, wo eine Kundennummer steht (Übersicht, Offen, Installation, Abrechnungen, Teilzahlungen, Reklamation, Vertrag), kopiert das kleine Symbol daneben sie in die Zwischenablage.

**Datumsfelder** speichern, sobald du das Feld verlässt (Enter, Tab oder Klick woanders). Ein unvollständiges Jahr wird nicht übernommen.

**Suchen:** Strg+K oder „/“ springt ins Suchfeld. Gesucht wird in Kundennamen, Kundennummern, Adressen, Angebotsnummern, Rechnungsnummern und Beträgen aus Abrechnungen. Enter öffnet den ersten Treffer. Der Zurück-Knopf des Browsers bzw. der Maus springt zur vorigen Ansicht und an dieselbe Stelle, auf der ersten Provisionsseite zurück zum Dokument (die App wird dabei nicht verlassen).

**Zu erledigen:** Eine Liste mit allem, was gerade einen Blick braucht, Wichtigstes oben: überfällige Provisionen, Zahlungen ohne Vertrag, Vorschläge zum Bestätigen, errechnete Faktoren zum Bestätigen, fehlende Faktoren für bald fällige Verträge, „Installation unklar“, Datum prüfen, nicht erkannte Dateien, auffällige Teilzahlungen. Meist lässt sich der Punkt direkt in der Zeile erledigen. **später** blendet einen Punkt 14 Tage aus. Bei *Prüfen* und *Provision nicht erkannt* steht der konkrete Grund dabei; passt für dich alles, klickst du **Passt so**. Der Hinweis (und das Etikett „prüfen“) verschwindet dann dauerhaft, bis sich am Vertrag etwas ändert, z. B. weil das PDF neu gelesen wird. In der Vertragsansicht steht „Geprüft, passt“ mit Datum und **Wieder als „prüfen“ markieren**. Nach neuen Abrechnungen erscheint oben ein Hinweis („Neu: Abrechnung …, 5 von 7 Positionen zugeordnet“) mit **Jetzt klären**.

**Übersicht:** Alle Verträge, gruppiert nach Unterschriftsmonat. Zeitraum *Letzte 12 Monate* (Standard), ein Jahr oder *Alle Jahre*.
- Drei Kacheln zum Anklicken: **Auszahlung**, **Unbezahlt**, **Eingegangen**. Ein Klick filtert die Liste.
- Filter *Alle / Unbezahlt / Bezahlt / Faktor fehlt / Prüfen*, Sortierung nach Datum, Kunde oder Provision.
- Pro Vertrag: Kunde und Angebot, **Basis** (Provision laut Regeln, nur Berechnungsgrundlage), **Faktor** (zum Eintragen), **Auszahlung** = Basis × Faktor, Status (installiert / bezahlt). Enter oder Pfeiltasten im Faktorfeld springen zum nächsten Vertrag. Ein ungültiger Faktor wird rot markiert und nicht gespeichert.
- Wie viel es ohne Rabatt gewesen wäre, steht als Hinweis unter den Beträgen.
- **Verträge ohne Provision** (Sonderaktion, Bestandskunde ohne Zusatzprodukt, auf „Keine“ gestellt) stehen mit „keine Provision“ und Grund statt 0,00 €. Sie bleiben als Verträge in der Liste, werden aber nicht weiter bearbeitet: keine Häkchen für installiert/bezahlt, nicht unter *Installation*, *Offen* oder *Zu erledigen*, kein „prüfen“, nicht in der Mehrfachauswahl. Im Vertrag steht „Keine Provision – Installation und Zahlung werden nicht verfolgt“. Stellt man den Vertrag wieder auf *Nach Regeln* oder *Manuell* mit Betrag, ist alles wieder da. Konnte die App keine Positionen lesen (z. B. Scan), steht dort „Provision nicht erkannt“.
- **Mehrere markieren** zeigt Auswahlkästchen, um viele Verträge auf einmal als installiert oder bezahlt abzuhaken.
- **CSV** (öffnet sich in Excel, mit MRR, Laufzeit und Modulen) und **Drucken**.

In der Vertragsansicht stehen alle Positionen mit angewandter Regel und Provision, dazu ein Notizfeld. Das **Unterschriftsdatum** lässt sich dort ändern. Normalerweise kommt es aus dem Dateinamen (…_unterschrieben_2026-11-20.pdf). Fehlt es dort, z. B. bei Scans, nimmt die App das Dateidatum und schreibt „bitte prüfen“ dazu. Liegt eine Rechnung aus einer Provisionsabrechnung, die diesem Vertrag zugeordnet ist, vor dem Unterschriftsdatum, steht beim Vertrag **Datum prüfen**, mit Knopf zum Übernehmen des Angebotsdatums, wenn das passt. Mit dem Schalter **Nach Regeln / Manuell / Keine** setzt du die Provision eines Vertrags auf einen eigenen Betrag oder auf 0 €. In der Übersicht steht dann „manuell“ bzw. „keine Provision“.

**Installation:** Reiter **Installation** in der Provisionsleiste (die Zahl daran: Verträge ohne künftigen Termin). Eine Liste aller noch nicht installierten Verträge (ab dem Stichtag) mit den Feldern **Geplant am**, **Installiert** und **Installiert am**, darunter die in den letzten 4 Monaten installierten zum Korrigieren. Enter im Datumsfeld speichert und springt zum nächsten Vertrag in derselben Spalte. Die Reihenfolge bleibt stehen, solange die Seite offen ist, erledigte Zeilen werden grün.

**Geplante Installation:** Ist ein Vertrag noch nicht installiert, steht in der Vertragsansicht unter *Status* das Feld **Installation geplant am**. Termine lassen sich auch unter *Installation* oder *Offen → Noch nicht installiert* direkt in der Liste eintragen. Mit Termin rechnet die App die Provision im passenden Monat (Spalte *Erwartet* mit „(geplant)“, *Prognose* im Jahr), und der Vertrag landet nicht unter „Installation unklar“. Ist der Termin vorbei und das Häkchen fehlt, fragt *Zu erledigen* nach: Häkchen setzen (dann gilt der geplante Tag als Installationstag) oder neues Datum eintragen. Trägst du bei *Installiert am* ein Datum in der Zukunft ein, wird daraus automatisch eine geplante Installation. Die CSV hat dafür die Spalte „Installiert am / geplant“.

**Verlauf:** In der Vertragsansicht steht unten, wer wann was geändert hat (Faktor, installiert, bezahlt, Zuordnung, Datum, Notiz …), auch Änderungen durch automatische Zuordnung.

**Ist kein Vertrag:** Liegt im Ordner ein PDF, das kein Vertrag ist, in der Vertragsansicht auf **Ist kein Vertrag – ausblenden** klicken. Es zählt dann nirgends mehr mit. Unter *Alle Dateien anzeigen* lässt es sich wieder einblenden.

**Doppelte Verträge:** Gibt es für dieselbe Kundennummer zwei unterschriebene Verträge innerhalb von 45 Tagen (z. B. erst eine alte, dann eine korrigierte Fassung mit neuer Angebotsnummer), fragt *Zu erledigen* „Doppelter Vertrag?“ und zeigt beide mit Datum, Basis und MRR („gleiche Provision und gleicher MRR“, wenn sie übereinstimmen). Auch die Vertragsansicht hat den Hinweis. **… ausblenden** blendet eine Fassung aus (unter *Alle Dateien anzeigen* steht dann „ausgeblendet, doppelt zu …“, dort lässt sie sich wieder einblenden; direkt danach geht es auch über **Rückgängig**). Eine Fassung, die schon über eine Abrechnung bezahlt ist, lässt sich nicht ausblenden. **Sind zwei Verträge** merkt sich das Paar, es kommt nicht wieder. Sind beide schon bezahlt, fragt die App nicht.

**Offen:** Alle unbezahlten Verträge ab dem Stichtag (siehe Einstellungen), aufgeteilt in:
- **Überfällig:** Die Provision hätte laut Ablauf (Installation + 2 Monate) schon in der letzten eingelesenen Abrechnung kommen müssen. Maßgeblich ist die neueste Abrechnung, nicht das heutige Datum, damit eine spät eingelesene Abrechnung keinen falschen Alarm auslöst.
- **Fällig mit der nächsten Abrechnung**, **Kommt noch**, **Noch nicht installiert** und **Installation unklar** (unterschrieben vor mehr als 8 Wochen, noch nicht als installiert markiert).
- **Teilweise bezahlt:** Kunden, für die schon Provision kam, aber deutlich weniger als erwartet. Auffällig ab 100 € Differenz und 2 Monaten ohne Zahlung (einstellbar).
- **Zahlungen ohne Zuordnung**, neueste zuerst, und die Summen der als Sonstige ausgebuchten Zeilen.
- Fehlt der Faktor, schätzt die App die Auszahlung mit deinem Ø-Faktor (gewichtet nach Provision) und schreibt „geschätzt“ dazu.
- Die Kacheln oben springen zum jeweiligen Abschnitt.

**Reklamation:** Unter *Offen → Überfällig* die Verträge anhaken und **Reklamation erstellen** wählen. Die App baut eine Liste (Kunde, Kundennummer, Angebot, Unterschrieben, Installiert, erwartet, Betrag) als Text zum Kopieren oder direkt als E-Mail, außerdem als CSV und zum Drucken. **Als reklamiert vermerken** setzt beim Vertrag das Datum. Danach steht er 4 Wochen nicht mehr unter *Zu erledigen*.

**Ohne Zahlung erledigen:** Kommt für einen Vertrag keine oder nicht die volle Provision mehr (storniert, vor der Installation gekündigt, anders verrechnet …), unter **Offen**, im Vertrag unter *Status* oder bei *Teilweise bezahlt* eine **Begründung** eintragen und auf **Erledigt** klicken. Die Begründung ist Pflicht, frühere Begründungen werden vorgeschlagen. Der Vertrag gilt dann als bezahlt, steht mit „erledigt: Begründung“ in der Übersicht und zählt nicht mehr bei *Offen* und *Erwartet*. **wieder öffnen** im Vertrag macht es rückgängig, direkt danach geht es auch über **Rückgängig** in der Meldung.

**Zahlungen:** Alle eingelesenen Provisionsabrechnungen und von Hand eingetragenen Zahlungen, neueste oben, mit Anzahl zugeordneter Positionen. Ein Klick auf eine Abrechnung zeigt jede Zeile mit dem zugeordneten Vertrag. Dort lässt sich eine einzelne Zuordnung lösen. Ergibt die Summe der gelesenen Zeilen nicht den Gesamtbetrag der Gutschrift, steht ein Warnhinweis dabei. Dateien im Abrechnungsordner, die die App nicht als Gutschrift erkennt, stehen ebenfalls hier. **Neu zuordnen** macht die Zuordnung einer Gutschrift rückgängig und gleicht neu ab. **Zahlung eintragen** ist für Zahlungen ohne Gutschrift-PDF.

**Provisionsabrechnungen automatisch zuordnen:** Einmal den Ordner mit den Provisions-Gutschriften wählen, beim Einrichten („Provisionsabrechnungen (optional)“) oder in der Provisionsübersicht über **Ordner wählen**. Die App braucht dafür nur Leserechte. Jede neue Gutschrift (PDF mit „Provisions-Gutschrift“, Zeilen mit Kunde, Kundennummer, Rechnung, Datum, Betrag, Provision) liest sie automatisch ein: beim Öffnen, beim Zurückwechseln zur App und bei offener App jede Minute.
- Pro Kundennummer werden die Provisionszeilen mit den offenen Verträgen dieses Kunden abgeglichen. **Automatisch gebucht wird nur, wenn es genau eine passende Lösung gibt** und der Faktor bekannt ist oder sich ein runder Faktor (in 0,05-Schritten) ergibt. Passende Verträge werden als bezahlt abgehakt, „Installiert“ wird eingetragen.
- Ein aus der Abrechnung errechneter Faktor ist markiert und steht unter *Zu erledigen* mit **Bestätigen**, bis du ihn einmal angesehen hast.
- **Vorschläge:** Gibt es mehrere mögliche Lösungen oder einen krummen Faktor, bucht die App nichts, sondern zeigt bei der Zeile einen Vorschlag („passt zu Angebot … mit Faktor …“) mit **Übernehmen** oder **Nein**.
- **Vertrag zuordnen …:** Bei jeder Zeile ohne Zuordnung lässt sich der Vertrag von Hand wählen, als volle Zahlung oder als Teilzahlung.
- **Rückbelastungen** (Zeilen mit Minusbetrag): Die App ordnet sie dem bezahlten Vertrag desselben Kunden zu, wenn es eindeutig ist (genau ein Vertrag mit dieser Auszahlung oder der einzige bezahlte Vertrag des Kunden). Ist der ganze Betrag zurückgebucht, gilt der Vertrag als **storniert**: Er zählt nicht mehr für die Ziele (Stück, MRR, Provision), bekommt keine neuen Zahlungen mehr zugeordnet und hat in der Übersicht den Vermerk „storniert“. Bei einem Teilbetrag zählt er weiter, nur die Provision ist um den Betrag kleiner. In der Jahresansicht steht die Rückbelastung als negativer Betrag bei *Erwartet* im Monat der Abrechnung, damit Erwartet und Eingegangen zusammenpassen. Ist es nicht eindeutig, steht unter *Zu erledigen* „Rückbelastung ohne Vertrag“; bei der Zeile **Rückbelastung zuordnen …** wählen und **Vertrag storniert** oder **Teil-Rückbelastung** klicken. **Zuordnung lösen** in der Abrechnung macht es rückgängig, die Zeile wird danach nicht mehr automatisch zugeordnet.
- Jede Gutschrift wird nur einmal gebucht, auch unter anderem Dateinamen. Beträge mit „€“, „EUR“ oder nachgestelltem Minus werden gelesen.
- **Automatischer Nachabgleich:** Positionen ohne Vertrag versucht die App bei jeder Änderung erneut zuzuordnen, z. B. wenn der Vertrag später im Ordner landet, ein Faktor eingetragen oder „Bezahlt“ entfernt wird. Wird „Bezahlt“ bei einem über eine Abrechnung gebuchten Vertrag entfernt, löst die App die Verknüpfung zu allen Zeilen dieses Vertrags.
- **In Teilen bezahlt:** Kommt die Provision verteilt über mehrere Abrechnungen, sucht die App unter den offenen Zeilen des Kunden (höchstens 4 Zeilen innerhalb von gut 4 Monaten) die, die zusammen die Auszahlung ergeben.
- **Als Sonstige ausbuchen:** Gehört eine Zahlung zu keinem Vertrag (z. B. alte Provision für Datenbanken), bei der Zeile „als Sonstige ausbuchen“ klicken und die Art eintragen. Unter *Offen* gibt es zusätzlich „Alte Zeilen gesammelt als Sonstige ausbuchen …“. Ausgebuchte Zeilen zählen weiter als eingegangen, werden aber nicht mehr zugeordnet. Über **anzeigen** lässt sich jede wieder zurücknehmen.

**Jahr:** Bildet den Ablauf *Vertrag › Installation › erste Abo-Abrechnung › Provision* ab.
- **Gezählt wird nach Installation, nicht nach Unterschrift:** Verträge, neuer MRR und Provision stehen im Monat nach der Installation (erste Rechnung), genau wie bei den Zielen. Im Dezember installiert zählt für Januar des Folgejahres. MQ-Kunden stehen nur unter *Ziele*.
- Kacheln: **Neuer MRR** (Summe der Monatsbeträge ohne Nutzerlizenzen, mit Vorjahr), **Provision**, **Eingegangen** und **Prognose** (was bis Jahresende voraussichtlich noch kommt, mit Ø-Faktor und deiner üblichen Installationszeit geschätzt).
- Pro Monat: Verträge, neuer MRR, Provision (Monat nach der Installation), **Erwartet** (Auszahlung im Monat, in dem die Provision kommen sollte, standardmäßig 2 Monate nach dem Installationsmonat; ist ein Vertrag laut Abrechnung schon bezahlt, zählt er im Monat der tatsächlichen Zahlung, damit Erwartet und Eingegangen zusammenpassen), **Eingegangen** (nach Abrechnungsmonat) und **Differenz** („passt“ bis 2 € Abweichung; mehr als erwartet steht neutral, weniger rot).
- Ist ein Ziel eingetragen, zeigt ein Balken den Stand (gleiche Zählweise wie unter *Ziele*).
- Ein Klick auf einen Monat öffnet den **Monatsabschluss**: was erwartet war und fehlt, was gekommen ist, was zusätzlich kam und was ohne Zuordnung ist. **Monat abschließen** vermerkt, dass du ihn geprüft hast.

**Ziele:** Reiter **Ziele**. Für das gewählte Jahr drei Karten mit Balken: **Neukunden (Stück)**, **Neuer MRR** und **Provision**, jeweils mit Ziel und Prozent, darunter eine Monatstabelle (Neukunden, MQ, Summe, kumuliert, Soll kumuliert, geplant, Bestandskunden, MRR, Provision) und die Liste der gezählten und der geplanten Kunden.
- **Neukunden zählen im Monat nach der Installation.** Im Dezember installiert zählt also für Januar des Folgejahres.
- Verträge mit dem Häkchen **Bestandskunde** zählen nicht als Neukunde, ihr MRR und ihre Provision aber schon (eigene Spalte).
- **MQ-Kunden** zählen sofort mit ihrem Datum.
- Verträge ohne Provision und ohne Zahlung erledigte (storniert) zählen nicht.
- Mit eingetragenem Installationstermin steht ein Vertrag als **geplant** im Balken (heller) und in der Spalte *Geplant*. Verträge ganz ohne Termin werden als Hinweis gezählt, mit Link zur Liste *Installation*.
- Verträge, deren Provision per Rückbelastung ganz zurückgebucht wurde (storniert), zählen nicht.
- **Ausblick:** Hochrechnung bis Jahresende bei gleichem Tempo wie bisher (mindestens die geplanten Installationen), Stand inklusive geplanter Installationen und wie viele Neukunden pro Monat noch nötig sind. Dazu der **Stichtag**: Installationen bis 30.11. zählen für das laufende Jahr, ab 1.12. für das nächste (MQ-Kunden zählen sofort). Ab September steht der Stichtag oben, im Dezember rot, und geplante Dezember-Installationen werden extra genannt, weil sie erst im Folgejahr zählen.
- **Quartale:** Q1 bis Q4 mit Neukunden, MQ, Summe, Soll (Jahresziel durch 4), Vorjahr, geplant, MRR und Provision, bei vergangenen Quartalen mit ✓ oder dem Fehlbetrag.
- **Vorjahresvergleich:** Die Karten zeigen den Vorjahreswert zum gleichen Zeitpunkt (im laufenden Jahr bis zum aktuellen Monat, sonst das ganze Vorjahr) mit Differenz in Grün oder Rot. In der Monatstabelle steht die Spalte *Vorjahr* mit dem Monatswert und in Klammern kumuliert, ebenso im Monatsbericht. Alte Verträge ohne Installationsdatum ordnet die App für abgeschlossene Jahre geschätzt ein (Zahlungsmonat minus Ablauf bis zur Auszahlung bzw. Unterschrift plus übliche Installationszeit) und setzt „≈“ davor. Das laufende Jahr zählt weiter streng nach Installation.
- **Monatsbericht** (Knopf auf *Ziele* und *Jahr*): eine Seite pro Monat zum Drucken oder als PDF speichern (Drucken → „Als PDF speichern“). Darin: Neukunden im Monat und kumuliert gegen das Soll, neuer MRR, eingegangene gegen erwartete Provision, die gezählten Kunden, die Installationen des Monats, die Zahlungen, fehlende Zahlungen, Rückbelastungen und was zum Stand heute offen ist (überfällig, reklamiert, unbezahlt, Abrechnungszeilen ohne Zuordnung, geplante Installationen im Folgemonat). Den Monat wählst du oben, voreingestellt ist der Vormonat.
- Die Ziele trägst du unter **Einstellungen → Ziele** pro Jahr ein (Neukunden in Stück, MRR und Provision in €), immer für das laufende und das nächste Jahr.

**MQ-Kunden:** Reiter **MQ-Kunden** für Kunden ohne Angebot. Oben Datum, Kunde, Kundennummer (optional), MRR, Provision und Notiz eintragen, Enter oder **Hinzufügen**. Das Datum bleibt für den nächsten Eintrag stehen. Darunter die Liste, direkt in der Zeile änderbar, **Löschen** mit Rückgängig, Export als CSV. Die Einträge zählen für die Ziele (Stück, MRR, Provision), nicht für Offen, Jahr oder den Abgleich mit Abrechnungen.

**Verkaufte Module:** Reiter **Module** in der Provisionsleiste. Für einen Monat: jedes Modul mit Stückzahl, Anzahl Verträge, Monatswert und Provision, darunter die Verträge des Monats mit ihren Modulen. Für **Ganzes Jahr**: eine Tabelle Modul × Monat mit den verkauften Stück. Umschaltbar zwischen *Module (monatlich)*, *Einmalig* und *Dienstleistungen*, Export als CSV. Gezählt wird nach Unterschriftsdatum. Ein KI-Bundle im Paketpreis zählt als eigenes Modul.

**Einstellungen:**
- **Stichtag:** Unbezahlte Verträge davor werden unter *Offen*, *Zu erledigen*, bei *Teilweise bezahlt*, im *Monatsabschluss* und in *Erwartet*/*Prognose* der Jahresansicht nicht mehr mitgezählt. **Vor dem Stichtag abhaken** hakt alle alten, noch unbezahlten Verträge auf einmal als bezahlt ab (Vermerk „Altbestand“, vorher wird eine Sicherung angelegt).
- **Überfällig ab … Monaten Verzug** (Standard 1), **„Installation unklar“ nach … Wochen** (Standard 8), Schwellen für *Teilweise bezahlt*, **Ablauf bis zur Auszahlung** (Monate nach Installation).
- **Ziele** pro Jahr: Neukunden (Stück), neuer MRR, Provision.
- Die **Regeln** für die Provisionsberechnung (siehe unten).
- **Sicherungen** und Export/Import der Datendatei (siehe unten).

**KI-Bundle:** Steht im Angebot eine Zeile wie „Paket L & KI-Bundle“, rechnet die App den KI-Anteil (99, 199 oder 499 €) aus dem Paketpreis heraus: das Paket mit 6 ×, den KI-Anteil mit 4 ×. Die Stufe erkennt sie an der Variante im Angebot (voreingestellt: HalloPetra „Einzelkämpfer“ = 99 €, „Betriebe“ = 199 €, „Mittelstand“ = 499 €; anpassbar unter **Regeln**). Ist sie nicht erkennbar, nimmt die App die kleinste Stufe und markiert den Vertrag mit „prüfen“. Im Vertrag lässt sich die Stufe von Hand wählen. Ein einzeln verkauftes KI-Bundle läuft direkt über die Regel „KI-Bundle“.

**Bestandskunden (Zusatzprodukte):** Kauft ein Bestandskunde HalloPetra, die App oder den PersonalManager dazu, in der Vertragsansicht unter „Nach Regeln“ das Häkchen **Bestandskunde** setzen. Dann zählen nur die Zusatzprodukte: KI-Bundle 4 × (auch wenn es im Paketpreis steckt), App Grundgebühr 395 €, PersonalManager Grundgebühr 395 €. Alle anderen Positionen stehen auf 0 €. Welche Regeln bei Bestandskunden zählen, legst du unter **Regeln** in der Spalte „Bestandskunde“ fest. In der Übersicht steht „Bestandskunde“, in der CSV eine eigene Spalte. Findet die App kein Zusatzprodukt im Angebot, markiert sie den Vertrag mit „prüfen“. Das Häkchen gibt es auch bei **Manuell**: Die eingetragene Provision bleibt, der Vertrag zählt aber bei den Zielen nicht als Neukunde.

**Regeln:** Über **Provision → Einstellungen**. Pro Regel: Bereich (monatlich, einmalig, Dienstleistung), ein Textstück aus dem Positionsnamen (leer = alle übrigen), Berechnung (Vielfaches des Betrags, Festbetrag, keine), optional ein Zeitraum („gilt ab“ / „gilt bis“, maßgeblich ist das **Installationsdatum**) und ob die Regel bei Bestandskunden zählt. Es gilt die erste passende Regel von oben. Voreingestellt:

| Bereich | Position enthält | Installiert bis 31.12.2026 | Installiert ab 01.01.2027 | Bestandskunde |
|---|---|---|---|---|
| Monatlich | Sonderaktion (z. B. HalloPetra Sonderaktion) | keine | keine | – |
| Monatlich | App aktive Mitarbeiter | keine | keine | – |
| Monatlich | PersonalManager aktive Mitarbeiter | keine | keine | – |
| Monatlich | App Grundgebühr | 295 € einmalig | 395 € einmalig | zählt |
| Monatlich | PersonalManager Grundgebühr | 295 € einmalig | 395 € einmalig | zählt |
| Monatlich | KI-Bundle | 4 × KI-Anteil | 4 × KI-Anteil | zählt |
| Monatlich | alle übrigen (inkl. Cloud) | 4 × Monatsbeitrag | 6 × Monatsbeitrag | – |
| Einmalig, Dienstleistung | alle | keine | keine | – |

**Welches Datum zählt:** Welche Regeln gelten, entscheidet das **Installationsdatum** (installiert ab 01.01.2027 = neue Provision). Ist ein Vertrag noch nicht installiert, rechnet die App mit dem geplanten Installationstermin, ohne Termin vorläufig mit dem heutigen Tag (früher kann nicht mehr installiert werden), nie vor der Unterschrift. Alte Verträge, die als installiert abgehakt sind, aber kein Datum haben, rechnen mit der Unterschrift. In der Vertragsansicht steht über den Positionen, nach welchem Datum gerechnet wurde. Hakt eine Provisionsabrechnung einen Vertrag als installiert ab, schätzt die App das Installationsdatum aus der ersten Rechnung (Rechnungsdatum minus einen Monat) statt aus dem Abrechnungsdatum; schon beim Abgleich rechnet sie mit diesem Datum, damit Faktor und Regeln zusammenpassen.

**Jahreswechsel-Check:** Liegt das Installationsdatum (bzw. der Termin) bis zu 21 Tage vor oder nach einem Regelwechsel und ändert sich dadurch die Provision, steht unter *Zu erledigen* „Jahreswechsel: Installationsdatum prüfen“, ebenso in der Vertragsansicht: das Datum mit Herkunft (installiert, geschätzt aus der ersten Rechnung, geplant), die Basis nach den geltenden Regeln und was es auf der anderen Seite des Stichtags wäre. **Datum stimmt** merkt sich das; ändert sich das Datum später, fragt die App noch einmal. Ist das Datum falsch, in der Vertragsansicht bei „Installiert am“ bzw. „Installation geplant am“ ändern, die Provision rechnet sich neu. Verträge ganz ohne Termin fasst *Zu erledigen* in einem Punkt zusammen („… Verträge noch ohne Installationstermin“, mit dem Unterschied in Summe) und führt zur Liste *Installation*.

Unten auf der Regel-Seite steht jede Position aus deinen Verträgen mit der Regel, die für sie gilt. So sieht man sofort, wenn ein neues Produkt eine eigene Regel braucht.

**Eingescannte Verträge:** Ein Scan enthält keinen Text. Kunde, Kundennummer, Positionen und Provision kommen deshalb aus dem digitalen Original-Angebot im Angebote-Ordner, das unterschriebene Dokument bleibt der Scan. Das Original gilt danach in der Angebotsliste als unterschrieben. Die Verknüpfung lässt sich jederzeit wieder lösen.
- **Texterkennung (automatisch):** Am PC liest die App jeden neuen Scan mit einer Texterkennung, die nur hier im Browser läuft (nichts wird hochgeladen; beim ersten Mal lädt die App dafür ca. 5 MB von ihrer eigenen Adresse). Findet sie die Angebotsnummer und liegt genau dieses Angebot im Angebote-Ordner, verknüpft sie den Scan selbst. Im Vertrag steht dann „Automatisch verknüpft: Angebotsnummer … per Texterkennung im Scan gefunden“. Steht oben auf Seite 1 nur ein Anschreiben, liest sie auch Seite 2. Schief eingescannte oder gedrehte Seiten werden ausgerichtet.
- **Vorschläge:** Klappt das nicht eindeutig, zeigt der Vertrag unter „Passt eines davon?“ bis zu drei wahrscheinliche Angebote, mit Grund (Angebotsnummer oder Kundennummer im Scan erkannt, Name passt, Datum passt), und **Das ist es** verknüpft. Unter *Zu erledigen* steht jeder offene Scan als „Scan zuordnen“ mit dem besten Vorschlag und **Verknüpfen**.
- Von Hand geht es wie bisher über **Original-Angebot verknüpfen** mit Suche. **Erneut lesen** startet die Texterkennung noch einmal. Abschalten lässt sie sich unter *Einstellungen → Eingescannte Verträge*.
- Steht im Dateinamen eines Scans ein Datum (2026-11-25, 20261125 oder 25.11.2026), gilt das als Unterschriftsdatum statt des Dateidatums.

**Fehlen Verträge?** Unter den Kacheln steht, wie viele PDFs die App im Ordner gefunden hat und wie viele davon Verträge sind. **Alle Dateien anzeigen** listet jede Datei mit Status. Mehrere PDFs mit derselben Angebotsnummer zählen als ein Vertrag (die neueste gilt), Unterordner werden bis zu sechs Ebenen tief gelesen. Ist eine Datei „nicht lesbar“, liegt sie meist nur in der Cloud: in OneDrive per Rechtsklick „Immer auf diesem Gerät behalten“ wählen, dann **Neu einlesen**. Wechselt man zurück zur App, liest sie den Ordner automatisch neu ein. Nicht lesbare Dateien versucht die App beim nächsten Mal erneut.

**Wo die Daten liegen:** Faktoren, Häkchen, Notizen, Zahlungen, MQ-Kunden, Regeln, Ziele und Einstellungen speichert die App in der Datei `_Unterschriftenmappe-Daten.json` im Ablageordner. OneDrive sichert und synchronisiert sie mit. Bitte nicht löschen.
- Oben in der Leiste steht, ob alles gespeichert ist („Gespeichert 14:32“, „Speichert …“ oder rot „Nicht gespeichert“ mit erneutem Versuch). Beim Schließen mit ungespeicherten Änderungen fragt Edge nach.
- **Zwischenspeicher:** Damit sie nicht jedes PDF bei jedem Start neu lesen muss, merkt sich die App die gelesenen Daten im Browser. Einmal pro Sitzung räumt sie dort auf: Einträge älterer App-Versionen und von Dateien, die es so nicht mehr gibt (umbenannt, geändert, gelöscht), sowie schon gebuchte Abrechnungen werden entfernt. Deine Daten in der Datei sind davon nicht betroffen.
- Vor dem Speichern liest die App die Datei neu. Hat sie sich inzwischen geändert (z. B. an einem zweiten PC), werden beide Stände zusammengeführt statt überschrieben.
- Kann die Datei nicht gelesen werden (z. B. OneDrive synchronisiert gerade), speichert die App **nichts**, zeigt einen roten Hinweis mit **Erneut versuchen** und versucht es beim Zurückwechseln selbst noch einmal. So kann ein Lesefehler die Daten nicht mehr leeren.
- **Sicherungen:** Jeden Tag beim ersten Speichern legt die App eine Kopie in den Unterordner `_Sicherungen` (30 Tage, ältere eine pro Monat), außerdem vor Sammel-Aktionen wie Altbestand abhaken, Sammel-Ausbuchen, Zahlung aufheben oder Regeln zurücksetzen. Unter **Einstellungen → Sicherungen** stehen alle Kopien mit **Wiederherstellen**; der aktuelle Stand wird vorher noch einmal gesichert.

---

## 6. Aus anderen Apps „zur Unterschrift“ schicken

Web-Apps können sich auf dem iPad leider nicht selbst ins Teilen-Menü eintragen, das geht nur mit einer App aus dem App Store. Ein Kurzbefehl kommt aber nahe heran: Er legt das PDF in einem festen Ordner ab und öffnet die Unterschriftenmappe.

**Einmal einrichten** (App **Kurzbefehle**, Bezeichnungen können je nach iPadOS-Version leicht abweichen):

1. **+** → neuer Kurzbefehl, Name **Zur Unterschrift**.
2. Oben auf das Info-Symbol bzw. die Details → **Im Share-Sheet anzeigen** einschalten. Als Eingabe **PDFs** bzw. **Dateien** wählen.
3. Aktion **Datei sichern** hinzufügen: Eingabe = *Kurzbefehleingabe*, Ziel = ein Ordner, z. B. *iCloud Drive › Zur Unterschrift*. **Nach Speicherort fragen** ausschalten, **Überschreiben** einschalten.
4. Aktion **URL öffnen** hinzufügen mit `https://hanssiedewurst.github.io/Unterschriftsmappe/`.

**Benutzen:** Im PDF (Mail, Dateien, Vorschau …) auf **Teilen** → **Zur Unterschrift** tippen. In der Unterschriftenmappe dann **PDF öffnen** → Ordner *Zur Unterschrift*. Die Dateiauswahl merkt sich den zuletzt benutzten Ordner, beim nächsten Mal ist es also nur noch ein Tipp.

---

## 7. Updates einspielen

1. Die geänderten Dateien im Repository hochladen (**Add file** → **Upload files**). Vorhandene Dateien mit gleichem Namen werden ersetzt.
2. In `sw.js` die Zeile `const VERSION = 'v…';` hochzählen.
   Ohne diesen Schritt behalten die iPads die alte Fassung im Offline-Speicher.
3. Die iPads holen die neue Version beim nächsten Öffnen mit Internet. Die App zeigt dann „Eine neue Version ist da“ mit dem Knopf **Neu laden**.

---

## 8. Datenschutz

- **Verträge, Feldinhalte, Unterschriften und Provisionsdaten** werden nur auf dem Gerät verarbeitet. Es gibt keinen Server der App, der Dokumente empfängt. Im OneDrive landen sie nur dort, wo du selbst speicherst.
- **GitHub** liefert nur die App-Dateien aus.
- **Keine externen Anbieter:** Die PDF-Bibliotheken und die Texterkennung liegen in diesem Repository (`lib/`), Schriften kommen vom Gerät selbst. Die Texterkennung liest Scans im Browser, das Ergebnis (nur Angebots- und Kundennummer und der Anfang des Textes) landet in der Datendatei. Es werden keine Dateien von Google, Cloudflare oder anderen Diensten nachgeladen.

---

## 9. Fehlersuche auf dem iPad

Wenn die App eine Unterschriftsstelle nicht erkennt, zeigt der Diagnose-Modus, was sie im PDF gefunden hat:

- **In Safari:** die Adresse mit `#diagnose` am Ende öffnen, also `https://hanssiedewurst.github.io/Unterschriftsmappe/#diagnose`.
- **In der App vom Home-Bildschirm:** fünfmal schnell auf den blauen Schriftzug „UNTERSCHRIFTENMAPPE“ oben links tippen.

Danach das Beispiel oder ein eigenes PDF öffnen. Unten erscheint ein Bericht. Mit **Text kopieren** lässt er sich in eine Nachricht einfügen.

---

## 10. Grenzen der aktuellen Version

- Passwortgeschützte oder gegen Bearbeitung gesperrte PDFs werden abgelehnt.
- Die automatische Erkennung braucht echten Text im PDF. Bei eingescannten Verträgen die Unterschriftsstelle über **Hinzufügen** → **Unterschrift** festlegen und für die Provision das Original-Angebot verknüpfen.
- Textfelder sind einzeilig. Zu langer Text wird automatisch kleiner gesetzt.
- Rechtlich ist eine auf dem iPad gezeichnete Unterschrift eine *einfache elektronische Signatur*. Für Verträge mit gesetzlicher Schriftform (z. B. Kündigung eines Arbeitsverhältnisses, Befristungsabrede, Bürgschaft) reicht das nicht.
