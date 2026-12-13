# Winter 2026 Horror (packwiz)

Minecraft 1.21.1, NeoForge 21.1.268. Langsamer Horror um [frombelowland](https://modrinth.com/mod/outln.frombelowland), dazu Stalker (The Knocker, Cave Dweller), Dunkelheit und Klang (True Darkness, Sound Physics, AmbientSounds, Presence Footsteps), Taschenlampen, The Graveyard, YUNG's und Simple Voice Chat.

- belowland braucht 3 bis 4 Spieltage, bis es losgeht (`/belowland` für Befehle). Keine Sodium-Forks, kein Embeddium, kein OptiFine.
- Server: `-javaagent:packwiz-agent.jar=<Pack-URL>` vor `-jar server.jar` (NeoForge ServerStarterJar), nach der Jar `--installer 21.1.268 nogui`. Java 21.

## Ablauf

```sh
~/go/bin/packwiz modrinth add <slug>   # Mod hinzufügen, danach side prüfen
~/go/bin/packwiz refresh
git commit -am "Was geändert wurde"
git push origin HEAD                   # Forgejo
./push-github.sh                       # öffentliche Kopie für Server und Clients
```
