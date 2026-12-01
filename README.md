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

Unter **Seiten ordnen** lässt sich die Reihenfolge ändern, und überflüssige Seiten lassen sich entfernen.

**Kopie an den Kunden:** Nach dem Speichern eines unterschriebenen Vertrags erscheint im Fenster „PDF ist fertig“ (am PC: „Gespeichert in …“) das Feld **Kopie an den Kunden**. Mailadresse eintragen → **Kopie per Mail senden**. Auf dem iPad öffnet sich das Teilen-Menü mit vorbereitetem Betreff und Text, die Adresse liegt in der Zwischenablage und wird in Mail bei „An“ eingefügt. Am PC öffnet sich das Mailprogramm, das PDF wird heruntergeladen und als Anhang eingefügt. Die Adresse merkt sich die App pro Angebot auf dem Gerät. Steht eine Kundenadresse im PDF, wird sie vorgeschlagen. Eine Kopie beim Kunden ist der beste Beleg, falls später jemand bestreitet, was unterschrieben wurde.

**Für Salesforce:** Im selben Fenster liest die App aus dem gespeicherten PDF Kunde, Kundennummer, Angebot, **MRR (monatlich)**, Einmalbetrag, Dienstleistungen, Laufzeit und Module. Der MRR ist der Monatsbetrag **ohne** Nutzerlizenzen („App aktive Mitarbeiter“, „PersonalManager aktive Mitarbeiter“), weil die monatlich änderbar sind. Sie stehen getrennt als „Nutzerlizenzen (flexibel)“. Welche Positionen nicht zum MRR zählen, lässt sich unter **Regeln → MRR für Salesforce** einstellen.
- **Daten kopieren** legt alles als Text in die Zwischenablage, zum Einfügen in die Verkaufschance.
- **An Salesforce senden** schickt das PDF mit diesen Daten an deine persönliche „E-Mail an Salesforce“-Adresse (in Salesforce unter *Einstellungen → E-Mail → Meine E-Mail an Salesforce*). Die Adresse trägt man einmal ein, die App merkt sie sich pro Gerät. Auf dem iPad liegt sie beim Senden in der Zwischenablage und wird in Mail bei „An“ eingefügt.
- Am PC setzt „Kopie an den Kunden“ die Salesforce-Adresse automatisch in BCC. So landet die Kundenmail mit Vertrag direkt beim Kontakt in Salesforce.
- In der Provisionsübersicht hat jeder Vertrag einen Kasten **Für Salesforce** mit „MRR kopieren“ und „Alle Daten kopieren“.
- Damit Salesforce den MRR automatisch in ein Feld der Verkaufschance übernimmt, braucht es auf Salesforce-Seite einen E-Mail-Dienst, der die Zeile „MRR (monatlich): …“ ausliest. Das richtet der Salesforce-Admin ein.

**Text im PDF ändern (z. B. Preis oder Laufzeit):** **Hinzufügen → Text ändern**. Alle änderbaren Texte werden blau hinterlegt. Auf einen Text tippen, neuen Wert eintragen, Ausrichtung prüfen (Beträge rechtsbündig), **Übernehmen**. Geänderte Stellen sind gestrichelt umrandet. Ein Tipp darauf ändert sie erneut, **Original** stellt sie wieder her. Mit **Fertig** endet der Modus.
- Beim Speichern wird der alte Text aus dem PDF entfernt, nicht nur überdeckt, und der neue in derselben Schrift, Größe und Farbe gesetzt, soweit die Zeichen in der eingebetteten Schrift vorhanden sind. Sonst nimmt die App Helvetica.
- **Automatisch mitrechnen** (Häkchen im Dialog, standardmäßig an): Ändert man Menge, Einzelpreis oder Rabatt in einer Preistabelle, rechnet die App den Gesamtpreis der Zeile, die Summe („Gesamtpreis (pro Monat)“ usw.) und einen Satz wie „Der Sonderpreis beträgt …“ neu. Automatisch geänderte Stellen sind grün gepunktet umrandet und lassen sich per Tipp von Hand überschreiben. Was nicht in der Tabelle steht (z. B. eine Summe auf einer anderen Seite in eigenem Wortlaut), bitte selbst prüfen.
- Am PC im Ordnermodus landet ein geändertes, noch nicht unterschriebenes Angebot als „…_geaendert_Datum.pdf“ im **Angebote**-Ordner. Mit Unterschrift geht es wie gewohnt nach **Unterschrieben**.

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

