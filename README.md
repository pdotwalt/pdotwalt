### Hallo, ich bin Philip 👋

EBA-Student (B.Sc.) an der Uni Tübingen. Ich baue Software, die **verstreute Informationen zusammenführt** und
**übersichtlich darstellt**.

#### 🎓 [Studium Autopilot](https://github.com/studium-autopilot/app)

Die App fürs WiWi-Studium in Tübingen: Mit einem Uni-Login kommen Fristen, Prüfungen, Stundenplan, ILIAS-Unterlagen, Noten
und Uni-Mail an einen Ort. Für iPhone, iPad, Mac und Windows.

<a href="https://apps.apple.com/de/app/studium-autopilot/id6833452900"><img src="https://img.shields.io/badge/App_Store-iPhone_·_iPad_·_Mac-2763bd?logo=apple&logoColor=white" alt="Im App Store: iPhone, iPad, Mac"></a>
<a href="https://apps.microsoft.com/detail/9N57V0SJNNWD"><img src="https://img.shields.io/badge/Microsoft_Store-Windows-2763bd?logo=windows&logoColor=white" alt="Im Microsoft Store: Windows"></a>

<img src="app-2026-12.png" alt="Vier Bildschirme der App: Heute mit nächster Frist, Prüfung, ECTS und Note; neue Folien im Ordner ihres Moduls; Countdown bis zur Klausur; Karteikarten für heute" width="100%">

<img src="quellen-2026-12.png" alt="Verteilte Uni-Infos in einer App: Öffentliche Quellen (Uni-Webseiten, Prüfungsamt, Lehrstühle, Fachschaft) gleicht ein stündlicher Uni-Abgleich ab, nur Geändertes prüft eine KI, Regeln und eine Datenschutzprüfung prüfen jeden Eintrag. ILIAS, Alma und die Uni-Mail kommen ohne KI direkt vom eigenen Gerät. Die App zeigt Heute, Unterlagen, Termine, Prüfungen, Noten und ECTS und Lernen. Optional und nur nach Zustimmung: den eigenen KI-Assistenten verbinden und die eigenen Geräte Ende-zu-Ende verschlüsselt abgleichen." width="100%">

- **Ein Code für alle Plattformen:** TypeScript mit React Native (Expo) und Electron, eigene native Module in Swift und
  Kotlin.
- **Uni-Abgleich:** eine Python-Pipeline gleicht öffentliche Uni-Seiten stündlich ab und veröffentlicht die geprüften
  Daten [offen als JSON](https://github.com/studium-autopilot/ecoba-daten).
- **KI auf Wunsch:** ein MCP-Server auf Cloudflare Workers verbindet Claude, ChatGPT & Co. mit dem eigenen Studium.
- **Privat:** kein Konto, keine Werbung, kein Tracking. Der Abgleich zwischen den eigenen Geräten ist Ende-zu-Ende
  verschlüsselt.

Angefangen hat es als [Obsidian-Vorlage](https://github.com/studium-autopilot/ecoba); die App ersetzt sie.

🛠️ TypeScript · React Native · Electron · Swift · Kotlin · Python · Cloudflare Workers · LLMs und MCP · GitHub Actions ·
Linux-Server

<sub>🇬🇧 Economics & Business student in Tübingen. I build Studium Autopilot, a study app for iPhone, iPad, Mac and Windows
that merges the university's scattered sources (ILIAS, Alma, mail, public pages checked by an AI pipeline) into one place.</sub>
