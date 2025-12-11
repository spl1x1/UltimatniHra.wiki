# Architektura sprite systému

## Přehled

Sprite systém spravuje všechny vizuální reprezentace herních objektů - od jednoduchých statických sprite až po komplexní animované postavy. Systém je navržen pro flexibilitu a efektivitu pomocí interface pattern.

---

## Základní komponenty

### ISprite (Interface)

Abstraktní rozhraní definující základní chování všech sprite:

```cpp
class ISprite {
public:
    virtual ~ISprite() = default;

    // Interface Methods
    virtual void Tick(float deltaTime) = 0;

    // Setters
    virtual void setDirection(Direction newDirection) = 0;
    virtual void setAnimation(AnimationType newAnimation) = 0;

    // Getters
    virtual std::tuple<std::string, SDL_FRect*> getFrame() = 0;
    [[nodiscard]] virtual int getWidth() const = 0;
    [[nodiscard]] virtual int getHeight() const = 0;
};
```

**Klíčové metody:**
- `Tick(deltaTime)` - Aktualizuje animaci sprite
- `setDirection(direction)` - Nastavuje směr sprite (UP, DOWN, LEFT, RIGHT, OMNI)
- `setAnimation(animation)` - Mění typ animace (IDLE, RUNNING, ATTACK1, atd.)
- `getFrame()` - Vrací název textury a SDL\_FRect pro aktuální frame
- `getWidth()` / `getHeight()` - Vrací rozměry sprite

---

## Enum typy

### AnimationType

```cpp
enum class AnimationType {
    NONE,      // Žádná animace
    IDLE,      // Stání
    RUNNING,   // Běh
    ATTACK1,   // První útok
    ATTACK2,   // Druhý útok
    INTERACT,  // Interakce
    DYING      // Smrt
};
```

### Direction

```cpp
enum class Direction {
    OMNI,   // Všesměrový (nemění se podle směru)
    UP,     // Nahoru
    DOWN,   // Dolů
    LEFT,   // Vlevo
    RIGHT   // Vpravo
};
```

---

## Pomocné třídy

### SpriteRenderingContext

Vnitřní třída spravující animační stav a rendering data:

**Atributy:**
- `textureName` - Základní název textury
- `activeAnimation` - Aktuální typ animace
- `direction` - Aktuální směr sprite
- `frameTime` - Akumulátor času pro animaci
- `frameCount` - Počet framů v animaci
- `frameDuration` - Délka jednoho framu (sekundy)
- `currentFrame` - Index aktuálního framu (1-based)
- `SpriteWidth` / `SpriteHeight` - Rozměry sprite
- `FrameSpacing` - Mezera mezi framy v spritesheet

**Klíčové metody:**
- `Tick(deltaTime)` - Posouvá animaci
- `getTexture()` - Vrací základní název textury
- `getFrameRect()` - Vrací SDL\_FRect pro aktuální frame
- `attachActiveAnimation(texture)` - Přidá suffix animace k názvu textury
- `attachActiveDirection(texture)` - Přidá suffix směru k názvu textury
- `attachFrameNumber(texture)` - Přidá číslo framu (pro speciální případy)

---

### SpriteContext

Statická helper třída pro převod enum na stringy:

```cpp
class SpriteContext {
public:
    static std::string animationTypeToString(AnimationType type);
    static std::string directionTypeToString(Direction type);
};
```

**Příklad výstupu:**
- `AnimationType::RUNNING` → `"RUNNING"`
- `Direction::UP` → `"UP"`

---

## Typy sprite implementací

### 1. Komplexní animované sprite (Player)

Pro entity s více animacemi a směry:

```cpp
class PlayerSprite : public ISprite {
    SpriteRenderingContext renderingContext = SpriteRenderingContext(
        "player",           // textureName
        Direction::DOWN,    // defaultní směr
        0.1f,              // frameDuration (10 FPS)
        8,                 // frameCount
        96,                // spriteWidth
        96,                // spriteHeight
        0.0f,              // frameSpacing
        0.0f               // yOffset
    );

public:
    void Tick(float deltaTime) override;
    void setDirection(Direction newDirection) override;
    void setAnimation(AnimationType newAnimation) override;
    std::tuple<std::string, SDL_FRect*> getFrame() override;
    [[nodiscard]] int getWidth() const override;
    [[nodiscard]] int getHeight() const override;
};
```