**Kunden-Ordner:** In der Seitenleiste unter **Kunden** steht jeder Kunde mit seinen Verträgen: *Kunde › Angebot › Provision & Status / PDF ansehen*. Kunde, Kundennummer, Adresse, Angebotsnummer, Datum, Laufzeit und alle Positionen kommen direkt aus dem Angebots-PDF. Die Kundennummer nimmt die App aus „Kunden Nr.“ im PDF, sonst aus der Zahl vor dem „_“ in der Angebotsnummer (1006213_4216 → 1006213). Verträge mit derselben Kundennummer landen beim selben Kunden. In der Kundenübersicht steht die Kundennummer oben rechts mit einem Knopf **Kopieren**. Wurde keine gefunden, steht dort ein Feld zum Eintragen; über **Ändern** lässt sich eine Nummer auch korrigieren. Die eingetragene Nummer gilt für alle Verträge des Kunden. Passen beide Nummern nicht zusammen, wird der Vertrag mit „prüfen“ markiert.

**Provision:** Der Knopf **Provision** oben öffnet die Übersicht. Oben steht auf allen Provisionsseiten dieselbe Leiste: **Übersicht · Offen · Teilzahlungen · Jahresübersicht · Module · Regeln**, rechts **Zahlung eintragen**. Die Zahl bei *Offen* sind die offenen Verträge, die rote Zahl bei *Teilzahlungen* die auffälligen Kunden.

- Kacheln: Provision, Auszahlung (Faktor bekannt), Faktor offen, Noch nicht abgerechnet, Eingegangen
- Monatsgruppen nach Unterschriftsdatum; fehlen in einem Monat alle Faktoren, steht dort „Faktor offen“ statt 0,00 €
- pro Vertrag: Provision, **Faktor** (zum Eintragen, sobald er bekannt ist), Auszahlung = Provision × Faktor
- Häkchen **Installiert** und **Abgerechnet** (mit Datum)
- Vermerk *Faktor offen*, und *prüfen*, wenn die gelesenen Positionen nicht zur Gesamtsumme im Angebot passen. Das gilt nur für Bereiche, die Provision bringen (standardmäßig die monatlichen Positionen). Weicht nur die Summe bei Einmalig oder Dienstleistung ab, steht im Vertrag ein Hinweis, aber kein „prüfen“.
- **Verträge ohne Provision** (z. B. nur Sonderaktion, Bestandskunde ohne Zusatzprodukt, auf „Keine“ gestellt) stehen mit „keine Provision“ und dem Grund statt mit 0,00 €. Sie zählen nicht als „Faktor offen“ oder „offen“ und erscheinen nicht unter *Nicht abgerechnet*.
- Konnte die App aus einem Vertrag keine Positionen lesen (z. B. Scan), steht dort „Provision nicht erkannt“. Der Filter **Prüfen** zeigt alle Verträge, die einen Blick brauchen.
- **CSV** öffnet sich direkt in Excel

In der Vertragsansicht stehen alle Positionen mit angewandter Regel und Provision, dazu ein Notizfeld. Das **Unterschriftsdatum** lässt sich dort ändern. Normalerweise kommt es aus dem Dateinamen (…_unterschrieben_2026-11-20.pdf). Fehlt es dort, z. B. bei Scans, nimmt die App das Dateidatum und schreibt „bitte prüfen“ dazu. Liegt eine Rechnung aus einer Provisionsabrechnung, die diesem Vertrag zugeordnet ist, vor dem Unterschriftsdatum, steht beim Vertrag **Datum prüfen**, mit Knopf zum Übernehmen des Angebotsdatums, wenn das passt. Mit dem Schalter **Nach Regeln / Manuell / Keine** setzt du die Provision eines Vertrags auf einen eigenen Betrag oder auf 0 €. In der Übersicht steht dann „manuell“ bzw. „keine Provision“.

