# Produktregistrierung mit Schlüsselrotation

Ein leichtgewichtiges Lizenzierungsverfahren, das Software an einen einzigen,
periodisch rotierenden Product Key bindet. Dadurch lässt sich die
gleichzeitige Nutzung einer kopierten Lizenz zuverlässig erkennen, ohne
Geräte-Fingerprinting oder Hardware-IDs zu benötigen.

## Inhalt

- [Aktivierung](#aktivierung)
- [Verifikation](#verifikation)
- [Schlüsselrotation](#schlüsselrotation)
- [Erkennung von Mehrfachnutzung](#erkennung-von-mehrfachnutzung)
- [Sicherheitsmodell](#sicherheitsmodell)

---

## Aktivierung

1. Der Kunde erhält einen initialen **Product Key**.
2. Die Software aktiviert diesen beim Lizenzserver.
3. Der Server legt einen Datensatz mit folgenden Feldern an:

   | Feld              | Bedeutung                                  |
   | ------------------ | ------------------------------------------ |
   | `customerId`       | Eindeutige Kunden-ID                       |
   | `currentKey`        | Aktuell gültiger Product Key                |
   | `lastChangedDate`  | Zeitpunkt der letzten Schlüsseländerung     |

4. Ab diesem Zeitpunkt authentifiziert sich die Software regelmäßig beim
   Lizenzserver (siehe [Verifikation](#verifikation)).

---

## Verifikation

Bei jeder Prüfung sendet die Software ihren aktuellen Product Key an den
Lizenzserver. Dieser beantwortet die Anfrage wie folgt:

| Prüfung                          | Ergebnis          |
| --------------------------------- | ----------------- |
| Key existiert und ist aktuell gültig | Software arbeitet weiter |
| Key existiert nicht oder ist veraltet | `403 Forbidden`    |

Da zu jedem Zeitpunkt nur genau ein Product Key je Kunde gültig ist, genügt
dieser einfache Abgleich, um abgelaufene oder kopierte Schlüssel zu erkennen.

---

## Schlüsselrotation

In regelmäßigen Abständen ersetzt die Software ihren Product Key durch einen
neuen. Der Ablauf ist als **Zwei-Phasen-Commit** ausgelegt: Weder Client noch
Server übernehmen den neuen Schlüssel endgültig, bevor die jeweils andere
Seite ihn bestätigt hat. So bleibt die Lizenz auch bei einer verlorenen
Nachricht nutzbar, statt ungewollt gesperrt zu werden.

| Schritt | Nachricht                    | Wirkung                                                        |
| ------- | ----------------------------- | --------------------------------------------------------------- |
| 1       | Client → Server: `current key` | Server validiert den Key.                                       |
| 2       | *(intern, Server)*            | Bei Erfolg: neuer Key wird erzeugt und als **ausstehend** markiert; der bisherige Key bleibt gültig. |
| 3       | Server → Client: `new key (pending)` | Client speichert den neuen Key **zusätzlich** zum bisherigen.    |
| 4       | Client → Server: `ACK`        | Bestätigt den Empfang des neuen Keys.                            |
| 5       | *(intern, Server)*            | **Commit:** `currentKey = new key`, `lastChangedDate = now`.     |
| 6       | Server → Client: `COMMIT-ACK` | Client verwirft den bisherigen Key endgültig.                    |

**Ausfallsicherheit:** Solange keine der beiden Bestätigungen (`ACK` in
Schritt 4, `COMMIT-ACK` in Schritt 6) verloren geht, ist der Vorgang
eindeutig. Geht eine Nachricht verloren, halten beide Seiten ihren jeweils
letzten bestätigten Zustand — die Rotation lässt sich gefahrlos wiederholen,
ohne dass ein Supportfall entsteht.

---

## Erkennung von Mehrfachnutzung

Wird die Software kopiert, verfügt die Kopie nur über den zum Kopierzeitpunkt
gültigen Product Key. Sobald eine der beiden Instanzen erfolgreich rotiert,
wird der jeweils andere Key ungültig:

| Szenario                              | Ergebnis                                                        |
| -------------------------------------- | ---------------------------------------------------------------- |
| Original rotiert zuerst                | Kopie sendet veralteten Key → `403 Forbidden`; Kopie unbrauchbar |
| Kopie rotiert zuerst                   | Original sendet veralteten Key → `403 Forbidden`                |

Im zweiten Fall verliert der legitime Kunde vorübergehend den Zugriff. Dies
wird bewusst in Kauf genommen: Der Kunde meldet sich in diesem Fall beim
Hersteller, der die betroffene Lizenz sperrt und einen neuen Product Key
ausstellt.

---

## Sicherheitsmodell

Das Verfahren verfolgt bewusst ein einfaches, klar begrenztes
Sicherheitsmodell:

- Zu jedem Zeitpunkt existiert **genau ein** gültiger Product Key pro Kunde.
- Jede Schlüsselrotation invalidiert den vorherigen Key.
- Besitz des aktuell gültigen Product Keys gilt als hinreichender Nachweis
  der Berechtigung.
- Eine vollständige Kopie der Software ist von der Serverseite aus nicht von
  einem Original unterscheidbar. Solche Fälle werden als Supportfall
  behandelt, nicht technisch verhindert.

Das Verfahren schützt vor **gleichzeitiger** Nutzung einer kopierten Lizenz,
nicht vor der Kopie selbst.