**Naming convention textúr:**
```
player_RUNNING_DOWN_1.png
player_RUNNING_DOWN_2.png
...
player_IDLE_UP_1.png
```

---

### 2. Jednoduché animované sprite (Tree)

Pro objekty s jednoduchou animací bez směrů:

```cpp
class TreeSprite : public ISprite {
    SpriteRenderingContext renderingContext = SpriteRenderingContext(
        "tree",            // textureName
        Direction::OMNI,   // všesměrový
        0.2f,             // frameDuration (5 FPS)
        16,               // frameCount
        96,               // spriteWidth
        64,               // spriteHeight
        0.0f,             // frameSpacing
        0.0f              // yOffset
    );

public:
    void Tick(float deltaTime) override;
    void setDirection(Direction newDirection) override {}; // prázdná implementace
    void setAnimation(AnimationType newAnimation) override {}; // prázdná implementace
    std::tuple<std::string, SDL_FRect*> getFrame() override;
    [[nodiscard]] int getWidth() const override;
    [[nodiscard]] int getHeight() const override;
};
```

**Naming convention textúr:**
```
tree.png  // Jediná textura se všemi framy horizontálně
```

---

### 3. Multiton sprite (Water)

Pro opakované instance stejného sprite (tiles):

```cpp
class WaterSprite {
    static std::list<std::unique_ptr<WaterSprite>> instances;
    static std::shared_mutex multitonMutex;
    static float lastDeltaTime;

    SpriteRenderingContext renderingContext = SpriteRenderingContext(
        "water",
        Direction::OMNI,
        0.2f,
        4,
        32,
        32,
        0.0f,
        0.0f
    );

public:
    std::tuple<std::string, SDL_FRect*> getFrame();

    static int getInstanceCount();
    static WaterSprite* getInstance(int id);
    static void Tick(float deltaTime);
    static void Init();
    static void Destroy();
};
```

**Použití:**
```cpp
// Inicializace
WaterSprite::Init();

// Update všech instancí najednou
WaterSprite::Tick(deltaTime);

// Přístup k instanci
auto frame = WaterSprite::getInstance(0)->getFrame();
```

---

## Návod pro vytvoření nového sprite

### Krok 1: Určete typ sprite

**Komplexní animovaný** (hráč, nepřátelé):
- Více animací (IDLE, RUNNING, ATTACK)
- Více směrů (UP, DOWN, LEFT, RIGHT)
- Používá `setDirection()` a `setAnimation()`

**Jednoduchý animovaný** (stromy, budovy):
- Jedna smyčka animace
- Všesměrový (OMNI)
- Prázdné implementace `setDirection()` a `setAnimation()`

**Multiton** (voda, opakující se tiles):
- Sdílená animace pro všechny instance
- Statické metody pro správu

---

### Krok 2: Vytvořte header soubor

**Příklad pro komplexní sprite** (`MyCharacterSprite.hpp`):

```cpp
#ifndef MYCHARACTERSPRITE_HPP
#define MYCHARACTERSPRITE_HPP

#include "Sprite.hpp"

class MyCharacterSprite : public ISprite {
    SpriteRenderingContext renderingContext = SpriteRenderingContext(
        "mycharacter",     // Název textury
        Direction::DOWN,   // Výchozí směr
        0.1f,             // Frame duration
        8,                // Počet framů
        64,               // Šířka
        64,               // Výška
        0.0f,             // Frame spacing
        0.0f              // Y offset
    );

public:
    void Tick(float deltaTime) override;
    void setDirection(Direction newDirection) override;
    void setAnimation(AnimationType newAnimation) override;
    std::tuple<std::string, SDL_FRect*> getFrame() override;
    [[nodiscard]] int getWidth() const override;
    [[nodiscard]] int getHeight() const override;
};

#endif
```

---

### Krok 3: Implementujte CPP soubor

**Příklad pro komplexní sprite** (`MyCharacterSprite.cpp`):

