# Ultimate Chat Bot – Anleitung

[English](guide.md) · [Fehler melden](https://github.com/lumeniah/ultimate-chat-bot-releases/issues/new?template=fehlerbericht.yml)

Schritt für Schritt von der Installation bis zum ersten Stream.

1. [Installation und Windows-Warnung](#1)
2. [Twitch-Konten verbinden](#2)
3. [Dashboard und Stream-Checkliste](#3)
4. [Chat und Zuschauer-Karte](#4)
5. [Befehle (Commands)](#5)
6. [Alerts einrichten](#6)
7. [OBS verbinden](#7)
8. [Kanalpunkte](#8)
9. [Abläufe & Geräte](#9)
10. [Alle Seiten kurz erklärt](#10)
11. [Häufige Fragen](#11)

<a id="1"></a>
## 1. Installation und Windows-Warnung

1. Lade „Ultimate-Chat-Bot-Setup-….exe“ von der Release-Seite herunter und starte sie.  
2. Windows zeigt eventuell „Der Computer wurde durch Windows geschützt“. Das liegt daran, dass die App keine kostenpflichtige Signatur hat. Klicke auf „Weitere Informationen“ und dann auf „Trotzdem ausführen“.  
3. Beim ersten Start hilft dir der Einrichtungs-Assistent. Du kannst ihn jederzeit unter Einstellungen wieder öffnen.  
4. Updates: Die App fragt beim Start, wenn es eine neue Version gibt. Vor jedem Update legt sie eine Sicherung an.

<a id="2"></a>
## 2. Twitch-Konten verbinden

1. Öffne „Einstellungen“.  
2. Klicke bei „Twitch-Streamer“ auf „Verbinden“. Es öffnet sich twitch.tv/activate; gib dort den Code aus der App ein und bestätige.  
3. Mache dasselbe bei „Twitch-Bot“ – mit dem Konto, unter dessen Namen der Bot schreiben soll (es darf auch dein eigenes sein).  
4. Mache den Bot in deinem Chat zum Moderator: /mod botname.  
Steht später ein orangefarbenes „!“ neben „Einstellungen“, braucht ein Konto neue Rechte für neue Funktionen. Dort steht dann, welches Konto, und ein Klick auf „Neu verbinden“ erledigt es.

![Twitch-Konten verbinden](images/de-accounts.webp)

<a id="3"></a>
## 3. Dashboard und Stream-Checkliste

Das Dashboard zeigt, ob Konten, Chat, OBS und Datenbank bereit sind, und die letzten Ereignisse.  
Schalte die Stream-Checkliste ein: Vor dem Stream siehst du mit ✔ und ✖, ob alles läuft – und hakst deine eigenen Punkte ab (z. B. „Mikro an“).

![Dashboard und Stream-Checkliste](images/de-dashboard.webp)

<a id="4"></a>
## 4. Chat und Zuschauer-Karte

Auf der Seite „Chat“ liest und schreibst du im Chat (als Bot oder als du selbst). Rechts sind Kanal-Einstellungen, Umfrage, Vorhersage, Werbung und Moderation.  
Fahre über eine Nachricht für Löschen, Timeout, Warnung oder Bann.  
Klicke auf einen Namen: Die Zuschauer-Karte zeigt Follow, Abo, Watchtime, Punkte, letzte Nachrichten und Moderations-Einträge. Du kannst eine Notiz schreiben. Für die letzten Nachrichten schalte unter „Moderation“ den Chat-Verlauf ein.

![Chat und Zuschauer-Karte](images/de-chat.webp)

<a id="5"></a>
## 5. Befehle (Commands)

Unter „Commands“ legst du eigene Befehle an, z. B. !discord mit deinem Link. Variablen wie {user} oder {count} machen Antworten lebendig.  
Fertige Befehle von Nightbot oder StreamElements kannst du ganz unten importieren.  
Timer, Zitate und Zähler haben eigene Seiten unter „Bot“.

![Befehle (Commands)](images/de-commands.webp)

<a id="6"></a>
## 6. Alerts einrichten

1. Öffne „Alerts“. Schalte die Ereignisse ein, die du zeigen willst (Follow, Abo, Bits, Raid …).  
2. Klicke bei einem Ereignis auf „Bearbeiten“: Text, Bild, Ton, Schrift und Dauer. Mit „Test“ siehst du den Alert sofort.  
3. Kopiere die Overlay-Adresse aus „So fügst du das Overlay in OBS ein“ und füge sie in OBS als Browserquelle ein (Breite 1920, Höhe 1080).  
Eigene Schriften fügst du unter „Eigene Schriftarten“ hinzu.

![Alerts einrichten](images/de-alerts.webp)

<a id="7"></a>
## 7. OBS verbinden

1. In OBS: Werkzeuge → WebSocket-Server-Einstellungen → „WebSocket-Server aktivieren“. Notiere das Passwort.  
2. In der App: Seite „OBS“ → Passwort eingeben → „Verbinden“.  
3. Danach kann die App Szenen wechseln, Quellen ein- und ausblenden und bei Ereignissen reagieren.

![OBS verbinden](images/de-obs.webp)

<a id="8"></a>
## 8. Kanalpunkte

Unter „Kanalpunkte“ legst du Belohnungen an und bearbeitest sie (nur Affiliates und Partner). Twitch erlaubt Änderungen nur an Belohnungen, die mit dieser App angelegt wurden.  
Offene Einlösungen erledigst du mit „Erledigt“ oder gibst die Punkte mit „Zurückerstatten“ zurück.  
Was bei einer Einlösung passieren soll (Ton, Szene, Licht …), stellst du unter „Abläufe & Geräte“ ein.

![Kanalpunkte](images/de-rewards.webp)

<a id="9"></a>
## 9. Abläufe & Geräte

Ein Ablauf ist „Wenn …, dann …“: z. B. wenn jemand die Belohnung „Hydrate“ einlöst, dann Ton abspielen und Chat-Nachricht schreiben.  
Auslöser: Ereignis, Chat-Befehl, Tastenkürzel, Streamstart/-ende oder ein Knopf (auch für das Stream Deck).  
Geräte: Philips Hue, Govee und Voicemod richtest du auf dieser Seite ein. Discord und VTube Studio haben eigene Seiten unter „Verbindungen“; in Abläufen nutzt du sie als Schritt.

![Abläufe & Geräte](images/de-flows.webp)

<a id="10"></a>
## 10. Alle Seiten kurz erklärt

Dashboard – Überblick und Checkliste. Chat – Chat lesen, schreiben, moderieren.  
Bot: Commands (eigene Befehle), Timer (Nachrichten in Abständen), Zitate, Zähler, KI (Antworten mit kostenloser KI).  
Zuschauer: Moderation (Spam-Schutz, Mod-Protokoll, Shared Chat, Chat-Verlauf), Watchtime, Punkte und Ränge, Kanalpunkte, Community (Spiele, Giveaway, Shop, Warteschlange).  
Stream & Overlays: Alerts, Widgets (Chat-, Ziel-, Countdown-Overlays), Overlay Studio (eigene Overlays), Sound & Musik (Songwünsche, Sounds), TTS (Vorlesen).  
Verbindungen: OBS, VTube Studio (Hotkeys bei Ereignissen), Discord (Live-Meldung, Clips, Zusammenfassung), Abläufe & Geräte (Wenn-dann-Abläufe, Lampen, Voicemod).  
App: Statistiken (mit Stream-Zusammenfassung), Einstellungen, Hilfe.

<a id="11"></a>
## 11. Häufige Fragen

Der Bot antwortet nicht? Ist der Chat verbunden (Dashboard) und der Bot Moderator? Sind „Befehle“ eingeschaltet?  
Das Overlay bleibt in OBS leer? Läuft der Overlay-Server (Alerts-Seite)? Stimmt die Adresse? Klicke in OBS bei der Quelle auf „Aktualisieren“.  
Ein „!“ bei Einstellungen? Ein Konto braucht neue Rechte – dort auf „Neu verbinden“ klicken.  
Wo sind meine Daten? Alles bleibt auf deinem PC (Einzelheiten unter „Datenschutz“ auf dieser Seite). Unter Einstellungen → Datensicherung siehst du die Sicherungen und kannst jede wiederherstellen.  
Neuer PC? Einstellungen → „Umzug auf einen neuen PC“.  
Bot soll ohne Fenster weiterlaufen oder mit Windows starten? Einstellungen → „Fenster & Autostart“.  
Etwas geht schief? Unten auf dieser Seite kannst du einen Fehlerbericht erstellen.

