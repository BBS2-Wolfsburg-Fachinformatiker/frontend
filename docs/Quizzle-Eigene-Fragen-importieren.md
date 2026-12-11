# Eigene Fragen importieren

*Quizzle · Vorschlag für das Team · Stand 11.12.2026*

Azubis laden eine CSV-Datei mit Fragen hoch und lernen danach mit eigenen Karteikarten und MC-Fragen, genauso wie mit den offiziellen Inhalten.

---

## 1. Grundidee: „Meine Sets“

Jeder Azubi kann selbst eine CSV-Datei mit Fragen hochladen und daraus **eigene Sets** mit Karteikarten und MC-Fragen erstellen.

Diese Sets sind standardmäßig **privat**: Nur die Person, die sie hochgeladen hat, sieht sie. Deshalb gibt es keine Entwürfe und keine Freigabe durch den Admin. Nach dem Import kann man sofort damit lernen.

## 2. Ablauf

```mermaid
flowchart LR
    A["1 · Import starten<br/>S05 → S18"] --> B["2 · Vorlage ausfüllen<br/>Excel / Sheets"]
    B --> C["3 · Lernfeld + Datei<br/>Name, Auswahl"]
    C --> D["4 · Vorschau prüfen<br/>Fehler je Zeile"]
    D --> E["5 · Importieren<br/>sofort verfügbar"]
    E --> F["6 · Lernen<br/>Karten + Tests"]
```

1. **Auf dem Bildschirm Lernfelder (S05)** gibt es einen neuen Bereich **„Meine Sets“** und den Button **„+ Fragen importieren“**.
2. **Vorlage:** Über den Button „Vorlage“ kann man die CSV-Vorlage teilen oder speichern und dann in Excel oder Google Sheets ausfüllen.
3. **Import einstellen:**
   - Lernfeld wählen oder „Ohne Lernfeld“;
   - einen Namen für das Set eingeben, falls die CSV keine Spalte `thema` hat;
   - die Datei auswählen (vom Handy, aus Google Drive, iCloud usw.).
4. **Vorschau:** zum Beispiel „38 Karten, 24 MC-Fragen, 3 Fehler“, mit Zeilennummern bei Fehlern. Dazu die Checkbox „Aus MC-Fragen auch Karteikarten erzeugen“.
5. **„Importieren“:** Das Set erscheint sofort unter „Meine Sets“ und, wenn ein Lernfeld gewählt wurde, auch in diesem Lernfeld (S06) neben den offiziellen Themen, mit dem Hinweis **„Eigenes“**.
6. **Set verwalten:** umbenennen, löschen oder erneut importieren (Fragen ersetzen oder neue hinzufügen).

## 3. Was man mit eigenen Sets machen kann

| Funktion | Eigene Sets |
|---|---|
| Karteikarten (S07) mit Gut / Mittel / Schlecht und Filtern | ja, wie bei offiziellen Inhalten |
| Thema-Test | ja, wenn das Set MC-Fragen enthält |
| Lernfeld-Prüfung | ja, per Checkbox „Eigene Themen einbeziehen“ in S10 |
| IHK-Simulation | **nein**, nur offizielle Inhalte, damit Ergebnisse vergleichbar bleiben |
| Lernfeld-Fortschritt im Profil | wird getrennt vom offiziellen Fortschritt angezeigt |

## 4. CSV-Format

Eine Zeile entspricht einer Frage. Trennzeichen ist das Semikolon, so speichert das deutsche Excel CSV-Dateien. Kodierung UTF-8, damit Umlaute erhalten bleiben.

Die Spalte `typ` hat einen von drei Werten:

- `karte` – Karteikarte mit Antwort
- `single` – MC-Frage mit genau einer richtigen Antwort
- `multiple` – MC-Frage mit mehreren richtigen Antworten

**Beispiel:**