```cpp
#include "MyCharacterSprite.hpp"

void MyCharacterSprite::Tick(float deltaTime) {
    renderingContext.Tick(deltaTime);
}

void MyCharacterSprite::setDirection(Direction newDirection) {
    renderingContext.setDirection(newDirection);
}

void MyCharacterSprite::setAnimation(AnimationType newAnimation) {
    renderingContext.setActiveAnimation(newAnimation);
}

std::tuple<std::string, SDL_FRect*> MyCharacterSprite::getFrame() {
    std::string texture = renderingContext.getTexture();
    texture = renderingContext.attachActiveAnimation(texture);
    texture = renderingContext.attachActiveDirection(texture);
    return {texture, renderingContext.getFrameRect()};
}

int MyCharacterSprite::getWidth() const {
    return renderingContext.getWidth();
}

int MyCharacterSprite::getHeight() const {
    return renderingContext.getHeight();
}
```

---

### Krok 4: Připravte textury

**Pro komplexní sprite:**
```
assets/sprites/mycharacter_IDLE_DOWN.png     (spritesheet 8 framů horizontálně)
assets/sprites/mycharacter_IDLE_UP.png
assets/sprites/mycharacter_IDLE_LEFT.png
assets/sprites/mycharacter_IDLE_RIGHT.png
assets/sprites/mycharacter_RUNNING_DOWN.png
...
```

**Pro jednoduchý sprite:**
```
assets/sprites/tree.png  (všechny framy horizontálně)
```

**Struktura spritesheet:**
```
[Frame1][Frame2][Frame3]...[FrameN]
```

---

## Integrace se systémem

### Do Entity

```cpp
class MyEntity : public Entity {
public:
    MyEntity() {
        sprite = std::make_unique<MyCharacterSprite>();
    }
};
```

### Do Structure

```cpp
class MyStructure : public IStructure {
    StructureRenderingComponent _renderingComponent;

public:
    MyStructure(int id, Coordinates topLeftCorner, const std::shared_ptr<Server>& server)
        : _renderingComponent(std::make_unique<MyStructureSprite>(), topLeftCorner) {
    }
};
```

---

## Technické poznámky

### Animační systém

- **Frame indexing**: 1-based (první frame = 1)
- **Frame looping**: Automaticky se vrací na frame 1 po dosažení `frameCount`
- **Delta time**: Animace je nezávislá na FPS díky `deltaTime`

### Naming conventions

**Komplexní:**
```
{texture}_{ANIMATION}_{DIRECTION}
```

**Jednoduchý:**
```
{texture}
```

**Multiton s frame number:**
```
{texture}_{frameNumber}
```

### Thread safety

- `WaterSprite` používá `std::shared_mutex` pro thread-safe přístup
- Standardní sprite nejsou thread-safe (každá entita má vlastní instanci)
- `lastDeltaTime` v `WaterSprite` zabraňuje vícenásobnému tickování za frame

### Výkon

- Sprite používají `std::unique_ptr` pro automatickou správu paměti
- SDL\_FRect je cachován v `SpriteRenderingContext`
- Texture string je konstruován on-demand v `getFrame()`

---

## Příklady použití

### Změna animace

```cpp
playerSprite->setAnimation(AnimationType::RUNNING);
```

### Změna směru

```cpp
playerSprite->setDirection(Direction::UP);
```

### Update a rendering

```cpp
// Update
playerSprite->Tick(deltaTime);

// Získání frame dat
auto [textureName, frameRect] = playerSprite->getFrame();

// Render
SDL_RenderTexture(renderer, textures[textureName], frameRect, &destRect);
```

---

## Doporučené postupy

- ✅ Používejte konzistentní naming convention pro textury
- ✅ Nastavte správný `frameDuration` pro plynulou animaci
- ✅ Pro statické objekty použijte `frameCount = 0`
- ✅ Používejte `Direction::OMNI` pro objekty bez směrů
- ✅ Implementujte prázdné metody u jednoduchých sprite
- ❌ Neměňte animaci každý frame (kontrolujte změnu)
- ❌ Nezapomeňte volat `Tick()` pro animované sprite
- ❌ Nepoužívejte multiton pro entity (pouze pro tiles)