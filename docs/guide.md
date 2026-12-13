# Ultimate Chat Bot – Guide

[Deutsch](anleitung.md) · [Report a bug](https://github.com/lumeniah/ultimate-chat-bot-releases/issues/new?template=fehlerbericht.yml)

Step by step from installing to your first stream.

1. [Installation and Windows warning](#1)
2. [Connect Twitch accounts](#2)
3. [Dashboard and stream checklist](#3)
4. [Chat and viewer card](#4)
5. [Commands](#5)
6. [Set up alerts](#6)
7. [Connect OBS](#7)
8. [Channel points](#8)
9. [Flows & devices](#9)
10. [All pages in short](#10)
11. [Frequent questions](#11)

<a id="1"></a>
## 1. Installation and Windows warning

1. Download “Ultimate-Chat-Bot-Setup-….exe” from the release page and run it.  
2. Windows may show “Windows protected your PC”. That's because the app has no paid signature. Click “More info” and then “Run anyway”.  
3. On first start the setup wizard helps you. You can open it again any time under Settings.  
4. Updates: the app asks at start when there is a new version. It makes a backup before every update.

<a id="2"></a>
## 2. Connect Twitch accounts

1. Open “Settings”.  
2. Click “Connect” at “Twitch streamer”. twitch.tv/activate opens; enter the code from the app there and confirm.  
3. Do the same at “Twitch bot” – with the account the bot should write as (it may be your own).  
4. Make the bot a moderator in your chat: /mod botname.  
If an orange “!” shows up next to “Settings” later, an account needs new permissions for new features. It tells you which account, and a click on “Reconnect” does it.

![Connect Twitch accounts](images/en-accounts.webp)

<a id="3"></a>
## 3. Dashboard and stream checklist

The dashboard shows whether accounts, chat, OBS and database are ready, plus the latest events.  
Turn on the stream checklist: before the stream you see with ✔ and ✖ whether everything runs – and tick off your own items (e.g. “mic on”).

![Dashboard and stream checklist](images/en-dashboard.webp)

<a id="4"></a>
## 4. Chat and viewer card

On the “Chat” page you read and write in chat (as the bot or as yourself). On the right are channel settings, poll, prediction, ads and moderation.  
Hover a message to delete it, time out, warn or ban.  
Click a name: the viewer card shows follow, sub, watchtime, points, recent messages and moderation entries. You can write a note. For recent messages, turn on the chat history under “Moderation”.

![Chat and viewer card](images/en-chat.webp)

<a id="5"></a>
## 5. Commands

Under “Commands” you create your own commands, e.g. !discord with your link. Variables like {user} or {count} make replies lively.  
You can import commands from Nightbot or StreamElements at the bottom.  
Timers, quotes and counters have their own pages under “Bot”.

![Commands](images/en-commands.webp)

<a id="6"></a>
## 6. Set up alerts

1. Open “Alerts”. Turn on the events you want to show (follow, sub, bits, raid …).  
2. Click “Edit” at an event: text, image, sound, font and duration. “Test” shows the alert right away.  
3. Copy the overlay address from “How to add the overlay in OBS” and add it in OBS as a browser source (width 1920, height 1080).  
Add your own fonts under “Own fonts”.

![Set up alerts](images/en-alerts.webp)

<a id="7"></a>
## 7. Connect OBS

1. In OBS: Tools → WebSocket Server Settings → “Enable WebSocket server”. Note the password.  
2. In the app: page “OBS” → enter the password → “Connect”.  
3. Then the app can switch scenes, show and hide sources and react to events.

![Connect OBS](images/en-obs.webp)

<a id="8"></a>
## 8. Channel points

Under “Channel points” you create and edit rewards (affiliates and partners only). Twitch only allows changes to rewards created with this app.  
Complete open redemptions with “Done” or give the points back with “Refund”.  
What happens on a redemption (sound, scene, light …) is set up under “Flows & devices”.

![Channel points](images/en-rewards.webp)

<a id="9"></a>
## 9. Flows & devices

A flow is “when …, then …”: e.g. when someone redeems “Hydrate”, play a sound and write a chat message.  
Triggers: event, chat command, hotkey, stream start/end or a button (also for the Stream Deck).  
Devices: Philips Hue, Govee and Voicemod are set up on this page. Discord and VTube Studio have their own pages under “Connections”; in flows you use them as steps.

![Flows & devices](images/en-flows.webp)

<a id="10"></a>
## 10. All pages in short

Dashboard – overview and checklist. Chat – read, write, moderate.  
Bot: Commands (own commands), Timers (messages at intervals), Quotes, Counters, AI (replies with free AI).  
Viewers: Moderation (spam protection, mod log, Shared Chat, chat history), Watchtime, Points & ranks, Channel points, Community (games, giveaway, shop, queue).  
Stream & overlays: Alerts, Widgets (chat, goal, countdown overlays), Overlay Studio (own overlays), Sound & music (song requests, sounds), TTS (read aloud).  
Connections: OBS, VTube Studio (hotkeys on events), Discord (live post, clips, summary), Flows & devices (when-then flows, lights, Voicemod).  
App: Statistics (with stream summary), Settings, Help.

<a id="11"></a>
## 11. Frequent questions

The bot doesn't reply? Is the chat connected (dashboard) and the bot a moderator? Are “commands” turned on?  
The overlay stays empty in OBS? Is the overlay server running (Alerts page)? Is the address right? Click “Refresh” on the source in OBS.  
An “!” at Settings? An account needs new permissions – click “Reconnect” there.  
Where is my data? Everything stays on your PC (details under “Privacy” on this page). Settings → Backup shows the backups, and you can restore each one.  
New PC? Settings → “Move to a new PC”.  
Should the bot keep running without a window or start with Windows? Settings → “Window & autostart”.  
Something goes wrong? At the bottom of this page you can create an error report.

