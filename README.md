# 🐈‍⬛ Stoat CE
by 31i-bit

**One client. Your server.**

## ⬇️ WINDOWS DOWNLOAD / WINDOWS HERUNTERLADEN

### [⬇️ WINDOWS-INSTALLER / LATEST WINDOWS INSTALLER (.EXE)](https://github.com/31i-bit/stoat-windows-client/releases/latest/download/community-setup-win-x64.exe)

**[Stoat CE 1.2.1 · Build #257](https://github.com/31i-bit/stoat-windows-client/releases/tag/community-v1.2.1) · Stabile Version / Stable release**

**Windows 10/11 · 64 Bit (x64)**

**Deutsch:** Herunterladen, installieren, Serveradresse einmal eingeben und loslegen. Kein GitHub-Konto erforderlich.

**English:** Download, install, enter your server address once, and get started. No GitHub account required.

[Weitere Downloads: Portable ZIP, Quellcode und Prüfsumme / Other downloads: Portable ZIP, source code and checksum](https://github.com/31i-bit/stoat-windows-client/releases/latest)

[Quellcodearchiv früherer Versionen / Source archive for previous versions](source-archive/README.md)

---

[Versionsgeschichte](https://31i-bit.github.io/stoat-community-client/#history) · [Version history](https://31i-bit.github.io/stoat-community-client/en/#history)

## Deutsch 🇩🇪

Wechsle zwischen dem offiziellen Stoat-Dienst und deinem eigenen Server. Steuere den Sprachchat, während dein Spiel im Vordergrund bleibt, und teile deinen Bildschirm mit H.264 oder H.265.

**Neu in Stoat CE 1.2.1** · Auch nach dem erneuten Beitritt zum Sprachkanal reagieren die Hotkeys für Mikrofon und Kopfhörer zuverlässiger. Push-to-Talk und Push-to-Mute beachten die gewählten Zusatztasten. In den neuen CE-Einstellungen kannst du die leisen Schaltertöne abschalten.

Stoat CE übernimmt ausgewählte Änderungen aus Stoat Desktop 1.7.0 und nutzt Electron 45.8.2 mit Chromium 156.0.8078.159.

Stoat CE ist ein eigenständiges, kostenloses Open-Source-Projekt auf Basis von Stoat Desktop. Wir übernehmen ausgewählte Änderungen aus dem Original und entwickeln Serverwahl, Sprachsteuerung und Videoübertragung für Windows gezielt weiter.

### Deine CPU hat schon genug zu tun

Wenn du deiner Gilde einen Bosskampf zeigst, muss der Rechner jedes Bild für die Übertragung komprimieren. Übernimmt die CPU diese Arbeit, konkurriert der Stream mit dem Spiel um Rechenzeit. Bei einem CPU-lastigen Spiel kann das als Ruckeln spürbar werden.

**Warum der Schalter allein nicht reicht**

Stoat Desktop lässt bei eingeschalteter Hardwarebeschleunigung die Wahl des Encoders weitgehend LiveKit und Chromium. Wird etwa VP8 ausgehandelt und kann deine Grafikkarte VP8 nur abspielen, übernimmt die CPU das Kodieren. Die Benutzeroberfläche kann dabei längst auf der GPU laufen.

**So nutzt Stoat CE deine Grafikkarte**

Wähle für die Bildschirmfreigabe H.264 oder H.265 (HEVC). CE gibt den gewünschten Codec an LiveKit weiter und bevorzugt bei H.264 geeignete Profile für den Hardwareencoder. Unterstützen Grafikkarte, Treiber und Gegenstelle die Kombination, kann die spezielle Videoeinheit der GPU die CPU entlasten.

**Was die Anzeige verrät**

Bei „H.264 GPU“ meldet WebRTC Hinweise auf Hardwarekodierung. „CPU“ steht für Softwarekodierung, „GPU/CPU“ für gemischten Betrieb bei mehreren aktiven Videostreams. Du kannst Simulcast abschalten, um nur eine Qualitätsstufe zu senden. Wer zuschaut, kann die Übertragung im echten Vollbild öffnen.

Unser Projekt richtet sich in erster Linie an Gaming-Gilden, kleinere Clans, Freundeskreise und private Gemeinschaften, die Wert auf Datenschutz, Sicherheit und die Kontrolle über ihre eigene Kommunikationsinfrastruktur legen. Unser Ziel ist es, private Stoat-Instanzen unter Windows ebenso komfortabel nutzbar zu machen wie den offiziellen Stoat-Dienst. Ob zu Hause, auf einem gemieteten Server oder bei einem Hosting-Anbieter: Der CE Client steht allen Nutzern kostenlos zur Verfügung.

### Funktionen und Verbesserungen in Stoat CE

- **Offizielle und private Server:** Wechsle direkt im Client zwischen dem offiziellen Stoat-Dienst und deiner eigenen Instanz. Keine BAT-Dateien oder Startparameter nötig.
- **Zuverlässigerer Clientstart:** Verbesserungen beim Start reduzieren das Auftreten schwarzer oder leerer Fenster bei privaten Stoat-Instanzen.
- **Push-to-Talk und Push-to-Mute:** Halte eine Taste gedrückt, um zu sprechen oder dein Mikrofon vorübergehend stummzuschalten. Die Freigabeverzögerung lässt sich von 0 bis 500 ms einstellen.
- **Sprachsteuerung:** Stoat CE erkennt die for-web-Version deines Servers. Ab 0.19.0 kannst du zwischen der CE-Steuerung und der integrierten Stoat-Steuerung wählen. Es ist immer nur eine aktiv. Auf älteren Versionen steht die CE-Steuerung zur Verfügung.
- **Anmeldung und Diagnose:** Du kannst die E-Mail-Adresse pro Server speichern, ohne das Passwort zu speichern. In den CE-Einstellungen im Tray-Menü kannst du den Cache leeren und lokale Protokolle öffnen oder löschen.
- **Optionaler PTT-Helfer:** Für bestimmte Spiele, bei denen die normale Tastaturerfassung eingeschränkt ist, etwa durch Anti-Cheat-Systeme, steht ein optionaler Helfer zur Verfügung.
- **Globale Hotkeys:** Steuere Mikrofon, Stummschaltung der Audioausgabe, Sprachverbindung und Clientfenster auch dann, wenn der Client nicht im Vordergrund ist.
- **Sprachkanäle:** Doppelklick zum Beitreten als Kompatibilitätsfunktion für ältere for-web-Versionen; ab for-web 0.18.0 steht diese Funktion auch nativ zur Verfügung.
- **Videocodecs:** Wählbare Hardwarekodierung mit H.264/H.265 und Softwarealternativen, abhängig von Hardware, Treibern und Gegenstelle.
- **Simulcast:** Optional abschaltbar, um Ressourcen zu sparen.
- **Echtes Video-Vollbild:** Video und Bildschirmübertragungen im echten Vollbild betrachten.
- **Bildschirmfreigabe:** Brich eine Bildschirmfreigabe ab, ohne dass dabei unnötige Fehlerdialoge erscheinen.
- **Desktop-Benachrichtigungen:** Erhalte Nachrichten über das Windows-Benachrichtigungssystem, ohne zusätzliches Web-Push auf deinem Server konfigurieren zu müssen.
- **Mehrsprachigkeit:** Die zusätzlichen Desktop-Funktionen und der Installer stehen in mehreren Sprachen zur Verfügung.
- **Flexible Installation:** Wähle zwischen Standardinstallation, benutzerdefinierter Installation und einer portablen ZIP-Version.
- **Integrierte Updates:** Halte den Client über seine eigene Updatefunktion aktuell.

### Keine Serveränderungen erforderlich

Alle zusätzlichen Desktop-Funktionen sind direkt im CE Client integriert und arbeiten unabhängig vom Server-Backend. Das vom jeweiligen Server bereitgestellte Web-Frontend bleibt unverändert. Änderungen am Server-Backend oder zusätzliche Serverkomponenten sind nicht erforderlich.

Windows 10 und 11 (64 Bit). Eine Linux-Version ist in Vorbereitung.

### Optionaler PTT-Helfer

Der CE Client bietet einen separaten, optionalen PTT-Helfer, um Tastatureingaben auch in Spielen mit besonderen Anforderungen an die Eingabeerfassung zuverlässig zu erkennen. Er läuft nur, wenn du ihn ausdrücklich aktivierst und PTT oder PTM nutzt, und kann erhöhte Windows-Berechtigungen benötigen. Der CE Client ist auch ohne Helper vollständig nutzbar.

### Windows-Sicherheit

Microsoft hat nach der bisherigen Rückmeldung keine grundsätzlichen Einwände gegen die Verwendung eines solchen Hilfsprogramms geäußert. Eine einzelne Erkennung durch Windows Defender wurde Microsoft zur Überprüfung vorgelegt. Abhängig von den Sicherheitseinstellungen können weiterhin vereinzelt Warnmeldungen auftreten.

### Über das Projekt

Die Community Edition für Stoat ist ein unabhängiges Community-Projekt von 31i-bit und kein offizielles Produkt von Stoat. Das Projekt basiert auf dem Open-Source-Desktop-Client von Stoat und wird unter der AGPLv3 veröffentlicht. Der Quellcode steht im jeweiligen Release zum Download bereit.


## English 🇬🇧

Switch between the official Stoat service and your own server. Control voice chat without leaving your game and share your screen in H.264 or H.265.

**New in Stoat CE 1.2.1** · Mute and deafen shortcuts work more reliably after rejoining a voice channel. Push-to-Talk and Push-to-Mute respect your chosen modifier keys. You can turn off the subtle switch sounds in the new CE settings.

Stoat CE incorporates selected changes from Stoat Desktop 1.7.0 and uses Electron 45.8.2 with Chromium 156.0.8078.159.

Stoat CE is a free, independent open-source project based on Stoat Desktop. We incorporate selected upstream changes and develop server selection, voice controls and video streaming for Windows.

### Give your game more CPU time

When you stream a boss fight to your guild, every frame needs encoding. If the CPU handles that work, the stream competes with your game for processing time. In a CPU-heavy game, you may notice stutter.

**Why the switch alone isn’t enough**

With hardware acceleration on, Stoat Desktop still leaves encoder selection largely to LiveKit and Chromium. If they negotiate VP8 and your graphics card can only decode it, the CPU does the encoding. The interface may already be running on the GPU.

**How Stoat CE uses your graphics card**

Choose H.264 or H.265 (HEVC) for screen sharing. CE passes your choice to LiveKit and prioritizes hardware-friendly profiles for H.264. If your graphics card, driver and receiving device support the combination, the GPU’s dedicated video engine can take work off the CPU.

**Read the encoder indicator**

“H.264 GPU” means WebRTC statistics suggest hardware encoding. “CPU” indicates software encoding and “GPU/CPU” indicates a mix across active video streams. Turn off simulcast to send a single quality level. Viewers can watch in true fullscreen.

Our project is designed primarily for gaming guilds, smaller clans, groups of friends and private communities that value privacy, security and control over their own communication infrastructure. Our goal is to make private Stoat instances as convenient to use on Windows as the official Stoat service. Whether hosted at home, on a rented server or by a hosting provider, the CE Client is available to everyone free of charge.

### Features and improvements in Stoat CE

- **Official and private servers:** Switch between the official Stoat service and your own instance directly in the client. No batch files or launch arguments needed.
- **Improved startup reliability:** Startup improvements reduce the occurrence of black or blank windows when connecting to self-hosted Stoat instances.
- **Push-to-Talk and Push-to-Mute:** Hold a key to speak or temporarily mute your microphone. You can set the release delay from 0 to 500 ms.
- **Voice controls:** Stoat CE detects your server’s for-web version. With 0.19.0 or later, you can choose between CE and native Stoat controls. Only one can be active at a time. CE controls also work with older versions.
- **Sign-in and diagnostics:** You can save your email address separately for each server without saving your password. Use CE settings in the system tray menu to clear the cache and open or delete local logs.
- **Optional PTT helper:** An optional helper is available for certain games where standard keyboard input capture is restricted, for example by anti-cheat systems.
- **Global hotkeys:** Control your microphone, deafen status, voice connection and client window even when the client is not in focus.
- **Voice channel navigation:** Double-click to join as a compatibility feature for older for-web versions; for-web 0.18.0 and newer also offer this natively.
- **Video codecs:** Selectable H.264/H.265 hardware encoding and software alternatives, depending on hardware, drivers and peer compatibility.
- **Simulcast:** Can be disabled to reduce resource usage.
- **True video fullscreen:** View video and screen sharing in true fullscreen.
- **Screen sharing:** Cancel screen sharing without unnecessary error dialogs.
- **Desktop notifications:** Receive message notifications through Windows without additional web push configuration on your server.
- **Multilingual interface:** Additional desktop features and the installer are available in multiple languages.
- **Flexible installation:** Choose between standard installation, custom installation and a portable ZIP distribution.
- **Integrated updates:** Keep the client up to date through its own update mechanism.

### No server modifications required

All additional desktop features are integrated directly into the CE Client and operate independently of the server backend. The web frontend provided by the respective server remains unchanged. No modifications to the server backend or additional server components are required.

Windows 10 and 11 (64-bit). A Linux version is in preparation.

### Optional PTT helper

The CE Client includes a separate, optional PTT helper designed to reliably capture keyboard input in games with special input capture requirements. It runs only when explicitly enabled and needed for PTT or PTM. It may require elevated Windows permissions. The CE Client remains fully usable without the helper.

### Windows security

Based on the feedback received so far, Microsoft has raised no fundamental objections to the use of such a helper. An individual Windows Defender detection has been submitted to Microsoft for review. Depending on security settings, warnings may still occur.

### About the project

Community Edition for Stoat is an independent community project by 31i-bit and is not an official Stoat product. It is based on the open-source Stoat desktop client and is released under the AGPLv3 license. Source code is available for download with the corresponding release.



## Versionsgeschichte / Version history

| Version | Build | Deutsch | English |
| --- | --- | --- | --- |
| [1.2.1](https://github.com/31i-bit/stoat-windows-client/releases/tag/community-v1.2.1) · 2026-12-25 | 257 | Sprach-Hotkeys, PTT und PTM verbessert, CE-Einstellungen gebündelt | Improved voice shortcuts, PTT and PTM, with CE settings in one place |
| [1.2.0](https://github.com/31i-bit/stoat-windows-client/releases/tag/community-v1.2.0) · 2026-12-19 | 242 | Schnellerer Start, flüssigere Serverwechsel und Wahl der Sprachsteuerung | Faster startup, smoother server switching and a choice of voice controls |
| [1.1.0](https://github.com/31i-bit/stoat-windows-client/releases/tag/community-v1.1.0) · 2026-12-07 | 205 | H.264 und H.265 mit Hardwarebeschleunigung und echtes Video-Vollbild | Hardware-accelerated H.264 and H.265 and true fullscreen video |
| [1.0.1](https://github.com/31i-bit/stoat-windows-client/releases/tag/community-v1.0.1) · 2026-11-29 | 170 | Sprachkanälen per Doppelklick oder Hotkey beitreten | Join voice channels with a double-click or hotkey |
| [1.0.0](https://github.com/31i-bit/stoat-windows-client/releases/tag/community-v1.0.0) · 2026-11-18 | 163 / 164 | Serverauswahl, Push-to-Talk und globale Hotkeys für Windows | Server selection, Push-to-Talk and global Windows shortcuts |

## Screenshots / Bildschirmfotos
---

### Server selection / Serverauswahl

**Choose your server / Server auswählen**

![Server selection](images/server-selection.png)

**Private server connection / Privaten Server verbinden**

![Private server connection](images/server-select.png)

### Desktop controls / Desktop-Steuerung

| Push-to-Talk / PTT | Global hotkeys / Globale Hotkeys |
|:--:|:--:|
| ![PTT settings](images/ptt-settings.png) | ![Hotkey settings](images/hotkey-settings.png) |

### Windows installer / Windows-Installer

![Windows installer](images/installer.png)

### System Tray Icon / Functions

![Windows installer](images/Systray&Functions.png)
  
### System Tray Icon / Codecs

![Windows installer](images/video-codecs.png)
