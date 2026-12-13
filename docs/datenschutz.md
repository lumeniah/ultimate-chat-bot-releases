# Datenschutz – Ultimate Chat Bot

Was die App über deine Zuschauer speichert und wohin Daten gehen. Du kannst den Text als Vorlage für deinen eigenen Datenschutzhinweis nehmen (zum Beispiel für ein Twitch-Panel). Das ist keine Rechtsberatung: Prüfe selbst, was für deinen Kanal gilt, und passe den Text an.

## Was gespeichert wird

• Twitch-Name und -ID von Personen, die im Chat schreiben oder zuschauen  
• Watchtime, Punkte, XP und Rang  
• Ereignisse wie Follows, Abos, Bits, Raids und Kanalpunkte-Einlösungen  
• Statistiken je Stream (Zuschauerzahlen, aktivste Chatter)  
• Moderationsaktionen (Timeouts, Bans, gelöschte Nachrichten) mit Grund  
• Notizen, die du selbst zu einer Person schreibst, und KI-Erinnerungen (Seite „KI“, nur wenn die KI eingerichtet ist)  
• Chat-Nachrichten nur, wenn „Chat-Verlauf speichern“ eingeschaltet ist (standardmäßig aus)

## Wo die Daten liegen

Alles liegt nur auf deinem PC, in einer Datenbank im App-Ordner, und in den Sicherungen, die du angelegt hast. Es gibt keinen Server und kein Konto beim Entwickler der App. Anmeldungen, Passwörter und Schlüssel speichert die App mit Windows verschlüsselt.

## Wie lange

Chat-Nachrichten löscht die App nach der eingestellten Zahl von Tagen (Standard 30). Watchtime, Punkte, Statistiken und Ereignisse bleiben, bis du sie löschst. Sicherungen löscht die App nach der eingestellten Anzahl; Sicherungen vor Updates, vor dem Wiederherstellen und in deinem zweiten Ordner löschst du selbst.

## Daten einer Person löschen

Unter Statistiken suchst du die Person und klickst auf „Alle Daten dieser Person löschen“. Das entfernt Watchtime, Punkte, Ereignisse, Chat-Nachrichten, Moderationseinträge und Notizen. KI-Erinnerungen löschst du auf der Seite „KI“. In älteren Sicherungen steht sie weiterhin, bis diese gelöscht werden.

## Weitergabe

Die App gibt keine Daten an den Entwickler oder an Werbung weiter. Sie verbindet sich nur mit Diensten, die du selbst einrichtest oder einschaltest:  
• Twitch (Chat, Ereignisse, Moderation)  
• KI-Anbieter, wenn du einen einrichtest: Bei Online-Anbietern gehen die Frage und der nötige Chat-Ausschnitt dorthin; lokale KI (z. B. Ollama, LM Studio) bleibt auf deinem PC  
• Discord, wenn du einen Webhook einträgst (Live-Meldung, Clips, Zusammenfassung)  
• BetterTTV, FrankerFaceZ und 7TV, wenn Drittanbieter-Emotes eingeschaltet sind (nur deine Kanal-ID)  
• YouTube für Titel bei Songwünschen  
• twitchinsights.net für die Liste bekannter Bots, wenn „Bekannte Bots“ eingeschaltet ist (nur Abruf der öffentlichen Liste)  
• Spotify, wenn „Jetzt läuft“ über dein Spotify-Konto eingeschaltet ist (nur das gerade gespielte Lied; der Zugang liegt verschlüsselt auf deinem PC). Das Lesen aus der Spotify-App auf deinem PC sendet nichts.  
• Hugging Face nur zum Herunterladen von Vorlesestimmen  
• GitHub für die Update-Prüfung; ein Fehlerbericht geht nur dorthin, wenn du ihn selbst meldest  
OBS, VTube Studio, Voicemod, Philips Hue und Govee laufen in deinem Heimnetz.
