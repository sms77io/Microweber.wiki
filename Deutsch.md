# Installation

1. `unzip -d /path/to/microweber/userfiles/modules/admin <archiv_name>.zip`
2. Administration: Nach `Modules` navigieren, filtern nach `Admin modules` & `Uninstalled` und `Sms77` für die Installation auswählen
3. Nach Neuladen der Seite auf das Modul klicken und einen API-Schlüssel eingeben - siehe [Screenshot](https://github.com/sms77io/Microweber/blob/master/_screenshots/settings.png)

## Funktionalitäten

- Massenversand an Benutzer - siehe [Screenshot](https://github.com/sms77io/Microweber/blob/master/_screenshots/sms_bulk.png)
  - Benutzer filterbar nach `ist_aktiv`, `ist_admin`, `ist_verifiziert`

### Optionen

*Generell*

`apiKey` Ein API-Schlüssel von Sms77.io.

*SMS*

`debug` Falls aktiviert werden keine SMS verschickt oder berechnet.

`delay` Datum/Zeit für zeitversetzten Versand.

`flash` Als Flash SMS versenden. Diese werden direkt im Display des Empfängers angezeigt.

`foreign_id` Geben Sie Ihre eigene ID für diese Nachricht an. Sie erhalten die foreign_id wiederum zurück bei Callbacks für Statusberichte etc. Max. 64 Zeichen, erlaubte Zeichen: `a-z, A-Z, 0-9, .-_@`.

`from` 	Absendernummer. Dieser darf maximal 11 alphanumerische oder 16 numerische Zeichen enthalten.

`label` Setzen Sie optional für jede SMS ein eigenes Label, um diese in Ihren Statistiken zuordnen zu können. Max. 100 Zeichen, erlaubte Zeichen: `a-z, A-Z, 0-9, .-_@`.

`no_reload` Reloadsperre ausschalten. Diese Sperre verhindert den Versand von gleichen SMS (Text, Typ & Empfänger gleich) innerhalb von 180 Sekunden.

`performance_tracking` Klick und [Performance Tracking](https://help.sms77.io/de/articles/3125341-performance-tracking) für im SMS Text gefundene URLs aktivieren

`text` Der Nachrichteninhalt. Bis zu 1520 Zeichen. Bei mehr als 160 Zeichen wird der Text auf mehrere SMS verteilt, jede SMS wird einzeln berechnet.