**KI-Bundle:** Steht im Angebot eine Zeile wie „Paket L & KI-Bundle“, rechnet die App den KI-Anteil (99, 199 oder 499 €) aus dem Paketpreis heraus: das Paket mit 6 ×, den KI-Anteil mit 4 ×. Die Stufe erkennt sie an der Variante im Angebot (voreingestellt: HalloPetra „Einzelkämpfer“ = 99 €, „Betriebe“ = 199 €, „Mittelstand“ = 499 €; anpassbar unter **Regeln**). Ist sie nicht erkennbar, nimmt die App die kleinste Stufe und markiert den Vertrag mit „prüfen“. Im Vertrag lässt sich die Stufe von Hand wählen. Ein einzeln verkauftes KI-Bundle läuft direkt über die Regel „KI-Bundle“.

**Bestandskunden (Zusatzprodukte):** Kauft ein Bestandskunde HalloPetra, die App oder den PersonalManager dazu, in der Vertragsansicht unter „Nach Regeln“ das Häkchen **Bestandskunde** setzen. Dann zählen nur die Zusatzprodukte: KI-Bundle 4 × (auch wenn es im Paketpreis steckt), App Grundgebühr 395 €, PersonalManager Grundgebühr 395 €. Alle anderen Positionen stehen auf 0 €. Welche Regeln bei Bestandskunden zählen, legst du unter **Regeln** in der Spalte „Bestandskunde“ fest. In der Übersicht steht „Bestandskunde“, in der CSV eine eigene Spalte. Findet die App kein Zusatzprodukt im Angebot, markiert sie den Vertrag mit „prüfen“.

**Regeln:** Über **Provision → Regeln**. Pro Regel: Bereich (monatlich, einmalig, Dienstleistung), ein Textstück aus dem Positionsnamen (leer = alle übrigen), Berechnung (Vielfaches des Betrags, Festbetrag, keine), optional ein Zeitraum („gilt ab“ / „gilt bis“, maßgeblich ist das Unterschriftsdatum) und ob die Regel bei Bestandskunden zählt. Es gilt die erste passende Regel von oben. Voreingestellt:

| Bereich | Position enthält | Aufträge bis 31.12.2026 | Aufträge ab 01.01.2027 | Bestandskunde |
|---|---|---|---|---|
| Monatlich | App aktive Mitarbeiter | keine | keine | – |
| Monatlich | PersonalManager aktive Mitarbeiter | keine | keine | – |
| Monatlich | App Grundgebühr | 295 € einmalig | 395 € einmalig | zählt |
| Monatlich | PersonalManager Grundgebühr | 295 € einmalig | 395 € einmalig | zählt |
| Monatlich | KI-Bundle | 4 × KI-Anteil | 4 × KI-Anteil | zählt |
| Monatlich | alle übrigen (inkl. Cloud) | 4 × Monatsbeitrag | 6 × Monatsbeitrag | – |
| Einmalig, Dienstleistung | alle | keine | keine | – |

Unten auf der Regel-Seite steht jede Position aus deinen Verträgen mit der Regel, die für sie gilt. So sieht man sofort, wenn ein neues Produkt eine eigene Regel braucht.

**Filtern, sortieren, mehrere abhaken:** Über der Vertragsliste wählst du *Alle / Nicht abgerechnet / Abgerechnet* und die Sortierung (neueste, älteste, Kunde, Provision). Im Jahresfeld gibt es zusätzlich **Alle Jahre**. Mit **Mehrere abhaken** erscheint vor jedem Vertrag ein Auswahlkästchen. Die ausgewählten Verträge lassen sich auf einmal als abgerechnet oder installiert markieren.

**Altbestand:** Im selben Bereich steht „Altbestand: alles unterschrieben bis … als abgerechnet abhaken“. Damit hakst du alle alten Verträge bis zu einem Datum auf einmal ab. Sie bekommen den Vermerk „Altbestand“. Was davon noch nicht bezahlt ist, nimmst du einzeln wieder heraus (Häkchen „Abgerechnet“ entfernen). Ab dann läuft alles Neue sauber über Faktor, Abrechnung und Zahlungen.

