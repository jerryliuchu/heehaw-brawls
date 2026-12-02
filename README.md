# Heehaw Brawls

An online multiplayer 2D brawler built in Java with [Processing](https://processing.org/) as an AP Computer Science
capstone project (2022). Pick a knife, shotgun, sniper or SMG, join a room, and fight in **Deathmatch** or **King of the
Hill** on tile-based maps, with players and bullets synced through Firebase.

![The arena map](CapstoneProject/Assets/map.png)

**Demo video:** [watch on Google Drive](https://drive.google.com/file/d/1hmnNGkWWgbH-LIaGjj3Cqg1oUaBu1jiz/view?usp=sharing)

## Run it

You need Java (any recent JDK or JRE).

```sh
cd CapstoneProject
java -jar Game.jar
```

Run it from inside `CapstoneProject/` so the game can find its `Assets/` folder.

### Online play needs your own Firebase key

Rooms, players and bullets are synced through a Firebase Realtime Database. The game reads a Google service-account key
from `CapstoneProject/key.json` at startup (see `src/FireBaseStuff/RoomChooser.java`). That file is **never committed**:
create your own Firebase project, download a service-account key for it, save it as `CapstoneProject/key.json`, and
point `setDatabaseUrl(...)` in `RoomChooser.java` at your database.

## Source layout

| Folder | What's in it |
|---|---|
| `CapstoneProject/src/FireBaseStuff` | Entry point (`Main`), room chooser, and the player and bullet data synced through Firebase |
| `CapstoneProject/src/Screens` | Menu, game-mode and weapon selection, instructions, death and post-match screens |
| `CapstoneProject/src/Players`, `Weapons`, `Tiles` | Avatars and collisions, the four weapons, and the tile map |
| `CapstoneProject/Assets` | Sprites, tiles, backgrounds and sounds |
| `CapstoneProject/doc` | Javadoc and the UML diagram |

## Credits

Built by Jerry Chu with two classmates (names coming soon) for the HHS AP Computer Science capstone. This is a cleaned
copy of the original class repository,
[HHSAPCompSci2021/capstoneproject-capstone-julian-jerry-stephen-hehehehaw](https://github.com/HHSAPCompSci2021/capstoneproject-capstone-julian-jerry-stephen-hehehehaw),
with the full commit history kept and a leaked service-account key removed from every commit.
