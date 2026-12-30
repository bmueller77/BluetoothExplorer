# Bluetooth Explorer

**Deutsch** | [English](README.en.md)

Eine Android-App, die zeigt, was ein Bluetooth-Gerät sendet: Messwerte, Zustände und Tastendrücke. Bekannte Geräte
erkennt sie von selbst. Bei unbekannten hilft sie Schritt für Schritt herauszufinden, welche Zahl wofür steht.

## Herunterladen

| Version | Datei | SHA-256 |
|---|---|---|
| 0.36.28.8 | [Bluetooth-Explorer-0.36.28.8.apk](https://raw.githubusercontent.com/bmueller77/BluetoothExplorer/main/apk/Bluetooth-Explorer-0.36.28.8.apk) | `b7664fb8a599135e3a8332e7be1a02dea9cb04a9638b8bd952d3453cd1492593` |

Stand: 30.12.2026. Benötigt wird Android 8.0 oder neuer und ein Handy mit Bluetooth LE.

## Anleitung

Dieselbe Anleitung steht auch in der App, hinter dem Fragezeichen oben rechts.

### 1. Installieren

1. Tippen Sie oben auf den Dateinamen. Das Handy lädt die Datei herunter.
2. Öffnen Sie die Datei. Fragt Android nach, erlauben Sie die Installation aus dieser Quelle.
3. Öffnen Sie die App und erlauben Sie den Zugriff auf „Geräte in der Nähe“. Ohne diese Erlaubnis findet sie nichts.
   Bis Android 11 fragt das Handy stattdessen nach dem Standort. Die App selbst wertet ihn nicht aus.

### 2. Gerät verbinden

1. Schalten Sie das Gerät ein und halten Sie es nah an das Handy.
2. Schließen Sie die App des Herstellers ganz. Viele Geräte sprechen immer nur mit einer App.
3. Tippen Sie das Gerät in der Liste oder im Radar an.
4. Manche Geräte müssen einmal gekoppelt werden, zum Beispiel Blutzuckermessgeräte. Die App sagt Ihnen dann, was zu tun
   ist. Zeigt das Gerät einen Code, tippen Sie ihn auf dem Handy ein oder bestätigen Sie ihn dort.

Ihr Gerät fehlt in der Liste? Tippen Sie auf „Mein Gerät ist nicht dabei“.

Unter „Geräte in der Nähe“ wechseln Sie zwischen „Liste“ und „Radar“. Das Radar zeigt dieses Handy in der Mitte und drei Ringe: nah, mittel und weit. Der Abstand ist aus der Signalstärke geschätzt; eine Richtung kennt Bluetooth nicht, der Winkel bedeutet also nichts. Die Suche endet nach 30 Sekunden. Mit „Laufend suchen“ geht sie weiter, und das Radar wandert mit, wenn Sie umhergehen. Das braucht mehr Akku. Sie läuft nur, solange die Startseite zu sehen ist. Ein Tipp auf die Überschrift „Ihre Geräte“ klappt Ihre eigenen Geräte zu oder auf.

### 3. Werte ablesen

Kennt die App das Gerät, zeigt sie seine Werte sofort an. Gespeicherte Messungen holt sie bei
Blutzuckermessgeräten mit dem genormten Bluetooth-Dienst selbst ab. Bei Körperwaagen wählen Sie je nach Modell vorher, wer
darauf steht, einen Speicherplatz, oder Sie tippen auf „Anmelden und messen“.

Kommt nichts an, lassen Sie das Gerät etwas messen oder drücken Sie eine Taste daran.

### 4. Unbekanntes Gerät einrichten

1. Tippen Sie auf „Jetzt einrichten“ und wählen Sie die Art des Geräts.
2. Folgen Sie den Schritten. Sie legen zum Beispiel etwas auf die Waage und tippen die Zahl ein, die Sie dort sehen.
3. Nach zwei oder mehr Zahlen findet die App meist die passende Stelle. Prüfen Sie, ob ihr Wert mit der Anzeige
   übereinstimmt.
4. Danach erscheint der Wert bei jeder Verbindung. Seinen Namen ändern Sie unter „Funktionen umbenennen oder löschen“.

Über „Etwas Neues einrichten“ kommen Schalter, Regler und Tasten dazu, sofern das Gerät das zulässt.

### 5. Genauer nachsehen

- **Alle Werte des Geräts anzeigen:** jede Zahl, die das Gerät gerade sendet. Was sich ändert, ist farbig hinterlegt.
- **Werte und Datum suchen:** Sie geben eine Zahl oder ein Datum vom Display ein, die App sucht die Stelle in den Daten.
- **Uhr des Geräts prüfen:** vergleicht die Uhr mit dem Handy. Bei einigen Geräten lässt sie sich auch stellen. Der
  Punkt erscheint nur, wenn die App die Uhr des Geräts kennt.
- **Für Experten:** Kanäle, Rohdaten, eigene Funktionen und Befehle sowie der Bericht.

> **⚠️ Achtung: Experten-Bereich.** Diese Kanäle und Befehle sind normalerweise gesperrt. Was ein Gerät damit macht, ist oft nicht dokumentiert. Ein falscher Befehl kann Einstellungen verändern, Daten löschen oder das Gerät dauerhaft unbrauchbar machen. Nutzen Sie dies nur auf eigene Gefahr und nur mit Geräten, die Ihnen gehören. Der Entwickler übernimmt keine Verantwortung für Schäden jeglicher Art.

Öffnen Sie einen gesperrten Kanal, zeigt die App diese Warnung einmal je Verbindung. Vor jedem Befehl an einen solchen Kanal fragt sie erneut.

### 6. Einstellungen weitergeben

Haben Sie ein Gerät eingerichtet, geben Sie seine Einstellungen über „Exportieren“ als Text weiter. Auf dem
anderen Handy kopieren Sie den Text und tippen auf „Einstellungen einfügen (JSON)“. Übernehmen Sie nur Einstellungen aus
Quellen, denen Sie vertrauen: Sie können auch Befehle an das Gerät enthalten.

### 7. Aktualisieren

Unter „Updates“ im Menü oben rechts auf der Startseite sucht die App nach einer neuen Version, lädt sie herunter und prüft sie. Android fragt vor dem
Installieren noch einmal nach. Ihre eingerichteten Geräte bleiben erhalten. Auf Wunsch sucht die App beim Öffnen selbst,
höchstens einmal am Tag. Das ist zunächst ausgeschaltet.

### 8. Wenn etwas nicht klappt

- **Gerät wird nicht gefunden:** Ist es eingeschaltet? Viele Geräte schalten sich nach einer Minute ab. Ist die Batterie
  voll? Ist es noch mit einer anderen App oder einem anderen Handy verbunden?
- **Keine Verbindung:** Schalten Sie das Gerät aus und wieder ein. Hilft das nicht, entfernen Sie die Kopplung in den Bluetooth-Einstellungen des Handys und koppeln
  Sie neu.
- **Es kommen keine Werte:** Manche Geräte sprechen nur verschlüsselt oder nur mit der App des Herstellers.
- **Fehler melden:** Unter „Für Experten“ gibt es „Bericht ansehen und senden“. Adressen sind darin gekürzt; die Seriennummer ist verborgen, solange Sie den Haken „Seriennummer anonymisieren“ gesetzt lassen. Ihre Messwerte stehen aber drin. Stellen Sie ihn deshalb nicht öffentlich ein, auch nicht hier unter „Issues“.

## Diese Geräte kennt die App

**Waagen**
- Arboleaf-Küchenwaage (QN-KS): Gewicht, Tara, Einheit umstellen, ausschalten
- CK829BLE-Küchenwaage (LFSc): Gewicht (nur Mithören)
- Beurer BF 990 und BF 500 \*: Gewicht und Körperwerte, Uhr lesen und stellen
- Soehnle Shape Sense Connect Lite \*: Gewicht und Körperwerte, Uhr lesen und stellen
- Arboleaf CS10P (QN-Scale) \*: Gewicht und Körperwerte
- Omron HBF-222T, HBF-227T, HBF-228T, HBF-230T, HBF-702T, KRD-703T, BCM-500 und VIVA \*: gespeicherte Messungen

**Blutzuckermessgeräte**
- Beurer GL 49: gespeicherte Messungen, Uhr lesen und stellen
- GlucoCheck Gold \*: gespeicherte Messungen, Uhr lesen und stellen
- Sinocare „SN-2L…“ \*: nur Uhr stellen
- Andere Messgeräte mit dem genormten Bluetooth-Dienst \*: gespeicherte Messungen

**Sonstiges**
- Arboleaf-Maßband (QN-Tape): Länge und Taste
- Anker-Prime-Powerbank (A1340): Akku, Temperatur, Leistung je Anschluss
- Philips-Hue-Lampe \*: schalten, Helligkeit, Farben
- Geräte mit dem genormten Uhr-Dienst \*: Uhr lesen und, wenn das Gerät es erlaubt, stellen
- Geräte mit dem genormten Puls-Dienst, etwa Galaxy Fit3: Puls live

\* Nach der Beschreibung des Protokolls eingebaut, in dieser App noch nicht an einem echten Gerät bestätigt.

**Smarthome (nur Mithören, ohne Verbindung)**
- Shelly BLU H&T (SBHT-…) \*: Temperatur, Luftfeuchte, Licht, Akku
- Shelly BLU Taster (SBBT-…) \*: Tastendruck, Akku
- Andere Sensoren im Format BTHome \*: dieselben Werte, wenn sie unverschlüsselt senden
- SwitchBot Bot \*: Betriebsart, Zustand, Akku

**Nur erkannt (über WLAN zu steuern, nicht über Bluetooth)**
- SwitchBot Hub Mini, Govee-Lampen, LaMetric Time, Shelly Gen4 sowie Samsung-Fernseher und -Monitore \*: kein Auslesen und keine Bedienung über Bluetooth

Viele weitere Geräte lassen sich selbst einrichten.

## Datenschutz

Messwerte und Einstellungen bleiben auf dem Handy, solange Sie sie nicht selbst weitergeben. Es gibt kein Konto und keine
Werbung. Ins Internet geht die App nur bei
der Suche nach Updates: Dann lädt sie die Datei `latest.json` und, wenn Sie das möchten, die neue Version von GitHub. Mess-
oder Gerätedaten sendet sie dabei nicht. GitHub sieht wie bei jeder Webseite Ihre Internetadresse.

Die App ist kein Medizinprodukt. Körperwerte von Waagen sind Schätzungen. Für Entscheidungen zu Ihrer Gesundheit gilt die
Anzeige des Messgeräts und der Rat Ihrer Ärztin oder Ihres Arztes.

## Echtheit prüfen

Alle Versionen sind mit demselben Schlüssel signiert. SHA-256 des Zertifikats:
`ddc9ef241298d091c9fba0fed36a7c1c8a9c5629ea0c6971f2cfc0875e785376`

## Unterstützen

Der Bluetooth Explorer ist mein Hobbyprojekt. Sie können ihn kostenlos und ohne Werbung nutzen. Wenn er Ihnen gefällt,
freue ich mich über einen kleinen Beitrag zu der Entwicklungsarbeit.

<p align="center">
  <a href="https://share.wero-wallet.eu/p/1/c/0LzxYZn5NY"><img src="docs/img/support-wero.png" height="200" alt="Wero"></a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://buymeacoffee.com/bmueller77"><img src="docs/img/support-buymeacoffee.png" height="200" alt="Buy Me a Coffee"></a>&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://paypal.me/BjoernMuellerFFM"><img src="docs/img/support-paypal.png" height="200" alt="PayPal"></a>
</p>

Das ist freiwillig und bringt keine Vorteile in der App. Eine Spendenquittung gibt es nicht.