**Zahlungen eintragen:** In der Übersicht auf **Zahlung eintragen** klicken, Betrag und **Abrechnungsmonat** aus der Monatsabrechnung eintragen.
- **Nur eintragen** speichert die Zahlung direkt für die Jahresübersicht, ohne Verträge zuzuordnen.
- **Passende Verträge suchen** sucht zusätzlich unter allen noch nicht abgerechneten Verträgen eine Kombination, deren Auszahlungen den Betrag ergeben, auch unter nicht installierten. Abweichungen bis 2 € gelten als Rundung. Fehlt ein Faktor, rechnet die App mit 0,6 bis 1,2 und zeigt, welcher Faktor sich ergäbe. **Diese Zuordnung übernehmen** hakt die Verträge als abgerechnet ab, trägt fehlende Faktoren ein und setzt vergessene „Installiert“-Häkchen.
- Unten stehen alle Zahlungen nach Monat. **Aufheben** macht eine Zahlung samt Zuordnung rückgängig.

**Provisionsabrechnungen automatisch zuordnen:** Einmal den Ordner mit den Provisions-Gutschriften wählen, beim Einrichten („Provisionsabrechnungen (optional)“) oder in der Provisionsübersicht über **Ordner wählen**. Die App braucht dafür nur Leserechte. Jede neue Gutschrift (PDF mit „Provisions-Gutschrift“, Zeilen mit Kunde, Kundennummer, Rechnung, Datum, Betrag, Provision) liest sie automatisch ein: beim Öffnen, beim Zurückwechseln zur App und bei offener App jede Minute.
- Pro Kundennummer werden die Provisionszeilen addiert und mit den offenen Verträgen dieses Kunden abgeglichen, genau wie bei **Passende Verträge suchen**. Passende Verträge werden als abgerechnet abgehakt, fehlende Faktoren und „Installiert“ werden eingetragen.
- Die Gutschrift erscheint als Zahlung im Abrechnungsmonat („Bis einschließlich“) und zählt in der Jahresübersicht als eingegangen.
- Jede Gutschrift wird nur einmal gebucht, auch wenn dieselbe Nummer unter einem anderen Dateinamen noch einmal im Ordner liegt.
- In der Kundenübersicht stehen unter **Provisionsabrechnungen** alle Zeilen des Kunden mit dem zugeordneten Vertrag.
- Was nicht passt (Kunde ohne Vertrag in der App, Teilzahlung, laufende Provision), steht unter **Offen → Zahlungen ohne Zuordnung**. Gehört eine solche Zahlung zu einem Vertrag, dort das Häkchen „Abgerechnet“ von Hand setzen.
- **Automatischer Nachabgleich:** Positionen, die beim Einlesen keinen Vertrag gefunden haben, versucht die App bei jeder Änderung erneut zuzuordnen, z. B. wenn der Vertrag später im Ordner landet, ein Faktor oder eine Kundennummer eingetragen wird oder „Abgerechnet“ entfernt wird. Erst pro Abrechnung, dann alle offenen Positionen eines Kunden über mehrere Abrechnungen zusammen. Passt es, wird der Vertrag abgehakt und eine Meldung erscheint.
- Hast du einen Vertrag schon von Hand als abgerechnet abgehakt, verknüpft die App die passende Abrechnungszeile nachträglich mit ihm. Dabei ändert sie am Vertrag nichts außer der Verknüpfung.
- **In Teilen bezahlt:** Kommt die Provision eines Vertrags verteilt über mehrere Abrechnungen (z. B. 2.373,14 € im April und 2 × 324,50 € im Mai), sucht die App unter den offenen Zeilen des Kunden die, die zusammen die Auszahlung ergeben, und ordnet sie dem Vertrag zu. Beim Kunden steht dann „in Teilen bezahlt“. Zeilen, die zu keinem Vertrag passen, bleiben „nicht zugeordnet“.
- **Als Sonstige ausbuchen:** Gehört eine Zahlung zu keinem Vertrag (z. B. alte Provision für Datenbanken), beim Kunden oder unter **Offen → Zahlungen ohne Zuordnung** auf „als Sonstige ausbuchen“ klicken und die Art eintragen (z. B. „Datenbanken“). Mit „Alle ohne Zuordnung mit Abrechnung bis … ausbuchen“ geht das für alle alten Zeilen auf einmal. Ausgebuchte Zeilen tauchen nicht mehr als „nicht zugeordnet“ auf, zählen nicht bei den Teilzahlungen und werden nicht mehr automatisch zugeordnet. Sie zählen aber weiter als eingegangen. Unter *Offen* steht die Summe pro Art, über **anzeigen** lässt sich jede Zeile wieder **zurücknehmen**.
- **Neu zuordnen** in der Zahlungsliste macht die Zuordnung einer Gutschrift rückgängig und gleicht sie neu ab, z. B. nachdem ein fehlender Vertrag eingelesen wurde.

