# 🎮 Ultimatní Hra - Wiki

Vítej v dokumentaci projektu **Ultimatní Hra**!  Jedná se o semestrální projekt 2D hry vytvořené v **C++** s využitím frameworku **SDL**.

---

## 📋 Obsah

1. [Přehled projektu](#přehled-projektu)
2. [Technologický stack](#technologický-stack)
3. [Architektura](#architektura)
4. [Rychlý start](#rychlý-start)
5. [Struktura projektu](#struktura-projektu)
6. [Aktuální stav vývoje](#aktuální-stav-vývoje)
7. [Příspěvek do projektu](#příspěvek-do-projektu)
8. [Užitečné zdroje](#užitečné-zdroje)

---

## Přehled projektu

**Ultimatní Hra** je 2D hra s následujícími charakteristikami: 

- 🎨 **Grafika**:  SDL-based rendering
- 🎮 **Gameplay**: Multiplayer podpora (single-player a server-client architektura)
- 🤖 **AI**:  Základní AI systém pro nepřátele
- 🌍 **Obsah**: Procedurálně generovaný svět
- 🔊 **Audio**: Zvukový engine
- 🖥️ **UI**: RmlUI-based UI systém (inventář, menu, HUD)

---

## Technologický stack

| Technologie | Účel | Verze |
|---|---|---|
| **C++** | Hlavní programovací jazyk | 97. 5% kódu |
| **SDL 2** | Grafika a vstup | - |
| **CMake** | Build systém | 2% konfigurace |
| **RmlUI** | UI framework | - |
| **Lua** | Skriptování | - |
| **FreeType** | Renderování fontů | - |
| **SDL_image** | Načítání obrázků | - |

---

## Architektura

Projekt je strukturován podle následujícího schématu:

```
UltimatniHra/
├── src/              # Zdrojové kódy
├── include/          # Header soubory
├── assets/           # Grafika, audio, textury
├── cmake/            # CMake moduly
├── Test/             # Testovací soubory
├── CMakeLists.txt    # Build konfigurace
└── README.md         # Základní informace
```

### Hlavní komponenty

- **Renderer**: SDL-based 2D renderovací engine
- **Entity System**: Základní konstrukt pro entity s dědičností
- **AI System**: Pathfinding a basic behaviour
- **Networking**: Server-client komunikace
- **UI Manager**: RmlUI integrace
- **Audio Engine**: Zvukový systém
- **World Generator**: Procedurální generace světa (Perlin noise)

---

## Rychlý start

### Požadavky

- [CMake](https://cmake.org/download/) 3.16+
- C++ kompilátor (MSVC, GCC, Clang)
- Git

### Instalace a build

```bash
# Klonování repozitáře
git clone https://github.com/spl1x1/UltimatniHra.git
cd UltimatniHra

# Vytvoření build adresáře
mkdir build
cd build

# Generování build souborů
cmake .. 

# Kompilace
cmake --build .  --config Release

# Spuštění
./UltimatniHra  # nebo na Windows: UltimatniHra.exe
```

---

## Struktura projektu

### `/src` - Zdrojové kódy
Obsahuje všechny implementační soubory (. cpp):
- Game engine jádro
- Renderingový systém
- AI logika
- Networking komponenty
- UI system
- World generation

### `/include` - Header soubory
Deklarace tříd a funkcí:
- Game headers
- Component definitions
- API definitions

### `/assets` - Herní obsah
- Grafika a textury (PNG, sprites)
- Audio soubory (zvuky, hudba)
- Mapovací data
- Konfigurace

### `/cmake` - Build konfigurace
- Custom CMake moduly
- Dependency management
- Compiler flags

---

## Aktuální stav vývoje

### ✅ Dokončeno
- Projektová struktura
- CMake konfigurace
- SDL integrace

### 🔄 V procesu
- Renderer
- Entity system
- Basic pathfinding

### 📋 TODO

1. 🎨 **Renderer** - 2D rendering engine
2. 🖥️ **UI systém** - inventář, menu, HP bar
3. ⏸️ **Pause** - zastavení procesů v menu
4. 🔊 **Audio engine** - zvuky a hudba
5. 🧵 **Multithreading** - synchronizace vláken
6. 🔌 **Network interface** - komunikace server/klient
7. 🌍 **Procedurální generace** - Perlin noise svět
8. 🏗️ **Generace struktur** - budovy a objekty
9. 👾 **Entity systém** - base class a dědičnost
10. 🧭 **Pathfinding** - základní navigace
11. 🤖 **AI systém** - chování nepřátel
12. 🖼️ **Assets** - grafika a animace
13. 🌐 **Networking** - synchronizace pozic

---

## Příspěvek do projektu

Pokud chceš přispět do projektu, sleduj tyto pokyny:

1. **Fork** repozitáře
2. Vytvoř **feature branch** (`git checkout -b feature/nova-funkcnost`)
3. Commituj své změny (`git commit -m 'Přidej novou funkcnost'`)
4. Push na branch (`git push origin feature/nova-funkcnost`)
5. Otevři **Pull Request**

### Coding standards

- Používej camelCase pro proměnné a metody
- Používej PascalCase pro třídy
- Dokumentuj komplexní funkce
- Pis komentáře v češtině nebo angličtině

---

## Užitečné zdroje

### Dokumentace
- 📖 [SDL 2 Documentation](https://wiki.libsdl.org/)
- 📖 [RmlUI Wiki](https://mikke89.github.io/RmlUiDoc/)
- 📖 [CMake Documentation](https://cmake.org/cmake/help/latest/)

### Tutoriály
- 🎥 [SDL 2 Tutorial Playlist](https://youtube.com/playlist?list=PLvv0ScY6vfd-RZSmGbLkZvkgec6lJ0BfX)
- 🎥 [SDL 3 Tutorials](https://glusoft.com/sdl3-tutorials/)
- 📚 [Game AI Beginner Guide](https://gamedev.net/tutorials/programming/artificial-intelligence/the-total-beginners-guide-to-game-ai-r4942/)

### Nástroje
- 🎨 [Aseprite](https://www.aseprite.org/) - pixel art editor
- 🖼️ [Itch.io Assets](https://itch.io/game-assets/tag-32x32) - herní assets
- 📋 [SDL Display Modes](https://www.studyplan.dev/sdl2/sdl2-display-modes) - rozlišení a okna

### Knihovny
- [SDL 2](https://github.com/libsdl-org/SDL)
- [SDL_image](https://github.com/libsdl-org/SDL_image)
- [RmlUI](https://github.com/mikke89/RmlUi)
- [FreeType](https://download.savannah.gnu.org/releases/freetype/)
- [Lua](https://github.com/coopeeo/lua-cmake-fork)

---

## 📞 Kontakt a dotazy

Máš dotazy nebo nápady? Otevři **Issue** v repozitáři!

---

**Poslední aktualizace**: 2025-12-11  
**Licence**:  Viz LICENSE soubor v repozitáři