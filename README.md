# Russia 2018 Mobile App (PI)

Cross-platform Java mobile application built with **Codename One** (NetBeans + Ant) as part of an academic integration project (`Projet d'Intégration`) for the 2018 World Cup companion platform.

## Project Structure

- [src/com/mycompany/myapp/](src/com/mycompany/myapp/) — Codename One application entry point (`MyApplication`)
- [src/com/mycompany/Entite/](src/com/mycompany/Entite/) — Domain models (`User`, teams, matches, players, venues)
- [src/com/mycompagny/Service/](src/com/mycompagny/Service/) — REST client services connecting to the Symfony backend
- [src/com/mycompany/gui/](src/com/mycompany/gui/) — Application forms and navigation views
- [src/com/codename1/uikit/materialscreens/](src/com/codename1/uikit/materialscreens/) — Material UI screens (`LoginForm`, `ProfileForm`, `StatsForm`, `WalkthruForm`)
- [image/](image/) — Team flags and player assets
- [build.xml](build.xml) & [codenameone_settings.properties](codenameone_settings.properties) — Codename One build configuration

## Requirements

- Java JDK 8+
- Apache Ant or NetBeans with the Codename One plugin
- Local Symfony backend (`Russia2018Symfony`) running on `http://127.0.0.1:8000`

## Building & Running

Open the project in NetBeans with Codename One installed and run the simulator, or build with Ant:

```bash
ant jar
```

## License

[MIT](LICENSE)