**Offene Provisionen:** Reiter **Offen** in der Provisionsleiste. Zeigt alle Verträge ohne Zahlung, die ab dem Datum im Feld **Alle offenen ab** unterschrieben wurden, mit Provision, Faktor, erwarteter Auszahlung und Monat. Das Datum merkt sich die App.

**Ohne Zahlung erledigen:** Kommt für einen Vertrag keine oder nicht die volle Provision mehr (storniert, vor der Installation gekündigt, anders verrechnet …), unter **Offen** bei „erledigen …“, im Vertrag unter *Status* oder unter **Teilzahlungen** bei „Rest als erledigt markieren …“ eine **Begründung** eintragen und auf **Erledigt** klicken. Die Begründung ist Pflicht, frühere Begründungen werden vorgeschlagen. Der Vertrag gilt dann als abgerechnet, steht in der Übersicht mit „erledigt: Begründung“, zählt nicht mehr bei *Offen*, *Teilzahlungen* und *Erwartet* in der Jahresübersicht, und die CSV hat dafür eine eigene Spalte. **wieder öffnen** im Vertrag macht es rückgängig.

**Teilzahlungen:** Reiter in der Provisionsleiste (erscheint, sobald Provisionsabrechnungen eingelesen sind; die Zahl daneben sind die auffälligen Kunden). Zeigt Kunden, für die schon Provision überwiesen wurde, aber deutlich weniger als erwartet, und seitdem nichts mehr kam, z. B. 400 € im Mai bei erwarteten 1.847 € und seit Monaten nichts.
- **Erwartet** ist die Auszahlung (Provision × Faktor, ohne Faktor mit 1,0 geschätzt) aller Verträge des Kunden, die noch offen sind oder über eine Provisionsabrechnung abgerechnet wurden. Altbestand und von Hand abgehakte Verträge zählen nicht mit.
- **Erhalten** sind alle Zeilen der Provisionsabrechnungen mit seiner Kundennummer, **Letzte Zahlung** der Abrechnungsmonat der jüngsten Zeile.
- Mit **Rest als erledigt markieren …** und einer Begründung verschwindet ein Kunde aus der Liste, wenn der Rest nicht mehr kommt.
- **Auffällig** ist ein Kunde, wenn die Differenz mindestens 100 € beträgt und seit mindestens 2 Monaten nichts kam. Beide Werte lassen sich oben ändern. Kunden mit großer Differenz, aber frischer Zahlung stehen darunter unter **Beobachten**.
- Auf der Kundenseite steht der Hinweis „Teilzahlung: erhalten … von erwartet …“ direkt über den Abrechnungen.

**Jahresübersicht:** Bildet den Ablauf *Vertrag › Installation › erste Abo-Abrechnung › Provision* ab. Pro Monat:
- **Unterschrieben / Provision:** nach Unterschriftsdatum
- **Erwartet:** Auszahlung im Monat, in dem die Provision kommen sollte. Standard sind 2 Monate nach dem Installationsmonat, einstellbar unter **Regeln → Ablauf bis zur Auszahlung**. Ein Vertrag aus dem November, der im Dezember installiert wird, erscheint deshalb im Februar des Folgejahres.
- **Eingegangen:** Zahlungen nach Abrechnungsmonat
- **Differenz:** Eingegangen minus Erwartet. „passt“ bei bis zu 2 € Abweichung. Erscheint, sobald für den Monat alle Faktoren eingetragen sind.