```csv
lernfeld;thema;typ;frage;antwort;option_1;option_2;option_3;option_4;richtig;erklaerung
LF4;Schutzziele (CIA);karte;Welche drei Schutzziele gibt es?;Vertraulichkeit, Integrität, Verfügbarkeit;;;;;;
LF4;Schutzziele (CIA);single;Welches Schutzziel ist verletzt, wenn Daten unbemerkt verändert wurden?;;Vertraulichkeit;Integrität;Verfügbarkeit;;2;Integrität heißt: Daten sind unverändert.
LF4;Schutzbedarfskategorien;multiple;Welche Schutzbedarfskategorien gibt es?;;normal;hoch;sehr hoch;kritisch;1,2,3;
```

- **`richtig`:** Nummer der richtigen Option (`2`) oder mehrere mit Komma (`1,2,3`).
- **`lernfeld` und `thema`** sind optional. Wenn sie leer sind, gilt die Auswahl auf dem Import-Bildschirm.
- **Bilder** gehören nicht in die CSV.

## 5. Was geprüft wird

- Alle Pflichtspalten sind vorhanden, `typ` hat einen der drei erlaubten Werte.
- Bei `karte` sind Frage und Antwort ausgefüllt.
- Bei `single` gibt es mindestens 2 Optionen und genau 1 richtige; bei `multiple` mindestens 2 Optionen und mindestens 1 richtige.
- Die Nummern in `richtig` passen zu vorhandenen Optionen.
- Doppelte Fragen im selben Thema werden markiert und übersprungen.
- Grenzen, zum Beispiel: höchstens 2 MB bzw. 1000 Zeilen pro Datei, höchstens 20 Sets pro Person, Texte bis 500 Zeichen.

## 6. Technik

- **Das Frontend liest die CSV** (Flutter-Pakete `file_picker` und `csv`). So sieht man Fehler sofort, auch auf dem Handy, ohne auf den Server zu warten.
- **Das Backend prüft trotzdem noch einmal** und setzt die Grenzen durch, denn dem Client allein darf man nicht vertrauen. Texte werden nur als reiner Text angezeigt, nie als HTML.
- **Datenmodell:** Ein Thema bekommt die Felder `ownerId` (`null` = offiziell) und `visibility` (`private`). Karten und Fragen gehören wie bisher zu einem Thema.
- **Der Admin kann denselben Import-Bildschirm nutzen**, nur mit der zusätzlichen Checkbox „als offizielle Inhalte veröffentlichen“. Eine Umsetzung für beide Fälle.

### Endpunkte

| Methode | Pfad | Zweck |
|---|---|---|
| `POST` | `/me/imports?dryRun=true` | nur prüfen, nichts speichern |
| `POST` | `/me/imports` | Set anlegen |
| `GET` | `/me/sets` | eigene Sets auflisten |
| `PATCH` | `/me/sets/{id}` | Set umbenennen oder ändern |
| `DELETE` | `/me/sets/{id}` | Set löschen |
| `GET` | `/learning-fields/{id}/topics` | liefert auch eigene Themen, markiert mit `ownedByMe: true` |

### Neue und geänderte Bildschirme

- **Neu: S18 „Fragen importieren“** – die Schritte 2 bis 5 des Ablaufs.
- **Neu: S19 „Meine Sets“** – Liste und Verwaltung der eigenen Sets.
- **Geändert:** S05 (Bereich „Meine Sets“), S06 (Hinweis „Eigenes“), S10 (Checkbox „Eigene Themen einbeziehen“) und das Profil (getrennter Fortschritt).

## 7. Was das Team entscheiden muss

1. **Nur private Sets** oder auch **mit der Klasse teilen**?
   *Vorschlag:* zuerst nur privat. Teilen kann später kommen (Kann), braucht dann aber Moderation und einen „Melden“-Button.
2. Muss ein Set **immer zu einem Lernfeld** gehören, oder ist „Ohne Lernfeld“ erlaubt?
3. Seid ihr einverstanden, dass die **IHK-Simulation nur offizielle Inhalte** nutzt?