Die Kachel **Noch nicht installiert** zeigt, was über alle Jahre noch in der Pipeline ist. Das Installationsdatum wird beim Abhaken von „Installiert“ gesetzt und lässt sich im Vertrag unter *Status* ändern. Dort steht auch, in welchem Monat die Provision erwartet wird. Beim Zahlungsabgleich schlägt die App bevorzugt Verträge vor, deren erwarteter Monat zum Abrechnungsmonat passt. Für einen sauberen Start oben rechts 2027 wählen.

**Verkaufte Module:** Reiter **Module** in der Provisionsleiste, oder in der Jahresübersicht auf einen Monatsnamen klicken. Für einen Monat: jedes Modul mit Stückzahl, Anzahl Verträge, Monatswert und Provision, darunter die Verträge des Monats mit ihren Modulen. Für **Ganzes Jahr**: eine Tabelle Modul × Monat mit den verkauften Stück. Umschaltbar zwischen *Module (monatlich)*, *Einmalig* und *Dienstleistungen*, Export als CSV. Gezählt wird nach Unterschriftsdatum. Ein KI-Bundle im Paketpreis zählt als eigenes Modul.

**Eingescannte Verträge:** Ein Scan enthält keinen Text, die App kann daraus also weder Kunde noch Preise lesen. Solche Verträge stehen in der Übersicht mit „Scan“. In der Vertragsansicht auf **Original-Angebot verknüpfen** klicken und das digitale Angebot aus dem Angebote-Ordner wählen. Kunde, Kundennummer, Positionen und Provision kommen dann exakt aus dem Original, das unterschriebene Dokument bleibt der Scan. Das Original gilt danach in der Angebotsliste als unterschrieben. Die Verknüpfung lässt sich jederzeit wieder lösen.

**Ohne Rabatt:** In der Übersicht steht unter Provision und Auszahlung, wie viel es ohne Rabatte gewesen wäre. Mit dem Schalter **Mit Rabatt / Ohne Rabatt** über der Liste rechnet die ganze Übersicht (Kacheln, Monatssummen, Verträge) mit Listenpreisen. Als Listenpreis gilt Menge × Einzelpreis, Rabattspalten und negative Rabattzeilen fallen weg. Ein Sonderpreis ohne eigene Rabattangabe (z. B. „Sonderpreis Meisterschüler“) lässt sich nicht zurückrechnen und zählt wie angeboten. Im Vertrag steht der Unterschied direkt bei der Provision und – sobald der Faktor eingetragen ist – auch bei der Auszahlung.

**Fehlen Verträge?** Unter den Kacheln steht, wie viele PDFs die App im Ordner gefunden hat, wie viele davon Verträge sind und wie viele in anderen Jahren liegen. **Alle Dateien anzeigen** listet jede Datei mit Status. Mehrere PDFs mit derselben Angebotsnummer zählen als ein Vertrag (die neueste gilt), Unterordner werden bis zu sechs Ebenen tief gelesen. Ist eine Datei „nicht lesbar“, liegt sie meist nur in der Cloud: in OneDrive per Rechtsklick „Immer auf diesem Gerät behalten“ wählen, dann **Neu einlesen**. Wechselt man zurück zur App, liest sie den Ordner automatisch neu ein.

**Wo die Daten liegen:** Faktoren, Häkchen, Notizen, Zahlungen und Regeln speichert die App in der Datei `_Unterschriftenmappe-Daten.json` im Ablageordner. OneDrive sichert und synchronisiert sie mit. Bitte nicht löschen, sonst sind die eingetragenen Faktoren weg.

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
- **Keine externen Anbieter:** Die PDF-Bibliotheken liegen in diesem Repository (`lib/`), Schriften kommen vom Gerät selbst. Es werden keine Dateien von Google, Cloudflare oder anderen Diensten nachgeladen.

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
